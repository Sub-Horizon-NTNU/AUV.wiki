# Vision

**Oppdatert:** 24. november 2026.

**Status:** Kandidatarkitektur under planlegging. Implementasjon og undervannsytelse er ikke validert.

## Formål og planlagt oppsett

Vision skal estimere objektposisjon, relevant orientering og et definert gripepunkt. Første oppsett planlegges med ett synkronisert stereopar, NVIDIA Light ESS på Jetson Orin Nano Super 8 GB og Calibmar for kamera-, hus- og stereokalibrering. Kameramodell, portutforming og programvareversjoner gjenstår å avklare.

Grunnkalibreringen lagres per fast optisk oppsett og lastes ved oppstart. Nye kalibreringer utføres ved relevante endringer. Husparametrene må kobles til validert korreksjon og rektifisering i den kjørende pipelinen.

## Pipeline

Synkroniserte bilder → optisk korreksjon og rektifisering → stereodybde og objektlokalisering → objektpunkter i 3D → gripepunkt i armrammen → gjentatte visuelle målinger under tilnærming.

Målinger må kvalitetskontrolleres og tidsstemples. Muligheten for egen finjustering av Light ESS er uavklart og er ikke en forutsetning for første oppsett.

## Dokumenter i repoet

| Dokument | Innhold |
| --- | --- |
| [Arkitektur og plan](https://github.com/Sub-Horizon-NTNU/AUV/blob/main/vision/kandidatarkitektur/ARKITEKTUR.md) | Komponenter, avklaringer og første gjennomføring |
| [Pipeline-rapport](https://github.com/Sub-Horizon-NTNU/AUV/blob/main/vision/kandidatarkitektur/PIPELINE.md) | Behandling fra kameraopptak til manipulatorgrensesnitt, med kilder |
| [Research](https://github.com/Sub-Horizon-NTNU/AUV/tree/main/vision/research) | Tidligere forslag, funn, alternativer og referanser |
| [Testgrunnlag](https://github.com/Sub-Horizon-NTNU/AUV/blob/main/vision/research/TESTPLAN.md) | Forsøk og målinger før arkitekturen valideres |

## Neste steg

Fastsett arbeidsavstand og toleranser, velg kamerarigg og hus, og valider geometrien mot uavhengige mål i vann. Deretter måles hele pipelinen på Jetson før en lokal gripetest.
