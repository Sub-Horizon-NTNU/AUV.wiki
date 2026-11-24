# Software

**Status:** Planlegging — teknologistakk og programvaregrensesnitt er ikke valgt.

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

### Implementasjon

Kode og konfigurasjon legges i [software/](https://github.com/Sub-Horizon-NTNU/AUV/tree/main/software). Opprett egne sider for moduler når dere har innhold, og bruk [sidemalen](Slik-dokumenterer-vi).

## Neste steg

Avklar første programvarestakk og lag en repeterbar oppstart på utviklingsmaskinen.
