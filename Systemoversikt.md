# Systemoversikt

**Status:** Utkast — arkitekturen er ikke vedtatt.

## Formål

Gi én felles oversikt over AUV-en og grensesnittene mellom delsystemene.

## Foreslått funksjonsdeling

| Delsystem | Ansvar |
|---|---|
| Mekanikk | Ramme, trykkhus, tetting, oppdrift og fester |
| Kraft og elektronikk | Batteri, vern, kraftfordeling, styring og stoppfunksjon |
| Sensorer | Målinger, montering, tidsstempler og kalibrering |
| Regulering | Kontroll av dybde, orientering og bevegelse |
| Persepsjon og navigasjon | Oppfatte mål, estimere egen tilstand og planlegge bevegelse |
| Oppdragsstyring | Velge handlinger og følge opp gjennomføring |
| Oppgavemekanikk | Markørslipp, utskyter og eventuell manipulator |

## Grensesnitt som skal avklares

- Kraft: spenningsnivåer, strømbehov, kontakter og vern.
- Data: forbindelser, meldinger, enheter og koordinatsystemer.
- Mekanikk: monteringspunkter, plassbehov, masse og fri sikt for sensorer.
- Feilhåndtering: hva hvert delsystem gjør ved bortfall eller ugyldige data.

Valgt løsning og systemdiagram legges inn her når arkitekturen er avklart. Lenke til detaljer under [Hardware](Hardware) og [Software](Software).

## Neste steg

Kartlegg eksisterende utstyr og tegn første systemdiagram med faktiske forbindelser.
