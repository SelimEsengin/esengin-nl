# TV-beheer (beurs)

- Beheer: https://esengin.nl/tv/beheer.html
- Tv 3: https://esengin.nl/tv/?3 (de tv onthoudt het nummer, daarna is esengin.nl/tv genoeg)
- Ander scherm kiezen op een tv: https://esengin.nl/tv/?kies

## Eenmalig: inloggen
Maak een GitHub-token aan via https://github.com/settings/personal-access-tokens/new:
- Repository access: *Only select repositories* → **esengin-nl**
- Permissions → **Contents: Read and write**
- Vervaldatum: na de beurs

Plak de token op de beheerpagina. De token blijft alleen op dat apparaat staan.

## Per tv (eenmalig)
1. Zet in Instellingen → Algemeen en privacy → Energie en energiebesparing **Automatisch uitschakelen** en **Automatische energiebesparing** uit.
2. Open de app Internet en ga naar `esengin.nl/tv/?<nummer>`.
3. Druk op OK voor volledig scherm.

## Goed om te weten
- Elke keer opslaan maakt een commit in deze repo. Daarna zet GitHub Pages de site opnieuw live, wat ½ tot 2 minuten duurt.
- GitHub Pages heeft een zachte limiet van ongeveer 10 publicaties per uur. Wijzig daarom liever meerdere schermen tegelijk in één keer.
- Geüploade bestanden komen in `tv/media/` en zijn openbaar.
- Ontbreekt het internet, dan blijft de tv de laatst bekende inhoud tonen. Rechtsonder verschijnt dan een rood stipje.
