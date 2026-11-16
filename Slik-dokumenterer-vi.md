# Slik dokumenterer vi

## Arbeidsmåte

1. Finn riktig side i sidemenyen og trykk **Edit**.
2. Oppdater siden, beskriv kort endringen og lagre.
3. Opprett en ny side når et tema trenger mer plass. Legg lenke på oversiktssiden og i sidemenyen der det passer.

Bruk enkle sidenavn med bindestrek, for eksempel `Manipulator` eller `Test-2026-11-16-gate`. Lenke mellom wikisider skrives som `[Hardware](Hardware)`.

## Sidemal

```markdown
# [Tema]

Status: Utkast / under arbeid / avklart
Ansvarlig:

## Formål
Hva skal dette løse?

## Løsning
Hvordan fungerer det? Ta med figurer og lenker til kildefiler.

## Status
Hva er foreslått, valgt, bygget og faktisk testet?
Lenke til relevante tester og beslutninger.

## Neste steg
Hva gjenstår? Lenke til Issues ved behov.
```

## Hold det enkelt

- Wikien forklarer løsningen. Kode og konstruksjonsfiler ligger i repoet.
- Issues brukes til oppgaver, feil og åpne spørsmål.
- Skill mellom antakelser, konkurransekrav, valgte løsninger og testresultater.
- Oppdater siden som beskriver gjeldende løsning. Bruk beslutningsloggen til å bevare hvorfor vi endret den.
- Oppgi kilde og utgave for eksterne krav. Bruk lenker som resten av teamet kan åpne.

## Redigere lokalt

Wikien er et eget Git-repo, separat fra kode-repoet:

```sh
git clone https://github.com/Sub-Horizon-NTNU/AUV.wiki.git
cd AUV.wiki
```

Rediger sidene, og bruk vanlig `git add`, `git commit` og `git push`. Kjør `git pull` før nye endringer. Nettleseren er nok for vanlig redigering.
