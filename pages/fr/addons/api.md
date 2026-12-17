# API JSON et vue de ligue

1. [Aperçu](#1-apercu)
2. [API JSON](#2-api-json)
3. [Vue de ligue](#3-vue-de-ligue)
4. [Ligues de football-data.org](#4-ligues-de-football-data-org)
5. [Calendrier ICS depuis l'API](#5-calendrier-ics-depuis-l-api)

L'extension API rend les données de tes ligues utilisables par d'autres sites et programmes : sous forme d'**interface JSON** (en lecture seule) et de **vue de ligue** toute prête, **générée côté serveur**, avec des designs interchangeables. Les deux utilisent la même logique de calcul que l'interface normale du LMO ; il n'y a pas de second calcul maintenu séparément.

> **Remarque :** L'extension API ne fait pas partie du paquet LMO, c'est un **téléchargement séparé** ([GitHub](https://github.com/henshingly/lmo_json-api)). Décompresse-la dans ton répertoire LMO (elle crée `addon/api/` et `template/api/`).

---

## 1. Aperçu

| Fichier | Rôle |
|---|---|
| `addon/api/lmo-api.php` | Interface JSON (lecture seule) |
| `addon/api/init-api.php` | Initialisation légère de l'interface (sans session) |
| `template/api/lmo-liga.php` | Vue de ligue complète en un seul fichier, avec designs (thèmes) |
| `template/api/api-liga.php` | La même vue avec les données de football-data.org |
| `template/api/api-liga-config.sample.php` | Modèle pour les paramètres de `api-liga.php` |
| `template/api/themes/` | Designs `karten` et `stadium` |
| `addon/api/lmo_json2ics.php` | Calendrier ICS à partir des données de l'API |

---

## 2. API JSON

Appel : `addon/api/lmo-api.php?file=XXX.l98&resource=...`

L'interface est en **lecture seule**, ne nécessite aucune connexion, ne dépose aucun cookie et autorise les requêtes depuis d'autres domaines (CORS). Les réponses sont mises en cache pendant 60 secondes.

| Paramètre | Signification |
|---|---|
| `file` | Nom de fichier de la ligue avec l'extension `.l98` (obligatoire, sans sous-dossiers) |
| `resource` | Ressource souhaitée (voir ci-dessous), par défaut `info` |
| `st` | Journée, uniquement pour `results` |
| `team` | Numéro d'équipe comme filtre, uniquement pour `program` |
| `team1`, `team2` | Numéros d'équipe, uniquement pour `h2h` |
| `lang` | Langue, p. ex. `Englisch` (nom du fichier de langue du LMO) ; sinon la langue par défaut |

| Ressource | Contenu |
|---|---|
| `info` | Métadonnées de la ligue |
| `table` | Classement (y compris champs supplémentaires propres au sport) |
| `results` | Résultats d'une journée |
| `program` | Calendrier, éventuellement pour une équipe |
| `cross` | Tableau croisé (toutes les rencontres sous forme de matrice) |
| `graph` | Évolution de la place au classement par journée (courbe de forme) |
| `h2h` | Confrontations directes de deux équipes |

Exemple :

```
addon/api/lmo-api.php?file=1l_2024-25.l98&resource=table
```

La ressource `table` indique pour chaque équipe le marquage du classement (`zone`) : `meister`, `championsLeague`, `championsLeagueQuali`, `europaLeague`, `conferenceLeague`, `relegation`, `absteiger` ou `null`. `farbschema` contient les couleurs correspondantes et, s'il est défini dans la ligue, le nom personnalisé (`name`). Si `null` apparaît partout, aucun marquage n'est saisi dans les [paramètres de base](#edit-league/4-parametres-de-base) de la ligue.

---

## 3. Vue de ligue

Appel : `template/api/lmo-liga.php?file=XXX.l98&view=...&theme=...`

**Exemple en direct:** [https://www.liga-manager-online.org/test/lmo_git/template/api/lmo-liga.php](https://www.liga-manager-online.org/test/lmo_git/template/api/lmo-liga.php)

Ce fichier remplace les pages HTML individuelles et génère la vue directement sur le serveur. La ligue peut se trouver dans un sous-dossier (p. ex. `file=dfb/04er-liga.l98`). Sans `file`, il affiche une sélection cliquable de toutes les ligues et sous-dossiers.

| Paramètre | Signification |
|---|---|
| `file` | Ligue, éventuellement avec sous-dossier |
| `dir` | Sous-dossier dont les ligues doivent être listées |
| `view` | `uebersicht` (par défaut), `tabelle`, `ergebnisse`, `spielplan`, `kreuztabelle`, `fieberkurve`, `direkte-duelle` |
| `theme` | Design : `karten` ou `stadium` |
| `st`, `team`, `team1`, `team2` | comme pour l'API JSON |
| `lang` | Langue |

**Ton propre design :** Crée dans `template/api/themes/` un nouveau dossier avec un `theme.php` (structure comme `stadium/theme.php`, dont l'en-tête indique les variables disponibles). Facultativement, un `meta.php` indique le nom affiché pour le sélecteur de design.

**Icônes d'équipe :** La vue affiche les icônes de `img/teams/`, avec la même recherche que dans le reste du LMO (voir [icônes d'équipe](#customization/1-icones-des-equipes)). S'il manque une icône, seul le nom apparaît.

---

## 4. Ligues de football-data.org

Appel : `template/api/api-liga.php?file=BL1&view=...&theme=...`

Ce fichier affiche des ligues de [football-data.org](https://www.football-data.org) avec les mêmes designs. Aucun fichier `.l98` n'est nécessaire ; `file` est ici le code de la compétition (p. ex. `BL1`, `PL`, `SA`). Sans `file`, une sélection s'affiche.

1. Copie `api-liga-config.sample.php` sous le nom `api-liga-config.php`.
2. Saisis ta propre clé API (gratuite sur football-data.org). Ne publie pas ce fichier.
3. PHP a besoin de l'extension `curl` et des droits d'écriture sur `template/api/cache/`. Les données sont mises en cache pendant 15 minutes.

Dans la configuration, tu définis aussi les ligues proposées, les zones de couleur et les écussons :

| `wappenQuelle` | Signification |
|---|---|
| `lmo` | icônes de `img/teams/`, sinon l'image du fournisseur (par défaut) |
| `nur-lmo` | uniquement les icônes de `img/teams/`, aucune image du fournisseur |
| `api` | uniquement les images du fournisseur |
| `aus` | pas d'écussons |

> **Confidentialité :** Le navigateur du visiteur charge les images du fournisseur directement depuis le serveur de celui-ci. Avec `nur-lmo`, tu l'évites.

`api-liga.php?file=BL1&icons=1` montre quelle icône a été attribuée à quelle équipe. Attribue les équipes non trouvées sous `teamIcons` dans la configuration. Les ligues sont prises en charge, pas les compétitions de coupe.

---

## 5. Calendrier ICS depuis l'API

`addon/api/lmo_json2ics.php` crée un fichier de calendrier à partir des données de l'API : choisis une ligue, choisis une équipe, puis télécharge ou abonne-toi (`webcal://`). Le script peut aussi se trouver sur un autre serveur et utiliser l'API d'un autre LMO. Les ligues dans des sous-dossiers n'apparaissent pas.

Pour ton propre LMO, il existe aussi l'[addon ICS](#addon-ics), qui place un lien directement dans le classement.
