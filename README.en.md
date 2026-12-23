# Fridge Manager

*[Deutsch](README.md) | English*

**What is left, what is about to expire, what can I cook with it, and what goes on the shopping list?**

[![Tests](https://github.com/HasoSchno70/Kuehlschrank-Drachenhauch/actions/workflows/pruefen.yml/badge.svg)](https://github.com/HasoSchno70/Kuehlschrank-Drachenhauch/actions/workflows/pruefen.yml)
![Drachenhauch 2026.62](https://img.shields.io/badge/Drachenhauch-2026.62-e25822)
![Drachenhauch Studio](https://img.shields.io/badge/built%20with-Studio-2aa198)
![License](https://img.shields.io/badge/license-MIT%20or%20Apache%202.0-blue)

![Storage locations with counts and expiry warnings](docs/bilder/en/lagerorte.png)

A project for the [Drachenhauch](https://github.com/HasoSchno70/Drachenhauch)
Studio: thirteen windows, five custom controls, an SQLite database and a report
for printing. It is a rewrite of a Python app (PySide6) and reads that app's
database `fridge_database.db` as it is.

## Screenshots

| | |
|---|---|
| **Inventory:** by best-before date, with store, minimum and ±1 per row<br>![Inventory](docs/bilder/en/bestand.png) | **Shopping:** sorted by the aisles of the chosen store<br>![Shopping list](docs/bilder/en/einkauf.png) |
| **Recipes:** your own, with times and what you can cook right now<br>![Recipes](docs/bilder/en/rezepte.png) | **What can I cook?** One click puts what is missing on the list<br>![Suggestions](docs/bilder/en/kochbar.png) |
| **Recipe:** every ingredient checked against what is in stock<br>![Recipe](docs/bilder/en/rezept.png) | **Statistics:** categories, locations and expiry as charts<br>![Charts](docs/bilder/en/diagramme.png) |

The kitchen in the pictures is made up. `docs/bilder/bilder.dh` creates it and
takes the pictures again. The interface is English; the data the app brings
along (storage locations, categories, units and the recipe catalogue) is German.

## What it does

* **Inventory:** a table with search and filters (expired, expiring soon, fresh,
  below minimum), ±1 per row, a context menu (edit, minimum, used up, expired,
  delete), undo and redo, CSV export. Drag a row onto a location on the right to
  move it there.
* **Locations:** tiles with counts and warnings; a click shows what is stored there.
* **Shopping:** a list to tick off, suggestions while typing, quick buttons for
  what you use most, filling up from the minimum quantities, sorting by the
  aisles of a store, printing as a report. Completing the purchase moves the
  items into the inventory.
* **Recipes:** your own recipes and a catalogue of 29 German dishes to take over,
  "What can I cook?", and suggestions that use up what is about to expire.
  Cooking uses the items that expire first. With your own key the app also
  searches Spoonacular.
* **Statistics:** tiles, charts by category, location and expiry, and hints.
* **Scanning:** a barcode asks Open Food Facts. The batch scan takes in many
  products at once and suggests locations and shelf lives it has learned.
* **Settings:** light or dark, German or English, notifications (expired, today,
  tomorrow, soon, below minimum, daily overview), locations with icon and
  colour, stores with aisle plans, backup and restore of the database.

| Key | |
|---|---|
| `Ctrl+N` | add a product |
| `Ctrl+Z` / `Ctrl+Y` | undo / redo |
| `Ctrl+E` | export the inventory as CSV |
| `F5` | refresh |
| `Ctrl+,` | settings |
| `Ctrl+Q` | quit |

## Getting started

1. Get **Drachenhauch 2026.62 or newer** with the Studio, most easily the package
   from the [release page](https://github.com/HasoSchno70/Drachenhauch/releases/latest).
2. Get this repository:

   ```
   git clone https://github.com/HasoSchno70/Kuehlschrank-Drachenhauch.git
   ```

3. In the Studio, open the folder from the file menu and press `F5`.

Building the project from the *Project* menu puts a standalone program into
`bau/`. Once the Studio has generated the project, it also starts without it:

```
dhrt run _studio/main.dh
```

Every change is tested on Linux against the latest Drachenhauch release;
development happens on Windows. The app has not been tested on macOS yet.

## Language

The interface comes in German and English: pick one in the settings, it applies
from the next start. Without a setting the app follows the system (or
`DHRT_LANG`): German on a German system, English otherwise. The English texts
are in `sprache/en.txt` (German, tab, English on each line). What is in the
database stays as it is.

## Where the data lives

Next to the program, in `_studio/` when started from the Studio:

| File | |
|---|---|
| `fridge_database.db` | the database |
| `barcode_cache.json` | answers from Open Food Facts, for 30 days |
| `uebersetzungen.json` | translated recipes |
| `backups/` | backups |

A new database starts with locations, categories and units; aisle plans for
seven German supermarket chains come with the app.

## Network

Everything works offline except looking up barcodes and searching for recipes
online.

* **Open Food Facts** needs no key.
* **Spoonacular** needs your own key: set `SPOONACULAR_API_KEY` or enter it in
  the search window. It is sent as a header, never in the address.
* **MyMemory** translates found recipes into German if you tick the box.

## Contributing

The tests need the Studio as source code, so a clone of Drachenhauch in the
folder **next to** this repository (`../Drachenhauch`), and `dhrt` on the path:

```
dhrt test tests/pruef
```

They run the app against their own servers on 127.0.0.1, never against the real
services. The environment variables for that start with `KUEHL_` and are listed
in the [German README](README.md#mitentwickeln).

## Origin

Until November 2026 this project lived in Drachenhauch under
`examples/studio/kuehlschrank/`, and its history came along. References such as
`HasoSchno70/Drachenhauch#527` in the commits point to the pull requests of that
time. How the port came about is told (in German) in
[`geschichte/kuehlschrank.md`](https://github.com/HasoSchno70/Drachenhauch/blob/main/geschichte/kuehlschrank.md).

## License

Your choice of [MIT](LICENSE-MIT) or [Apache 2.0](LICENSE-APACHE), like
Drachenhauch itself.
