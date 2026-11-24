# Sonar-simulering

**Status:** Steg 1 er implementert på branchen `sonar` og numerisk kontrollert. Modellen er ikke kalibrert eller validert med sonaropptak fra basseng.

## Formål og omfang

Simulatoren skal gjøre det mulig å undersøke lydveier, returtid og multipath for Ping360 i et basseng. Første steg er en separat C++17-beregningskjerne med et kommandolinjeprogram, bygget med CMake og tilrettelagt for CLion.

[Kode og eksempelkonfigurasjon](https://github.com/Sub-Horizon-NTNU/AUV/tree/sonar/sonar%20simulering) ligger i mappen `sonar simulering`, etter uttrykkelig valgt plassering. [README med oppsett, kommandoer og beregninger](https://github.com/Sub-Horizon-NTNU/AUV/blob/sonar/sonar%20simulering/README.md) er inngangen til bruk av programmet.

Bassengmål, sonarplassering, orientering og akustiske koeffisienter kan endres i en konfigurasjonsfil. Standardoppsettet på 10 × 5 × 3 meter er et regneeksempel. Faktiske bassengdimensjoner og materialdata er ikke avklart.

## Beregningsmodell

Bassenget er en rektangulær 3D-boks med homogent vann og konstant lydhastighet. Koordinatsystemet er høyrehendt, med z opp, bunn ved z=0 og vannoverflate ved z=`pool_depth_m`. Sonaren står stille. Den nominelle strålebredden er 2° horisontalt og 25° vertikalt, tilnærmet med et endelig antall vektede stråler.

Ved hvert flatetreff beregnes et tilbakespredt ekko som følger hele lydveien tilbake. Strålen kan fortsette med speilende refleksjon til senere flater. For et treff etter samlet utgående avstand `s` blir:

- samlet lydvei `2s` meter;
- returtid `2s/c` sekunder, der `c` er lydhastigheten i m/s;
- vist avstand `s` meter;
- antall kontaktpunkter langs tur/retur `2k−1`, der `k` er antall utgående treff.

Første utgående treff merkes direkte ekko; senere treff merkes multipath. Merkingen er kjent informasjon fra simulatoren og er ikke en algoritme som klassifiserer ekte sonardata.

Ekkostyrken er en relativ energimodell med strålevekt, innfallsvinkel, refleksjons-/tilbakespredningsandeler, geometrisk spredning og absorpsjon. Verdiene er ikke kalibrerte trykkverdier eller Ping360-byteverdier. En vilkårlig referanse på 1 meter begrenser spredningsleddet nær sonaren. Ligning og koeffisientbetydning er beskrevet i README.

## Resultater og bruk

Programmet beregner ett ping eller alle 400 motorvinkler ved samme posisjon. CSV-eksporten inneholder:

| Fil | Innhold |
|---|---|
| `echoes.csv` | Lydvei, returtid, vist avstand, relativ styrke og direkte-/multipath-merking for hvert ekko. |
| `paths.csv` | Hele tur/retur-veien som ordnede 3D-punkter med flatenavn. Kobles til ekko med `ping_id` og `echo_id`. |
| `profiles.csv` | Avstandsprofil med separate direkte- og multipath-bidrag og summen av disse. |

Lydveier kan også hentes direkte fra C++-API-et uten filskriving. Dette er grunnlaget for den planlagte visualiseringen. Eksporten nekter å overskrive eksisterende resultatfiler; en ny kjøring bruker en ny resultatmappe. Skrivingen er ikke atomisk for hele filsettet, så I/O-feil kan etterlate ufullstendige filer.

## Numerisk kontroll 2026-11-24

Kontrollen gjelder [implementasjonscommit `9c5c44c`](https://github.com/Sub-Horizon-NTNU/AUV/commit/9c5c44c95c9501bacfbb26b6d166e85afc3627a7), Windows og CLion 2024.3.2 med medfølgende GCC 13.1.0, CMake 3.30.5 og Ninja, i Debug-oppsett.

- Bygging uten kompilatoradvarsler og 3 av 3 CTest-tester bestått. Den numeriske testen dekker sju grupper: direkte/multipath, skrå refleksjon, rekkevidde/blindsone, vertikal stråle/orientering, hjørner/lukkede lydveier, koeffisientgrenser og ugyldig konfigurasjon.
- Formatteringskontroll bestått for seks C++-filer med medfølgende clang-format 20.0.0git.
- Et uavhengig analytisk oppsett med 8 meter til første vegg ga vist avstand 8, 18, 28 og 38 meter, med samlet lydvei 16, 36, 56 og 76 meter og tilsvarende returtider.
- Uavhengig kontroll av en full eksempelskanning omfattet 50 852 ekko/lydveier og 240 000 avstandsbin. Punktene lå i boksen, tur/retur-lengdene stemte med rapportert lydvei og tid, og energikanalene var endelige og ikke-negative.
- Gjenbruk av resultatmappe ble avvist uten endring av eksisterende ekkofil.

Dette dokumenterer programvare og numeriske sammenhenger innenfor modellen. Det dokumenterer ikke fysisk nøyaktighet i et basseng eller funksjon på AUV-en. Gjentakbare kommandoer finnes i README.

## Begrensninger og videre steg

Modellen omfatter bare tilbakeførte tilbakespredningsveier. Den dekker ikke alle asymmetriske multipath-veier eller rent speilende lukkede returveier. Interferens, diffraksjon, sidelober, detaljert overflateruhet og elektronikk er utelatt. Det beregnes ikke et frekvensavhengig bølgefelt ved 750 kHz.

Ekko som ankommer før 0,75 meter beholdes som geometridata, men undertrykkes i profilen. Dette gjelder også om pulshalen ville passert grensen. Pulsbidrag utenfor maksimal rekkevidde klippes. Skanningen inkluderer ikke bevegelse eller opptakstidsstempler.

Steg 2 er en raylib-applikasjon som visualiserer beregningene. Konfigurasjonspanel og syntetiske IMU-/DVL-data er planlagt videre arbeid. Ingen av disse er implementert i steg 1. En full AUV-modell inngår ikke i dette simulatoromfanget.

## Kilder

- [Blue Robotics: Ping360-spesifikasjoner](https://bluerobotics.com/store/sonars/imaging-sonars/ping360-sonar-r1-rp/) — nominelle strålebredder, rekkevidde og motoroppløsning.
- [Ping360-protokollen](https://docs.bluerobotics.com/ping-protocol/pingmessage-ping360/) — vinkel og samplet ekkostyrke; simulatoren bruker eget dataformat.
- [Cerqueira mfl.: raytracing for sonar-simulering](https://arxiv.org/abs/2001.03539) — faglig bakgrunn, ikke en påstand om at denne implementasjonen gjenskaper artikkelens simulator.
