# History (All-time table)

1. [System requirements](#1-system-requirements)
2. [Installation](#2-installation)
3. [Embedding](#3-embedding)
4. [Parameters](#4-parameters)
5. [Templates](#5-templates)
6. [Notes](#6-notes)
7. [Download](#7-download)
8. [Version history](#8-version-history)

The **History** add-on builds an **all-time table** from the league files of several seasons: points, goals, wins, draws, losses, championships, relegations and seasons per team across all seasons in the league archive.

---

## 1. System requirements

- A working (classic) LMO
- PHP 8.2 to 8.6 (like the LMO)
- League files of the past seasons in the league archive

---

## 2. Installation

1. Copy the four folders of the download into the main directory of the LMO. **No** LMO files are changed, only new ones are added.
2. In the admin area open **Options → Addons → history** and check the settings for the CSV files.
   - `lmo_autocreate`: leave the `1` for now.
   - `lmo_ftpdir`, `lmo_ftpuser`, `lmo_ftpserver`, `lmo_ftppass`: **optional**. PHP first creates the output folders (`output/…`) itself. Only if PHP has no write permission, the FTP access is used as a fallback.

On the first call the same folder structure as in the league directory is created in the `output` folder, then the folders are filled with the CSV files of the leagues that were read.

---

## 3. Embedding

You call the script with an `<iframe>` or with `include()`. The complete archive folder or one of its subfolders is evaluated, optionally also single leagues.

**HTML**

```html
<iframe src="<url_to_lmo>/addon/history/lmo-history.php?his_liga=xyz.l98&his_folder=archive/bundesliga"></iframe>
```

**PHP**

```php
<?php
require_once("PathToLMO/init.php");
$his_liga = "xyz.l98";                    // the current league file
$his_folder = "archive/bundesliga";        // folder with the leagues of the past seasons
$his_headline = "All-time table of the Bundesliga";
include (PATH_TO_ADDONDIR . "/history/lmo-history.php");
?>
```

Without `$his_headline` the heading is “History Tabelle”.

---

## 4. Parameters

| Parameter | Meaning |
|---|---|
| `his_liga` | File name of the current league |
| `his_folder` | Folder with the league archive; subfolders are evaluated as well |
| `his_ligen` | Single leagues used for the calculation, separated by commas (use only in an emergency) |
| `his_sort` | Sort order, see below |
| `his_template` | Template of the output, see below |
| `his_logo` | Name of the league logo in `img/liga/big` and `img/liga/small` (without file extension), optional |
| `his_headline` | Heading of the table |

**Sort order (`his_sort`):**

- 0 points (default)
- 1 wins
- 2 draws
- 3 losses
- 4 games
- 5 plus points or goals
- 6 difference plus/minus of the goals
- 7 average points per game
- 8 difference plus points/minus points
- 9 plus points
- 10 championships
- 11 relegations
- 12 seasons

---

## 5. Templates

| Template | Display |
|---|---|
| `history` | default, compact table |
| `history_mid` | medium view |
| `history_all` | all columns |
| `history_modern` | modern, responsive layout with dark mode, the first three places are coloured, less important columns are hidden on small screens |

You can put your own templates in the folder `template/history` and pass their name (without `.tpl.php`) in `his_template`.

---

## 6. Notes

- The folders under `output/` must be writable for PHP (typically permissions 775).
- The CSV files are only recalculated if the league file is newer than the existing CSV.
- In case of a tie every sort order uses: points, goal difference, goals scored, then team name (A to Z).
- Minus points are also calculated for leagues without minus points (3-point rule). You can exclude single team seasons from the table via `config/history/exclude.txt`.
- League logo: the templates `history_all` and `history_modern` only show a logo if it is found. The search uses `his_logo`, the name of the archive folder and the name of the league file, in this order.
- `his_folder`, `his_liga`, `his_ligen` and `his_template` are validated (no `..`, only existing templates), arrays in the URL are ignored.

---

## 7. Download

- [History on GitHub](https://github.com/liga-manager-online/lmo_addon_history/releases/latest)

---

## 8. Version history

**1.7.4**

- PHP 8.4: `fgetcsv()` with the `$escape` parameter, no more notices in the error log.

**1.7.3**

- Template `history_modern`: the title bar is as wide as the table.

**1.7.2**

- Minus points also for leagues with the 3-point rule; team seasons can be excluded from the table.

**1.7.1**

- Teams with only one season show 0 instead of empty fields in minus points and difference.

**1.7.0**

- New template `history_modern`, league logo via `his_logo`, correct column heading “Team”.

**1.6.0**

- Runs with the current LMO and PHP 8, parameter validation, uniform tie-break rule, CSV cache, HTML5/UTF-8, responsive templates.
