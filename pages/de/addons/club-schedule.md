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

Bei **Spalte Liga** kann das Logo der Liga angezeigt werden: Es wird aus `img/liga/small` (oder `big`) geholt. Gesucht wird wie überall im LMO zuerst nach dem Dateinamen der Ligadatei (ohne `.l98`), danach nach dem Liganamen ohne Saison, jeweils auch mit anderer Schreibweise (ohne Leerzeichen und Sonderzeichen, ä→ae, ö→oe, ü→ue, ß→ss oder ohne Umlaute); aus „1. Fussball Bundesliga 2026/27“ wird zum Beispiel `1FussballBundesliga.svg`. Das Logo gilt so für alle Saisons. Ohne Logo steht der Liganame als Text.

**Mannschaftsauswahl:** Beim Speichern einer neuen Konfiguration werden die Mannschaften vorgewählt, deren Name dem Vereinsnamen entspricht. Die Konfiguration lässt sich schon mit einer gewählten Mannschaft abschließen.

### Die vier Schritte im Überblick

1. **Konfigurationsdatei wählen:** Hier wählst du die Konfiguration (Datei `.cfg` im Ordner `config/vereinsplan`), die bearbeitet oder aktiviert werden soll. Es können mehrere Konfigurationen nebeneinander bestehen, zum Beispiel eine pro Verein oder Mannschaft. Unter „Ansicht Liga-Ergebnisspeicherung“ legst du fest, ob der Abschnitt „Vereinsplan“ im Formular der Liga-Bearbeitung nur für Voll-Admins oder für alle Benutzer mit Zugang zur Liga-Bearbeitung erscheint. Dort kann auch „Vereinsplan-Dateien erstellen“ voreingestellt werden.
2. **Basiseinstellungen:** Name der Konfiguration, Angaben zum Verein, Aussehen, Spalten, Slider, PDF und Ausgabedateien (siehe unten).
3. **Ligen wählen:** Alle gefundenen Ligen im Ligaverzeichnis werden angezeigt. „Alles auswählen“, „Auswahl aufheben“ und „Auswahl umkehren“ erleichtern die Auswahl. Nicht alle Arten von KO-Runden werden vom Vereinsplan unterstützt.
4. **Mannschaften wählen:** Je gewählter Liga werden die Mannschaften des Vereins markiert. Mit „fertigstellen“ wird die Konfiguration gespeichert. Danach zeigt das Addon die Links zum Plan und zu den Ergebnissen an, die du in deine Homepage einfügst (siehe [Einbindung](#3-einbindung)).

### Basiseinstellungen im Detail (Schritt 2)

**Konfiguration und Ligaverzeichnis**

| Einstellung | Bedeutung |
|---|---|
| Aktuelle Konfiguration überschreiben / neue Konfiguration | Die geladene `.cfg` wird überschrieben oder unter neuem Namen gespeichert (die Endung `.cfg` ist fest). Der Name bestimmt auch die Namen der Ausgabedateien. |
| Ligaverzeichnis | Ordner mit den Liga-Dateien, relativ zum LMO-Verzeichnis (Vorgabe `ligen/`). |

**Verein**

| Einstellung | Bedeutung |
|---|---|
| Vereinsname (lang) / (kurz) | Name des Vereins für Titel und Kopfzeilen. Beim Speichern einer neuen Konfiguration werden damit auch die Mannschaften vorgewählt, deren Name oder Kurzname passt. |
| Vereinshalle, Stadion | Steht dieser Name in der Notiz einer Begegnung (zum Beispiel bei Turnieren), wird sie als Heimspiel des Vereins gewertet. |

**Formatsteuerung**

| Einstellung | Bedeutung |
|---|---|
| Datumsformat | Aufbau des Datums nach der PHP-Schreibweise `date()`, z. B. `d.m.y` ergibt 23.01.27, `d.m.Y` ergibt 23.01.2027. |
| Datum immer anzeigen | Ausgeschaltet (Vorgabe) steht das Datum nur bei der ersten von mehreren aufeinanderfolgenden Begegnungen desselben Tages; bei den folgenden bleibt das Feld leer. Eingeschaltet erscheint das Datum bei jeder Begegnung. Gilt für alle Ausgaben (Gesamt-, Heim- und Auswärtsplan). |
| Uhrzeitformat | Aufbau der Uhrzeit, z. B. `H:i` ergibt 15:30. |
| Tordummy | Zeichen für das Ergebnis noch nicht gespielter Begegnungen (Vorgabe `-`). |
| Cachefaktor | Nach so vielen Aufrufen des Plans wird die Ausgabe neu erzeugt. Bei `0` wird bei jedem Aufruf neu erzeugt; je mehr Besucher die Seite hat, desto höher kann der Wert sein. |
| Gewähltes Team hervorheben | Heimspiele des Vereins werden in der Ausgabe markiert. |

**Aussehen**

| Einstellung | Bedeutung |
|---|---|
| Spielplan Template / Stylesheet Basis | Aufbau und Gestaltung des Spielplans. Die Vorschau zeigt, wie die Auswahl aussieht. Empfohlen: `vereinsplan-modern` mit `vereinsplan-karten`, `vereinsplan-tabelle` oder `vereinsplan-zeitleiste`. |
| Ergebnisse Template / Stylesheet Slider | Aufbau der kompakten Ergebnisliste und Stylesheet für die Slider-Ansicht. |
| XHTML unterstützen | Nur für alte XHTML-Seiten nötig; moderne Templates sind HTML5. |

**Spalten der Ausgabe**

| Einstellung | Bedeutung |
|---|---|
| Teamname | Anzeige als langer, mittlerer oder kurzer Name der Mannschaft. |
| Teamlogo | Kleines Logo, großes Logo, großes Logo mit Text oder ausgeblendet (Logos aus `img/teams/small` bzw. `big`, gesucht über den langen Mannschaftsnamen, wie im LMO). |
| Spielplan verlinken (neues Fenster) | Der Teamname verlinkt auf den Spielplan der Mannschaft. |
| Homepage-Symbol / verlinken (neues Fenster) | Symbol und Link zur Homepage der Mannschaft, falls im LMO eingetragen. |
| Spalte Liga | Als Liga-Symbol, als Text, als Liga-Logo (`img/liga`, sonst Text) oder ausgeblendet. Bei Text ist der Spaltenkopf einstellbar; „Liga verlinken“ verweist auf die Tabelle der Liga. |
| Spalte Notiz | Als Notiz-Symbol, als Text oder ausgeblendet; Spaltenkopf und Symbol sind einstellbar. |
| Spalte Bericht | Link zum Spielbericht oder ausgeblendet; Spaltenkopf, Symbol und neues Fenster sind einstellbar. |

**Slider-Ansicht (nur dynamische Ausgabe)**

| Einstellung | Bedeutung |
|---|---|
| Slider-Ansicht erstellen | Der Plan wird zusätzlich mit auf- und zuklappbaren Monaten erzeugt. |
| Slider-JS einbinden | Bindet das nötige JavaScript mit ein. Ausschalten, wenn deine Seite es schon enthält. |
| Start | Beim Öffnen ist der aktuellste Monat aufgeklappt, alle Monate sind zugeklappt oder alle sind aufgeklappt. |

**PDF**

| Einstellung | Bedeutung |
|---|---|
| PDF-Dokument erstellen | Erzeugt zusätzlich eine PDF-Datei des Plans. |
| PDF-Link anzeigen (neues Fenster) | Zeigt in der Ausgabe den Link zum PDF. |
| PDF-Querformat | Die Seite wird quer statt hoch gedruckt. |
| Spalte Liga / Notiz anzeigen | Legt fest, ob diese Spalten im PDF stehen. |
| Neue Seite je Monat | Jeder Monat beginnt auf einer neuen PDF-Seite. |
| 1. und 2. Vereinslogo | Zwei Logos im PDF-Kopf (Dateiname ohne Endung, Breite und Höhe sowie Position x/y in PDF-Punkten; die Vorgaben passen für A4). |

**Ausgabedateien**

Je Konfiguration entstehen im Ordner `output` die Dateien `<Name>.txt` (Spielplan), `<Name>.pdf.txt` (PDF-Link) und `<Name>_res.txt` (Ergebnisse). „Dateien am Ende erstellen“ erzeugt sie beim Beenden des Assistenten sofort. Danach werden sie vom Addon automatisch aktualisiert, sobald eine Liga im Adminbereich gespeichert wird und „Vereinsplan erstellen“ dort aktiviert ist.

### Hinweise

- **Datum nur einmal je Tag:** Spielen mehrere Mannschaften des Vereins am selben Tag (zum Beispiel 23.01. in zwei Ligen), erscheint das Datum nur bei der ersten Karte. Mit „Datum immer anzeigen“ steht es bei jeder.
- **Begegnungen ohne Datum:** Hat eine Begegnung im LMO noch keine Anstoßzeit, wird sie in einem eigenen Abschnitt „Begegnungen ohne Datum“ aufgeführt.
- **Liga-Logo:** Das Logo wird über den Liganamen ohne Saison gefunden, ein Logo gilt also für alle Saisons.
- **Änderungen sichtbar machen:** Der Plan ist eine fertig erzeugte Datei. Nach geänderten Einstellungen oder Logos muss er neu erstellt werden („Vereinsplan erstellen“ im Admin-Bereich oder Speichern einer Liga).

![Vereinsplan im neuen Kartendesign](./assets/media/vereinsplan04.png)

---

## 3. Einbindung

> Eine ausführliche Installationsanleitung liegt jeder Version bei.

Die fertigen Pläne lassen sich auf zwei Wegen in deine Homepage einbinden:

- **Als Link oder Seite des LMO:** Gesamtspielplan `addon/vereinsplan/showvereinsplan.php`, weitere Konfiguration `addon/vereinsplan/showvereinsplan.php?cfg=<Name>`, PDF `addon/vereinsplan/vereinsplan-pdf.php`. Am Ende des Assistenten zeigt das Addon die passenden Links an.
- **Als Textdatei:** Die Dateien `<Name>.txt` und `<Name>_res.txt` im Ordner `output` enthalten den fertigen HTML-Code und lassen sich in eigene Seiten einbinden (zum Beispiel per PHP-`include`).

Schreibrechte werden für die Ordner `config/vereinsplan` und `output` benötigt. Nach jeder Änderung der Einstellungen den Plan neu erstellen (siehe Hinweise in Abschnitt 2).

---

## 4. Download

- [Vereinsplan Version 1.5.0](https://github.com/liga-manager-online/lmo_addon_vereinsplan/releases/latest)
- [Aktuellste Anpassungen (GitHub)](https://github.com/liga-manager-online/lmo_addon_vereinsplan/commits/main)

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
