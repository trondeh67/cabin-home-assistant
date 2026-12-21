# ADR-0002: Frostsikring av bod via redundante temperatursensorer

**Dato:** 2025-05-23
**Status:** Akseptert
**Beslutningstaker:** Trond Erling

## Kontekst

Bod inneholder bereder som er eneste varmekilde i rommet.
Sikom skrur av bereder i sparemodus. Ved langvarig fravær
i vintermåneder er det risiko for frostskade om temperaturen
faller for lavt.

Dette er den eneste sikkerhetskritiske funksjonen i systemet
— konsekvens ved feil er potensiell frostskade, ikke bare
ukomfort.

## Beslutning

Automatisk frostsikring aktiverer bereder når temperaturen
i bod faller under konfigurerbar terskel (standard 10°C),
med hysterese som skrur bereder av igjen ved 12°C.

Logikken er kun aktiv når anlegget er i sparemodus (idle)
— ikke under forhåndsoppvarming eller full drift der Sikom
allerede styrer bereder.

**Temperatursensorer (redundant oppsett):**
- Dedikert temperatursensor i bod
- Verisure røykvarsler med temperatursensor i bod
- Laveste avleste verdi brukes som beslutningsgrunnlag

**Varsling:**
- Push-melding til alle familiemedlemmer med HA-app
  når frostsikring aktiveres

**Konfigurerbart i GUI:**
- Nedre terskel for aktivering (standard 10°C)
- Øvre terskel for deaktivering (standard 12°C)

## Begrunnelse

- Bereder er eneste varmekilde i bod —
  ingen passiv oppvarming fra andre kilder
- Redundante sensorer eliminerer enkeltpunkt-
  feil i den sikkerhetskritiske målingen
- Laveste verdi som beslutningsgrunnlag gir
  konservativ og sikker logikk
- Hysterese mellom 10°C og 12°C forhindrer
  unødvendig av/på-sykling av bereder
- Terskel på 10°C gir margin til Verisures
  varsling på 9°C — HA reagerer først

## Fallback ved HA-nedetid

HA-nedetid er akseptert risiko med to uavhengige fallbacks:

1. **Verisure** varsler eier ved 9°C —
   eksternt system uavhengig av HA
2. **Sikom** kan betjenes manuelt uavhengig av HA

Terskelrekkefølge ved synkende temperatur:

| Terskel | System | Handling |
|---------|--------|----------|
| 10°C | HA | Aktiverer bereder automatisk (primær) |
| 9°C | Verisure | Varsler eier (fallback) |

## Alternativer vurdert

- **Én temperatursensor:** Avvist — enkeltpunkt-
  feil i sikkerhetskritisk funksjon er uakseptabelt
- **Fast bereder i sparemodus:** Avvist —
  unødvendig energibruk store deler av året
- **Verisure-varsel som eneste sikring:** Avvist —
  varsel krever manuell handling, ikke automatisk
  respons

## Konsekvenser

- Avhengighet av HA for automatisk respons —
  dekket av fallback-strategi
- Push-varsling sikrer bevissthet i familien
  når frostsikring aktiveres
- Konfigurerbare terskler gjør løsningen
  tilpasningsdyktig uten kodeendringer
- Logikken er deaktivert under aktiv bruk —
  ingen konflikt med Sikom-styring

## Implementasjonsnotat: oppstartsatferd

HA fyrer `numeric_state`-triggere når en sensor går fra
`unavailable` til en numerisk verdi (recorder-restore ved
oppstart). Dette er ikke en ekte terskelkryssing, men HA
kan ikke skille de to tilfellene via triggerkonfigurasjon
(`for:`-varighet hjelper ikke — timeren starter fra
overgangsøyeblikket, og restore skjer typisk ~1 minutt
etter oppstart).

**Valgt løsning:** `bereder_av`-automatiseringen sjekker
`trigger.from_state.state not in ['unavailable', 'unknown']`
før varselet sendes. Sikom-kommandoen sendes uansett
(idempotent). Varselet undertrykkes kun ved restore.

**Konsekvens:** `bereder_av` har ikke `homeassistant: start`-trigger.
Dersom HA krasjer akkurat idet bereder skulle slukkes, og
boden er varm ved neste oppstart, vil bereder stå på til
temperaturen igjen synker under 10°C og stiger over 12°C.
Akseptert risiko — Verisure varsler uavhengig ved 9°C.

