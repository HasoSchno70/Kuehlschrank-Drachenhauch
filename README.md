# Kühlschrank-Verwaltung

*Deutsch | [English](README.en.md)*

**Was ist noch da, was läuft ab, was koche ich daraus und was muss auf den Einkaufszettel?**

[![Prüfen](https://github.com/HasoSchno70/Kuehlschrank-Drachenhauch/actions/workflows/pruefen.yml/badge.svg)](https://github.com/HasoSchno70/Kuehlschrank-Drachenhauch/actions/workflows/pruefen.yml)
![Drachenhauch 2026.62](https://img.shields.io/badge/Drachenhauch-2026.62-e25822)
![Drachenhauch Studio](https://img.shields.io/badge/gebaut%20im-Studio-2aa198)
![Lizenz](https://img.shields.io/badge/Lizenz-MIT%20oder%20Apache%202.0-blue)

![Lagerorte mit Anzahl und Ablaufwarnungen](docs/bilder/de/lagerorte.png)

Ein Projekt für das [Drachenhauch](https://github.com/HasoSchno70/Drachenhauch)
Studio: dreizehn Fenster, fünf eigene Controls, eine SQLite-Datenbank und ein
Bericht zum Drucken. Es ist die Neufassung einer Python-App (PySide6) und liest
deren Datenbank `fridge_database.db` ohne Umwandlung.

## Bilder

| | |
|---|---|
| **Bestand:** nach Ablaufdatum, mit Markt, Mindestmenge und ±1 je Zeile<br>![Bestand](docs/bilder/de/bestand.png) | **Einkauf:** sortiert nach den Gängen des gewählten Markts<br>![Einkaufsliste](docs/bilder/de/einkauf.png) |
| **Rezepte:** die eigenen, mit Zeiten und was sich gerade kochen lässt<br>![Rezepte](docs/bilder/de/rezepte.png) | **Was kann ich kochen?** Fehlendes geht mit einem Klick auf die Liste<br>![Vorschläge](docs/bilder/de/kochbar.png) |
| **Rezept:** jede Zutat mit dem abgeglichen, was da ist<br>![Rezept](docs/bilder/de/rezept.png) | **Statistik:** Kategorien, Lagerorte und Ablauf als Diagramme<br>![Diagramme](docs/bilder/de/diagramme.png) |

Die Küche in den Bildern ist erfunden. `docs/bilder/bilder.dh` legt sie an und
macht die Bilder neu.

## Was es kann

* **Bestand:** Tabelle mit Suche und Filtern (abgelaufen, bald ablaufend, frisch,
  unter Minimum), ±1 je Zeile, Kontextmenü (bearbeiten, Mindestmenge,
  verbraucht, abgelaufen, löschen), Rückgängig und Wiederholen, Export als CSV.
  Eine Zeile auf einen Lagerort rechts ziehen verlegt sie.
* **Lagerorte:** Kacheln mit Anzahl und Warnungen; ein Klick zeigt, was dort liegt.
* **Einkauf:** Liste zum Abhaken, Vorschläge beim Tippen, Schnellknöpfe für
  das, was am häufigsten verbraucht wird, Auto-Ergänzen aus den Mindestmengen,
  Sortieren nach den Gängen eines Markts, Drucken als Bericht. „Einkauf
  abschließen“ übernimmt die Zeilen in den Bestand.
* **Rezepte:** eigene Rezepte und ein Katalog mit 29 deutschen Gerichten zum
  Übernehmen, „Was kann ich kochen?“, „Ablaufende verwerten“. Kochen verbraucht
  zuerst, was am frühesten abläuft. Mit einem eigenen Schlüssel sucht die App
  auch bei Spoonacular.
* **Statistik:** Kacheln, Diagramme nach Kategorie, Lagerort und Ablauf, Hinweise.
* **Scannen:** Ein Barcode fragt Open Food Facts. Der Stapelscan nimmt viele
  Produkte auf einmal auf und schlägt gelernte Lagerorte und Haltbarkeiten vor.
* **Einstellungen:** hell oder dunkel, Deutsch oder Englisch, Benachrichtigungen
  (abgelaufen, heute, morgen, bald, unter Minimum, Übersicht des Tages),
  Lagerorte mit Sinnbild und Farbe, Supermärkte mit Gangplan, Sicherung und
  Wiederherstellen der Datenbank.

| Taste | |
|---|---|
| `Strg+N` | Produkt hinzufügen |
| `Strg+Z` / `Strg+Y` | rückgängig / wiederholen |
| `Strg+E` | Bestand als CSV exportieren |
| `F5` | auffrischen |
| `Strg+,` | Einstellungen |
| `Strg+Q` | beenden |

## Loslegen

1. **Drachenhauch 2026.62 oder neuer** mit dem Studio holen, am einfachsten das
   Paket von der [Release-Seite](https://github.com/HasoSchno70/Drachenhauch/releases/latest).
2. Dieses Repo holen:

   ```
   git clone https://github.com/HasoSchno70/Kuehlschrank-Drachenhauch.git
   ```

3. Im Studio *Datei → Öffnen*, den Ordner wählen und `F5` drücken.

*Projekt → Bauen* legt ein eigenständiges Programm nach `bau/`. Hat das Studio
das Projekt einmal erzeugt, startet es auch ohne Studio:

```
dhrt run _studio/main.dh
```

Geprüft wird bei jeder Änderung unter Linux gegen die neueste Fassung von
Drachenhauch; entwickelt wird unter Windows. Unter macOS ist die App bisher
nicht geprüft.

## Sprache

Die Oberfläche gibt es deutsch und englisch: *Einstellungen → Allgemein →
Sprache*, ab dem nächsten Start. Ohne Einstellung gilt die Sprache des Systems
(oder `DHRT_LANG`): deutsch auf einem deutschen System, sonst englisch. Die
englischen Texte stehen in `sprache/en.txt` (je Zeile deutsch, Tabulator,
englisch). Was in der Datenbank steht (Lagerorte, Kategorien, Einheiten,
Rezepte), bleibt, wie es dort steht.

## Wo die Daten liegen

Neben dem Programm, beim Start aus dem Studio in `_studio/`:

| Datei | |
|---|---|
| `fridge_database.db` | die Datenbank |
| `barcode_cache.json` | Antworten von Open Food Facts, 30 Tage lang |
| `uebersetzungen.json` | übersetzte Rezepte |
| `backups/` | Sicherungen |

Eine neue Datenbank bekommt Lagerorte, Kategorien und Einheiten; Gangpläne für
sieben Märkte bringt die App mit.

## Netz

Ohne Netz läuft alles außer der Suche nach Barcodes und fremden Rezepten.

* **Open Food Facts** braucht keinen Schlüssel.
* **Spoonacular** geht nur mit eigenem Schlüssel: `SPOONACULAR_API_KEY` oder im
  Suchfenster eintragen. Er geht als Kopfzeile hinaus, nie in der Adresse.
* **MyMemory** übersetzt gefundene Rezepte ins Deutsche, wenn das Häkchen
  gesetzt ist.

## Mitentwickeln

Die Sammlungen brauchen das Studio als Quelltext, also einen Klon von Drachenhauch
im Ordner **neben** diesem Repo (`../Drachenhauch`), und `dhrt` im Pfad:

```
dhrt test tests/pruef
```

Sie fahren die App mit eigenen Servern auf 127.0.0.1, nie gegen die echten
Dienste. Dafür gibt es Umgebungsvariablen: `KUEHL_OFF_URL`, `KUEHL_SPOON_URL`
und `KUEHL_UE_URL` ersetzen die Adressen der Dienste, `KUEHL_HEUTE` und
`KUEHL_JETZT` die Uhr, `KUEHL_MELDUNGEN` schreibt Benachrichtigungen in eine
Datei, `KUEHL_EXPORT`, `KUEHL_EXPORT_ORDNER`, `KUEHL_SICHERUNG` und
`KUEHL_ZETTEL` ersetzen die Dateidialoge.

## Herkunft

Bis November 2026 lag das Projekt in Drachenhauch unter
`examples/studio/kuehlschrank/`, die Geschichte ist mitgekommen. Verweise wie
`HasoSchno70/Drachenhauch#527` in den Commits zeigen auf die Pull Requests von
damals. Wie der Port entstand und worin er von der Python-App abweicht, steht in
[`geschichte/kuehlschrank.md`](https://github.com/HasoSchno70/Drachenhauch/blob/main/geschichte/kuehlschrank.md).

## Lizenz

Wahlweise [MIT](LICENSE-MIT) oder [Apache 2.0](LICENSE-APACHE), wie Drachenhauch
selbst.
