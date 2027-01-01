# Darts- en volleybalpatch

1. [Systeemeisen](#1-systeemeisen)
2. [Installatie](#2-installatie)
3. [Volleybal](#3-volleybal)
4. [Darts](#4-darts)
5. [Download](#5-download)

De patch breidt de LMO uit met twee sporten: **volleybal** met setstanden, set- en balpunten, en **darts** met legs, afgelaste wedstrijden en beslissingswedstrijden.

> **Opmerking:** De patch zit niet in het LMO-pakket, maar is een **aparte download** ([GitHub](https://github.com/liga-manager-online/lmo_patch_dart_volleyball)). Anders dan een add-on **vervangt hij bestanden van de LMO**.

---

## 1. Systeemeisen

- LMO vanaf versie 4.2.0
- PHP 8.2 of nieuwer, geen verdere extensies

---

## 2. Installatie

1. Maak een back-up van je LMO-map.
2. Kopieer de inhoud van de map `lmo/` naar de hoofdmap van de LMO en overschrijf de bestaande bestanden, ook in `lang/`.
3. Maak een nieuwe competitie aan en kies in de eerste stap de **Sporttak**. Bij bestaande competities vind je die in de [basisinstellingen](#edit-league/4-basisinstellingen).

Bestaande competities blijven ongewijzigd werken.

> **Belangrijk na elke LMO-update:** Een update overschrijft de bestanden van de patch. Installeer daarna de **actuele** versie van de patch opnieuw. Een oudere versie kan nieuwe functies van de LMO weer verwijderen.

---

## 3. Volleybal

Een competitie geldt als volleybalcompetitie als de sporttak **Volleyball** is gekozen of de naam van de competitie het woord „Volleyball” bevat.

**Winnende sets:** In de basisinstellingen kies je 3 (standaard) of 2 winnende sets.

**Uitslagen invoeren:** In het uitslagveld komt de setstand, bijvoorbeeld `3:1`. De afzonderlijke sets vul je in het notitieveld in, gescheiden door een komma of puntkomma:

```
(25:23,25:18,23:25,27:25)
```

Daaruit berekent de LMO de set- en balpunten.

**Weergave van de stand:** Die hangt af van een toevoeging aan het eind van de competitienaam. Bezoekers zien de toevoeging niet.

| Naam van de competitie | Weergave |
|---|---|
| `Volleyball Seizoen XY` | kort |
| `Volleyball Seizoen XY -M` | middel, met punten 3P tot 0P |
| `Volleyball Seizoen XY -X` | volledig, met alle uitslagen van 3:0 tot 0:3 |
| `Volleyball Seizoen XY -O` | oude sortering met verschil in plaats van quotiënt |

**Punten:** De punten voor winst en verlies stel je zoals gewoonlijk in de basisinstellingen in.

---

## 4. Darts

Bij de sporttak **Dart** komen in de uitslageneditor erbij:

- gewonnen **legs** voor thuis en uit
- **afgelaste, gestaakte en verplaatste wedstrijden** met een passende weergave in het speelschema
- een **beslissingswedstrijd** na afloop van de wedstrijd

---

## 5. Download

- [Darts- en volleybalpatch op GitHub](https://github.com/liga-manager-online/lmo_patch_dart_volleyball)
