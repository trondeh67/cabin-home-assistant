# ADR-0001: Tidsbasert forhåndsstyring av hytteoppvarming

**Dato:** 2025-05-23
**Status:** Akseptert
**Beslutningstaker:** Trond Erling

## Kontekst

Hytta (tømmerhytte) har tre varmesystemer med ulike
oppvarmingstider og integrasjonsmuligheter:

- Daikin varmepumpe — native HA-integrasjon, lang
  oppvarmingstid, må starte tidlig
- Sikom gulvvarme inkl. bereder — ingen API, styres
  via Google Home, middels oppvarmingstid
- Mill panelovner — native HA-integrasjon, rask respons

Hytta forlates også for dagsturer der normal varme
skal opprettholdes — Verisure-alarm er derfor ikke
egnet som trigger for varmestyring.

## Beslutning

Tidsbasert forhåndsstyring med konfigurerbare
oppstartsoffset per varmekilde, trigget av manuelt
angitt ankomsttidspunkt i HA-dashboard.

**Standardoppsett:**
- Daikin starter 48 timer før ankomst
- Sikom (inkl. bereder) starter 24 timer før ankomst
- Mill starter 8 timer før ankomst

**Modi:**
- **Sparemodus:** Minimumstemeraturer, bereder av
- **Forhåndsoppvarming:** Trinnvis oppstart per offset
- **Full drift:** Alle kilder på driftstemperatur

**Konfigurerbart i GUI:**
- Driftstemperatur per varmekilde per modus
- Timer-offset per varmekilde før ankomst

**Grensesnitt:**
- Knapp: Angi ankomsttidspunkt → starter forhåndsoppvarming
- Knapp: Avbryt ankomst → tilbake til sparemodus
- Knapp: Tving full drift → umiddelbar oppstart
- Knapp: Forlat hytta → alt til sparemodus
  (erstatter ankomstknapper når anlegget er i drift)

## Begrunnelse

- Ulike oppvarmingstider krever ulik ledtid —
  sekvensiell oppstart gir komfort ved ankomst
  uten overdreven energibruk
- Verisure egner seg ikke som trigger da hytta
  forlates for dagsturer med normal varme
- Manuelt angitt tidspunkt er eneste pålitelige
  kilde til faktisk ankomsttidspunkt
- Enkel brukerflate skjuler kompleksiteten —
  én handling setter hele sekvensen i gang

## Kjent risiko og akseptert avveiing

Google Home-kall til Sikom skjer uovervåket,
typisk midt på natten. Ingen tilbakemelding på
at kommando er utført. Konsekvens ved feil er
kald gulvvarme ved ankomst — ikke kritisk.
Testet og funnet tilstrekkelig stabilt.

Daikin og Mill bekrefter tilstand via native
integrasjon og er ikke utsatt for samme risiko.

## Alternativer vurdert

- **Manuell styring via separate apper:** Avvist —
  krever aktiv handling per system, ingen
  koordinering, ikke egnet for forhåndsstyring
- **Verisure som trigger:** Avvist — hytta forlates
  for dagsturer der normal varme skal opprettholdes
- **Fast tidsstyring (klokkeslett):** Avvist —
  ankomsttidspunkt varierer, fast plan gir
  unødvendig energibruk eller kald hytte

## Konsekvenser

- Krever at ankomsttidspunkt angis aktivt —
  ingen automatisk deteksjon
- Avhengighet av Google Home for Sikom alene
- Fleksibel og energieffektiv løsning som
  skalerer med endringer i bruksmønster
- Offsetter og temperaturer kan justeres uten
  å endre automatiseringslogikken
