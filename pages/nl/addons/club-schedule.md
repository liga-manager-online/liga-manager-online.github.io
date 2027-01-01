# Clubschema

De Clubschema-add-on maakt uit alle LMO-competities een totaalschema van je club, met vrij te kiezen competities en teams. De uitvoerbestanden kun je via een link in je homepage opnemen.

![Weergave van het clubschema](./assets/media/vereinsplan01.png)

**Functies:**

- Uitgebreide configuratiemogelijkheden in het beheergedeelte
- Uitvoer naar keuze als dynamische weergave (schuiffunctie per maand) of statische weergave
- Aanmaken van totaal-, thuis- en uitschema
- Compacte uitslagenlijst met betrekking tot de huidige speeldag
- PDF-export van de clubschema's
- Ondersteuning van veel LMO-uitvoervariabelen in de meegeleverde templates
- Modern, responsief ontwerp (kaarten, tabel of tijdlijn) met lichte en donkere modus
- Voorbeeldafbeeldingen bij de keuze van template en stylesheet

---

1. [Systeemeisen](#1-systeemeisen)
2. [Configuratie](#2-configuratie)
3. [Opnemen](#3-opnemen)
4. [Download](#4-download)
5. [Versiegeschiedenis](#5-versiegeschiedenis)

![Beheeraanroep van het clubschema](./assets/media/vereinsplan02.png)

---

## 1. Systeemeisen

- Een werkende LMO vanaf versie 4.2.0 (PHP 8). De integratie in de beheerinterface is al onderdeel van LMO, handmatige wijzigingen in LMO-bestanden zijn niet meer nodig.
- Voor de PDF-export is de PDF-klassenbibliotheek nodig (`addon/classlib/classes/pdf` met de PDF-class van [Wayne Munro, R&OS Ltd](http://www.ros.co.nz/pdf)). Ze wordt vanaf LMO 4.2.0 met de LMO meegeleverd; de PDF-add-on is niet nodig.

---

## 2. Configuratie

De **Clubschema**-add-on wordt beheerd via de LMO-beheerinterface.

![Configuratie van het clubschema](./assets/media/vereinsplan03.png)

**Ontwerp:** nieuwe configuraties gebruiken het responsieve template `vereinsplan-modern` (HTML5, UTF-8) met de stylesheet `vereinsplan-karten`. Je kunt ook kiezen voor `vereinsplan-tabelle` (compacte tabel, op mobiel als kaarten) of `vereinsplan-zeitleiste`. Alle drie volgen automatisch de lichte of donkere modus van het apparaat en de thuiswedstrijden van je club zijn gemarkeerd. In stap 2 van de configuratie toont een voorbeeld hoe template en stylesheet eruitzien.

De klassieke templates (`vereinsplan`, `vereinsplan-mid`, `vereinsplan-full`) en de stylesheet `vereinsplan` blijven beschikbaar. De verwijderde templates `vereinsplan-v112` en `vereinsplan-xhtml1-*` worden in bestaande configuraties automatisch vervangen door `vereinsplan` of `vereinsplan-full`.

**Kolom competitie** kan het logo van de competitie tonen: het wordt uit `img/liga/small` (of `big`) gehaald. Zoals overal in LMO wordt eerst de bestandsnaam van het competitiebestand (zonder `.l98`) gezocht en daarna de competitienaam zonder seizoen, beide ook in andere schrijfwijzen (zonder spaties en speciale tekens, ä→ae, ö→oe, ü→ue, ß→ss of zonder umlauts); bijvoorbeeld "1. Fussball Bundesliga 2026/27" vindt `1FussballBundesliga.svg`, zodat één logo voor alle seizoenen volstaat. Zonder logo wordt de naam van de competitie als tekst getoond.

**Teamkeuze:** bij het opslaan van een nieuwe configuratie worden de teams voorgeselecteerd waarvan de naam overeenkomt met de clubnaam. De configuratie kan al met één geselecteerd team worden afgerond.

### De vier stappen in het kort

1. **Configuratiebestand kiezen:** Kies de configuratie (een `.cfg`-bestand in de map `config/vereinsplan`) die je wilt bewerken of activeren. Er kunnen meerdere configuraties naast elkaar bestaan, bijvoorbeeld één per club of team. Onder "Weergave opslaan competitieresultaten" bepaal je of de sectie "Clubschema" in het bewerkingsformulier van de competitie alleen voor volledige beheerders of voor alle gebruikers met toegang tot het bewerken van competities zichtbaar is. Daar kan ook "Clubschema-bestanden aanmaken" vooraf worden ingesteld.
2. **Basisinstellingen:** naam van de configuratie, gegevens van de club, uiterlijk, kolommen, sliderweergave, PDF en uitvoerbestanden (zie hieronder).
3. **Competities kiezen:** Alle gevonden competities in de competitiemap worden getoond. "Alles selecteren", "Selectie opheffen" en "Selectie omkeren" maken kiezen makkelijker. Het clubschema ondersteunt niet alle soorten knock-outrondes.
4. **Teams kiezen:** Bij elke gekozen competitie worden de teams van je club gemarkeerd. Met "afronden" wordt de configuratie opgeslagen. Daarna toont de add-on de links naar het schema en naar de resultaten die je in je homepage opneemt (zie [Opnemen](#3-opnemen)).

### Basisinstellingen in detail (stap 2)

**Configuratie en competitiemap**

| Instelling | Betekenis |
|---|---|
| Huidige configuratie overschrijven / nieuwe configuratie | De geladen `.cfg` wordt overschreven of onder een nieuwe naam opgeslagen (de extensie `.cfg` ligt vast). De naam bepaalt ook de namen van de uitvoerbestanden. |
| Competitiemap | Map met de competitiebestanden, relatief ten opzichte van de LMO-map (standaard `ligen/`). |

**Club**

| Instelling | Betekenis |
|---|---|
| Clubnaam (lang) / (kort) | Naam van de club voor titels en kopregels. Bij het opslaan van een nieuwe configuratie worden ook de teams voorgeselecteerd waarvan de naam of korte naam overeenkomt. |
| Clubhal, stadion | Staat deze naam in de notitie van een wedstrijd (bijvoorbeeld bij toernooien), dan telt de wedstrijd als thuiswedstrijd van de club. |

**Opmaakbesturing**

| Instelling | Betekenis |
|---|---|
| Datumnotatie | Opbouw van de datum in PHP-notatie `date()`, bijv. `d.m.y` geeft 23.01.27 en `d.m.Y` geeft 23.01.2027. |
| Datum altijd tonen | Uit (standaard): de datum staat alleen bij de eerste van meerdere opeenvolgende wedstrijden op dezelfde dag; bij de volgende blijft het veld leeg. Aan: de datum staat bij elke wedstrijd. Geldt voor alle uitvoer (totaal-, thuis- en uitschema). |
| Tijdnotatie | Opbouw van de tijd, bijv. `H:i` geeft 15:30. |
| Doelpuntenplaatshouder | Teken voor de uitslag van nog niet gespeelde wedstrijden (standaard `-`). |
| Cachefactor | Na dit aantal aanroepen wordt de uitvoer opnieuw aangemaakt. Bij `0` gebeurt dat bij elke aanroep; hoe meer bezoekers de pagina heeft, hoe hoger de waarde kan zijn. |
| Gekozen team markeren | Thuiswedstrijden van de club worden in de uitvoer gemarkeerd. |

**Uiterlijk**

| Instelling | Betekenis |
|---|---|
| Sjabloon schema / stylesheet basis | Opbouw en vormgeving van het schema. Het voorbeeld toont hoe de keuze eruitziet. Aanbevolen: `vereinsplan-modern` met `vereinsplan-karten`, `vereinsplan-tabelle` of `vereinsplan-zeitleiste`. |
| Sjabloon resultaten / stylesheet slider | Opbouw van de compacte resultatenlijst en stylesheet voor de sliderweergave. |
| XHTML ondersteunen | Alleen nodig voor oude XHTML-pagina's; moderne sjablonen zijn HTML5. |

**Kolommen van de uitvoer**

| Instelling | Betekenis |
|---|---|
| Teamnaam | Getoond als lange, middellange of korte teamnaam. |
| Teamlogo | Klein logo, groot logo, groot logo met tekst of verborgen (logo's uit `img/teams/small` of `big`, gezocht via de lange teamnaam, zoals in de LMO). |
| Schema linken (nieuw venster) | Link naar het schema van het team. |
| Homepagesymbool / linken (nieuw venster) | Symbool en link naar de homepage van het team, als die in de LMO is ingevuld. |
| Kolom competitie | Als competitiesymbool, als tekst, als competitielogo (`img/liga`, anders tekst) of verborgen. Bij tekst is de kolomkop instelbaar; "Competitie linken" verwijst naar de stand van de competitie. |
| Kolom notitie | Als notitiesymbool, als tekst of verborgen; kolomkop en symbool zijn instelbaar. |
| Kolom verslag | Link naar het wedstrijdverslag of verborgen; kolomkop, symbool en nieuw venster zijn instelbaar. |

**Sliderweergave (alleen dynamische uitvoer)**

| Instelling | Betekenis |
|---|---|
| Sliderweergave aanmaken | Het schema wordt ook aangemaakt met in- en uitklapbare maanden. |
| Slider-JS insluiten | Sluit het benodigde JavaScript in. Uitzetten als je pagina het al bevat. |
| Start | Bij het openen is de meest recente maand uitgeklapt, zijn alle maanden ingeklapt of zijn alle uitgeklapt. |

**PDF**

| Instelling | Betekenis |
|---|---|
| PDF-document aanmaken | Maakt aanvullend een PDF-bestand van het schema. |
| PDF-link tonen (nieuw venster) | Toont in de uitvoer de link naar de PDF. |
| PDF liggend | De pagina wordt liggend in plaats van staand afgedrukt. |
| Kolom competitie / notitie tonen | Bepaalt of deze kolommen in de PDF staan. |
| Nieuwe pagina per maand | Elke maand begint op een nieuwe PDF-pagina. |
| 1e en 2e clublogo | Twee logo's in de PDF-kop (bestandsnaam zonder extensie, breedte en hoogte en positie x/y in PDF-punten; de standaardwaarden passen bij A4). |

**Uitvoerbestanden**

Per configuratie komen in de map `output` de bestanden `<naam>.txt` (schema), `<naam>.pdf.txt` (PDF-link) en `<naam>_res.txt` (resultaten). "Bestanden aan het einde aanmaken" maakt ze aan zodra de wizard is afgerond. Daarna werkt de add-on ze automatisch bij wanneer in het beheer een competitie wordt opgeslagen met "Clubschema-bestanden aanmaken" daar ingeschakeld.

### Opmerkingen

- **Datum één keer per dag:** Spelen meerdere teams van de club op dezelfde dag (bijvoorbeeld 23.01. in twee competities), dan staat de datum alleen op de eerste kaart. Met "Datum altijd tonen" staat hij op elke kaart.
- **Wedstrijden zonder datum:** Heeft een wedstrijd in de LMO nog geen aanvangstijd, dan staat hij in een aparte sectie "Wedstrijden zonder datum".
- **Competitielogo:** Het logo wordt gevonden via de competitienaam zonder seizoen, dus één logo geldt voor alle seizoenen.
- **Wijzigingen zichtbaar maken:** Het schema is een kant-en-klaar bestand. Na gewijzigde instellingen of logo's moet het opnieuw worden aangemaakt ("Clubschema aanmaken" in het beheer of het opslaan van een competitie).

![Clubschema in het nieuwe kaartontwerp](./assets/media/vereinsplan04.png)

---

## 3. Opnemen

> Bij elke versie hoort een uitgebreide installatiehandleiding.

De kant-en-klare schema's kunnen op twee manieren in je homepage worden opgenomen:

- **Als link of pagina van de LMO:** totaalschema `addon/vereinsplan/showvereinsplan.php`, andere configuratie `addon/vereinsplan/showvereinsplan.php?cfg=<naam>`, PDF `addon/vereinsplan/vereinsplan-pdf.php`. Aan het einde van de wizard toont de add-on de bijbehorende links.
- **Als tekstbestand:** de bestanden `<naam>.txt` en `<naam>_res.txt` in de map `output` bevatten de kant-en-klare HTML-code en kunnen in eigen pagina's worden opgenomen (bijvoorbeeld met een PHP-`include`).

Schrijfrechten zijn nodig voor de mappen `config/vereinsplan` en `output`. Maak het schema na elke wijziging van de instellingen opnieuw aan (zie de opmerkingen in sectie 2).

---

## 4. Download

- [Clubschema versie 1.5.0](https://github.com/liga-manager-online/lmo_addon_vereinsplan/releases/latest)
- [Laatste aanpassingen (GitHub)](https://github.com/liga-manager-online/lmo_addon_vereinsplan/commits/main)

---

## 5. Versiegeschiedenis

**1.0.0**

- Basisuitvoer

**1.1.0**

- Sortering van de competities in de configuratie-interface
- Competitiemap te kiezen in de configuratie-interface
- Diverse schuiffuncties in het uitvoerbestand
- PDF-aanmaak in combinatie met de LMO-add-on PDF Printer 1.0 Alpha 1
- En nog veel meer

**1.3.0**

- Ondersteunt links: teamschema, homepage, stand of wedstrijdverslag
- Neemt teamwapens op
- PDF-aanmaak via de geïntegreerde LMO-PDF-Classlib
- Aanzienlijke configuratie-uitbreidingen in het beheergedeelte
- Ondersteunt veel LMO-uitvoervariabelen in het template
- Bugfixes uit het LMO-forum
- En nog veel meer

**1.5.0**

- Nieuw ontwerp: template `vereinsplan-modern` met de stylesheets kaarten, tabel en tijdlijn (mobiel en pc, lichte en donkere modus), standaard voor nieuwe configuraties
- Voorbeeldafbeeldingen bij de keuze van template en stylesheet
- Teams worden voorgeselecteerd op basis van de clubnaam; "voltooien" kan al met één team
- Oude templates samengevoegd en omgezet naar HTML5/UTF-8, de eerdere namen worden automatisch vervangen
- GIF-afbeeldingen vervangen door SVG
- "PDF-link tonen" was in het beheergedeelte altijd uitgeschakeld

**1.4.1**

- Beveiliging: parameters worden gecontroleerd, de beheerformulieren zijn beschermd tegen vervalste aanvragen (CSRF), configuratiebestanden worden alleen in de configuratiemap met de extensie `.cfg` opgeslagen
- Nieuwe configuraties werden met de verkeerde extensie `.tvh` in plaats van `.cfg` opgeslagen

**1.4.0**

- Aangepast aan LMO 4.2.0 en PHP 8
- Integratie in de beheerinterface via hooks in de LMO-kern
- PDF-export via de eigen PDF-Classlib van LMO (Cezpdf)
- Talrijke bugfixes
