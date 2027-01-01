# Darts and volleyball patch

1. [System requirements](#1-system-requirements)
2. [Installation](#2-installation)
3. [Volleyball](#3-volleyball)
4. [Darts](#4-darts)
5. [Download](#5-download)

The patch extends the LMO with two sports: **volleyball** with set results, set points and rally points, and **darts** with legs, cancelled matches and deciding matches.

> **Note:** The patch is not part of the LMO package but a **separate download** ([GitHub](https://github.com/liga-manager-online/lmo_patch_dart_volleyball)). Unlike an add-on, it **replaces files of the LMO**.

---

## 1. System requirements

- LMO 4.2.0 or newer
- PHP 8.2 or newer, no further extensions

---

## 2. Installation

1. Back up your LMO directory.
2. Copy the content of the folder `lmo/` into the main directory of the LMO and overwrite the existing files, including those in `lang/`.
3. Create a new league and choose the **Sport** in the first step. For existing leagues you find it in the [basic settings](#edit-league/4-basic-settings).

Existing leagues continue to work unchanged.

> **Important after every LMO update:** An update overwrites the files of the patch. Install the **current** version of the patch again afterwards. An older version can remove new functions of the LMO again.

---

## 3. Volleyball

A league counts as a volleyball league if the sport **Volleyball** is selected or the league name contains the word "Volleyball".

**Winning sets:** In the basic settings you choose 3 (default) or 2 winning sets.

**Entering results:** The result field takes the set score, for example `3:1`. Enter the individual sets in the note field, separated by commas or semicolons:

```
(25:23,25:18,23:25,27:25)
```

From this the LMO calculates set points and rally points.

**Display of the table:** It depends on a suffix at the end of the league name. The suffix is not shown to visitors.

| League name | Display |
|---|---|
| `Volleyball Season XY` | short |
| `Volleyball Season XY -M` | medium, with points 3P to 0P |
| `Volleyball Season XY -X` | complete, with all results from 3:0 to 0:3 |
| `Volleyball Season XY -O` | old sorting with difference instead of quotient |

**Points:** You set the points for win and defeat in the basic settings as usual.

---

## 4. Darts

With the sport **Dart**, the results editor additionally offers:

- **legs** won for home and away
- **cancelled, abandoned and postponed matches** with a matching display in the schedule
- a **deciding match** after the end of the game

---

## 5. Download

- [Darts and volleyball patch on GitHub](https://github.com/liga-manager-online/lmo_patch_dart_volleyball)
