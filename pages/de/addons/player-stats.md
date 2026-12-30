# Spielerstatistik

1. [Konfiguration](#1-konfiguration)

![Useransicht](./assets/media/spielerstatistik01.png)

Mit diesem Addon kannst du Spielerstatistiken für den Liga Manager Online erfassen und veröffentlichen. Die flexible Konfiguration macht es für viele verschiedene Sportarten nutzbar.

Du kannst drei Arten von Spalten anlegen: **Text**, **Zahlen** und **Formeln**. Die Reihenfolge der Spalten änderst du im Adminbereich per Maus oder Finger: Fasse das Symbol ↔ im Spaltenkopf an, ziehe die Spalte an die neue Stelle und lasse sie los. Die Reihenfolge wird sofort gespeichert und gilt auch in der Besucheransicht, Besucher selbst können sie nicht ändern. Die erste Spalte (Name) bleibt immer vorn. Formeln und die eingestellte Vorsortierung wandern mit. Ungespeicherte Eingaben in der Tabelle solltest du vorher mit **Spielerstatistik updaten** sichern. Nach dem Anlegen der Spieler erscheint die Aufstellung darunter, wo du für jeden Spieler die passenden Werte einträgst. In Formelspalten kannst du mit den Zahlenspalten rechnen (z. B. Durchschnittstore).

**Spielerfotos einbinden**

- **Ordner:** Speichere die Fotos im Verzeichnis `img/spieler/`. Der LMO sucht zuerst dort, dann in `img/spieler/big/` und zuletzt in `img/spieler/small/`. Der erste Treffer wird verwendet.
- **Dateiname:** Der Dateiname ist der Spielername, genau wie er in der ersten Spalte (Name) der Statistik steht, plus Dateiendung, zum Beispiel `Max Mustermann.jpg`. Der LMO probiert nacheinander (in jedem Ordner und mit jedem Dateityp):
  1. den Namen ohne das Zeichen `/`,
  2. den Namen mit umgeschriebenen Umlauten und Akzenten, Leerzeichen und Punkte bleiben erhalten. Umgeschrieben wird auf beide Arten: `ä`→`ae`, `ö`→`oe`, `ü`→`ue`, `ß`→`ss` oder vereinfacht `ä`→`a`, `ö`→`o`, `ü`→`u`, `é`→`e`. Beispiel: `Jörg Müller` → `Joerg Mueller.jpg` oder `Jorg Muller.jpg`. Auch Dateien, bei denen die Umlaute einfach fehlen, werden gefunden (`Jrg Mller.jpg`),
  3. den Namen ohne alle Sonderzeichen. Erhalten bleiben nur die Buchstaben `a-z`, `A-Z` und die Ziffern `0-9`. Leerzeichen, Punkte, Bindestriche und Apostrophe entfallen. Beispiele: `Jörg Müller` → `JoergMueller.jpg` oder `JorgMuller.jpg`, `Jean-Pierre O'Neil` → `JeanPierreONeil.jpg`,
  4. den Namen aus 3. ohne angehängte Ziffern oder die Zeichen `I`, `(`, `A`, `)`. So findet `Max Mustermann 2` das Foto `MaxMustermann.jpg`.
- **Empfehlung:** Benenne die Dateien nach Schritt 3, also nur mit Buchstaben und Ziffern, zum Beispiel `MaxMustermann.jpg`. Das funktioniert auf jedem Server, auch bei Systemen mit anderer Zeichenkodierung.
- **Dateitypen:** Zuerst wird nach `.svg` gesucht, danach nach den Typen aus `config/classlib/cfg.txt` in der dort eingetragenen Reihenfolge (Standard: GIF, JPG, PNG, JPEG, bei neuen Installationen auch WebP). Gibt es ein Foto in mehreren Typen, gewinnt der erste Treffer.
- **Groß- und Kleinschreibung:** Auf Linux-Servern zählt sie. `max mustermann.jpg` wird für `Max Mustermann` nicht gefunden.
- **Spaltenicons im selben Ordner:** In `img/spieler/` liegen auch die Icons der Spaltenüberschriften (zum Beispiel `Tore.svg`). Ein Spieler, der genau wie eine Spalte heißt, würde dieses Icon als Foto bekommen.
- **Anzeige:** Alle Fotos werden mit derselben Höhe angezeigt, die Breite ergibt sich automatisch aus dem Seitenverhältnis. Die Höhe stellst du in der Konfiguration der Spielerstatistik unter **Höhe der Spielerfotos** ein (Standard 64 Pixel, `0` = Originalgröße). Der Browser skaliert nur die Anzeige und lädt immer die ganze Datei, achte also auf eine sinnvolle Dateigröße.
- **Vergrößerung:** Ein Klick auf ein Foto öffnet es in einer vergrößerten Ansicht (Overlay) mit dem Spielernamen darunter. Geschlossen wird es per Klick, mit der Taste Esc oder über das Kreuz oben rechts. Dafür wird dieselbe Datei verwendet. Für eine scharfe Vergrößerung speichere also ein ausreichend großes Foto.

**Spielerlinks einbinden**
Um Spieler zu verlinken, lege im Adminbereich eine Spalte **„Spielerlink"** (Text 032 aus `lang/spieler/lang-Deutsch.txt`; in anderen Sprachen der entsprechende Text aus `lang/spieler/lang-[Sprache].txt`, z. B. „Players Link" auf Englisch) an. Für jeden Spieler kann ein Link hinterlegt werden – fehlt die Angabe, wird nicht verlinkt. Die Überschrift wird in jeder Sprache erkannt, die Statistik funktioniert also auch dann, wenn die Seite in einer anderen Sprache angezeigt wird als der, in der die Spalte angelegt wurde. Sie muss aber genau so geschrieben sein wie der Text der jeweiligen Sprache.

