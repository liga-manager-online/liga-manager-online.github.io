# JSON-API und Liga-Ansicht

1. [Überblick](#1-ueberblick)
2. [JSON-API](#2-json-api)
3. [Liga-Ansicht](#3-liga-ansicht)
4. [Ligen von football-data.org](#4-ligen-von-football-data-org)
5. [ICS-Kalender aus der API](#5-ics-kalender-aus-der-api)

Die API-Erweiterung macht die Daten deiner Ligen für andere Seiten und Programme nutzbar: als **JSON-Schnittstelle** (nur lesend) und als fertige, **serverseitig erzeugte Liga-Ansicht** mit wechselbaren Designs. Beide nutzen dieselbe Rechenlogik wie die normale LMO-Oberfläche, es gibt keine zweite, parallel gepflegte Berechnung.

> **Hinweis:** Die API-Erweiterung ist nicht im LMO-Paket enthalten, sondern ein **separater Download** ([GitHub](https://github.com/henshingly/lmo_json-api)). Entpacke sie in dein LMO-Verzeichnis (sie legt `addon/api/` und `template/api/` an).

---

## 1. Überblick

| Datei | Zweck |
|---|---|
| `addon/api/lmo-api.php` | JSON-Schnittstelle (nur lesend) |
| `addon/api/init-api.php` | Schlanke Initialisierung der Schnittstelle (ohne Session) |
| `template/api/lmo-liga.php` | Komplette Liga-Ansicht in einer Datei, mit Designs (Themes) |
| `template/api/api-liga.php` | Dieselbe Ansicht mit Daten von football-data.org |
| `template/api/api-liga-config.sample.php` | Vorlage für die Einstellungen von `api-liga.php` |
| `template/api/themes/` | Designs `karten` und `stadium` |
| `addon/api/lmo_json2ics.php` | ICS-Kalender aus den API-Daten |

---

## 2. JSON-API

Aufruf: `addon/api/lmo-api.php?file=XXX.l98&resource=...`

Die Schnittstelle ist **nur lesend**, braucht keine Anmeldung, setzt keine Cookies und erlaubt Abrufe von anderen Domains (CORS). Antworten werden 60 Sekunden zwischengespeichert.

| Parameter | Bedeutung |
|---|---|
| `file` | Dateiname der Liga mit Endung `.l98` (Pflicht, ohne Unterordner) |
| `resource` | Gewünschte Ressource (siehe unten), Standard `info` |
| `st` | Spieltag, nur für `results` |
| `team` | Teamnummer als Filter, nur für `program` |
| `team1`, `team2` | Teamnummern, nur für `h2h` |
| `lang` | Sprache, z. B. `Englisch` (Name der LMO-Sprachdatei); sonst die Standardsprache |

| Ressource | Inhalt |
|---|---|
| `info` | Liga-Metadaten |
| `table` | Tabelle (inkl. sportartspezifischer Zusatzfelder) |
| `results` | Ergebnisse eines Spieltags |
| `program` | Spielplan, optional für ein Team |
| `cross` | Kreuztabelle (alle Begegnungen als Matrix) |
| `graph` | Tabellenplatz-Verlauf je Spieltag (Fieberkurve) |
| `h2h` | Direkte Duelle zweier Teams |

Beispiel:

```
addon/api/lmo-api.php?file=1l_2024-25.l98&resource=table
```

Die Ressource `table` nennt zu jedem Team die Tabellenmarkierung (`zone`): `meister`, `championsLeague`, `championsLeagueQuali`, `europaLeague`, `conferenceLeague`, `relegation`, `absteiger` oder `null`. Unter `farbschema` stehen die Farben dazu und, falls in der Liga vergeben, der eigene Name (`name`). Steht überall `null`, sind in den [Grundeinstellungen](#edit-league/4-grundeinstellungen) der Liga keine Markierungen eingetragen.

---

## 3. Liga-Ansicht

Aufruf: `template/api/lmo-liga.php?file=XXX.l98&view=...&theme=...`

**Live-Beispiel:** [https://www.liga-manager-online.org/test/lmo_git/template/api/lmo-liga.php](https://www.liga-manager-online.org/test/lmo_git/template/api/lmo-liga.php)

Diese Datei ersetzt die einzelnen HTML-Seiten und erzeugt die Ansicht direkt auf dem Server. Die Liga kann auch in einem Unterordner liegen (z. B. `file=dfb/04er-liga.l98`). Ohne `file` zeigt sie eine Auswahl aller Ligen und Unterordner zum Anklicken.

| Parameter | Bedeutung |
|---|---|
| `file` | Liga, ggf. mit Unterordner |
| `dir` | Unterordner, dessen Ligen aufgelistet werden sollen |
| `view` | `uebersicht` (Standard), `tabelle`, `ergebnisse`, `spielplan`, `kreuztabelle`, `fieberkurve`, `direkte-duelle` |
| `theme` | Design: `karten` oder `stadium` |
| `st`, `team`, `team1`, `team2` | wie bei der JSON-API |
| `lang` | Sprache |

**Eigenes Design:** Lege unter `template/api/themes/` einen neuen Ordner mit einer `theme.php` an (Aufbau wie `stadium/theme.php`, dort steht am Anfang, welche Variablen zur Verfügung stehen). Optional gibt eine `meta.php` den Anzeigenamen für den Design-Umschalter an.

**Teamicons:** Die Ansicht zeigt die Icons aus `img/teams/`, mit derselben Suche wie im übrigen LMO (siehe [Teamicons](#customization/1-teamicons)). Fehlt ein Icon, erscheint nur der Name.

---

## 4. Ligen von football-data.org

Aufruf: `template/api/api-liga.php?file=BL1&view=...&theme=...`

Diese Datei zeigt Ligen von [football-data.org](https://www.football-data.org) in denselben Designs. Eine `.l98`-Datei ist nicht nötig, `file` ist hier das Kürzel des Wettbewerbs (z. B. `BL1`, `PL`, `SA`). Ohne `file` erscheint eine Auswahl.

1. Kopiere `api-liga-config.sample.php` als `api-liga-config.php`.
2. Trage deinen eigenen API-Key ein (kostenlos bei football-data.org). Veröffentliche diese Datei nicht.
3. PHP braucht die Erweiterung `curl` und Schreibrechte für `template/api/cache/`. Die Daten werden 15 Minuten zwischengespeichert.

In der Konfiguration legst du auch die auswählbaren Ligen, die Farbzonen und die Wappen fest:

| `wappenQuelle` | Bedeutung |
|---|---|
| `lmo` | Icons aus `img/teams/`, sonst das Bild des Anbieters (Standard) |
| `nur-lmo` | nur Icons aus `img/teams/`, kein Bildabruf beim Anbieter |
| `api` | nur Bilder des Anbieters |
| `aus` | keine Wappen |

> **Datenschutz:** Bilder des Anbieters lädt der Browser des Besuchers direkt von dessen Server. Mit `nur-lmo` vermeidest du das.

`api-liga.php?file=BL1&icons=1` zeigt, welches Icon welchem Team zugeordnet wurde. Nicht gefundene Teams ordnest du in der Konfiguration unter `teamIcons` zu. Unterstützt werden Ligen, keine Pokalwettbewerbe.

---

## 5. ICS-Kalender aus der API

`addon/api/lmo_json2ics.php` erstellt aus den API-Daten eine Kalenderdatei: Liga wählen, Team wählen, dann herunterladen oder abonnieren (`webcal://`). Das Script kann auch auf einem anderen Server liegen und die API eines fremden LMO nutzen. Ligen in Unterordnern erscheinen nicht.

Für den eigenen LMO gibt es außerdem das [ICS-Addon](#addon-ics), das einen Link direkt in die Tabelle setzt.
