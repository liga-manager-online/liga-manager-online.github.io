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

**Column league** can show the league logo: it is taken from `img/liga/small` (or `big`). The league name without season is searched, as in LMO for team logos also in other spellings (without spaces and special characters, ä→ae, ö→oe, ü→ue, ß→ss, or without umlauts); for example "1. Fussball Bundesliga 2026/27" finds `1FussballBundesliga.svg`, so one logo serves all seasons. Without a logo the league name is shown as text.

**Team selection:** When a new configuration is saved, the teams whose name matches the club name are preselected. The configuration can be finished with just one team selected.

![Club schedule in the new card design](./assets/media/vereinsplan04.png)

---

## 3. Integration

> Detailed installation instructions are included with every version.

---

## 4. Download

- [Club schedule version 1.5.0](https://github.com/henshingly/lmo-vereinsplan/releases/latest)
- [Latest adjustments (GitHub)](https://github.com/henshingly/lmo-vereinsplan/commits/main)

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
