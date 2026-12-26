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

**Colonne ligue** peut afficher le logo de la ligue : il est repris de `img/liga/small` (ou `big`). Le nom de la ligue sans saison est recherché, comme dans LMO pour les logos d'équipes aussi avec d'autres graphies (sans espaces ni caractères spéciaux, ä→ae, ö→oe, ü→ue, ß→ss ou sans tréma) ; par exemple « 1. Fussball Bundesliga 2026/27 » trouve `1FussballBundesliga.svg`, un seul logo suffit donc pour toutes les saisons. Sans logo, le nom de la ligue est affiché en texte.

**Choix des équipes :** à l'enregistrement d'une nouvelle configuration, les équipes dont le nom correspond au nom du club sont présélectionnées. La configuration peut être terminée avec une seule équipe sélectionnée.

![Calendrier du club avec le nouveau design en cartes](./assets/media/vereinsplan04.png)

---

## 3. Intégration

> Des instructions d'installation détaillées sont fournies avec chaque version.

---

## 4. Téléchargement

- [Calendrier du club version 1.5.0](https://github.com/henshingly/lmo-vereinsplan/releases/latest)
- [Derniers ajustements (GitHub)](https://github.com/henshingly/lmo-vereinsplan/commits/main)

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
