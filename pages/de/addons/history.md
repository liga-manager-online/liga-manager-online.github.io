# History (Ewige Tabelle)

1. [Systemvoraussetzungen](#1-systemvoraussetzungen)
2. [Installation](#2-installation)
3. [Einbinden](#3-einbinden)
4. [Parameter](#4-parameter)
5. [Templates](#5-templates)
6. [Hinweise](#6-hinweise)
7. [Download](#7-download)
8. [Versionsverlauf](#8-versionsverlauf)

Das Addon **History** erstellt aus den Ligadateien mehrerer Spielzeiten eine **Ewige Tabelle**: Punkte, Tore, Siege, Unentschieden, Niederlagen, Meisterschaften, Abstiege und Spielzeiten je Mannschaft über alle Saisons des Ligenarchivs.

---

## 1. Systemvoraussetzungen

- Lauffähiger LMO (klassisch)
- PHP 8.2 bis 8.6 (wie der LMO)
- Ligadateien der alten Spielzeiten im Ligenarchiv

---

## 2. Installation

1. Kopiere die vier Ordner des Downloads in das Hauptverzeichnis des LMO. Es werden **keine** LMO-Dateien geändert, sondern nur neue hinzugefügt.
2. Öffne im Adminbereich **Optionen → Addons → history** und prüfe die Angaben für die CSV-Dateien.
   - `lmo_autocreate`: Lass vorerst die `1` stehen.
   - `lmo_ftpdir`, `lmo_ftpuser`, `lmo_ftpserver`, `lmo_ftppass`: **optional**. Die Ausgabeordner (`output/…`) legt PHP zuerst selbst an. Nur wenn PHP dafür keine Schreibrechte hat, wird der FTP-Zugang als Rückfall genutzt.

Beim ersten Aufruf entsteht im Ordner `output` die gleiche Ordnerstruktur wie im Ligenverzeichnis, danach werden die Ordner mit den CSV-Dateien der gelesenen Ligen gefüllt.

---

## 3. Einbinden

Du rufst das Skript per `<iframe>` oder per `include()` auf. Ausgewertet wird der komplette Archivordner oder ein Unterordner davon, wahlweise auch einzelne Ligen.

**HTML**

```html
<iframe src="<url_zum_lmo>/addon/history/lmo-history.php?his_liga=xyz.l98&his_folder=archiv/bundesliga"></iframe>
```

**PHP**

```php
<?php
require_once("PfadZumLMO/init.php");
$his_liga = "xyz.l98";                    // die aktuelle Ligadatei
$his_folder = "archiv/bundesliga";        // Ordner mit den Ligen der alten Spielzeiten
$his_headline = "Ewige Tabelle der Bundesliga";
include (PATH_TO_ADDONDIR . "/history/lmo-history.php");
?>
```

Ohne `$his_headline` lautet die Überschrift „History Tabelle“.

---

## 4. Parameter

| Parameter | Bedeutung |
|---|---|
| `his_liga` | Dateiname der aktuellen Liga |
| `his_folder` | Ordner mit dem Ligenarchiv; Unterordner werden mit ausgewertet |
| `his_ligen` | Einzelne Ligen für die Berechnung, durch Komma getrennt (nur im Notfall nutzen) |
| `his_sort` | Sortierung, siehe unten |
| `his_template` | Template der Ausgabe, siehe unten |
| `his_logo` | Name des Ligalogos in `img/liga/big` und `img/liga/small` (ohne Dateiendung), optional |
| `his_headline` | Überschrift der Tabelle |

**Sortierung (`his_sort`):**

- 0 Punkte (Standard)
- 1 Siege
- 2 Unentschieden
- 3 Niederlagen
- 4 Spiele
- 5 Pluspunkte bzw. Tore
- 6 Differenz Plus/Minus bei den Toren
- 7 Durchschnitt der Punkte pro Spiel
- 8 Differenz Pluspunkte/Minuspunkte
- 9 Pluspunkte
- 10 Meisterschaften
- 11 Abstiege
- 12 Spielzeiten

---

## 5. Templates

| Template | Darstellung |
|---|---|
| `history` | Standard, kompakte Tabelle |
| `history_mid` | mittlere Ansicht |
| `history_all` | alle Spalten |
| `history_modern` | modernes, responsives Layout mit Dunkelmodus, die ersten drei Plätze sind farbig, weniger wichtige Spalten entfallen auf kleinen Bildschirmen |

Eigene Templates legst du im Ordner `template/history` ab und gibst ihren Namen (ohne `.tpl.php`) bei `his_template` an.

---

## 6. Hinweise

- Die Ordner unter `output/` müssen für PHP beschreibbar sein (typisch Rechte 775).
- Die CSV-Dateien werden nur neu berechnet, wenn die Ligadatei neuer ist als die vorhandene CSV.
- Bei Gleichstand gilt für jede Sortierung: Punkte, Tordifferenz, erzielte Tore, dann Teamname (A bis Z).
- Minuspunkte werden auch für Ligen ohne Minuspunkte (3-Punkte-Regel) berechnet. Einzelne Mannschaftssaisons kannst du über `config/history/exclude.txt` von der Wertung ausnehmen.
- Ligalogo: Die Templates `history_all` und `history_modern` zeigen ein Logo nur an, wenn es gefunden wird. Gesucht wird nacheinander nach `his_logo`, dem Namen des Archivordners und dem Namen der Ligadatei.
- `his_folder`, `his_liga`, `his_ligen` und `his_template` werden geprüft (keine `..`, nur vorhandene Templates), Arrays in der URL werden ignoriert.

---

## 7. Download

- [History auf GitHub](https://github.com/liga-manager-online/lmo_addon_history/releases/latest)

---

## 8. Versionsverlauf

**1.7.4**

- PHP 8.4: `fgetcsv()` mit dem Parameter `$escape`, keine Hinweise mehr im Error-Log.

**1.7.3**

- Template `history_modern`: Der Titelbalken ist so breit wie die Tabelle.

**1.7.2**

- Minuspunkte auch für Ligen mit 3-Punkte-Regel; Mannschaftssaisons können von der Wertung ausgenommen werden.

**1.7.1**

- Mannschaften mit nur einer Saison zeigen in Minuspunkte und Differenz 0 statt leerer Felder.

**1.7.0**

- Neues Template `history_modern`, Ligalogo über `his_logo`, richtige Spaltenüberschrift „Mannschaft“.

**1.6.0**

- Läuft mit aktuellem LMO und PHP 8, Parameterprüfung, einheitliche Gleichstandsregel, CSV-Cache, HTML5/UTF-8, responsive Templates.
