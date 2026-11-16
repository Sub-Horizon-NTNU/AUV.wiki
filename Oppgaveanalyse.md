> **Status: Foreløpig analyse.** Dette er et planleggingsgrunnlag, ikke vedtatte komponentvalg eller endelige konkurransekrav. Kontroller kildene mot valgt konkurranseår.

[Tilbake til oppgaver og krav](Oppgaver-og-krav)

# AUV: oppgaveanalyse, arkitektur og prioritering

Dato: 16. november 2026.

## Beslutningsgrunnlag

Målet er en pålitelig første AUV som løser hovedoppgaver, med ambisiøse utvidelser når testresultatene tillater det. Dette er en teknisk vurdering, ikke en endelig innkjøpsliste eller en bekreftelse på framtidige konkurranseregler. Budsjett, teamkapasitet, byggetid, eksisterende komponenter og ønsket kjøretøystørrelse er foreløpig ukjent.

Oppgavegrunnlaget er de vedlagte introduksjonene for 2024 og 2025. Begge inneholder foreløpige oppgaveideer. Farger, geometri, mål og scoring skal derfor kontrolleres mot håndboken for konkurranseåret. Håndboken for 2027 står fortsatt som «COMING SOON» på den offisielle siden ved gjennomgangen.

Kilder:

