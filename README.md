# Treinendatabase

Eenvoudige treinendatabase in één HTML-bestand (geen installatie, geen server). Opslag in de browser (localStorage), import/export via JSON.

- Treinen toevoegen/bewerken met loknummer, naam/klasse, eigenaar en plaatje
- DCC-adres wordt automatisch: eerste 2 + laatste 2 cijfers van het loknummer
- Sorteren, zoeken op eigenaar/adres, adresconflicten rood gemarkeerd
- Loks aan/uitvinken voor printout, uitgevinkte loks verbergen
- `treinen-testdata.json`: voorbeelddata (Britse en Ierse locs, willekeurige eigenaren) — laden via "Importeren"

## Gedeeld gebruiken met een Google Sheet
Zet de gepubliceerde CSV-link van de Sheet in `SHEET_URL` bovenin het script (of open `index.html?sheet=<link>`). De pagina is dan een alleen-lezen weergave van de Sheet. Kolommen: Loknummer, DCC (leeg = automatisch), Naam, Eigenaar, Plaatje (link). Zie `treinen-sjabloon.csv`.

## Twee pagina's
- `index.html`: BMB-pagina, alleen-lezen weergave van de gedeelde Google Sheet.
- `lokaal.html`: voor iedereen; eigen database in de browser met JSON import/export en bewerken.
