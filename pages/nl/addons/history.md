# History (Eeuwige ranglijst)

1. [Systeemeisen](#1-systeemeisen)
2. [Installatie](#2-installatie)
3. [Insluiten](#3-insluiten)
4. [Parameters](#4-parameters)
5. [Templates](#5-templates)
6. [Opmerkingen](#6-opmerkingen)
7. [Download](#7-download)
8. [Versiegeschiedenis](#8-versiegeschiedenis)

De add-on **History** maakt uit de competitiebestanden van meerdere seizoenen een **eeuwige ranglijst**: punten, doelpunten, winst, gelijkspel, verlies, kampioenschappen, degradaties en seizoenen per team over alle seizoenen in het competitiearchief.

---

## 1. Systeemeisen

- Een werkende (klassieke) LMO
- PHP 8.2 tot 8.6 (zoals de LMO)
- Competitiebestanden van eerdere seizoenen in het competitiearchief

---

## 2. Installatie

1. Kopieer de vier mappen van de download naar de hoofdmap van de LMO. Er worden **geen** LMO-bestanden gewijzigd, alleen nieuwe toegevoegd.
2. Open in het beheer **Opties → Addons → history** en controleer de instellingen voor de CSV-bestanden.
   - `lmo_autocreate`: laat voorlopig de `1` staan.
   - `lmo_ftpdir`, `lmo_ftpuser`, `lmo_ftpserver`, `lmo_ftppass`: **optioneel**. PHP maakt de uitvoermappen (`output/…`) eerst zelf aan. Alleen als PHP geen schrijfrechten heeft, wordt de FTP-toegang als terugval gebruikt.

Bij de eerste aanroep ontstaat in de map `output` dezelfde mappenstructuur als in de competitiemap, daarna worden de mappen gevuld met de CSV-bestanden van de gelezen competities.

---

## 3. Insluiten

Je roept het script aan met een `<iframe>` of met `include()`. Beoordeeld wordt de volledige archiefmap of een submap daarvan, eventueel ook losse competities.

**HTML**

```html
<iframe src="<url_to_lmo>/addon/history/lmo-history.php?his_liga=xyz.l98&his_folder=archive/bundesliga"></iframe>
```

**PHP**

```php
<?php
require_once("PathToLMO/init.php");
$his_liga = "xyz.l98";                    // het huidige competitiebestand
$his_folder = "archive/bundesliga";        // map met de competities van eerdere seizoenen
$his_headline = "Eeuwige ranglijst van de Bundesliga";
include (PATH_TO_ADDONDIR . "/history/lmo-history.php");
?>
```

Zonder `$his_headline` is de kop “History Tabelle”.

---

## 4. Parameters

| Parameter | Betekenis |
|---|---|
| `his_liga` | Bestandsnaam van de huidige competitie |
| `his_folder` | Map met het competitiearchief; submappen worden meegenomen |
| `his_ligen` | Losse competities voor de berekening, gescheiden door komma's (alleen in noodgevallen gebruiken) |
| `his_sort` | Sortering, zie hieronder |
| `his_template` | Template van de uitvoer, zie hieronder |
| `his_logo` | Naam van het competitielogo in `img/liga/big` en `img/liga/small` (zonder extensie), optioneel |
| `his_headline` | Kop van de tabel |

**Sortering (`his_sort`):**

- 0 punten (standaard)
- 1 overwinningen
- 2 gelijke spelen
- 3 nederlagen
- 4 wedstrijden
- 5 pluspunten of doelpunten
- 6 verschil plus/min bij de doelpunten
- 7 gemiddelde punten per wedstrijd
- 8 verschil pluspunten/minpunten
- 9 pluspunten
- 10 kampioenschappen
- 11 degradaties
- 12 seizoenen

---

## 5. Templates

| Template | Weergave |
|---|---|
| `history` | standaard, compacte tabel |
| `history_mid` | gemiddelde weergave |
| `history_all` | alle kolommen |
| `history_modern` | moderne, responsieve opmaak met donkere modus, de eerste drie plaatsen zijn gekleurd, minder belangrijke kolommen verdwijnen op kleine schermen |

Eigen templates plaats je in de map `template/history`; de naam (zonder `.tpl.php`) geef je op bij `his_template`.

---

## 6. Opmerkingen

- De mappen onder `output/` moeten voor PHP beschrijfbaar zijn (meestal rechten 775).
- De CSV-bestanden worden alleen opnieuw berekend als het competitiebestand nieuwer is dan de bestaande CSV.
- Bij gelijke stand geldt voor elke sortering: punten, doelsaldo, gescoorde doelpunten, daarna teamnaam (A tot Z).
- Minpunten worden ook berekend voor competities zonder minpunten (3-puntenregel). Afzonderlijke teamseizoenen kun je via `config/history/exclude.txt` uitsluiten.
- Competitielogo: de templates `history_all` en `history_modern` tonen een logo alleen als het gevonden wordt. Gezocht wordt achtereenvolgens naar `his_logo`, de naam van de archiefmap en de naam van het competitiebestand.
- `his_folder`, `his_liga`, `his_ligen` en `his_template` worden gecontroleerd (geen `..`, alleen bestaande templates), arrays in de URL worden genegeerd.

---

## 7. Download

- [History op GitHub](https://github.com/liga-manager-online/lmo_addon_history/releases/latest)

---

## 8. Versiegeschiedenis

**1.7.4**

- PHP 8.4: `fgetcsv()` met de parameter `$escape`, geen meldingen meer in het foutlogboek.

**1.7.3**

- Template `history_modern`: de titelbalk is even breed als de tabel.

**1.7.2**

- Minpunten ook voor competities met de 3-puntenregel; teamseizoenen kunnen van de beoordeling worden uitgesloten.

**1.7.1**

- Teams met slechts één seizoen tonen 0 in plaats van lege velden bij minpunten en verschil.

**1.7.0**

- Nieuw template `history_modern`, competitielogo via `his_logo`, juiste kolomkop “Team”.

**1.6.0**

- Werkt met de huidige LMO en PHP 8, parametercontrole, uniforme regel bij gelijke stand, CSV-cache, HTML5/UTF-8, responsieve templates.