## Implementasjonsnotat: kald bod ved avreise (2026-12-21)

`forlat_hytta` slår bereder av uten å se på temperaturen i bod. Var
boden allerede under terskelen da, skjedde det ingen ny kryssing, og
`bereder_pa` utløste aldri — bereder kunne stå av i kald bod. Det
samme gjaldt hvis en Sikom-kommando gikk tapt.

**Løsning:** `bereder_pa` utløses i tillegg:
- 1 minutt etter at `hytte_status` blir `ledig` (etter avreise eller
  avbrutt planlegging)
- hver time kl. xx:17 så lenge en av sensorene er under terskelen —
  sendes stille (ingen push), kun som ny kommando i tilfelle den forrige
  gikk tapt. Minutt 17 er valgt for å unngå kollisjon med
  Sikom-kommandoer på hele timer.

## Revisjon 2026-12-21: to nivåer og bekreftet varsling

**Problem:** I streng kulde klarer bereder ikke alltid å få boden over
av-terskelen. Temperaturen svinger da rundt på-terskelen, og hver
kryssing ga et nytt push-varsel — mye støy uten ny informasjon.
Samtidig er det viktigste å vite at Sikom faktisk har slått på bereder,
noe HA ikke kan lese.

**Beslutning:**

| Nivå | Terskel (standard) | Handling |
|------|--------------------|----------|
| 1 – frostvakt | `bod_frostvakt_temp_pa` (10 °C) | Bereder på. Ett varsel med knappen «Sjekket: bereder er på». Én påminnelse etter 2 t hvis ubekreftet. Deretter stille til begge sensorene er over `bod_frostvakt_temp_av`. `forlat_hytta` slår ikke bereder av mens boden er under av-terskelen, så en bekreftelse gjelder fortsatt etter avreise. |
| — Verisure | 9 °C | Uavhengig fallback ved HA-nedetid (uendret) |
| 2 – frostalarm | `bod_frostalarm_temp` (5 °C) | Bereder holder ikke boden varm — noen må til hytta. Kritisk varsel (Android: `alarm_stream`, iPhone: critical) som går gjennom stille modus, gjentas hver time til bekreftet. Over når begge sensorene er minst 1 °C over terskelen. |

Varsellåser (`input_boolean.bod_frostvakt_aktiv/_bekreftet`,
`bod_frostalarm_aktiv/_bekreftet`) gjenopprettes ved omstart. Bekreftelse
fra én telefon fjerner varselet fra alle.

**Begrensninger:**
- Bekreftelsen er menneskelig — HA kan ikke lese Sikom. Strømmåleren som
  kunne bekreftet bereder automatisk finnes bare i Sikom-appen.
- Påminnelsen på nivå 1 bruker `for: 2 t`; en HA-omstart i det vinduet
  nullstiller ventetiden, og påminnelsen kan da utebli.

## Revisjon 2026-12-21 (2): robusthet ved feil

- **Google Assistant SDK-feil stopper ikke lenger frostvakten.** Varselet
  sendes før Sikom-kommandoen, og kommandoen har `continue_on_error`.
  Tidligere ga en utløpt Google-innlogging verken bereder eller varsel.
- **Varsellåsene nullstilles på sensorene som har verdi.** Å kreve begge
  sensorene over terskelen gjorde at en utilgjengelig sensor (f.eks.
  Verisure-skyen nede) holdt låsen på — og neste kuldeperiode ga da ikke
  varsel.
- **Sensorutfall varsles** (`bod_sensor_helse`): én sensor uten verdi i
  2 t betyr at redundansen er borte; begge betyr at frostsikringen er
  blind.

## Revisjon 2026-12-21 (3): bereder av ved avreise kun når boden er varm

`forlat_hytta` (og dermed `avbryt_planlegging`) slår bereder av bare når
alle bod-sensorer med verdi er over `bod_frostvakt_temp_av`. Ellers står
bereder på, og `bod_frostvakt_bereder_av` slår den av når boden er varm
nok. Tidligere slo avreise bereder av uansett; var varsellåsen allerede
på, kom det da ikke nytt varsel når boden ble kald.
