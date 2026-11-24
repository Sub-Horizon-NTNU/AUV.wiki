# Software

**Status:** Farkostens samlede teknologistakk og programvaregrensesnitt er under planlegging. En separat numerisk sonar-simulator er implementert som utviklingsverktøy.

## Formål

Forklare hvordan programvaren settes opp, kjøres og henger sammen.

## Foreslått funksjonsdeling

- Drivere og kommunikasjon med sensorer og aktuatorer.
- Kalibrering og tilstandsestimering.
- Vision og annen persepsjon.
- Navigasjon og regulering.
- Oppdragsstyring og oppgavekontroll.
- Logging, replay og feilhåndtering.

Dette er funksjoner som må dekkes, ikke vedtatte programvarepakker.

## Oppsett og kjøring

Når første programvare er valgt, dokumenter:

1. Nødvendig maskinvare og programvareversjoner.
2. Installasjon og konfigurasjon.
3. Kommandoer for oppstart og stopp.
4. Hvordan oppsettet kontrolleres og hvor logger finnes.

## Kildefiler

### Vision

En [kandidatarkitektur for vision](Vision) beskriver første planlagte oppsett med stereokamera, NVIDIA Light ESS, Jetson Orin Nano Super 8 GB og Calibmar. Arkitekturen er under planlegging og er ikke ytelsesvalidert.

Dokumentasjonen er delt i [kandidatarkitektur](https://github.com/Sub-Horizon-NTNU/AUV/tree/main/vision/kandidatarkitektur) og [research](https://github.com/Sub-Horizon-NTNU/AUV/tree/main/vision/research). Research omfatter tidligere forslag, alternativer, kilder og testgrunnlag.

### Sonar-simulering

[Sonar-simulering](Sonar-simulering) beskriver steg 1 av en C++17-simulator for Ping360 i et rektangulært basseng. Den beregner et avgrenset sett direkte ekko og multipath-ekko, med full lydvei og avstandsprofil. Numeriske tester er gjennomført; bassengkalibrering og sammenligning med ekte sonaropptak gjenstår.

[Koden](https://github.com/Sub-Horizon-NTNU/AUV/tree/sonar/sonar%20simulering) ligger på branchen `sonar` i mappen `sonar simulering`, etter særskilt valgt plassering. Raylib-visualisering, konfigurasjonspanel og syntetiske IMU-/DVL-data er videre steg og er ikke implementert.

### Øvrig implementasjon

Kode og konfigurasjon legges i [software/](https://github.com/Sub-Horizon-NTNU/AUV/tree/main/software). Opprett egne sider for moduler når dere har innhold, og bruk [sidemalen](Slik-dokumenterer-vi).

## Neste steg

Avklar første programvarestakk og lag en repeterbar oppstart på utviklingsmaskinen.
