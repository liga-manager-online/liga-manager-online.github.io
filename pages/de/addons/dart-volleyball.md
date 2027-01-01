# Dart- und Volleyball-Patch

1. [Systemvoraussetzungen](#1-systemvoraussetzungen)
2. [Installation](#2-installation)
3. [Volleyball](#3-volleyball)
4. [Dart](#4-dart)
5. [Download](#5-download)

Der Patch erweitert den LMO um zwei Sportarten: **Volleyball** mit Satzergebnissen, Satz- und Ballpunkten sowie **Dart** mit Legs, Spielabsagen und Entscheidungsspielen.

> **Hinweis:** Der Patch ist nicht im LMO-Paket enthalten, sondern ein **separater Download** ([GitHub](https://github.com/liga-manager-online/lmo_patch_dart_volleyball)). Anders als ein Addon **ersetzt er Dateien des LMO**.

---

## 1. Systemvoraussetzungen

- LMO ab Version 4.2.0
- PHP 8.2 oder neuer, keine weiteren Erweiterungen

---

## 2. Installation

1. Sichere dein LMO-Verzeichnis.
2. Kopiere den Inhalt des Ordners `lmo/` in das Hauptverzeichnis des LMO und überschreibe die vorhandenen Dateien, auch in `lang/`.
3. Lege eine neue Liga an und wähle im ersten Schritt die **Sportart**. Bei bestehenden Ligen findest du sie in den [Grundeinstellungen](#edit-league/4-grundeinstellungen).

Vorhandene Ligen funktionieren unverändert weiter.

> **Wichtig nach jedem LMO-Update:** Ein Update überschreibt die Dateien des Patches. Spiele danach die **aktuelle** Version des Patches neu auf. Eine ältere Version kann neue Funktionen des LMO wieder entfernen.

---

## 3. Volleyball

Eine Liga gilt als Volleyball-Liga, wenn die Sportart **Volleyball** gewählt ist oder der Liganame das Wort „Volleyball“ enthält.

**Gewinnsätze:** In den Grundeinstellungen wählst du 3 (Standard) oder 2 Gewinnsätze.

**Ergebnisse eingeben:** In das Ergebnisfeld kommt der Satzstand, zum Beispiel `3:1`. Die einzelnen Sätze trägst du in das Notizfeld ein, getrennt durch Komma oder Semikolon:

```
(25:23,25:18,23:25,27:25)
```

Daraus berechnet der LMO Satz- und Ballpunkte.

**Darstellung der Tabelle:** Sie hängt von einem Zusatz am Ende des Liganamens ab. Der Zusatz wird Besuchern nicht angezeigt.

| Name der Liga | Darstellung |
|---|---|
| `Volleyball Saison XY` | kurz |
| `Volleyball Saison XY -M` | mittel, mit Punkten 3P bis 0P |
| `Volleyball Saison XY -X` | vollständig, mit allen Ergebnissen von 3:0 bis 0:3 |
| `Volleyball Saison XY -O` | alte Sortierung mit Differenz statt Quotient |

**Punkte:** Die Punkte für Sieg und Niederlage stellst du wie gewohnt in den Grundeinstellungen ein.

---

## 4. Dart

Bei der Sportart **Dart** kommen im Ergebniseditor hinzu:

- gewonnene **Legs** für Heim und Gast
- **Spielabsage, Spielabbruch und Spielverlegung** mit passender Anzeige im Spielplan
- **Entscheidungsspiel** nach dem Spielende

---

## 5. Download

- [Dart- und Volleyball-Patch auf GitHub](https://github.com/liga-manager-online/lmo_patch_dart_volleyball)
