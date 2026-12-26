# Vereinsplan

Das Addon Vereinsplan erstellt aus allen LMO-Ligen einen Gesamtspielplan deines Vereins – mit frei wählbaren Ligen und Mannschaften. Die Ausgabedateien lassen sich per Link in deine Homepage einbinden.

![Vereinsplan-Ansicht](./assets/media/vereinsplan01.png)

**Features:**
- Umfangreiche Konfigurationsmöglichkeiten im Admin-Bereich
- Ausgabe wahlweise als dynamische (Slider-Funktion je Monat) oder statische Ansicht
- Erstellung von Gesamt-, Heim- und Auswärtsplan
- Kompakte Ergebnisliste bezogen auf den aktuellen Spieltag
- PDF-Export der Vereinspläne
- Unterstützung vieler LMO-Ausgabevariablen in den mitgelieferten Templates
- Modernes, responsives Design (Karten, Tabelle oder Zeitleiste) mit hellem und dunklem Modus
- Vorschaubilder bei der Auswahl von Template und Stylesheet

---

1. [Systemvoraussetzung](#1-systemvoraussetzung)
2. [Konfiguration](#2-konfiguration)
3. [Einbindung](#3-einbindung)
4. [Download](#4-download)
5. [Versionsverlauf](#5-versionsverlauf)

![Administrationsaufruf Vereinsplan](./assets/media/vereinsplan02.png)

---

## 1. Systemvoraussetzung

- Lauffähiger LMO ab Version 4.2.0 (PHP 8). Die Einbindung in die Admin-Oberfläche ist im LMO bereits enthalten, manuelle Änderungen an LMO-Dateien sind nicht mehr nötig.
- Für den PDF-Export wird die PDF-Klassenbibliothek (`addon/classlib/classes/pdf` mit der PDF-Class von [Wayne Munro, R&OS Ltd](http://www.ros.co.nz/pdf)) benötigt. Sie wird ab LMO 4.2.0 mit dem LMO ausgeliefert, das PDF-Addon ist nicht nötig.

---

## 2. Konfiguration

Die Verwaltung des **Vereinsplan**-Addons erfolgt über die LMO-Admin-Oberfläche.

![Vereinsplan-Konfiguration](./assets/media/vereinsplan03.png)

**Design:** Neue Konfigurationen verwenden das responsive Template `vereinsplan-modern` (HTML5, UTF-8) mit dem Stylesheet `vereinsplan-karten`. Alternativ stehen `vereinsplan-tabelle` (kompakte Tabelle, auf dem Handy als Karten) und `vereinsplan-zeitleiste` zur Wahl. Alle drei passen sich automatisch dem hellen oder dunklen Modus des Geräts an, Heimspiele deines Vereins sind markiert. In Schritt 2 der Konfiguration zeigt eine Vorschau, wie Template und Stylesheet aussehen.

Die klassischen Templates (`vereinsplan`, `vereinsplan-mid`, `vereinsplan-full`) und das Stylesheet `vereinsplan` bleiben verfügbar. Die entfernten Templates `vereinsplan-v112` und `vereinsplan-xhtml1-*` werden bei bestehenden Konfigurationen automatisch durch `vereinsplan` bzw. `vereinsplan-full` ersetzt.

Bei **Spalte Liga** kann das Logo der Liga angezeigt werden: Es wird aus `img/liga/small` (oder `big`) geholt. Gesucht wird nach dem Liganamen ohne Saison, wie im LMO bei Teamlogos auch mit anderer Schreibweise (ohne Leerzeichen und Sonderzeichen, ä→ae, ö→oe, ü→ue, ß→ss oder ohne Umlaute); aus „1. Fussball Bundesliga 2026/27“ wird zum Beispiel `1FussballBundesliga.svg`. Das Logo gilt so für alle Saisons. Ohne Logo steht der Liganame als Text.

**Mannschaftsauswahl:** Beim Speichern einer neuen Konfiguration werden die Mannschaften vorgewählt, deren Name dem Vereinsnamen entspricht. Die Konfiguration lässt sich schon mit einer gewählten Mannschaft abschließen.

![Vereinsplan im neuen Kartendesign](./assets/media/vereinsplan04.png)

---

## 3. Einbindung

> Eine ausführliche Installationsanleitung liegt jeder Version bei.

---

## 4. Download

- [Vereinsplan Version 1.5.0](https://github.com/henshingly/lmo-vereinsplan/releases/latest)
- [Aktuellste Anpassungen (GitHub)](https://github.com/henshingly/lmo-vereinsplan/commits/main)

---

## 5. Versionsverlauf

**1.0.0**
- Basisausgabe

**1.1.0**
- Sortierung der Ligen in der Konfigurationsoberfläche
- Liga-Verzeichnis in der Konfigurationsoberfläche wählbar
- Diverse Slider-Funktionen in der Ausgabedatei
- PDF-Erstellung im Zusammenspiel mit LMO-Addon PDF-Printer 1.0 Alpha 1
- Und einiges mehr

**1.3.0**
- Unterstützt Links: Teamspielplan, Homepage, Tabelle oder Spielbericht
- Bindet Mannschaftswappen ein
- PDF-Erstellung über die integrierte LMO-PDF-Classlib
- Erhebliche Konfigurationserweiterungen im Admin-Bereich
- Unterstützt viele LMO-Ausgabevariablen im Template
- Bugfixes aus dem LMO-Forum
- Und einiges mehr

**1.5.0**
- Neues Design: Template `vereinsplan-modern` mit den Stylesheets Karten, Tabelle und Zeitleiste (Handy und PC, heller und dunkler Modus), Vorgabe für neue Konfigurationen
- Vorschaubilder bei der Auswahl von Template und Stylesheet
- Mannschaften werden anhand des Vereinsnamens vorgewählt, "fertigstellen" ist schon mit einer Mannschaft möglich
- Alte Templates zusammengefasst und auf HTML5/UTF-8 umgestellt, die bisherigen Namen werden automatisch ersetzt
- GIF-Grafiken durch SVG ersetzt
- "PDF Link anzeigen" war im Admin-Bereich immer deaktiviert

**1.4.1**
- Sicherheit: Parameter werden geprüft, die Admin-Formulare sind gegen Fremdaufrufe (CSRF) geschützt, Konfigurationsdateien werden nur noch im Konfigurationsordner mit der Endung `.cfg` gespeichert
- Neue Konfigurationen wurden mit der falschen Endung `.tvh` statt `.cfg` gespeichert

**1.4.0**
- Anpassung an LMO 4.2.0 und PHP 8
- Einbindung in die Admin-Oberfläche über Hooks im LMO-Kern
- PDF-Export über die LMO-eigene PDF-Classlib (Cezpdf)
- Zahlreiche Fehlerkorrekturen

---
