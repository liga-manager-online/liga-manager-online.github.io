# JSON-API en competitieweergave

1. [Overzicht](#1-overzicht)
2. [JSON-API](#2-json-api)
3. [Competitieweergave](#3-competitieweergave)
4. [Competities van football-data.org](#4-competities-van-football-data-org)
5. [ICS-agenda uit de API](#5-ics-agenda-uit-de-api)

De API-uitbreiding maakt de gegevens van je competities bruikbaar voor andere sites en programma's: als (alleen-lezen) **JSON-interface** en als kant-en-klare, **op de server gegenereerde competitieweergave** met wisselbare ontwerpen. Beide gebruiken dezelfde rekenlogica als de gewone LMO-interface; er is geen tweede, apart onderhouden berekening.

> **Opmerking:** De API-uitbreiding zit niet in het LMO-pakket, maar is een **aparte download** ([GitHub](https://github.com/henshingly/lmo_json-api)). Pak haar uit in je LMO-map (ze maakt `addon/api/` en `template/api/` aan).

---

## 1. Overzicht

| Bestand | Doel |
|---|---|
| `addon/api/lmo-api.php` | JSON-interface (alleen lezen) |
| `addon/api/init-api.php` | Lichte initialisatie van de interface (zonder sessie) |
| `template/api/lmo-liga.php` | Complete competitieweergave in één bestand, met ontwerpen (thema's) |
| `template/api/api-liga.php` | Dezelfde weergave met gegevens van football-data.org |
| `template/api/api-liga-config.sample.php` | Voorbeeld voor de instellingen van `api-liga.php` |
| `template/api/themes/` | Ontwerpen `karten` en `stadium` |
| `addon/api/lmo_json2ics.php` | ICS-agenda uit de API-gegevens |

---

## 2. JSON-API

Aanroep: `addon/api/lmo-api.php?file=XXX.l98&resource=...`

De interface is **alleen-lezen**, vereist geen aanmelding, plaatst geen cookies en staat aanvragen vanaf andere domeinen toe (CORS). Antwoorden worden 60 seconden gecachet.

| Parameter | Betekenis |
|---|---|
| `file` | Bestandsnaam van de competitie met extensie `.l98` (verplicht, zonder submappen) |
| `resource` | Gewenste bron (zie hieronder), standaard `info` |
| `st` | Speeldag, alleen voor `results` |
| `team` | Teamnummer als filter, alleen voor `program` |
| `team1`, `team2` | Teamnummers, alleen voor `h2h` |
| `lang` | Taal, bijv. `Englisch` (naam van het LMO-taalbestand); anders de standaardtaal |

| Bron | Inhoud |
|---|---|
| `info` | Metagegevens van de competitie |
| `table` | Stand (incl. sportspecifieke extra velden) |
| `results` | Uitslagen van een speeldag |
| `program` | Speelschema, optioneel voor één team |
| `cross` | Kruistabel (alle wedstrijden als matrix) |
| `graph` | Verloop van de ranglijstpositie per speeldag (vormcurve) |
| `h2h` | Onderlinge duels van twee teams |

Voorbeeld:

```
addon/api/lmo-api.php?file=1l_2024-25.l98&resource=table
```

De resource `table` geeft bij elk team de markering in de stand (`zone`): `meister`, `championsLeague`, `championsLeagueQuali`, `europaLeague`, `conferenceLeague`, `relegation`, `absteiger` of `null`. Onder `farbschema` staan de bijbehorende kleuren en, indien in de competitie ingesteld, de eigen naam (`name`). Staat overal `null`, dan zijn er in de [basisinstellingen](#edit-league/4-basisinstellingen) van de competitie geen markeringen ingevuld.

---

## 3. Competitieweergave

Aanroep: `template/api/lmo-liga.php?file=XXX.l98&view=...&theme=...`

**Live voorbeeld:** [https://www.liga-manager-online.org/test/lmo_git/template/api/lmo-liga.php](https://www.liga-manager-online.org/test/lmo_git/template/api/lmo-liga.php)

Dit bestand vervangt de afzonderlijke HTML-pagina's en genereert de weergave direct op de server. De competitie mag in een submap staan (bijv. `file=dfb/04er-liga.l98`). Zonder `file` toont het een aanklikbare keuze van alle competities en submappen.

| Parameter | Betekenis |
|---|---|
| `file` | Competitie, evt. met submap |
| `dir` | Submap waarvan de competities worden getoond |
| `view` | `uebersicht` (standaard), `tabelle`, `ergebnisse`, `spielplan`, `kreuztabelle`, `fieberkurve`, `direkte-duelle` |
| `theme` | Ontwerp: `karten` of `stadium` |
| `st`, `team`, `team1`, `team2` | zoals bij de JSON-API |
| `lang` | Taal |

**Eigen ontwerp:** Maak in `template/api/themes/` een nieuwe map met een `theme.php` (opbouw als `stadium/theme.php`; bovenaan staat welke variabelen beschikbaar zijn). Optioneel geeft een `meta.php` de weergavenaam voor de ontwerpkiezer.

**Teamiconen:** De weergave toont de iconen uit `img/teams/`, met dezelfde zoekmethode als in de rest van de LMO (zie [teamiconen](#customization/1-teamiconen)). Ontbreekt een icoon, dan verschijnt alleen de naam.

---

## 4. Competities van football-data.org

Aanroep: `template/api/api-liga.php?file=BL1&view=...&theme=...`

Dit bestand toont competities van [football-data.org](https://www.football-data.org) in dezelfde ontwerpen. Een `.l98`-bestand is niet nodig; `file` is hier de code van de competitie (bijv. `BL1`, `PL`, `SA`). Zonder `file` verschijnt een keuzelijst.

1. Kopieer `api-liga-config.sample.php` naar `api-liga-config.php`.
2. Vul je eigen API-sleutel in (gratis bij football-data.org). Maak dit bestand niet openbaar.
3. PHP heeft de extensie `curl` en schrijfrechten voor `template/api/cache/` nodig. De gegevens worden 15 minuten gecachet.

In de configuratie bepaal je ook de beschikbare competities, de kleurzones en de clublogo's:

| `wappenQuelle` | Betekenis |
|---|---|
| `lmo` | iconen uit `img/teams/`, anders de afbeelding van de aanbieder (standaard) |
| `nur-lmo` | alleen iconen uit `img/teams/`, geen afbeeldingen van de aanbieder |
| `api` | alleen afbeeldingen van de aanbieder |
| `aus` | geen clublogo's |

> **Privacy:** Afbeeldingen van de aanbieder laadt de browser van de bezoeker rechtstreeks van diens server. Met `nur-lmo` voorkom je dat.

`api-liga.php?file=BL1&icons=1` toont welk icoon aan welk team is toegewezen. Niet gevonden teams wijs je in de configuratie toe onder `teamIcons`. Competities worden ondersteund, bekertoernooien niet.

---

## 5. ICS-agenda uit de API

`addon/api/lmo_json2ics.php` maakt uit de API-gegevens een agendabestand: competitie kiezen, team kiezen en dan downloaden of abonneren (`webcal://`). Het script kan ook op een andere server staan en de API van een andere LMO gebruiken. Competities in submappen worden niet getoond.

Voor je eigen LMO is er ook de [ICS-add-on](#addon-ics), die een link rechtstreeks in de stand plaatst.
