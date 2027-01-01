# Club schedule

The Club schedule add-on creates an overall schedule of your club from all LMO leagues, with freely selectable leagues and teams. The output files can be included in your homepage via a link.

![Club schedule view](./assets/media/vereinsplan01.png)

**Features:**

- Extensive configuration options in the admin area
- Output either as a dynamic view (slider function per month) or a static view
- Creation of overall, home and away schedules
- Compact results list relating to the current match day
- PDF export of the club schedules
- Support for many LMO output variables in the supplied templates
- Modern, responsive design (cards, table or timeline) with light and dark mode
- Preview images when selecting the template and stylesheet

---

1. [System requirements](#1-system-requirements)
2. [Configuration](#2-configuration)
3. [Integration](#3-integration)
4. [Download](#4-download)
5. [Version history](#5-version-history)

![Administration call of the club schedule](./assets/media/vereinsplan02.png)

---

## 1. System requirements

- A working LMO 4.2.0 or later (PHP 8). The integration into the admin interface is already part of LMO, so no manual changes to LMO files are needed any more.
- PDF export needs the PDF class library (`addon/classlib/classes/pdf` with the PDF class by [Wayne Munro, R&OS Ltd](http://www.ros.co.nz/pdf)). It ships with the LMO from 4.2.0; the PDF add-on is not needed.

---

## 2. Configuration

The **Club schedule** add-on is managed via the LMO admin interface.

![Club schedule configuration](./assets/media/vereinsplan03.png)

**Design:** New configurations use the responsive template `vereinsplan-modern` (HTML5, UTF-8) with the stylesheet `vereinsplan-karten`. Alternatively you can choose `vereinsplan-tabelle` (compact table, shown as cards on mobile) and `vereinsplan-zeitleiste`. All three follow the light or dark mode of the device automatically, and your club's home games are highlighted. In step 2 of the configuration, a preview shows what the template and stylesheet look like.

The classic templates (`vereinsplan`, `vereinsplan-mid`, `vereinsplan-full`) and the stylesheet `vereinsplan` remain available. The removed templates `vereinsplan-v112` and `vereinsplan-xhtml1-*` are replaced automatically in existing configurations by `vereinsplan` or `vereinsplan-full`.

**Column league** can show the league logo: it is taken from `img/liga/small` (or `big`). As everywhere in LMO, the file name of the league file (without `.l98`) is searched first, then the league name without season, each also in other spellings (without spaces and special characters, ä→ae, ö→oe, ü→ue, ß→ss, or without umlauts); for example "1. Fussball Bundesliga 2026/27" finds `1FussballBundesliga.svg`, so one logo serves all seasons. Without a logo the league name is shown as text.

**Team selection:** When a new configuration is saved, the teams whose name matches the club name are preselected. The configuration can be finished with just one team selected.

### The four steps at a glance

1. **Choose the configuration file:** Select the configuration (a `.cfg` file in the folder `config/vereinsplan`) to edit or activate. Several configurations can exist side by side, for example one per club or team. Under "View league result saving" you decide whether the "Club schedule" section in the league edit form is shown only to full admins or to all users who can edit leagues. "Create club schedule files" can also be preset there.
2. **Basic settings:** name of the configuration, club details, appearance, columns, slider, PDF and output files (see below).
3. **Choose leagues:** All leagues found in the league folder are listed. "Select all", "Clear selection" and "Invert selection" make choosing easier. Not all types of knockout rounds are supported by the club schedule.
4. **Choose teams:** For each chosen league the teams of your club are marked. "Finish" saves the configuration. The add-on then shows the links to the schedule and to the results that you insert into your homepage (see [Integration](#3-integration)).

### Basic settings in detail (step 2)

**Configuration and league folder**

| Setting | Meaning |
|---|---|
| Overwrite current configuration / new configuration | The loaded `.cfg` is overwritten or saved under a new name (the extension `.cfg` is fixed). The name also determines the names of the output files. |
| League folder | Folder with the league files, relative to the LMO folder (default `ligen/`). |

**Club**

| Setting | Meaning |
|---|---|
| Club name (long) / (short) | Name of the club for titles and headers. When a new configuration is saved, the teams whose name or short name matches are also preselected. |
| Club hall, stadium | If this name appears in the note of a match (for example at tournaments), the match counts as a home match of the club. |

**Format control**

| Setting | Meaning |
|---|---|
| Date format | Layout of the date in PHP `date()` notation, e.g. `d.m.y` gives 23.01.27, `d.m.Y` gives 23.01.2027. |
| Always show date | Off (default): the date is shown only for the first of several consecutive matches on the same day; for the following ones the field stays empty. On: the date appears for every match. Applies to all outputs (overall, home and away schedule). |
| Time format | Layout of the time, e.g. `H:i` gives 15:30. |
| Goal dummy | Character for the result of matches not yet played (default `-`). |
| Cache factor | After this many requests the output is created again. With `0` it is created anew on every request; the more visitors the page has, the higher the value can be. |
| Highlight chosen team | Home matches of the club are marked in the output. |

**Appearance**

| Setting | Meaning |
|---|---|
| Schedule template / Stylesheet base | Structure and design of the schedule. The preview shows what the choice looks like. Recommended: `vereinsplan-modern` with `vereinsplan-karten`, `vereinsplan-tabelle` or `vereinsplan-zeitleiste`. |
| Results template / Stylesheet slider | Structure of the compact results list and stylesheet for the slider view. |
| Support XHTML | Only needed for old XHTML pages; modern templates are HTML5. |

**Columns of the output**

| Setting | Meaning |
|---|---|
| Team name | Shown as long, medium or short team name. |
| Team logo | Small logo, large logo, large logo with text, or hidden (logos from `img/teams/small` or `big`, found via the long team name, as in LMO). |
| Link schedule (new window) | Link to the schedule of the team. |
| Homepage symbol / link (new window) | Symbol and link to the team's homepage, if entered in LMO. |
| Column league | As league symbol, as text, as league logo (`img/liga`, otherwise text) or hidden. For text the column header can be set; "Link league" points to the league table. |
| Column note | As note symbol, as text or hidden; column header and symbol can be set. |
| Column report | Link to the match report or hidden; column header, symbol and new window can be set. |

**Slider view (dynamic output only)**

| Setting | Meaning |
|---|---|
| Create slider view | The schedule is additionally created with collapsible months. |
| Include slider JS | Includes the required JavaScript. Switch off if your page already contains it. |
| Start | On opening, the latest month is expanded, all months are collapsed, or all are expanded. |

**PDF**

| Setting | Meaning |
|---|---|
| Create PDF document | Additionally creates a PDF file of the schedule. |
| Show PDF link (new window) | Shows the link to the PDF in the output. |
| PDF landscape | The page is printed in landscape instead of portrait. |
| Show column league / note | Decides whether these columns appear in the PDF. |
| New page per month | Each month starts on a new PDF page. |
| 1st and 2nd club logo | Two logos in the PDF header (file name without extension, width and height, and position x/y in PDF points; the defaults fit A4). |

**Output files**

For each configuration the folder `output` receives the files `<name>.txt` (schedule), `<name>.pdf.txt` (PDF link) and `<name>_res.txt` (results). "Create files at the end" creates them as soon as the wizard is finished. After that the add-on updates them automatically whenever a league is saved in the admin area with "Create club schedule" activated there.

### Notes

- **Date once per day:** If several teams of the club play on the same day (for example 23 January in two leagues), the date appears only on the first card. With "Always show date" it appears on every one.
- **Matches without date:** If a match has no kick-off time in LMO yet, it is listed in a separate section "Matches without date".
- **League logo:** The logo is found via the league name without season, so one logo serves all seasons.
- **Making changes visible:** The schedule is a finished file. After changing settings or logos it has to be created again ("Create club schedule" in the admin area or saving a league).

![Club schedule in the new card design](./assets/media/vereinsplan04.png)

---

## 3. Integration

> Detailed installation instructions are included with every version.

The finished schedules can be added to your homepage in two ways:

- **As a link or page of the LMO:** overall schedule `addon/vereinsplan/showvereinsplan.php`, another configuration `addon/vereinsplan/showvereinsplan.php?cfg=<name>`, PDF `addon/vereinsplan/vereinsplan-pdf.php`. At the end of the wizard the add-on shows the matching links.
- **As a text file:** the files `<name>.txt` and `<name>_res.txt` in the folder `output` contain the finished HTML code and can be included in your own pages (for example with a PHP `include`).

Write access is needed for the folders `config/vereinsplan` and `output`. After every change of the settings, create the schedule again (see the notes in section 2).

---

## 4. Download

- [Club schedule version 1.5.0](https://github.com/liga-manager-online/lmo_addon_vereinsplan/releases/latest)
- [Latest adjustments (GitHub)](https://github.com/liga-manager-online/lmo_addon_vereinsplan/commits/main)

---

## 5. Version history

**1.0.0**

- Basic output

**1.1.0**

- Sorting of the leagues in the configuration interface
- League directory selectable in the configuration interface
- Various slider functions in the output file
- PDF creation in combination with the LMO add-on PDF Printer 1.0 Alpha 1
- And a lot more

**1.3.0**

- Supports links: team schedule, homepage, table or match report
- Includes team crests
- PDF creation via the integrated LMO PDF Classlib
- Considerable configuration extensions in the admin area
- Supports many LMO output variables in the template
- Bug fixes from the LMO forum
- And a lot more

**1.5.0**

- New design: template `vereinsplan-modern` with the cards, table and timeline stylesheets (mobile and desktop, light and dark mode), default for new configurations
- Preview images when selecting the template and stylesheet
- Teams are preselected based on the club name; "finish" is possible with a single team
- Old templates merged and converted to HTML5/UTF-8, the previous names are replaced automatically
- GIF graphics replaced by SVG
- "Show PDF link" was always disabled in the admin area

**1.4.1**

- Security: parameters are validated, the admin forms are protected against forged requests (CSRF), configuration files are saved only in the configuration folder with the extension `.cfg`
- New configurations were saved with the wrong extension `.tvh` instead of `.cfg`

**1.4.0**

- Adapted to LMO 4.2.0 and PHP 8
- Integration into the admin interface via hooks in the LMO core
- PDF export via the LMO's own PDF Classlib (Cezpdf)
- Numerous bug fixes
