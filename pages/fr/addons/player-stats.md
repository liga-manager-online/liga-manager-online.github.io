# Statistiques des joueurs

1. [Configuration](#1-configuration)

![Vue utilisateur](./assets/media/spielerstatistik01.png)

Avec cet addon, tu peux enregistrer et publier des statistiques de joueurs pour Liga Manager Online. La configuration flexible permet de l'utiliser pour de nombreux sports différents.

Tu peux créer trois types de colonnes : **texte**, **nombres** et **formules**. Tu modifies l'ordre des colonnes dans l'espace d'administration, à la souris ou au doigt : saisis le symbole ↔ dans l'en-tête de la colonne, fais glisser la colonne à sa nouvelle place et relâche. L'ordre est enregistré immédiatement et s'applique aussi à la vue visiteur ; les visiteurs ne peuvent pas le modifier. La première colonne (Name) reste toujours en premier. Les formules et le tri par défaut configuré suivent le mouvement. Enregistre d'abord les saisies non sauvegardées du tableau avec **Mettre à jour les statistiques du joueur**. Après la création des joueurs, la composition apparaît en dessous, où tu saisis les valeurs correspondantes pour chaque joueur. Dans les colonnes de formules, tu peux calculer avec les colonnes numériques (p. ex. moyenne de buts).

**Intégrer des photos de joueurs**

- **Dossier :** enregistre les photos dans le répertoire `img/spieler/`. Le LMO cherche d'abord là, puis dans `img/spieler/big/` et enfin dans `img/spieler/small/`. Le premier résultat est utilisé.
- **Nom de fichier :** le nom de fichier est le nom du joueur exactement comme dans la première colonne (Name) de la statistique, plus l'extension, par exemple `Max Mustermann.jpg`. Le LMO essaie successivement (dans chaque dossier et avec chaque type de fichier) :
  1. le nom sans le caractère `/`,
  2. le nom avec trémas et accents transcrits ; les espaces et les points sont conservés. Les deux transcriptions sont essayées : `ä`→`ae`, `ö`→`oe`, `ü`→`ue`, `ß`→`ss` ou simplifié `ä`→`a`, `ö`→`o`, `ü`→`u`, `é`→`e`. Exemple : `Jörg Müller` → `Joerg Mueller.jpg` ou `Jorg Muller.jpg`. Les fichiers où les trémas manquent simplement sont aussi trouvés (`Jrg Mller.jpg`),
  3. le nom sans aucun caractère spécial. Seuls les lettres `a-z`, `A-Z` et les chiffres `0-9` sont conservés. Les espaces, points, traits d'union et apostrophes sont supprimés. Exemples : `Jörg Müller` → `JoergMueller.jpg` ou `JorgMuller.jpg`, `Jean-Pierre O'Neil` → `JeanPierreONeil.jpg`,
  4. le nom du point 3 sans chiffres finaux ni les caractères `I`, `(`, `A`, `)`. Ainsi, `Max Mustermann 2` trouve la photo `MaxMustermann.jpg`.
- **Recommandation :** nomme les fichiers selon l'étape 3, c'est-à-dire uniquement avec des lettres et des chiffres, par exemple `MaxMustermann.jpg`. Cela fonctionne sur tous les serveurs, y compris ceux avec un autre codage des caractères.
- **Types de fichier :** `.svg` est cherché en premier, puis les types de `config/classlib/cfg.txt` dans l'ordre indiqué (par défaut GIF, JPG, PNG, JPEG, et WebP pour les nouvelles installations). Si une photo existe en plusieurs types, le premier résultat l'emporte.
- **Majuscules et minuscules :** sur les serveurs Linux, elles comptent. `max mustermann.jpg` n'est pas trouvé pour `Max Mustermann`.
- **Icônes de colonnes dans le même dossier :** `img/spieler/` contient aussi les icônes des en-têtes de colonnes (par exemple `Tore.svg`). Un joueur qui porterait exactement le nom d'une colonne recevrait cette icône comme photo.
- **Affichage :** toutes les photos sont affichées à la même hauteur ; la largeur découle automatiquement du rapport hauteur/largeur. Tu règles la hauteur dans la configuration des statistiques des joueurs sous **Hauteur des photos des joueurs** (par défaut 64 pixels, `0` = taille d'origine). Le navigateur ne fait que redimensionner l'affichage et charge toujours le fichier entier ; veille donc à une taille de fichier raisonnable.
- **Agrandissement :** un clic sur une photo l'ouvre en vue agrandie (superposition) avec le nom du joueur en dessous. Elle se ferme par un clic, avec la touche Échap ou avec la croix en haut à droite. Le même fichier est utilisé ; enregistre donc une photo suffisamment grande pour un agrandissement net.

**Intégrer des liens de joueurs**
Pour lier des joueurs, crée dans l'espace d'administration une colonne **« Liens hypertextes du joueur »** (texte 032 dans `lang/spieler/lang-Francais.txt` ; dans les autres langues le texte correspondant de `lang/spieler/lang-[langue].txt`, p. ex. « Spielerlink » en allemand). Un lien peut être enregistré pour chaque joueur ; s'il manque, rien n'est lié. L'en-tête est reconnu dans toutes les langues ; la statistique fonctionne donc aussi lorsque la page est affichée dans une autre langue que celle dans laquelle la colonne a été créée. Il doit toutefois être écrit exactement comme le texte de la langue concernée.

**Intégrer des graphiques de colonne**
Au lieu d'en-têtes textuels, tu peux aussi utiliser des icônes pour les colonnes. Pour cela, enregistre une image nommée d'après la colonne dans le répertoire `img/spieler/`. Les mêmes formats que pour les icônes d'équipes et de ligues s'appliquent (SVG de préférence, sinon les types de fichier de `config/classlib/cfg.txt` : GIF, JPG et PNG par défaut, ainsi que WebP pour les nouvelles installations). Des exemples sont déjà inclus.

**Statistiques de plusieurs clubs avec écussons**
Si tu utilises **« Équipe »** (texte 025 dans `lang/spieler/lang-Francais.txt` ; dans les autres langues le texte correspondant de `lang/spieler/lang-[langue].txt`, p. ex. « Verein » en allemand) comme en-tête de colonne, la prise en charge des clubs est activée : sélection déroulante, écussons de clubs (s'ils existent) et liens vers les sites des clubs. S'il existe un écusson, la statistique n'affiche que l'écusson (le nom du club apparaît en info-bulle), sinon le nom du club en texte. L'en-tête est reconnu dans toutes les langues ; la statistique fonctionne donc aussi lorsque la page est affichée dans une autre langue que celle dans laquelle la colonne a été créée. Il doit toutefois être écrit exactement comme le texte de la langue concernée.

---

## 1. Configuration

### Vue du visiteur

| Paramètre | Signification |
|---|---|
| Affichage par page | Nombre d'entrées affichées ; `0` = sans limite |
| Pré-tri | Colonne selon laquelle trier d'abord |
| Tri | Ordre du pré-tri |
| Colonne de tri supplémentaire | Affiche une colonne de tri distincte ; sinon, le tri se fait via les en-têtes du tableau |
| Affichage par club | Active la répartition par clubs |
| Afficher les valeurs zéro | Affiche aussi les champs vides ; les chaînes sont toujours affichées |

### Vue d'administration

| Paramètre | Signification |
|---|---|
| Pré-tri admin | Colonne selon laquelle trier d'abord |
| Administrateur auxiliaire | Donne aux administrateurs auxiliaires accès aux statistiques des joueurs |
| Administrateur auxiliaire (colonnes) | Donne en plus aux administrateurs auxiliaires accès à la gestion des colonnes |
