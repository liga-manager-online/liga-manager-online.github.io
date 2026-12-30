# Player statistics

1. [Configuration](#1-configuration)

![User view](./assets/media/spielerstatistik01.png)

With this add-on you can record and publish player statistics for the Liga Manager Online. The flexible configuration makes it usable for many different sports.

You can create three kinds of columns: **text**, **numbers** and **formulas**. You change the order of the columns in the admin area with the mouse or your finger: grab the ↔ symbol in the column heading, drag the column to its new position and release it. The order is saved immediately and also applies in the visitor view; visitors cannot change it themselves. The first column (Name) always stays in front. Formulas and the configured default sorting move along. Save any unsaved entries in the table first with **Update Player Statistics**. After creating the players, the line-up appears below, where you enter the matching values for each player. In formula columns you can calculate with the number columns (e.g. average goals).

**Including player photos**

- **Folder:** Save the photos in the directory `img/spieler/`. The LMO looks there first, then in `img/spieler/big/` and finally in `img/spieler/small/`. The first match is used.
- **File name:** The file name is the player's name exactly as it appears in the first column (Name) of the statistics, plus the file extension, for example `Max Mustermann.jpg`. The LMO tries the following in turn (in every folder and with every file type):
  1. the name without the character `/`,
  2. the name with umlauts and accents transcribed; spaces and dots are kept. Both ways of transcribing are tried: `ä`→`ae`, `ö`→`oe`, `ü`→`ue`, `ß`→`ss` or simplified `ä`→`a`, `ö`→`o`, `ü`→`u`, `é`→`e`. Example: `Jörg Müller` → `Joerg Mueller.jpg` or `Jorg Muller.jpg`. Files where the umlauts are simply missing are found too (`Jrg Mller.jpg`),
  3. the name without any special characters. Only the letters `a-z`, `A-Z` and the digits `0-9` are kept. Spaces, dots, hyphens and apostrophes are dropped. Examples: `Jörg Müller` → `JoergMueller.jpg` or `JorgMuller.jpg`, `Jean-Pierre O'Neil` → `JeanPierreONeil.jpg`,
  4. the name from 3. without trailing digits or the characters `I`, `(`, `A`, `)`. So `Max Mustermann 2` finds the photo `MaxMustermann.jpg`.
- **Recommendation:** Name the files according to step 3, i.e. only with letters and digits, for example `MaxMustermann.jpg`. This works on every server, including systems with a different character encoding.
- **File types:** `.svg` is searched first, then the types from `config/classlib/cfg.txt` in the order listed there (default: GIF, JPG, PNG, JPEG, plus WebP for new installations). If a photo exists in several types, the first match wins.
- **Upper and lower case:** On Linux servers case matters. `max mustermann.jpg` is not found for `Max Mustermann`.
- **Column icons in the same folder:** `img/spieler/` also holds the icons of the column headings (for example `Tore.svg`). A player named exactly like a column would get that icon as a photo.
- **Display:** All photos are shown at the same height; the width follows automatically from the aspect ratio. You set the height in the player statistics configuration under **Height of player photos** (default 64 pixels, `0` = original size). The browser only scales the display and always loads the whole file, so keep the file size sensible.
- **Enlargement:** Clicking a photo opens it in an enlarged view (overlay) with the player's name below. It is closed by clicking, with the Esc key or with the cross at the top right. The same file is used, so save a sufficiently large photo for a sharp enlargement.

**Including player links**
To link players, create a column **"Players Link"** (text 032 in `lang/spieler/lang-English.txt`; in other languages the matching text from `lang/spieler/lang-[language].txt`, e.g. "Spielerlink" in German) in the admin area. A link can be stored for each player; if it is missing, nothing is linked. The heading is recognised in every language, so the statistics also work when the page is displayed in a different language than the one the column was created in. It must, however, be written exactly like the text of the respective language.

**Including column graphics**
Instead of text headings you can also use icons for columns. To do so, save an image named after the column in the directory `img/spieler/`. The same formats apply as for team and league icons (SVG preferred, otherwise the file types from `config/classlib/cfg.txt`: GIF, JPG and PNG by default, plus WebP for new installations). Examples are already included.

**Statistics of several clubs with crests**
If you use **"Team"** (text 025 in `lang/spieler/lang-English.txt`; in other languages the matching text from `lang/spieler/lang-[language].txt`, e.g. "Verein" in German) as a column heading, club support is activated: dropdown selection, club crests (if available) and links to club homepages. If a club crest exists, the statistics show only the crest (the club name appears as a tooltip), otherwise the club name as text. The heading is recognised in every language, so the statistics also work when the page is displayed in a different language than the one the column was created in. It must, however, be written exactly like the text of the respective language.

---

## 1. Configuration

### Visitor view

| Setting | Meaning |
|---|---|
| Display per page | Number of entries shown; `0` = no limit |
| Pre-sorting | Column by which to sort first |
| Sorting | Order of the pre-sorting |
| Extra sort column | Shows a separate sort column; otherwise sorting is done via the table heads |
| Display by club | Activates the split by clubs |
| Show zero values | Also shows empty fields; strings are always shown |

### Admin view

| Setting | Meaning |
|---|---|
| Pre-sorting admin | Column by which to sort first |
| Helper admin | Gives helper admins access to the player statistics |
| Helper admin (columns) | Also gives helper admins access to the column management |
