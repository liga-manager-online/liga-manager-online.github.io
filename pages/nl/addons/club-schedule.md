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

**Kolom competitie** kan het logo van de competitie tonen: het wordt uit `img/liga/small` (of `big`) gehaald. De competitienaam zonder seizoen wordt gezocht, zoals in LMO bij teamlogo's ook in andere schrijfwijzen (zonder spaties en speciale tekens, ä→ae, ö→oe, ü→ue, ß→ss of zonder umlauts); bijvoorbeeld "1. Fussball Bundesliga 2026/27" vindt `1FussballBundesliga.svg`, zodat één logo voor alle seizoenen volstaat. Zonder logo wordt de naam van de competitie als tekst getoond.

**Teamkeuze:** bij het opslaan van een nieuwe configuratie worden de teams voorgeselecteerd waarvan de naam overeenkomt met de clubnaam. De configuratie kan al met één geselecteerd team worden afgerond.

![Clubschema in het nieuwe kaartontwerp](./assets/media/vereinsplan04.png)

---

## 3. Opnemen

> Bij elke versie hoort een uitgebreide installatiehandleiding.

---

## 4. Download

- [Clubschema versie 1.5.0](https://github.com/henshingly/lmo-vereinsplan/releases/latest)
- [Laatste aanpassingen (GitHub)](https://github.com/henshingly/lmo-vereinsplan/commits/main)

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
