# Train Database

Simple train database in a single HTML file (no install, no server). Data is stored in the browser (localStorage); import/export with JSON.

- Add/edit locos: loco number, name/class, owner and a picture
- DCC address is automatic: first 2 + last 2 digits of the loco number
- Sort, search by owner/address, address conflicts highlighted in red
- Check/uncheck locos for a printout; hide unchecked locos
- `trains-testdata.json`: example data (British and Irish locos, random owners) - load it with "Import"

## Links
- BMB page (shared list): https://bask185.github.io/train-database/
- Public page (own database, JSON import/export): https://bask185.github.io/train-database/lokaal.html
- File mode page (JSON file + pictures): https://bask185.github.io/train-database/offline.html
- Repository: https://github.com/bask185/train-database

## Two pages
- `index.html`: BMB page, read-only view of the shared Google Sheet (set `SHEET_URL` in the script).
- `lokaal.html`: for everyone; own database in the browser with JSON import/export and editing.

## Optional columns
Loco number and name are always shown (file mode also shows the picture by default). Everything else is optional: DCC address, owner, manufacturer, article number, livery, decoder type, notes. Tick the ones you want under **Show columns** (`lokaal.html` and `offline.html`); the choice is remembered in your browser. Hidden columns are also hidden in the form, filters, sorting and printout, and DCC conflict checking only runs when the DCC column is on. When you open or import a file, columns that contain data are switched on automatically.

## Google Sheet columns
Loco number, DCC (empty = automatic), Name, Owner, Picture (link). See `trains-template.csv`. Dutch headers (Loknummer, Naam, Eigenaar, Plaatje) also work.

## File mode (`offline.html`)
No browser storage: open a JSON file, edit, save it back (direct save in Chrome/Edge; download in Firefox). Pictures are paths relative to the HTML file (e.g. `pictures/37401.jpg`) or https links. To use local pictures, save this page next to a `pictures` folder and open it from disk.
