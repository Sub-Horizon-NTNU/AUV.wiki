# Sonar-simulering

**Status:** Steg 1 med numerisk simulator og steg 2 med en enkel raylib-visualisering er implementert på branchen `sonar`. Modellen er ikke kalibrert eller validert med sonaropptak fra basseng.

## Formål og omfang

Simulatoren skal gjøre det mulig å undersøke lydveier, returtid og multipath for Ping360 i et basseng. Første steg er en separat C++17-beregningskjerne med et kommandolinjeprogram, bygget med CMake. Et eget VS Code-arbeidsområde gir oppgaver for bygging, kjøring, testing og debugging; manuell CMake-/CLion-bruk er også dokumentert.

[Kode og eksempelkonfigurasjon](https://github.com/Sub-Horizon-NTNU/AUV/tree/sonar/sonar%20simulering) ligger i mappen `sonar simulering`, etter uttrykkelig valgt plassering. [README med oppsett, kommandoer og beregninger](https://github.com/Sub-Horizon-NTNU/AUV/blob/sonar/sonar%20simulering/README.md) er inngangen til bruk av programmet.

Bassengmål, sonarplassering, orientering og akustiske koeffisienter kan endres i en konfigurasjonsfil. Standardoppsettet på 10 × 5 × 3 meter er et regneeksempel. Faktiske bassengdimensjoner og materialdata er ikke avklart.

## Beregningsmodell

Bassenget er en rektangulær 3D-boks med homogent vann og konstant lydhastighet. Koordinatsystemet er høyrehendt, med z opp, bunn ved z=0 og vannoverflate ved z=`pool_depth_m`. Sonaren står stille. Den nominelle strålebredden er 2° horisontalt og 25° vertikalt, tilnærmet med et endelig antall vektede stråler.

API-standardmodusen `return_model=reciprocal` beholder den opprinnelige kompatibilitetsmodellen med automatisk reversert lydvei. Eksempelkonfigurasjonen bruker nå `receiver_paths`: speilende stråler må faktisk treffe en effektiv mottakerkule etter flatetreff og være innenfor mottakerens 2° × 25°-vifte. Bare første kvalifiserte speilende mottak per stråle beholdes. Diffuse bidrag kobles fra trefflaten til mottakersenteret direkte eller via maksimalt én ekstra speilende returflate med bildekildemetoden. Returveien tvinges ikke til å følge utgående vei baklengs.

For faktisk samlet lydvei L er returtiden L/c og vist avstand L/2. Samlet lengde begrenses til 2 × maksimal rekkevidde, og nøkkelen `max_outward_hits` begrenser i denne modusen alle utgående og returnerende veggkontakter samlet. `receiver_radius_m=0.05` er en ukalibrert effektiv fangståpning, ikke en målt Ping360-dimensjon; den må ligge innenfor bassenget. `return_reflections` tillater 0 eller 1 ekstra diffus-returvegg (standard 1). Speilende timing slutter ved kulens inngang, mens diffuse veier slutter i senteret. Den gamle sammenhengen 2s/c gjelder fortsatt når kompatibilitetsmodusen eksplisitt reverserer en vei med utgående lengde s.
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

Cyan viser direkte profilbidrag og sonar/utgående puls, gult viser multipath-bidrag, fysisk lydvei/treff og returpuls. Lilla viser den tilsynelatende rettlinjede plasseringen, ikke et faktisk objekt; punktet kan ligge utenfor utsnittet. Fem sekunders avspilling er en pedagogisk nedbremsing, ikke fysisk bølgeutbredelse. Bilde og profil deler sterkeste kombinerte bin i hele skanningen som referanse, med justerbar gain og spenn; verdiene er ikke kalibrerte akustiske dB.

Et enkelt utkastpanel endrer bassengmål, sonarposisjon, rekkevidde og maksimalt antall utgående kontaktpunkter. **Apply draft** validerer verdiene samlet; ugyldige verdier beholder siste gyldige simulering. **Reload config** leser konfigurasjonsfilen på nytt, eller eksempelstandardene dersom ingen fil ble oppgitt. Endringer i panelet lagres ikke til fil. Programmet viser nå et simulert 400-vinklers sonarbilde ved siden av geometrien; det leser ikke ekte sonardata. README beskriver kontrollene og manuelt bygg.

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

## Sonarbilde, spredning og forbedret bølgefront

Eksempelkonfigurasjonen aktiverer nå ruhet (0,15 mm RMS, 750 kHz) og 1024 seedede partikkelproksier; uten konfigurasjonsfil beholdes legacy-flater uten partikler. Ruhetsmodellen skiller koherent retur, diffus retur og videreføring med en begrenset relativ energifordeling; partikler gir bare rette enkeltspredte tur/retur-veier, ikke refleksjon fra homogent vann. [Hansen 2021, s. 3–4](https://www.uio.no/studier/emner/matnat/ifi/IN3015/h24/curriculum/sonar_introduction_2021_compressed.pdf) gir bakgrunn; README angir formler, kildebegrensninger og nye CSV-felt. Bildet har kanalene All/Direct/Multipath/Particles; klikk velger nærmeste modellerte ankomst, ikke en entydig fysisk bidragsyter.

Den statiske frontmodellen har 32 × 192 stråler (6144); animerte utsendinger bruker 8 × 64 med analytisk speiling i rektangulær geometri gjennom hele enveisvinduet Rmax/c. Den stopper ikke ved siste ekkokontakt; skjøter ved vegger kobler naboflater uten falske linjer gjennom veggen. Dette er en geometrisk illustrasjon uten trykk, interferens, energiamplitude, diffus forgrening eller partikkelspredte fronter.

Det native vindusoppsettet har minstestørrelse 1000 × 700, med Profile/Details/Settings lukket som standard. Musedrag i 3D roterer kameraet, hjulet zoomer og Reset tilbakestiller. Particle markers påvirker bare synlighet; spredningsfysikken endres under Settings. Play 360 scan bruker en separat illustrativ klokke (standard 10 sekunder per runde); manuell vinkel eller bildevalg pauser skanningen. Help/H forklarer direkte ekko, multipath, strålebredde og avstandsringer.

[Revisjon a658584](https://github.com/Sub-Horizon-NTNU/AUV/commit/a658584c17e1a642dc8e0b24b95cdac80ec34cc0) bestod 5/5 CTest, uavhengig review og formatteringskontroll. Vindusbilder fra 1000×700 til 1920×1080 ble kontrollert; full automatisert testing av GUI-inndata er ikke utført. Beregnings-/CSV-kontrollen fra [cac4c46](https://github.com/Sub-Horizon-NTNU/AUV/commit/cac4c46eaeb3673eb2e3ae03cdbe82ae06a90545) omfattet 51 799 ekko, inkludert 955 volumreturer, og 240 000 bin med endelige trekanalssummer, korrekte ID-er, avstander og tider. Dette er programvarekontroll, ikke bassengvalidering.
## Mottakerruter og flytting av sonar

**All returns** er på som standard og viser samme pings godtatte ruter samtidig, cyan ut og gult tilbake, med ankomstmarkører og antall. Auto-vinduet for alle returer er 2Rmax/c, med justerbar visningssyklus; valgt rute alene bruker faktisk ut-/totallengde som faseskille. Wavefront er fortsatt et separat ideelt enveisdiagnostikkbilde, ikke energitransporten til mottakeren.

**Move sonar** velger bassengrammens topputsnitt: TX/RX kan dras i XY med forhåndsvisning; slipp beregner én ny 400-vinklers stasjonær skanning. XY avgrenses med mottakeråpningens klaring, mens z, orientering, kanal og hodevinkel beholdes og utkastposisjonen synkroniseres. Escape eller overlegg avbryter forhåndsvisningen; høyde endres i Settings. Hver posisjon normaliserer bildet til sin egen skanntopp, så lysstyrke mellom posisjoner er ikke en absolutt energisammenligning eller dokumentert lokaliseringsnøyaktighet.

CSV beholder tidligere kolonner og legger til returtype, indeks for returstart, separate ut-/returlengder og mottaksvinkler. Energivektene og relativ skalering mellom speilende, diffuse og partikkelkanaler er heuristikker uten bassengkalibrering. [Aalto geometrisk akustikk](https://research.cs.aalto.fi/acoustics/virtual-acoustics/research/room-acoustics-modeling/69-geometrical-acoustics.html) og [COMSOL mottakerkule](https://doc.comsol.com/6.3/doc/com.comsol.help.aco/aco_ug_geometrical_aco.11.13.html) underbygger geometriprinsippene, ikke undervannskalibrering.

Implementasjonscommit `6b26359` bygget uten advarsler med Windows GCC 13.1/CMake 3.30.5 Debug og bestod 5/5 CTest, inkludert 12 numeriske grupper, ti filers formatteringskontroll og uavhengig review. Uavhengig 400-vinklers eksportkontroll omfattet 30 487 ekko (29 512 diffuse, 20 speilende og 955 volumreturer), faktiske lydveilenger, tid/rekkevidde, kontaktgrenser og endepunkter ved mottakeren. Skjermbilder med flyttekontroller ved 1000×700/1920×1080 og 3D/detaljer ble kontrollert; levende museflytting ble ikke testet. Eldre resultater gjelder sine historiske kodeversjoner; dette er fortsatt ikke bassengvalidering.
## Avspilling og estimert basseng

Playback gir Loop (på som standard), visningssyklus 1–30 sekunder, Auto eller fysisk visningsvindu 1–100 ms og valgfri relativ fading. Vinduet endrer ikke mottakerrekkevidden; TX-bredde 1–1000 µs er en utkastverdi som må brukes med Apply og endrer selve pulsen. Fading er en illustrativ transportproksi, ikke trykk. Ved 360-avspilling beholdes opptil 32 uforanderlige utsendingsøyeblikk med egen startretning/geometri og alder, ved en illustrativ visningsrate; gamle fronter roteres ikke med hodet.

Estimated pool bruker bare kombinerte intensitetsprofiler og opptaksbredder, med et rektangulært basseng og vannrett skann som prior. Den får ikke faktiske bassengmål, posisjon, ekkomerking eller lydveier. Hvite veggseksjoner er kandidater; målte bin filtreres med samme gain/spenn som Raw returns. Resultatet kan være delvis eller falle tilbake til rådata, og sammenhengende speilekko kan fortsatt lure metoden.

Den historiske eksempelvisningen i 0404a97 gav tre seksjoner: sideavstand 2,477 m mot 2,5 m faktisk, én ende 4,635 m mot 5 m (36,5 cm avvik), mens fjerde vegg ble utelatt. Implementasjonscommit `0404a97`, kontrollert 2026-11-25 bestod 6/6 CTest i optimalisert build-vscode. Dette er et avgrenset programvareeksempel, ikke generell lokaliseringsnøyaktighet eller bassengvalidering.

I gjeldende versjon gir Relaxed/Balanced (standard)/Strict ulike evidensgrenser og maskebredder på mellomlagrede skanninger, uten endring av gain eller fysikk. Balanced gav i sentrert eksempel fire avstander rundt 4,97/4,97/2,47/2,47 m mot 5/5/2,5/2,5 m faktisk; ved XY=(2,1,5) omtrent 7,97/1,97/3,46/1,47 m. Strict utelot den svake fjernveggen. Filteret tåler små hull og adskilte støttesekvenser, men beholder mye multipath på samme avstand og er ikke en generell klassifikator.

Coords sammenligner TX-forskyvning fra bassengsenteret i utledede veggakser nærmest lokale XY-akser. Motstående veggpar kreves; ukjente akser vises som `?`, og sann posisjon projiseres separat. Dette er ikke absolutt romposisjon eller et vedvarende kart. Play route besøker 48 punkter i en ellipse ved fast dybde, hvert 0,5 sekund, som separate 400-vinklers stasjonære skanninger; manuell Move stopper ruten.

[Revisjon 150c7a2](https://github.com/Sub-Horizon-NTNU/AUV/commit/150c7a2) bestod 7/7 CTest i optimalisert build-playback-opt, og et skjermbilde ved 1000×700 ble kontrollert. Avstandene er avgrensede eksempelresultater, ikke generell felt- eller lokaliseringsnøyaktighet.

## Begrensninger og videre steg

**Align sonar** viser et mottakersentrert topputsnitt med invers full sonarpose, +X opp og +Y venstre, som sonarbildet; **Pool frame** gjenoppretter bassengrammen. 3D/Side avslutter denne justeringen, og 3D forblir et fritt bassengkamera med sonarens akser (X rød, Y grønn, Z blå). Sparsomme bølgefrontpiler viser faktisk utbredelsesretning, cyan før og gult etter refleksjon; pillengden er en visuell markør, ikke energi eller trykk. [Revisjon 238c3c2](https://github.com/Sub-Horizon-NTNU/AUV/commit/238c3c27482d5283f0014f45f5387a9c57f80a01) bestod 5/5 tester og uavhengig review/formatteringskontroll; skjermbilder ble kontrollert, men automatiserte GUI-klikk ble ikke utført.

Mottakermodusen prøver et avgrenset sett faktiske speilende og diffuse returveier; valgfrie partikkelbidrag bruker rette tur-retur-veier. Endelig stråletetthet kan bomme på mottakeren, og høyereordens diffuse kjeder og alle mulige returveier er ikke dekket. Interferens, diffraksjon, sidelober, detaljert overflateruhet og elektronikk er utelatt. Det beregnes ikke et frekvensavhengig bølgefelt ved 750 kHz.

Ekko som ankommer før 0,75 meter beholdes som geometridata, men undertrykkes i profilen. Dette gjelder også om pulshalen ville passert grensen. Pulsbidrag utenfor maksimal rekkevidde klippes. Flytting beregner separate stasjonære skanninger; ingen dynamisk bevegelsesmodell eller opptakstidsstempler inngår.

Steg 2 omfatter den enkle visualiseringen og utkastpanelet. Syntetiske IMU-/DVL-data og sensorfusjon er videre arbeid. En full AUV-modell inngår ikke i dette simulatoromfanget.

## Kilder

- [Blue Robotics: Ping360-spesifikasjoner](https://bluerobotics.com/store/sonars/imaging-sonars/ping360-sonar-r1-rp/) — nominelle strålebredder, rekkevidde og motoroppløsning.
- [Ping360-protokollen](https://docs.bluerobotics.com/ping-protocol/pingmessage-ping360/) — vinkel og samplet ekkostyrke; simulatoren bruker eget dataformat.
- [Cerqueira mfl.: raytracing for sonar-simulering](https://arxiv.org/abs/2001.03539) — faglig bakgrunn, ikke en påstand om at denne implementasjonen gjenskaper artikkelens simulator.
