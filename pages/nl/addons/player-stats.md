# Spelersstatistieken

1. [Configuratie](#1-configuratie)

![Gebruikersweergave](./assets/media/spielerstatistik01.png)

Met deze add-on kun je spelersstatistieken voor de Liga Manager Online vastleggen en publiceren. De flexibele configuratie maakt hem bruikbaar voor veel verschillende sporten.

Je kunt drie soorten kolommen aanmaken: **tekst**, **getallen** en **formules**. De volgorde van de kolommen wijzig je in het beheergedeelte met de muis of je vinger: pak het symbool ↔ in de kolomkop, sleep de kolom naar de nieuwe plek en laat los. De volgorde wordt direct opgeslagen en geldt ook in de bezoekersweergave; bezoekers kunnen haar zelf niet wijzigen. De eerste kolom (Name) blijft altijd vooraan. Formules en de ingestelde standaardsortering verhuizen mee. Sla niet-opgeslagen invoer in de tabel eerst op met **Spelerstatistieken bijwerken**. Na het aanmaken van de spelers verschijnt de opstelling eronder, waar je voor elke speler de passende waarden invoert. In formulekolommen kun je met de getalkolommen rekenen (bijv. gemiddeld aantal doelpunten).

**Spelersfoto's opnemen**

- **Map:** Sla de foto's op in de map `img/spieler/`. De LMO zoekt eerst daar, dan in `img/spieler/big/` en tenslotte in `img/spieler/small/`. De eerste treffer wordt gebruikt.
- **Bestandsnaam:** De bestandsnaam is de naam van de speler precies zoals in de eerste kolom (Name) van de statistiek, plus de bestandsextensie, bijvoorbeeld `Max Mustermann.jpg`. De LMO probeert achtereenvolgens (in elke map en met elk bestandstype):
  1. de naam zonder het teken `/`,
  2. de naam met omgeschreven umlauten en accenten; spaties en punten blijven staan. Beide omschrijvingen worden geprobeerd: `ä`→`ae`, `ö`→`oe`, `ü`→`ue`, `ß`→`ss` of vereenvoudigd `ä`→`a`, `ö`→`o`, `ü`→`u`, `é`→`e`. Voorbeeld: `Jörg Müller` → `Joerg Mueller.jpg` of `Jorg Muller.jpg`. Ook bestanden waarin de umlauten simpelweg ontbreken worden gevonden (`Jrg Mller.jpg`),
  3. de naam zonder enig speciaal teken. Alleen de letters `a-z`, `A-Z` en de cijfers `0-9` blijven staan. Spaties, punten, koppeltekens en apostrofs vervallen. Voorbeelden: `Jörg Müller` → `JoergMueller.jpg` of `JorgMuller.jpg`, `Jean-Pierre O'Neil` → `JeanPierreONeil.jpg`,
  4. de naam uit 3. zonder achtervoegde cijfers of de tekens `I`, `(`, `A`, `)`. Zo vindt `Max Mustermann 2` de foto `MaxMustermann.jpg`.
- **Aanbeveling:** Geef de bestanden een naam volgens stap 3, dus alleen met letters en cijfers, bijvoorbeeld `MaxMustermann.jpg`. Dat werkt op elke server, ook bij systemen met een andere tekenset.
- **Bestandstypen:** Eerst wordt `.svg` gezocht, daarna de typen uit `config/classlib/cfg.txt` in de daar vermelde volgorde (standaard GIF, JPG, PNG, JPEG, bij nieuwe installaties ook WebP). Bestaat een foto in meerdere typen, dan wint de eerste treffer.
- **Hoofdletters en kleine letters:** Op Linux-servers tellen ze mee. `max mustermann.jpg` wordt voor `Max Mustermann` niet gevonden.
- **Kolomiconen in dezelfde map:** In `img/spieler/` staan ook de iconen van de kolomkoppen (bijvoorbeeld `Tore.svg`). Een speler die precies zo heet als een kolom zou dat icoon als foto krijgen.
- **Weergave:** Alle foto's worden met dezelfde hoogte getoond; de breedte volgt automatisch uit de beeldverhouding. De hoogte stel je in bij de configuratie van de spelersstatistiek onder **Hoogte van de spelersfoto's** (standaard 64 pixels, `0` = originele grootte). De browser schaalt alleen de weergave en laadt altijd het hele bestand, let dus op een verstandige bestandsgrootte.
- **Vergroting:** Een klik op een foto opent die vergroot (overlay) met de naam van de speler eronder. Sluiten kan met een klik, met de Esc-toets of met het kruisje rechtsboven. Hetzelfde bestand wordt gebruikt, sla dus een voldoende grote foto op voor een scherpe vergroting.

**Spelerslinks opnemen**
Om spelers te koppelen maak je in het beheergedeelte een kolom **„Spelers Link"** (tekst 032 in `lang/spieler/lang-Nederlands.txt`; in andere talen de overeenkomstige tekst uit `lang/spieler/lang-[taal].txt`, bijv. „Spielerlink" in het Duits) aan. Voor elke speler kan een link worden opgeslagen; ontbreekt die, dan wordt er niet gekoppeld. De kolomkop wordt in elke taal herkend, de statistiek werkt dus ook wanneer de pagina in een andere taal wordt getoond dan die waarin de kolom is aangemaakt. Hij moet echter precies zo geschreven zijn als de tekst van de betreffende taal.

**Kolomafbeeldingen opnemen**
In plaats van tekstkoppen kun je ook iconen voor kolommen gebruiken. Sla daarvoor een afbeelding met de kolomnaam op in de map `img/spieler/`. Dezelfde formaten gelden als bij team- en competitie-iconen (SVG heeft voorrang, anders de bestandstypen uit `config/classlib/cfg.txt`: standaard GIF, JPG en PNG, bij nieuwe installaties ook WebP). Voorbeelden zijn al aanwezig.

**Statistieken van meerdere clubs met wapens**
Gebruik je **„Team"** (tekst 025 in `lang/spieler/lang-Nederlands.txt`; in andere talen de overeenkomstige tekst uit `lang/spieler/lang-[taal].txt`, bijv. „Verein" in het Duits) als kolomkop, dan wordt clubondersteuning geactiveerd: keuzelijst, clubwapens (indien aanwezig) en links naar clubhomepages. Bestaat er een clubwapen, dan toont de statistiek alleen het wapen (de clubnaam verschijnt als tooltip), anders de clubnaam als tekst. De kolomkop wordt in elke taal herkend, de statistiek werkt dus ook wanneer de pagina in een andere taal wordt getoond dan die waarin de kolom is aangemaakt. Hij moet echter precies zo geschreven zijn als de tekst van de betreffende taal.

---

## 1. Configuratie

### Bezoekersweergave

| Instelling | Betekenis |
|---|---|
| Weergave per pagina | Aantal getoonde vermeldingen; `0` = geen beperking |
| Voorsortering | Kolom waarop eerst wordt gesorteerd |
| Sortering | Volgorde van de voorsortering |
| Extra sorteerkolom | Toont een aparte sorteerkolom; anders gebeurt het sorteren via de tabelkoppen |
| Per club tonen | Activeert de verdeling per club |
| Nulwaarden tonen | Toont ook lege velden; tekenreeksen worden altijd getoond |

### Beheerweergave

| Instelling | Betekenis |
|---|---|
| Voorsortering beheerder | Kolom waarop eerst wordt gesorteerd |
| Hulpbeheerder | Geeft hulpbeheerders toegang tot de spelersstatistieken |
| Hulpbeheerder (kolommen) | Geeft hulpbeheerders ook toegang tot het kolombeheer |