- 2024-primeren (grunnlagsdokument; PDF ikke vedlagt), spesielt side 5-14.
- 2025-primeren (grunnlagsdokument; PDF ikke vedlagt), spesielt side 8-17.
- [2026-oppgaver](https://robonation.gitbook.io/robosub-resources/section-3-autonomy-challenge/3.2-task-descriptions).
- [2026-kjøretøykrav](https://robonation.gitbook.io/robosub-resources/section-5-rules-and-requirements/5.3-vehicle-requirements).
- [2026-oppgavespesifikasjoner](https://robonation.gitbook.io/robosub-resources/section-5-rules-and-requirements/5.4-competition-specifications).
- [Offisiell 2027-side](https://robosub.org/programs/2027/).

Vanskelighet vurderes fra 1 til 5: 1 = enkel funksjon på en fungerende plattform; 3 = betydelig integrasjon og bassengtesting; 5 = krevende samspill mellom persepsjon, navigasjon og mekanikk. Dette er relative vurderinger. Alle oppgavene forutsetter en sikker, trimmet og regulerbar AUV. «Basis» betyr en enklere løsning på oppgaven, ikke garanterte poeng etter en framtidig poengtabell.

## Anbefalingen

Bygg én AUV rundt stabil bevegelse, pålitelig lokalisering, fast frontstereo, bunnkamera og enkel oppgaveprogramvare. Legg til en separat markørslipper tidlig. Utvikle akustisk mottaker og enkel oppgavemekanikk mens basisplattformen testes. Bruk én enkel manipulator til første plukk-og-lever-demonstrasjon. Klargjør mekaniske fester, kraft, nettverk og massebudsjett for større ambisjoner, inkludert en eventuell arm nummer to.

En andre arm, stereo på begge armer, bildedannende sonar og full omgivelsesrekonstruksjon er mulige utvidelser. Ingen av oppgavebeskrivelsene dokumenterer at disse er nødvendige for å løse hovedoppgavene. Hver utvidelse må gi en målbar gevinst som forsvarer integrasjon, strøm, varme, oppdrift, vekt og testarbeid.

## Oppgaveoversikt

| Oppgave eller støttefunksjon | Forekomst i vedlegg | Basis / avansert vanskelighet | Foreslått prioritet |
|---|---|---|---|
| Pre-qualification | 2024 s. 14; 2025 s. 17 | 3 / 3 | Første komplette demonstrasjon |
| Start med tilfeldig orientering | 2024 s. 5; 2025 s. 8 | 2-3 / 3 | Etter vanlig gatepassering |
| Gate og valg som skal huskes | 2024 s. 6; 2025 task 1, s. 10 | 3 / 3-4 | Første oppgave |
| Style-rotasjon | Tillegg til gate begge år | Yaw 3 / roll-pitch 5 | Sen bonus |
| Path-markører | 2024 s. 7 og 13; 2025 s. 9 | 2-3 / 3 | Tidlig støtte til overganger |
| Hydrothermal Vent / Buoy | 2024 s. 8 | 4 / 4 | Gjenbrukbar ferdighet, åravhengig |
| Navigate the Channel / Slalom | 2025 task 2, s. 11 | 4 / 4 | Etter stabil synsbasert navigasjon |
| Bins / Drop a BRUV | 2024 s. 9; 2025 task 3, s. 12 | 3 / 4 | Tidlig poengoppgave |
| Torpedoes / Tagging | 2024 s. 10; 2025 task 4, s. 13 | 4 / 5 | Etter presis stasjonsholding |
| Akustisk søk etter pinger | Begge år, spesielt octagon | 4 / 5 | Start mottakerutvikling tidlig |
| Finne og sentrere ved octagon | 2024 s. 11-12; 2025 task 5, s. 14-15 | 3-4 / 4 | Etter akustisk/visuelt søk |
| Samle, sortere og levere | Samme octagonoppgave | 5 / 5 | Én gjenstand først |
| Return Home | 2025 task 6, s. 16 | 4 / 5 | Når overgangene er pålitelige |

## Analyse av hver oppgave

### 1. Pre-qualification

**Oppgaven:** Begge introduksjoner viser en autonom rute gjennom en gate, rundt en markør og tilbake. Fullstendig manøver og gyldighetskrav må hentes fra den relevante håndboken.

**Hardware:** Basisplattform, trykksensor, IMU, frontkamera, lokal posisjonsestimering og nok reguleringsautoritet til å følge ruten. DVL er en nyttig del av den planlagte løsningen, men er ikke dokumentert som et påbud i vedleggene.

**Software:** Estimering av posisjon og orientering, dybde- og retningsregulering, waypoint-kjøring, deteksjon av gate/markør, og en oppdragssekvens med tydelig fullføring og tidsavbrudd.

**Vanskelighet 3/5:** Dette blir den første testen av hele systemkjeden. En forhåndskjent testbane gjør persepsjonen enklere, men avslører kalibreringsfeil, drift og ustabil regulering.

**Første testmål:** Gjennomfør samme manøver autonomt flere ganger uten tether-data eller operatørinngrep. Mål faktisk bane og feil ved vendepunkt og retur med en uavhengig referanse.

### 2. Start med tilfeldig orientering

**Oppgaven:** Coin flip kan gi omtrent 90 eller 180 graders startorientering i forhold til gate/startområdet.

**Hardware:** IMU, frontkamera og kontrollert yaw. Oversiktlig frontsyn og en sikker søkerotasjon er mer verdifullt enn flere armer.

**Software:** Startsekvens som først etablerer dybde og stabilitet, søker etter gaten, identifiserer riktig gate og deretter stiller inn innflygingen. Oppdraget må bruke det tillatte startgrunnlaget i årets regler; det skal ikke være avhengig av ekstern informasjon mens kjøringen pågår.

**Vanskelighet 2-3/5:** Moderate tillegg til en fungerende gateoppgave. Viktigste feil er at systemet starter framdrift før det har kontroll på orienteringen, eller låser på feil struktur.

**Første testmål:** Samme gateoppgave fra flere startretninger, uten å endre navigasjonslogikken mellom forsøkene.

### 3. Gate og konsistent oppgavevalg

**Oppgaven:** Passer gaten og gjør et valg som får betydning senere. I 2024 knyttes valget til retning/farge; i 2025 til reef shark/sawfish. Symbolene og betydningen skal ligge i konfigurasjon, ikke bygges inn i mekanikken.

**Hardware:** Fast frontkamera eller stereopar, hensiktsmessig lys, IMU, trykksensor og regulerbar framdrift. Kjøretøyets faktiske volum med parkerte armer må få plass med margin.

**Software:** Finn stolper og fri åpning, gjenkjenn riktig side/symbol, estimer avstand og innflygingsretning, og styr gjennom. Lagre oppgavevalget i felles oppdragstilstand. Bekreft passering med flere observasjoner eller en kombinasjon av geometri og forflytning.

**Vanskelighet 3/5:** Moderat visuell oppgave, men deteksjon alene er utilstrekkelig. Kameravinkel, skygger og kroppens bredde må regnes med. Et tapt mål på kort avstand trenger en planlagt håndtering.

**Første testmål:** Gjentatte passeringer fra varierende avstand og sideforskyvning, uten berøring, og med korrekt lagret valg.

### 4. Style: yaw, roll og pitch

**Oppgaven:** Ekstra rotasjoner ved gateoppgaven. Skisser og bonusnivåer er åravhengige.

**Hardware:** Yaw kan ofte gjennomføres med basisframdriften. Full roll/pitch krever tilstrekkelig moment i de aktuelle aksene, kontroll over oppdrift/tyngdepunkt, og mekanikk som tåler orienteringen. Antall thrustere alene avgjør ikke hvilke bevegelser som kan styres.

**Software:** Rotasjonsbane, robust orienteringsrepresentasjon, kontinuerlig opptelling av rotasjon, og tilbakegang til en stabil tilstand. Håndter at DVL-bunnlås og kameramål kan falle bort under manøveren.

**Vanskelighet:** Yaw 3/5, store roll/pitch-manøvre 5/5. Dette kan utfordre sensorer, kontroll og trim samtidig.

**Prioritet:** Sen bonus. Ikke la bonusmanøvre bestemme hele første kjøretøy hvis de svekker stabilitet og testframdrift.

### 5. Path-markører og overgang mellom oppgaver

**Oppgaven:** Bunnmarkører gir retning mot neste oppgave. De er navigasjonsstøtte; 2025-vedlegget sier uttrykkelig at path ikke gir poeng i seg selv.

**Hardware:** Nedovervendt kamera og lys med dekning under kjøretøyet. DVL hjelper med bevegelse mellom observasjoner. Monter kamera slik at markørslipper eller arm ikke dekker det.

**Software:** Segmentering av markøren, estimering av lengdeakse, og valg mellom de to retningene langs aksen ved hjelp av oppdragskontekst. Deretter søk etter neste oppgave. Markøren gir ikke nødvendigvis avstand eller et nøyaktig målpunkt.

**Vanskelighet 2-3/5:** Bildedelen kan være enkel. Den vanskelige delen er tvetydig retning og en trygg overgang når neste objekt ikke er synlig.

**Første testmål:** Finn markøren fra flere vinkler, velg riktig retning og gå over til et avgrenset søk uten å fortsette ukontrollert.

### 6. Hydrothermal Vent / Buoy, 2024

**Oppgaven:** Finn en rød bøye og sirkle rundt i valgt retning. Den erstattes av slalom i 2025-vedlegget.

**Hardware:** Frontsyn, lokal bevegelsesestimering og kontrollert sideveis bevegelse/yaw. Stereo hjelper med å holde avstand og oppdage sammenstøtsfare.

**Software:** Deteksjon og sporing, relativ avstandsregulering og en sirkelbane rundt objektet. Bekreft fullført omrunding gjennom bevegelsen rundt bøyesenteret. En 360-graders rotasjon av selve AUV-en er ikke det samme som å sirkle rundt bøyen.

**Vanskelighet 4/5:** Krever kontroll av avstand og framdrift mens synsvinkelen endres. Målet kan bevege seg eller forsvinne fra kameraet.

**Prioritet:** Egen oppgave bare dersom årets bane krever den. Ferdighetene relativ posisjonering og sideveis bevegelse kan uansett gjenbrukes.

### 7. Navigate the Channel / Slalom, 2025 task 2

**Oppgaven:** Naviger mellom eller under grupper av vertikale rør slik den endelige årsutgaven beskriver. 2025-primeren oppgir at mål og plassering fortsatt er under avklaring.

**Hardware:** Frontstereo med passende synsfelt, dybdesensor, IMU, DVL og god lateral kontroll. Sonar kan undersøkes som støtte, men er ikke et dokumentert krav.

**Software:** Skill rørene fra hverandre, estimer frie korridorer, planlegg med hele kjøretøyets volum og sikkerhetsmargin, og spor passerte hindergrupper. Armer skal parkeres innenfor den planlagte profilen.

**Vanskelighet 4/5:** Tynne og ensartede rør kan gi svak stereodybde. Rørene kan svaie. Feil assosiasjon mellom rørene gir feil bane selv om hver deteksjon er riktig.

**Første testmål:** Passer én hindergruppe uten berøring, deretter flere grupper med varierende avstand og dybde. Utvid til bonusvarianten etter stabil grunnpassering.

### 8. Ocean Temperatures / Bins og Drop a BRUV, 2025 task 3

**Oppgaven:** Slipp markører i en boks. I 2024 velges riktig rød/blå halvdel; i 2025 gir sentrert plassering mer poeng i primeren. Navnet BRUV betyr ikke at teamet må bygge et fungerende undervannsvideokamera: primeren beskriver markørslipp.

**Hardware:** Bunnkamera, enkel markørslipper med uavhengig utløsning for de planlagte markørene, dybdesensor og stabil horisontal posisjonering. Utform markørene etter årets mål- og massekrav. En manipulatorarm er ikke nødvendig for et vanlig slipp.

**Software:** Finn boksen/riktig område, sentrer slippunktet relativt til utløseren, vent til hastigheten er liten og slipp. Kameraplassering og utløseroffset må kalibreres. Bekreft utløsning med sensor hvis mulig, og treff med syn når det er synlig.

**Vanskelighet 3/5 for grovt treff, 4/5 for presis plassering.** Strømning og markørens synkebane kan gi feil etter slippet. DVL-høyde over bassengbunn er ikke automatisk høyde over en opphøyd boks eller et bord.

**Første testmål:** Gjentatte treff fra valgt slipphøyde. Endre én parameter om gangen og logg hastighet, høyde og treffpunkt.

### 9. Mapping / Torpedoes og Tagging, 2025 task 4

**Oppgaven:** Skyt konkurranseprosjektiler gjennom tavleåpninger. I 2024 varierer åpningene og samme kart kan ikke gi poeng flere ganger. I 2025 avhenger foretrukket rekkefølge av dyret valgt ved gaten. «Mapping» er oppgavetemaet i 2024; vedlegget sier ikke at oppgaven krever et fullstendig SLAM-kart.

**Hardware:** Frontstereo eller kalibrert frontkamera med kjent tavlegeometri, fast og repeterbar utskyter, tilstrekkelig antall skudd, og stabil posisjonering. En fast utskyter med kjent retning gjør armmontert sikting unødvendig i første versjon.

**Software:** Finn tavle og åpninger, identifiser mål, estimer tavlens orientering, plasser utskyteraksen mot valgt åpning og vent på liten bevegelse før avfyring. Husk hvilket mål som er forsøkt/fullført. Kalibrer bane og sikteoffset under vann.

**Vanskelighet 4/5 for stor åpning, 5/5 for liten åpning og bonuskrav.** Synsfeil, mekanisk variasjon og prosjektilbane summeres. Å se senteret i kamerabildet betyr ikke at utskyteren peker gjennom det.

**Første testmål:** Dokumenter repeterbarheten til utskyteren i en fast testrigg før den integreres. Test deretter stor åpning mens AUV-en holder posisjon. Prosjektiler og hastighet skal oppfylle konkurransens sikkerhetskrav.

### 10. Akustisk pinger-navigasjon

**Oppgaven:** Finn retningen mot en pinger som hjelper AUV-en fram til oppgavestedet. Begge år bruker pinger ved octagon; andre pingerplasseringer er åravhengige.

**Hardware:** En egen mottakerkjede med hydrofoner, forsterkning, passende filtrering og synkronisert sampling. Mitt utgangspunkt er en kalibrert array med fire hydrofoner og kjent geometri; valget må verifiseres mot nødvendig retningsdekning. Full 3D-retning krever egnet geometri og håndtering av tvetydigheter. Strømforsyning, vibrasjoner og thrusterstøy må tas med i plasseringen.

**Software:** Oppdag riktige pulser, filtrer på aktuell frekvens, estimer retning fra tids- eller faseforskjeller, forkast usikre ekko og naviger mot kilden. Bruk flere posisjoner og kamera til å bekrefte oppgavestedet. Passiv lytting til en ukjent utsendelsestid gir ikke uten videre metrisk avstand til pinger.

**Vanskelighet 4/5, robust oppgavelokalisering med refleksjoner 5/5.** Bassengvegger gir multipath og kan gjøre den sterkeste ankomsten misvisende.

**Prioritet:** Utvikle mottakeren tidlig, selv om full integrasjon kommer senere. Dette er et selvstendig elektronikksystem med egen testkurve. Vanlig aktiv bildedannende sonar og passiv pingerlytting er ulike funksjoner.

Et fire-hydrofonoppsett med TDOA er også beskrevet i [Stanford-teamets egen rapport for 2025](https://robonation.org/app/uploads/sites/4/2025/07/RS25_TDR_Stanford-University-AUV-compressed.pdf). Det er et implementasjonseksempel, ikke bevis på en garantert løsning for deres kjøretøy.

### 11. Octagon: finne, sentrere og eventuelt stige opp

**Oppgaven:** Lokaliser octagon-området og bordet under det. Både 2024- og 2025-primeren beskriver pinger og innsamlingsområde. Hvilke enkle delhandlinger som gir poeng, inkludert oppstigning, skal bestemmes fra årets håndbok; grunnleggende oppstigning er eksplisitt beskrevet i 2026.

**Hardware:** Akustisk mottaker, front- og bunnsyn, dybdesensor, DVL og kontrollert vertikal framdrift. Et oppovervendt kamera kan gi bedre direkte observasjon av overflaterammen hvis testene viser at eksisterende kameraer ikke ser den.

**Software:** Akustisk grovsøk, visuell bekreftelse av riktig bord/ramme, sentrering og kontrollert stigning med riktig oppdragsstatus. Begrens risikoen for å overflate utenfor tillatt område.

**Vanskelighet 3-4/5 etter at området er funnet.** Å høre en pinger er ikke nok til å vite at kjøretøyets fulle volum er innenfor octagon. Bunnlås og syn kan endres nær overflaten.

**Første testmål:** Finn bordet og hold en stabil arbeidsposisjon. Legg bare til oppstigning som konkurransehandling hvis relevant håndbok tillater og belønner den.

### 12. Collect Samples / Ocean Cleanup: plukke, sortere og levere

**Oppgaven:** I 2024 plukkes prøver representert ved PVC-strukturer. I 2025 viser primeren søppelobjekter, to samlekasser og bonus for sortering. Objektformer og mål er ikke en endelig mekanisk spesifikasjon i disse introduksjonene.

**Hardware:** Én enkel arm eller annen egnet griper, leddfeedback, kloåpningsmåling og strøm-/momentbegrensning eller kraftmåling. Myke eller tilpassede fingre kan øke toleransen. Arbeidsområdet må være synlig for et kamera; et armkamera legges til hvis skrogsynet blir blokkert. Konstruksjonen må tåle kontakt uten stor kameraforskyvning eller ustabilitet. Beregn trim med arm utstrakt og objekt i kloen.

**Software:** Segmenter objektet, estimer tilgjengelig gripegeometri, velg gripepunkt og innflyging, samordne ROV og arm, lukk kontrollert og bekreft grep. Flytt til kassen, slipp og bekreft levering. Oppdater antall først etter en pålitelig leveringsbekreftelse. Strømspiss alene er ikke bevis på at riktig objekt er grepet.

**Vanskelighet 5/5:** Dette er den mest krevende integrasjonsoppgaven. Dere kan lykkes med deteksjon, armbevegelse og klo hver for seg og likevel mislykkes når de kombineres.

**Første testmål:** Ett kjent objekt, én kurv, én arm og ingen sortering. Bygg videre til flere former, korrekt kurv og flere leveringer. Stereo på armene kan gi lokal dybde og flere synsvinkler, men legger til kalibrering og synkronisering. To armer kommer etter et repeterbart ettarmsgrep hvis oppgaven gir dem en faktisk fordel.

**Leddvalg:** Skulder + klorotasjon + åpning/lukking er en aktuell testprototype når AUV-en gjør grovplasseringen. Legg til albue dersom rekkevidde, innflygingsretning eller kollisjonskrav viser behov. Verken to eller tre armledd garanterer vilkårlig gripestilling. CAD og bassengtest skal dokumentere dekning av de faktiske gripeposisjonene.

### 13. Opptelling og bonusrotasjoner etter levering

**Oppgaven:** 2025-primeren knytter antall rotasjoner til antall gjenstander i samlekassene.

**Hardware:** Ingen nødvendig ny oppgavemekanikk utover dokumentert rotasjonskontroll og sensorer for å bekrefte levering.

**Software:** Skill mellom oppdaget, grepet, forsøkt levert og bekreftet levert. Tell bekreftede leveringer og gjennomfør riktig rotasjon. Ved usikker telling må strategien ha et eksplisitt valg om bonusforsøket.

**Vanskelighet 3/5 etter robust manipulering, men avhengig av en 5/5-oppgave.** Et feilaktig antall kan gjøre en korrekt rotasjon irrelevant.

**Prioritet:** Sen programvareutvidelse når hovedhandlingen er stabil.

### 14. Return Home, 2025 task 6

**Oppgaven:** Returner gjennom startgaten ved slutten av kjøringen.

**Hardware:** Samme navigasjonssensorer og frontsyn som ellers. DVL alene er ikke en feilfri posisjonsreferanse.

**Software:** Husk gaten eller dens kartposisjon, naviger til et område der den kan gjenkjennes, identifiser riktig gate og gjennomfør kontrollert passering fra retursiden. Hold styr på posisjonsusikkerhet og håndter tapt observasjon. Gjentatte like strukturer kan gi falsk gjenkjenning.

**Vanskelighet 4/5 på kort, oversiktlig rute; 5/5 etter en lang rute med få gjenkjennbare referanser.** Integrert hastighet og heading akkumulerer feil.

**Første testmål:** Kort ut-og-tilbake med synlig gate, deretter lengre ruter der gaten er ute av synet. Ikke gjør full SLAM til eneste vei til et tidlig returforsøk.

## Kontroll mot 2026

2026 viderefører gate, slalom, bins, torpedo, octagon og retur. Bins inkluderer samhandling med magnetiske sensorer for å slå av lys. Octagon bruker rollebaserte objekter og kurver, og har også handlinger knyttet til oppstigning og riktig orientering mot symboler. Pingerne hjelper til med torpedo- og octagonoppgavene. Dette styrker argumentet for konfigurerbar oppdragslogikk og utskiftbare verktøy. En liten magnetmodul med egnet rekkevidde kan være et alternativ til en komplisert arm for lysinteraksjonen; plasseringen må vurderes mot kompass og annen magnetfølsom instrumentering. Disse endringene erstatter ikke oppgaveanalysen fra vedleggene og er ingen antakelse om 2027. Se [2026-oppgavene](https://robonation.gitbook.io/robosub-resources/section-3-autonomy-challenge/3.2-task-descriptions).

## Samlet hardwarearkitektur

### A. Grunnplattform

| Del | Første utgave | Hvorfor / avgjørelse før innkjøp |
|---|---|---|
| Ramme og oppdrift | Modulær ramme, lavt tyngdepunkt, justerbar ballast, oppdrift etter reglene | Dokumenter trim med tom/full oppgavemekanikk og parkert/utstrakt arm |
| Framdrift | Vurder åtte thrustere i en dokumentert 6-DOF-geometri som utgangspunkt | Bekreft nødvendig kraft/moment og termisk/elektrisk kapasitet. Seks kan også være tilstrekkelig med egnet geometri og valgte funksjoner |
| Batteri og kraft | Batteri/BMS, sikringer, hovedbryting, overvåking og regulerte kraftskinner | Mål samtidige topper fra thrustere, klo, lys og compute; unngå at mekanikk resetter datamaskinen |
| Tetting og tilkoblinger | Servicevennlige trykkhus, gjennomføringer, lekkasjedeteksjon og testpunkter | Tilgjengelighet og repeterbar tetting bestemmer hvor mye dere får testet |
| Lavnivåkontroller | Egen kontroller for sensorer, thrustere og sikker tilstand | Den raske stabiliseringen må tåle at visionprosessen stopper |
| Hoveddatamaskin | Onboard CPU/GPU med lokal lagring og varmevei til omgivelsene | Velg etter målt kjøretid på realistiske kameradata, ikke bare modellens navn |

ArduPilots [offisielle framdriftsoversikt](https://ardupilot.org/sub/docs/sub-frames.html) viser at kontrollerbare akser avhenger av geometri. En vanlig seks-thruster «Vectored»-konfigurasjon har ikke den samme aksekontrollen som «Vectored_6DOF». Ikke anta at et bestemt thrusterantall alene betyr full orienteringskontroll.

### B. Sensorer og oppgavemoduler

| Del | Anbefalt rolle | Prioritet |
|---|---|---|
| IMU + trykksensor | Stabilisering, orientering og dybde | P0 |
| Fast frontstereo + lys | Gate, slalom, torpedotavle, objekter og visuell bevegelse | P0 |
| Nedovervendt kamera + lys | Path, bins, arbeidsbord og slippunkt | P0 |
| DVL med kjent montering | Hastighetsmåling og støtte til stasjonsholding/lokal posisjon | P0 i deres planlagte arkitektur; kjøretøyet bør håndtere bortfall |
| Markørslipper | Bin-oppgaven; separat fra manipulatoren | P1 |
| Hydrofonarray og mottaker | Pinger-søk | P1-utvikling, P2-integrasjon |
| Enkel fast torpedoutskyter | Reproduserbar sikting og utløsning | P2 |
| Én enkel arm/griper | Ett objekt til én kurv | P2-P3 etter stabil nærkontroll |
| Armkamera | Se kontaktområdet dersom skrogsynet ikke dekker det | Legg til ved dokumentert behov |
| Stereo på arm | Lokal 3D-geometri og ekstra synsvinkler | P3 |
| Bildedannende sonar | Søk/lokalisering når optisk syn er utilstrekkelig | P3, etter forsøk med konkrete sonar-/objekttyper |
| Andre arm | Flere mulige gripe- og håndteringsstrategier | P3 |
| Oppovervendt kamera | Direkte observasjon av overflateramme ved octagon | P3, dersom øvrig syn ikke er nok |

P0 = fundament, P1 = første oppgavekapasitet, P2 = utvidet hovedløype, P3 = ambisiøse tillegg. Dette er en utviklingsprioritering, ikke offisiell scoring eller en påstand om obligatorisk hardware.

Monter kamera og DVL på stive, kjente fester. Sett av fri DVL-strålegang også med arm i arbeid. Lys, kamera og klo må vurderes som én geometri: kraftige lys alene løser ikke refleksjoner, skygge eller blindsoner.

Ved bruk av flere akustiske systemer må dere teste om sonar og DVL forstyrrer hverandre. En sonar som måler nærmeste ekko er heller ikke nødvendigvis en god måler av gripepunktet på et lite objekt. Test minste måleavstand, oppløsning og objektrespons før en slik rolle besluttes.

### C. Klargjøring for ambisjoner

Klargjør fester, ledige kontakter, nettverksporter, kraftkapasitet og masse-/oppdriftsmargin for ekstra verktøy. Unngå å kjøpe alle valgfrie sensorer før behovet er målt. Kjøretøyets kollisjonsvolum og sikkerhetsfunksjoner skal fortsatt stemme etter hver utvidelse.

## Samlet softwarearkitektur

1. **Drivere og tid:** Sensordata med riktige enheter, koordinatsystemer, tidsstempler og gyldighetsflagg. Logg også hvorfor en måling avvises.
2. **Kalibrering:** Kameraegenskaper under vann, stereo, kamera-til-skrog, DVL-til-skrog, armledd og verktøyoffset. Et armkamera trenger en kamerastilling som følger målte leddvinkler.
3. **Tilstandsestimering:** Kombiner IMU, DVL og dybde med syn der det er pålitelig. Estimer usikkerhet og håndter bortfall. Skille lokal, jevn bevegelsesestimering fra korrigert kartposisjon. Unngå å telle samme underliggende sensorinformasjon som uavhengige målinger i flere filterinnganger.
4. **Persepsjon:** Objekt- og symbolgjenkjenning, segmentering, passende 3D-geometri og kvalitetsmål. Enkle farge-/geometrimetoder kan være gode utgangspunkt på enkle objekter; bruk lærte modeller der de gir en målt fordel.
5. **Navigasjon:** Oppgaveområder, avgrensede søkemønstre, lokal kollisjonshåndtering, innflyging og gjenfinning. En posisjonskoordinat uten usikkerhet er ikke tilstrekkelig beslutningsgrunnlag.
6. **Regulering:** Dybde, orientering, fart og posisjon; deretter synsbasert relativ regulering mot oppgaveobjekt. Kartkorreksjoner skal ikke bli brå, uønskede thrusterkommandoer.
7. **Oppdragsstyring:** Tilstandsmaskin eller behavior tree med valg fra gate, fullføringskriterier, tidsbudsjett, begrensede nye forsøk og håndtering av delvis suksess.
8. **Oppgavekontroll:** Egne moduler for markørslipp, torpedo og manipulering. Hvert verktøy har en eksplisitt sikker og parkert tilstand.
9. **Logging og replay:** Synkroniserte bilder, estimerte tilstander, kommandoer, akustiske målinger og hendelser. Kunne feilsøke etter at kjøretøyet er tatt opp.
10. **Sikker tilstand:** Forhåndsbestemt respons ved lekkasje, spenningsfall, tapt compute og ugyldige målinger, tilpasset konkurransereglene. Nødstopp skal ikke være avhengig av at hovedprogrammet fungerer.

En ROS 2-basert modulstruktur er et relevant utgangspunkt hvis teamet har kompetansen. Det er ikke et konkurransekrav. Lavnivåreguleringen kan ligge på en autopilot; støtte for deres konkrete sensorer, dybdehold, posisjonsestimat og moduser må testes.

Aktuelle NVIDIA-byggeklosser er [Fast-FoundationStereo](https://github.com/NVlabs/Fast-FoundationStereo) for stereomatching, [cuVSLAM](https://github.com/nvidia-isaac/cuVSLAM) for visuell odometri/SLAM og [FoundationPose](https://github.com/NVlabs/FoundationPose) for objektpose med nødvendige referanser og dybdedata. De er kandidater til enkeltfunksjoner. Undervannsdata, kjøretid, strøm og samlet ende-til-ende-forsinkelse må måles. En modellbenchmark er ikke et løfte om presisjon eller frekvens på deres AUV.

DVL-posisjon driver over tid, slik [produsentdokumentasjonen](https://docs.waterlinked.com/dvl/dead-reckoning/) beskriver. Bruk gjenkjennbare oppgaver/landemerker til korreksjon og avslutt innflygingen med relative målinger til målet. En datamaskin på land kan brukes til utvikling og analyse. 2026-reglene krever autonomibeslutninger og ressursene for kjøringen om bord og forbyr kommunikasjon med ekstern datamaskin under tellende kjøring.

## Prioritert bygge- og testrekkefølge

Dette er avhengigheter og beslutningsporter, ikke et tidsestimat. Elektronikk for hydrofoner og mekaniske testjigger kan utvikles parallelt av teamet uten at de blir avhengigheter for første autonome gatepassering.

| Rekkefølge | Leveranse | Foreslått beståttkriterium før neste utvidelse |
|---|---|---|
| 0 | Årets krav, oppgavemål, sikkerhet, systembudsjett og testtilgang | Kravliste, oppgavekopier og plan for uavhengig måling; ingen kritiske ukjente om tetting eller stopp |
| 1 | Tett og trimmet kjøretøy, kraft og nødstopp | Repeterbare undervannstester; nødstopp virker uavhengig av hoveddatamaskinen |
| 2 | Sensorer, tidsstempler, logging og stabil regulering | Dokumentert dybde-/retningshold og kontrollert bevegelse uten uforklarte resetter |
| 3 | Lokal navigasjon og pre-qualification-lignende rute | Gjentatte autonome ut-og-tilbake-forsøk; faktisk feil målt ved vendepunkt og retur |
| 4 | Gate, oppgavevalg, path og én overgang | Flere komplette sekvenser fra varierte startstillinger, uten berøring eller manuell hjelp |
| 5 | Bin og markørslipp | Repeterbar utløser og treff; velg slipphøyde etter målt spredning |
| 6 | Slalom eller årets tilsvarende navigasjonsoppgave | Flere hindergrupper passeres uten kontakt, med arm/verktøy parkert |
| 7 | Pinger-søk og bekreftet ankomst | Riktig kilde oppsøkes fra varierte posisjoner med refleksjoner og relevant thrusterstøy |
| 8 | Torpedo i stor åpning og kort Return Home | Mekanisk spredning og synsbasert sikting er tilstrekkelig; riktig returgate identifiseres |
| 9 | Ett objekt til én kurv | Hele sekvensen søk-grip-verifiser-flytt-slipp-verifiser gjentas autonomt |
| 10 | Sortering, flere objekter og årets verktøyinteraksjon | Forbedret oppgavefullføring uten tap av grunnfunksjonene |
| 11 | Bonusser, armstereo, sonar eller andre arm | Målt gevinst på en konkret sviktmodus, og full regresjon av hovedløypen |

Som første interne mål kan dere bruke minst 8 vellykkede forsøk av 10 for en ny isolert oppgave, etterfulgt av komplette sammenkjedede forsøk. Dette er et foreslått utviklingsmål, ikke et estimat av konkurransesannsynlighet. Varier startstilling, lys, rute og testdag. Ti identiske forsøk måler mindre enn ti realistisk varierte forsøk.

Oppgavenes presisjonskrav skal utledes av geometri: fri åpning minus kjøretøy/markør/prosjektil og nødvendig margin. Sett et samlet feilbudsjett for syn, kalibrering, kontroll, mekanikk og bevegelse under forsinkelsen. Ikke fastsett «1 cm på alt» eller godta en vilkårlig posisjonsfeil uten å knytte den til oppgaven.

## Hva bør bestemmes før designet låses?

- Hvilket konkurranseår og hvilken håndbok skal være kontrakten for kjøretøyet?
- Hvor mange personer og bassengtimer er faktisk tilgjengelige?
- Hvilke deler finnes allerede, og hvilke er bare planlagt?
- Hvilken oppgaverekkefølge gir best forventet utbytte med årets poeng og deres målte fullføringsrate?
- Dekker front- og bunnkamera alle første oppgavene med verktøy montert?
- Er framdrift, trim og strøm dimensjonert for én arm utstrakt med objekt?
- Kan markørslipper og utskyter testes uavhengig av kjøretøyet?
- Hvilke loggdata og hvilken ekstern referanse gjør at feil kan forklares etter testen?

En nyttig prioriteringsregel er forventede oppgavepoeng multiplisert med målt sannsynlighet for fullføring, vurdert mot kjøre- og utviklingstid samt risiko for å avslutte hele kjøringen. Vedleggene gir ikke en tilstrekkelig endelig poengtabell til en tallfestet optimalisering. Hovedanbefalingen er derfor å prioritere felles ferdigheter og dokumentert repeterbarhet, og bruke modulgrensesnitt til å bevare ambisjonene.
