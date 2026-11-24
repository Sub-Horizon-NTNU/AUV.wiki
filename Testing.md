# Testing

**Status:** Numeriske programvaretester for sonar-simulatoren er registrert. Disse er ikke basseng- eller AUV-validering.

## Formål

Gjøre tester repeterbare og bevare det vi lærer.

## Testoversikt

Registrerte kontroller og testrapporter:

| Dato | Test | Resultat | Rapport |
|---|---|---|---|
| 2026-11-24 | Numerisk Ping360-simulator, steg 1 | 3/3 CTest bestått; analytiske lydveier og full CSV-skanning kontrollert | [Oppsett, kodeversjon, resultater og begrensninger](Sonar-simulering#numerisk-kontroll-2026-11-24) |

## Enkel mal for en testrapport

Kopier teksten under til en ny side med navn som `Test-2026-11-16-gate`. Datoen i navnet skal være faktisk testdato.

```markdown
# Test: [navn]

Dato:
Gjennomført av:
Kodeversjon / commit:
Hardware-oppsett og kalibrering:

## Mål og beståttkriterium
Hva skal testen vise? Bestem kriteriet før testen.

## Oppsett og fremgangsmåte
Utstyr, forhold og trinn som gjør at andre kan gjenta testen.

## Resultat
Målinger, antall forsøk og hva som faktisk skjedde.
Lenker til bilder, video og logger.

## Konklusjon og neste steg
Bestått, ikke bestått eller uavklart. Hva følger vi opp?
```

Opprett en [Issue](https://github.com/Sub-Horizon-NTNU/AUV/issues) for feil som må følges opp, og lenk mellom feilen og testrapporten. Store rålogger og videoer kan lagres separat med lenke her.
