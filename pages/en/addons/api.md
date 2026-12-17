# JSON API and league view

1. [Overview](#1-overview)
2. [JSON API](#2-json-api)
3. [League view](#3-league-view)
4. [Leagues from football-data.org](#4-leagues-from-football-data-org)
5. [ICS calendar from the API](#5-ics-calendar-from-the-api)

The API extension makes the data of your leagues usable for other sites and programs: as a (read-only) **JSON interface** and as a ready-made, **server-rendered league view** with switchable designs. Both use the same calculation logic as the regular LMO interface; there is no second, separately maintained calculation.

> **Note:** The API extension is not part of the LMO package but a **separate download** ([GitHub](https://github.com/henshingly/lmo_json-api)). Unpack it into your LMO directory (it creates `addon/api/` and `template/api/`).

---

## 1. Overview

| File | Purpose |
|---|---|
| `addon/api/lmo-api.php` | JSON interface (read-only) |
| `addon/api/init-api.php` | Lightweight initialisation of the interface (no session) |
| `template/api/lmo-liga.php` | Complete league view in one file, with designs (themes) |
| `template/api/api-liga.php` | The same view with data from football-data.org |
| `template/api/api-liga-config.sample.php` | Template for the settings of `api-liga.php` |
| `template/api/themes/` | Designs `karten` and `stadium` |
| `addon/api/lmo_json2ics.php` | ICS calendar from the API data |

---

## 2. JSON API

Call: `addon/api/lmo-api.php?file=XXX.l98&resource=...`

The interface is **read-only**, needs no login, sets no cookies and allows requests from other domains (CORS). Responses are cached for 60 seconds.

| Parameter | Meaning |
|---|---|
| `file` | File name of the league with extension `.l98` (required, no sub-folders) |
| `resource` | Requested resource (see below), default `info` |
| `st` | Match day, only for `results` |
| `team` | Team number as a filter, only for `program` |
| `team1`, `team2` | Team numbers, only for `h2h` |
| `lang` | Language, e.g. `Englisch` (name of the LMO language file); otherwise the default language |

| Resource | Content |
|---|---|
| `info` | League metadata |
| `table` | Table (incl. sport-specific extra fields) |
| `results` | Results of a match day |
| `program` | Schedule, optionally for one team |
| `cross` | Cross table (all pairings as a matrix) |
| `graph` | Table position history per match day (form curve) |
| `h2h` | Head-to-head of two teams |

Example:

```
addon/api/lmo-api.php?file=1l_2024-25.l98&resource=table
```

For each team the resource `table` gives the table marking (`zone`): `meister`, `championsLeague`, `championsLeagueQuali`, `europaLeague`, `conferenceLeague`, `relegation`, `absteiger` or `null`. `farbschema` holds the matching colours and, if set in the league, the own name (`name`). If every entry is `null`, no markings are entered in the [basic settings](#edit-league/4-basic-settings) of the league.

---

## 3. League view

Call: `template/api/lmo-liga.php?file=XXX.l98&view=...&theme=...`

**Live example:** [https://www.liga-manager-online.org/test/lmo_git/template/api/lmo-liga.php](https://www.liga-manager-online.org/test/lmo_git/template/api/lmo-liga.php)

This file replaces the individual HTML pages and renders the view directly on the server. The league may be in a sub-folder (e.g. `file=dfb/04er-liga.l98`). Without `file` it shows a clickable selection of all leagues and sub-folders.

| Parameter | Meaning |
|---|---|
| `file` | League, optionally with sub-folder |
| `dir` | Sub-folder whose leagues should be listed |
| `view` | `uebersicht` (default), `tabelle`, `ergebnisse`, `spielplan`, `kreuztabelle`, `fieberkurve`, `direkte-duelle` |
| `theme` | Design: `karten` or `stadium` |
| `st`, `team`, `team1`, `team2` | as in the JSON API |
| `lang` | Language |

**Your own design:** Create a new folder in `template/api/themes/` with a `theme.php` (structure like `stadium/theme.php`, whose header lists the available variables). Optionally a `meta.php` provides the display name for the design switcher.

**Team icons:** The view shows the icons from `img/teams/`, found in the same way as in the rest of the LMO (see [team icons](#customization/1-team-icons)). If an icon is missing, only the name appears.

---

## 4. Leagues from football-data.org

Call: `template/api/api-liga.php?file=BL1&view=...&theme=...`

This file shows leagues from [football-data.org](https://www.football-data.org) in the same designs. No `.l98` file is needed; `file` is the code of the competition (e.g. `BL1`, `PL`, `SA`). Without `file` a selection appears.

1. Copy `api-liga-config.sample.php` to `api-liga-config.php`.
2. Enter your own API key (free of charge at football-data.org). Do not publish this file.
3. PHP needs the extension `curl` and write access to `template/api/cache/`. The data is cached for 15 minutes.

In the configuration you also set the selectable leagues, the colour zones and the crests:

| `wappenQuelle` | Meaning |
|---|---|
| `lmo` | icons from `img/teams/`, otherwise the provider's image (default) |
| `nur-lmo` | only icons from `img/teams/`, no images from the provider |
| `api` | only the provider's images |
| `aus` | no crests |

> **Privacy:** The visitor's browser loads the provider's images directly from the provider's server. With `nur-lmo` you avoid this.

`api-liga.php?file=BL1&icons=1` shows which icon was assigned to which team. Assign teams that were not found under `teamIcons` in the configuration. Leagues are supported, cup competitions are not.

---

## 5. ICS calendar from the API

`addon/api/lmo_json2ics.php` creates a calendar file from the API data: choose a league, choose a team, then download or subscribe (`webcal://`). The script may also run on another server and use the API of someone else's LMO. Leagues in sub-folders are not listed.

For your own LMO there is also the [ICS add-on](#addon-ics), which puts a link directly into the table.
