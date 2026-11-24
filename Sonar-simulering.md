# Sonar-simulering

**Status:** Steg 1 med numerisk simulator og steg 2 med en enkel raylib-visualisering er implementert på branchen `sonar`. Modellen er ikke kalibrert eller validert med sonaropptak fra basseng.

## Formål og omfang

Simulatoren skal gjøre det mulig å undersøke lydveier, returtid og multipath for Ping360 i et basseng. Første steg er en separat C++17-beregningskjerne med et kommandolinjeprogram, bygget med CMake. Et eget VS Code-arbeidsområde gir oppgaver for bygging, kjøring, testing og debugging; manuell CMake-/CLion-bruk er også dokumentert.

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

Lydveier kan også hentes direkte fra C++-API-et uten filskriving. Visualiseringen bruker disse dataene. Eksporten nekter å overskrive eksisterende resultatfiler; en ny kjøring bruker en ny resultatmappe. Skrivingen er ikke atomisk for hele filsettet, så I/O-feil kan etterlate ufullstendige filer.

## Oppsett i VS Code på Windows

[Sonar.code-workspace](https://github.com/Sub-Horizon-NTNU/AUV/blob/sonar/Sonar.code-workspace) åpner simulatorprosjektet. Microsoft C/C++ og CMake Tools er anbefalte utvidelser og er installert på det kontrollerte oppsettet. Et nytt utsjekk klargjøres fra roten av kode-repoet med:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File '.\sonar simulering\scripts\dev.ps1' -Action Setup
```

[Oppsettskriptet](https://github.com/Sub-Horizon-NTNU/AUV/blob/sonar/sonar%20simulering/scripts/dev.ps1) finner eksisterende GCC, CMake, Ninja, CTest og GDB via `PATH` eller en installert CLion-verktøypakke. Det laster ikke ned verktøy. Manglende verktøy må installeres før Setup kjøres igjen. Personlige verktøystier skrives i lokale, Git-ignorerte editorfiler. Eksisterende filer som ikke eies av skriptet, bevares og stopper oppsettet.

Ctrl+Shift+B bygger prosjektet. «Tasks: Run Task» gir blant annet `Sonar: Run`, `Sonar: Scan` og `Sonar: Test`. Kjøring og skanning lager nye resultatmapper automatisk. F5 er konfigurert som `Sonar: Debug simulator`, med bygging før start. Tidligere `output/debug-current` flyttes til en unik mappe under `output/debug-history`; resultatene slettes ikke. Nye debugresultater skrives i `output/debug-current`. Byggemappen er `build-vscode`, atskilt fra det opprinnelige manuelle bygget.

README beskriver oppgavene, terminalkommandoer, regenerering av lokale editorfiler og håndtering av eksisterende konfigurasjon. Arbeidsområdet må være betrodd for å kjøre prosjektoppgaver; eventuell Workspace Trust-bekreftelse forutsetter tillit til prosjektet.

## Raylib-visualisering, steg 2

VS Code-oppgaven **Tasks: Run Task → Sonar: Visualize** bygger og åpner visualiseringen. Fra repo-roten er tilsvarende kommando:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File '.\sonar simulering\scripts\dev.ps1' -Action View
```

Første bygg trenger Git og nettverkstilgang for å hente offisiell raylib 6.2, låst til commit `02566453880e06bec97f5b8160fa6fe1e98397ca`. Kilden lagres i den ignorerte byggemappen; ingen global raylib-installasjon utføres. Visualiseringen trenger C-kompilator og OpenGL 3.3. Det vanlige kommandolinjebygget har `SONAR_BUILD_VIEWER=OFF`, henter ikke raylib og trenger ikke C-kompilator. `View` slår visualiseringen på; andre byggehandlinger i hjelpeskriptet slår den av.

Programmet viser ett ping med 3D-, topp- og sidevisning. Venstre/høyre piltast endrer hodevinkel, opp/ned velger ekko, og mellomrom pauser avspillingen. Knapper og en glidebryter gir avspilling på nytt og manuell fremdrift. Inspektøren viser lydvei, vist avstand (`lydvei / 2`), returtid i millisekunder og kontaktflater. Klikk i profilen velger nærmeste modellerte ankomst etter avstand; dette identifiserer ikke et ekko i måledata.

Cyan viser direkte profilbidrag og sonar/utgående puls, gult viser multipath-bidrag, fysisk lydvei/treff og returpuls. Lilla viser den tilsynelatende rettlinjede plasseringen, ikke et faktisk objekt; punktet kan ligge utenfor utsnittet. Fem sekunders avspilling er en pedagogisk nedbremsing, ikke fysisk bølgeutbredelse. Profilen bruker dB relativt til sterkeste kanalbin i gjeldende ping, med gulv ved −60 dB; verdiene er ikke kalibrerte akustiske dB.

Et enkelt utkastpanel endrer bassengmål, sonarposisjon, rekkevidde og maksimalt antall utgående kontaktpunkter. **Apply draft** validerer verdiene samlet; ugyldige verdier beholder siste gyldige simulering. **Reload config** leser konfigurasjonsfilen på nytt, eller eksempelstandardene dersom ingen fil ble oppgitt. Endringer i panelet lagres ikke til fil. Programmet viser ikke et helt 360°-sonarbilde og leser ikke ekte sonardata. README beskriver kontrollene og manuelt bygg.

## Numerisk kontroll 2026-11-24

Kontrollen gjelder [implementasjonscommit `9c5c44c`](https://github.com/Sub-Horizon-NTNU/AUV/commit/9c5c44c95c9501bacfbb26b6d166e85afc3627a7), Windows og CLion 2024.3.2 med medfølgende GCC 13.1.0, CMake 3.30.5 og Ninja, i Debug-oppsett.

- Bygging uten kompilatoradvarsler og 3 av 3 CTest-tester bestått. Den numeriske testen dekker sju grupper: direkte/multipath, skrå refleksjon, rekkevidde/blindsone, vertikal stråle/orientering, hjørner/lukkede lydveier, koeffisientgrenser og ugyldig konfigurasjon.
- Formatteringskontroll bestått for seks C++-filer med medfølgende clang-format 20.0.0git.
- Et uavhengig analytisk oppsett med 8 meter til første vegg ga vist avstand 8, 18, 28 og 38 meter, med samlet lydvei 16, 36, 56 og 76 meter og tilsvarende returtider.
- Uavhengig kontroll av en full eksempelskanning omfattet 50 852 ekko/lydveier og 240 000 avstandsbin. Punktene lå i boksen, tur/retur-lengdene stemte med rapportert lydvei og tid, og energikanalene var endelige og ikke-negative.
- Gjenbruk av resultatmappe ble avvist uten endring av eksisterende ekkofil.

Dette dokumenterer programvare og numeriske sammenhenger innenfor modellen. Det dokumenterer ikke fysisk nøyaktighet i et basseng eller funksjon på AUV-en. Gjentakbare kommandoer finnes i README.

## Kontroll av VS Code-oppsett 2026-11-24

Kontrollen gjelder [miljøcommit `9dc0c89`](https://github.com/Sub-Horizon-NTNU/AUV/commit/9dc0c892128ecb0a7d8b2770f777038f70f34802) på Windows PowerShell 5.1, med VS Code 1.147.0, C/C++ 1.35.6 og CMake Tools 1.25.10. Eksisterende GCC 13.1.0, CMake 3.30.5, Ninja og GDB 15.2 fra CLion-verktøypakken ble brukt; ingen manglende komponenter måtte lastes ned.

Gjentatt Setup, bevaring av ikke-administrerte editorfiler, rent oppsett/bygg, 3 av 3 CTest, nye resultatmapper ved gjentatt kjøring, 400-vinklers skanning og arkivering av debugresultater ble kontrollert. GDB fra kommandolinjen stoppet ved `main.cpp` og avsluttet programmet normalt. Det betrodde arbeidsområdet med C++-/CMake-visninger ble observert i VS Code; GUI-snarveier og F5 ble ikke prøvd gjennom hele forløpet. C++-beregningene og CMake-filene er uendret, og den tidligere numeriske kontrollen beholder sitt opprinnelige omfang.

## Kontroll av visualisering 2026-11-24

[Implementasjonscommit `4acdeef`](https://github.com/Sub-Horizon-NTNU/AUV/commit/4acdeeffcec3a9f4ffff08f72faad00c177fa874) bestod 4 av 4 CTest med visualiseringen aktivert og 3 av 3 i et nytt bygg uten visualisering, på samme Windows-verktøyoppsett. Modelltestene dekker blant annet pulsmarkør, transformert tilsynelatende plassering, mellomlagring av ping, ugyldige utkast, vinkelomslag og tomme ekkolister. Bygg-, formatterings- og PowerShell-parsekontroller bestod. En åttebilders OpenGL-kjøring ble gjennomført og skjermbildet visuelt kontrollert; det interaktive vinduet ble også åpnet og observert. Automatiserte tester av mus/tastatur er ikke utført. Beregningskjernen er uendret; dette etablerer ikke fysisk nøyaktighet i et basseng.

## Sonarbilde, scattering og grov bølgefront

Visningen sammenligner nå raytracing med et simulert 400-vinklers sonarbilde. Bildet og profilen bruker samme referanse over hele skannet. Kanalene All, Direct, Multipath og Particles kan sammenlignes; klikk velger nærmeste kvalifiserte modellerte ekko. Gain og span endrer bare visningen.

Panelet Scattering gir valg mellom den opprinnelige modellen og en ruhetsavhengig tilnærming. Glatte flater gir primært speilende retur nær rett innfall; ruhet gir et forenklet diffust bidrag. API-standardene beholder legacy uten partikler, mens eksempelkonfigurasjonen bruker 0,15 mm RMS ruhet og 1024 punktspredere. Partiklene er repeterbare, enkeltspredende representasjoner av partikler/bobler, ikke en kalibrert vannmodell. Det koherente energileddet bygger på kvadratet av en tilnærmet amplitudefaktor; mottakerloben og diffus retur er heuristikker. Gyldighetsbegrensninger og ligninger er beskrevet i README.

Wavefront viser en grov geometrisk front i et 36 × 7 strålenett. Fronten følger utgående segmenter med avstand c*t og en egen enveis klokke, langsomt avspilt. Dette er ikke et trykkfelt og inkluderer ikke interferens, brytning, diffus forgrening eller partikkelspredte fronter. Den stopper ved siste beholdte kontakt; manglende videre tegning betyr ikke fysisk absorpsjon.

Implementasjonscommit [cac4c46](https://github.com/Sub-Horizon-NTNU/AUV/commit/cac4c46eaeb3673eb2e3ae03cdbe82ae06a90545) bestod 5/5 tester med visualisering og 3/3 uten. Uavhengig review og CSV-kontroll omfattet 51 799 ekko, derav 955 volumbidrag, og 240 000 bin. Skjermbilder av begge moduser ble kontrollert. Dette er numerisk programvareverifikasjon, ikke bassengvalidering. CSV har nye typefelt og en separat volume_intensity-kanal; detaljer finnes i README.

Faglig grunnlag: [Hansen, UiO 2021, side 3–4](https://www.uio.no/studier/emner/matnat/ifi/IN3015/h24/curriculum/sonar_introduction_2021_compressed.pdf) og [Delft, avsnitt 4.2.3](https://ocw.tudelft.nl/wp-content/uploads/Reader_chapter_4_01.pdf).
## Begrensninger og videre steg

Flateekko bruker tilbakeførte lydveier; valgfrie partikkelbidrag bruker rette tur-retur-veier. Den dekker ikke alle asymmetriske multipath-veier eller rent speilende lukkede returveier. Interferens, diffraksjon, sidelober, detaljert overflateruhet og elektronikk er utelatt. Det beregnes ikke et frekvensavhengig bølgefelt ved 750 kHz.

Ekko som ankommer før 0,75 meter beholdes som geometridata, men undertrykkes i profilen. Dette gjelder også om pulshalen ville passert grensen. Pulsbidrag utenfor maksimal rekkevidde klippes. Skanningen inkluderer ikke bevegelse eller opptakstidsstempler.

Steg 2 omfatter den enkle visualiseringen og utkastpanelet. Syntetiske IMU-/DVL-data og sensorfusjon er videre arbeid. En full AUV-modell inngår ikke i dette simulatoromfanget.

## Kilder

- [Blue Robotics: Ping360-spesifikasjoner](https://bluerobotics.com/store/sonars/imaging-sonars/ping360-sonar-r1-rp/) — nominelle strålebredder, rekkevidde og motoroppløsning.
- [Ping360-protokollen](https://docs.bluerobotics.com/ping-protocol/pingmessage-ping360/) — vinkel og samplet ekkostyrke; simulatoren bruker eget dataformat.
- [Cerqueira mfl.: raytracing for sonar-simulering](https://arxiv.org/abs/2001.03539) — faglig bakgrunn, ikke en påstand om at denne implementasjonen gjenskaper artikkelens simulator.
