# Calendrier du club

L'addon Calendrier du club crée un calendrier global de ton club à partir de toutes les ligues du LMO, avec des ligues et équipes au choix. Les fichiers de sortie peuvent être intégrés à ton site via un lien.

![Vue du calendrier du club](./assets/media/vereinsplan01.png)

**Caractéristiques :**

- De nombreuses options de configuration dans l'espace d'administration
- Sortie sous forme de vue dynamique (fonction de défilement par mois) ou de vue statique
- Création de calendriers globaux, à domicile et à l'extérieur
- Liste compacte des résultats relative à la journée en cours
- Export PDF des calendriers du club
- Prise en charge de nombreuses variables de sortie du LMO dans les modèles fournis
- Design moderne et adaptatif (cartes, tableau ou frise chronologique) avec mode clair et sombre
- Aperçus lors du choix du modèle et de la feuille de style

---

1. [Configuration requise](#1-configuration-requise)
2. [Configuration](#2-configuration)
3. [Intégration](#3-integration)
4. [Téléchargement](#4-telechargement)
5. [Historique des versions](#5-historique-des-versions)

![Appel de l'administration du calendrier du club](./assets/media/vereinsplan02.png)

---

## 1. Configuration requise

- Un LMO 4.2.0 ou supérieur fonctionnel (PHP 8). L'intégration dans l'interface d'administration fait déjà partie du LMO, des modifications manuelles de fichiers du LMO ne sont plus nécessaires.
- L'export PDF nécessite la bibliothèque de classes PDF (`addon/classlib/classes/pdf` avec la classe PDF de [Wayne Munro, R&OS Ltd](http://www.ros.co.nz/pdf)). Elle est livrée avec le LMO à partir de la version 4.2.0 ; l'add-on PDF n'est pas nécessaire.

---

## 2. Configuration

L'addon **Calendrier du club** se gère via l'interface d'administration du LMO.

![Configuration du calendrier du club](./assets/media/vereinsplan03.png)

**Design :** les nouvelles configurations utilisent le modèle adaptatif `vereinsplan-modern` (HTML5, UTF-8) avec la feuille de style `vereinsplan-karten`. Tu peux aussi choisir `vereinsplan-tabelle` (tableau compact, affiché en cartes sur mobile) ou `vereinsplan-zeitleiste`. Les trois suivent automatiquement le mode clair ou sombre de l'appareil, et les matchs à domicile de ton club sont mis en évidence. À l'étape 2 de la configuration, un aperçu montre l'aspect du modèle et de la feuille de style.

Les modèles classiques (`vereinsplan`, `vereinsplan-mid`, `vereinsplan-full`) et la feuille de style `vereinsplan` restent disponibles. Les modèles supprimés `vereinsplan-v112` et `vereinsplan-xhtml1-*` sont remplacés automatiquement dans les configurations existantes par `vereinsplan` ou `vereinsplan-full`.

**Colonne ligue** peut afficher le logo de la ligue : il est repris de `img/liga/small` (ou `big`). Comme partout dans LMO, on cherche d'abord le nom de fichier de la ligue (sans `.l98`), puis le nom de la ligue sans saison, chacun aussi avec d'autres graphies (sans espaces ni caractères spéciaux, ä→ae, ö→oe, ü→ue, ß→ss ou sans tréma) ; par exemple « 1. Fussball Bundesliga 2026/27 » trouve `1FussballBundesliga.svg`, un seul logo suffit donc pour toutes les saisons. Sans logo, le nom de la ligue est affiché en texte.

**Choix des équipes :** à l'enregistrement d'une nouvelle configuration, les équipes dont le nom correspond au nom du club sont présélectionnées. La configuration peut être terminée avec une seule équipe sélectionnée.

### Les quatre étapes en bref

1. **Choisir le fichier de configuration :** Sélectionne la configuration (fichier `.cfg` dans le dossier `config/vereinsplan`) à modifier ou à activer. Plusieurs configurations peuvent coexister, par exemple une par club ou par équipe. Sous « Affichage enregistrement des résultats de la ligue », tu décides si la section « Calendrier du club » du formulaire de modification de la ligue n'apparaît que pour les administrateurs complets ou pour tous les utilisateurs pouvant modifier des ligues. « Créer les fichiers du plan du club » peut aussi y être présélectionné.
2. **Réglages de base :** nom de la configuration, données du club, apparence, colonnes, vue en curseur, PDF et fichiers de sortie (voir ci-dessous).
3. **Choisir les ligues :** Toutes les ligues trouvées dans le dossier des ligues sont listées. « Tout sélectionner », « Désélectionner tout » et « Inverser la sélection » facilitent le choix. Le calendrier du club ne prend pas en charge tous les types de tours à élimination directe.
4. **Choisir les équipes :** Pour chaque ligue choisie, les équipes de ton club sont cochées. « terminer » enregistre la configuration. Le module affiche ensuite les liens vers le calendrier et vers les résultats, à insérer dans ta page d'accueil (voir [Intégration](#3-intégration)).

### Réglages de base en détail (étape 2)

**Configuration et dossier des ligues**

| Réglage | Signification |
|---|---|
| Écraser la configuration actuelle / nouvelle configuration | Le `.cfg` chargé est écrasé ou enregistré sous un nouveau nom (l'extension `.cfg` est fixe). Le nom détermine aussi les noms des fichiers de sortie. |
| Dossier des ligues | Dossier contenant les fichiers de ligue, relatif au dossier du LMO (par défaut `ligen/`). |

**Club**

| Réglage | Signification |
|---|---|
| Nom du club (long) / (court) | Nom du club pour les titres et en-têtes. Lors de l'enregistrement d'une nouvelle configuration, les équipes dont le nom ou le nom court correspond sont aussi présélectionnées. |
| Salle, stade du club | Si ce nom figure dans la note d'une rencontre (par exemple lors de tournois), la rencontre compte comme match à domicile du club. |

**Contrôle du format**

| Réglage | Signification |
|---|---|
| Format de date | Aspect de la date en notation PHP `date()`, p. ex. `d.m.y` donne 23.01.27 et `d.m.Y` donne 23.01.2027. |
| Toujours afficher la date | Désactivé (par défaut) : la date n'apparaît que pour la première de plusieurs rencontres consécutives du même jour ; pour les suivantes le champ reste vide. Activé : la date apparaît à chaque rencontre. Valable pour toutes les sorties (calendrier complet, à domicile et à l'extérieur). |
| Format de l'heure | Aspect de l'heure, p. ex. `H:i` donne 15:30. |
| Caractère de score | Caractère pour le résultat des rencontres pas encore jouées (par défaut `-`). |
| Facteur de cache | Après ce nombre d'appels, la sortie est regénérée. Avec `0`, elle est regénérée à chaque appel ; plus la page a de visiteurs, plus la valeur peut être élevée. |
| Mettre en évidence l'équipe choisie | Les matchs à domicile du club sont marqués dans la sortie. |

**Apparence**

| Réglage | Signification |
|---|---|
| Modèle du calendrier / feuille de style de base | Structure et design du calendrier. L'aperçu montre le rendu du choix. Recommandé : `vereinsplan-modern` avec `vereinsplan-karten`, `vereinsplan-tabelle` ou `vereinsplan-zeitleiste`. |
| Modèle des résultats / feuille de style du curseur | Structure de la liste compacte des résultats et feuille de style de la vue en curseur. |
| Prendre en charge XHTML | Nécessaire seulement pour d'anciennes pages XHTML ; les modèles modernes sont en HTML5. |

**Colonnes de la sortie**

| Réglage | Signification |
|---|---|
| Nom de l'équipe | Affiché comme nom long, moyen ou court de l'équipe. |
| Logo de l'équipe | Petit logo, grand logo, grand logo avec texte ou masqué (logos de `img/teams/small` ou `big`, recherchés d'après le nom long de l'équipe, comme dans le LMO). |
| Lier le calendrier (nouvelle fenêtre) | Lien vers le calendrier de l'équipe. |
| Symbole du site / lier (nouvelle fenêtre) | Symbole et lien vers le site de l'équipe, s'il est renseigné dans le LMO. |
| Colonne Ligue | Comme symbole de ligue, comme texte, comme logo de ligue (`img/liga`, sinon texte) ou masquée. Pour le texte, l'en-tête est réglable ; « Lier la ligue » renvoie au classement de la ligue. |
| Colonne Note | Comme symbole de note, comme texte ou masquée ; en-tête et symbole sont réglables. |
| Colonne Rapport | Lien vers le rapport du match ou masquée ; en-tête, symbole et nouvelle fenêtre sont réglables. |

**Vue en curseur (sortie dynamique uniquement)**

| Réglage | Signification |
|---|---|
| Créer la vue en curseur | Le calendrier est aussi généré avec des mois dépliables. |
| Intégrer le JS | Intègre le JavaScript nécessaire. À désactiver si ta page le contient déjà. |
| Début | À l'ouverture, le mois le plus récent est déplié, tous les mois sont repliés ou tous sont dépliés. |

**PDF**

| Réglage | Signification |
|---|---|
| Créer un document PDF | Crée en plus un fichier PDF du calendrier. |
| Afficher le lien PDF (nouvelle fenêtre) | Affiche dans la sortie le lien vers le PDF. |
| PDF en format paysage | La page est imprimée en paysage au lieu de portrait. |
| Afficher la colonne Ligue / Note | Décide si ces colonnes figurent dans le PDF. |
| Nouvelle page par mois | Chaque mois commence sur une nouvelle page du PDF. |
| 1er et 2e logo du club | Deux logos dans l'en-tête du PDF (nom de fichier sans extension, largeur et hauteur, et position x/y en points PDF ; les valeurs par défaut conviennent pour l'A4). |

**Fichiers de sortie**

Pour chaque configuration, le dossier `output` reçoit les fichiers `<nom>.txt` (calendrier), `<nom>.pdf.txt` (lien PDF) et `<nom>_res.txt` (résultats). « Créer les fichiers à la fin » les crée dès la fin de l'assistant. Ensuite, le module les met à jour automatiquement chaque fois qu'une ligue est enregistrée dans l'administration avec « Créer les fichiers du plan du club » activé à cet endroit.

### Remarques

- **La date une fois par jour :** Si plusieurs équipes du club jouent le même jour (par exemple le 23.01. dans deux ligues), la date n'apparaît que sur la première carte. Avec « Toujours afficher la date », elle apparaît sur chacune.
- **Rencontres sans date :** Si une rencontre n'a pas encore d'heure de coup d'envoi dans le LMO, elle est listée dans une section à part « Rencontres sans date ».
- **Logo de la ligue :** Le logo est trouvé d'après le nom de la ligue sans la saison ; un seul logo sert donc pour toutes les saisons.
- **Rendre les modifications visibles :** Le calendrier est un fichier déjà généré. Après modification de réglages ou de logos, il faut le créer à nouveau (« Créer le plan du club » dans l'administration ou enregistrement d'une ligue).

![Calendrier du club avec le nouveau design en cartes](./assets/media/vereinsplan04.png)

---

## 3. Intégration

> Des instructions d'installation détaillées sont fournies avec chaque version.

Les calendriers terminés peuvent être intégrés à ta page d'accueil de deux façons :

- **Comme lien ou page du LMO :** calendrier complet `addon/vereinsplan/showvereinsplan.php`, autre configuration `addon/vereinsplan/showvereinsplan.php?cfg=<nom>`, PDF `addon/vereinsplan/vereinsplan-pdf.php`. À la fin de l'assistant, le module affiche les liens correspondants.
- **Comme fichier texte :** les fichiers `<nom>.txt` et `<nom>_res.txt` du dossier `output` contiennent le code HTML terminé et peuvent être inclus dans tes propres pages (par exemple avec un `include` PHP).

Les droits d'écriture sont nécessaires pour les dossiers `config/vereinsplan` et `output`. Après chaque modification des réglages, crée à nouveau le calendrier (voir les remarques de la section 2).

---

## 4. Téléchargement

- [Calendrier du club version 1.5.0](https://github.com/liga-manager-online/lmo_addon_vereinsplan/releases/latest)
- [Derniers ajustements (GitHub)](https://github.com/liga-manager-online/lmo_addon_vereinsplan/commits/main)

---

## 5. Historique des versions

**1.0.0**

- Sortie de base

**1.1.0**

- Tri des ligues dans l'interface de configuration
- Répertoire des ligues sélectionnable dans l'interface de configuration
- Diverses fonctions de défilement dans le fichier de sortie
- Création de PDF en combinaison avec l'addon LMO PDF Printer 1.0 Alpha 1
- Et bien plus

**1.3.0**

- Prend en charge les liens : calendrier de l'équipe, page d'accueil, classement ou compte rendu du match
- Inclut les écussons d'équipe
- Création de PDF via la Classlib PDF intégrée du LMO
- Importantes extensions de configuration dans l'espace d'administration
- Prend en charge de nombreuses variables de sortie du LMO dans le modèle
- Corrections de bogues issues du forum du LMO
- Et bien plus

**1.5.0**

- Nouveau design : modèle `vereinsplan-modern` avec les feuilles de style cartes, tableau et frise chronologique (mobile et PC, mode clair et sombre), valeur par défaut pour les nouvelles configurations
- Aperçus lors du choix du modèle et de la feuille de style
- Les équipes sont présélectionnées d'après le nom du club ; « terminer » est possible dès une seule équipe
- Anciens modèles regroupés et convertis en HTML5/UTF-8, les noms précédents sont remplacés automatiquement
- Graphiques GIF remplacés par du SVG
- « Afficher le lien PDF » était toujours désactivé dans l'espace d'administration

**1.4.1**

- Sécurité : les paramètres sont vérifiés, les formulaires d'administration sont protégés contre les requêtes falsifiées (CSRF) et les fichiers de configuration ne sont enregistrés que dans le dossier de configuration avec l'extension `.cfg`
- Les nouvelles configurations étaient enregistrées avec la mauvaise extension `.tvh` au lieu de `.cfg`

**1.4.0**

- Adaptation au LMO 4.2.0 et à PHP 8
- Intégration dans l'interface d'administration via des hooks dans le noyau du LMO
- Export PDF via la Classlib PDF propre au LMO (Cezpdf)
- Nombreuses corrections de bogues