**Spaltengrafiken einbinden**
Statt Text-Überschriften kannst du auch Icons für Spalten verwenden. Speichere dazu eine Grafik mit dem Spaltennamen im Verzeichnis `img/spieler/`. Es gelten dieselben Formate wie bei den Team- und Liga-Icons (SVG bevorzugt, sonst die Dateitypen aus `config/classlib/cfg.txt`, standardmäßig GIF, JPG, PNG und bei neuen Installationen auch WebP). Beispiele sind bereits enthalten.

**Statistiken mehrerer Vereine mit Wappen**
Wenn du als Spaltenüberschrift **„Verein"** (Text 025 aus `lang/spieler/lang-Deutsch.txt`; in anderen Sprachen der entsprechende Text aus `lang/spieler/lang-[Sprache].txt`, z. B. „Team" auf Englisch) verwendest, wird die Vereinsunterstützung aktiviert: Dropdown-Auswahl, Vereinswappen (falls vorhanden) und Links zu Vereinshomepages. Gibt es ein Vereinswappen, zeigt die Statistik nur das Wappen (der Vereinsname erscheint als Tooltip), sonst den Vereinsnamen als Text. Die Überschrift wird in jeder Sprache erkannt, die Statistik funktioniert also auch dann, wenn die Seite in einer anderen Sprache angezeigt wird als der, in der die Spalte angelegt wurde. Sie muss aber genau so geschrieben sein wie der Text der jeweiligen Sprache.

---

## 1. Konfiguration

### Besucher-Ansicht

| Einstellung | Bedeutung |
|---|---|
| Anzeige pro Seite | Anzahl der angezeigten Einträge; `0` = keine Begrenzung |
| Vorsortierung | Spalte, nach der zuerst sortiert wird |
| Sortierung | Reihenfolge der Vorsortierung |
| Extra Sortierspalte | Zeigt eine separate Sortierspalte an; sonst erfolgt die Sortierung über die Tabellenköpfe |
| Vereinsweise anzeigen | Aktiviert die Aufteilung nach Vereinen |
| Nullwerte einblenden | Zeigt auch leere Felder an; Zeichenketten werden immer angezeigt |

### Admin-Ansicht

| Einstellung | Bedeutung |
|---|---|
| Vorsortierung Admin | Spalte, nach der zuerst sortiert wird |
| Hilfsadmin | Gibt Hilfsadmins Zugriff auf die Spielerstatistik |
| Hilfsadmin (Spalten) | Gibt Hilfsadmins auch Zugriff auf die Spaltenverwaltung |

---