# History (Classement de tous les temps)

1. [Configuration requise](#1-configuration-requise)
2. [Installation](#2-installation)
3. [Intégration](#3-integration)
4. [Paramètres](#4-parametres)
5. [Modèles](#5-modeles)
6. [Remarques](#6-remarques)
7. [Téléchargement](#7-telechargement)
8. [Historique des versions](#8-historique-des-versions)

L'addon **History** crée à partir des fichiers de championnat de plusieurs saisons un **classement de tous les temps** : points, buts, victoires, matchs nuls, défaites, titres, relégations et saisons par équipe sur toutes les saisons de l'archive des championnats.

---

## 1. Configuration requise

- Un LMO (classique) fonctionnel
- PHP 8.2 à 8.6 (comme le LMO)
- Fichiers de championnat des saisons précédentes dans l'archive des championnats

---

## 2. Installation

1. Copie les quatre dossiers du téléchargement dans le répertoire principal du LMO. **Aucun** fichier du LMO n'est modifié, seuls de nouveaux fichiers sont ajoutés.
2. Dans l'espace d'administration, ouvre **Options → Addons → history** et vérifie les réglages des fichiers CSV.
   - `lmo_autocreate` : laisse pour l'instant le `1`.
   - `lmo_ftpdir`, `lmo_ftpuser`, `lmo_ftpserver`, `lmo_ftppass` : **facultatif**. PHP crée d'abord lui-même les dossiers de sortie (`output/…`). L'accès FTP n'est utilisé en secours que si PHP n'a pas de droits d'écriture.

Au premier appel, la même structure de dossiers que dans le répertoire des championnats est créée dans le dossier `output`, puis les dossiers sont remplis avec les fichiers CSV des championnats lus.

---

## 3. Intégration

Tu appelles le script avec un `<iframe>` ou avec `include()`. Le dossier d'archive complet ou l'un de ses sous-dossiers est évalué, éventuellement aussi des championnats isolés.

**HTML**

```html
<iframe src="<url_to_lmo>/addon/history/lmo-history.php?his_liga=xyz.l98&his_folder=archive/bundesliga"></iframe>
```

**PHP**

```php
<?php
require_once("PathToLMO/init.php");
$his_liga = "xyz.l98";                    // le fichier du championnat actuel
$his_folder = "archive/bundesliga";        // dossier avec les championnats des saisons précédentes
$his_headline = "Classement de tous les temps de la Bundesliga";
include (PATH_TO_ADDONDIR . "/history/lmo-history.php");
?>
```

Sans `$his_headline`, le titre est « History Tabelle ».

---

## 4. Paramètres

| Paramètre | Signification |
|---|---|
| `his_liga` | Nom de fichier du championnat actuel |
| `his_folder` | Dossier avec l'archive des championnats ; les sous-dossiers sont également évalués |
| `his_ligen` | Championnats isolés utilisés pour le calcul, séparés par des virgules (à n'utiliser qu'en cas de nécessité) |
| `his_sort` | Tri, voir ci-dessous |
| `his_template` | Modèle de la sortie, voir ci-dessous |
| `his_logo` | Nom du logo du championnat dans `img/liga/big` et `img/liga/small` (sans extension), facultatif |
| `his_headline` | Titre du tableau |

**Tri (`his_sort`) :**

- 0 points (par défaut)
- 1 victoires
- 2 matchs nuls
- 3 défaites
- 4 matchs
- 5 points ou buts marqués
- 6 différence plus/moins des buts
- 7 moyenne de points par match
- 8 différence points marqués/points perdus
- 9 points marqués
- 10 titres
- 11 relégations
- 12 saisons

---

## 5. Modèles

| Modèle | Affichage |
|---|---|
| `history` | par défaut, tableau compact |
| `history_mid` | vue intermédiaire |
| `history_all` | toutes les colonnes |
| `history_modern` | mise en page moderne et adaptative avec mode sombre, les trois premières places en couleur, les colonnes moins importantes disparaissent sur les petits écrans |

Place tes propres modèles dans le dossier `template/history` et indique leur nom (sans `.tpl.php`) dans `his_template`.

---

## 6. Remarques

- Les dossiers sous `output/` doivent être accessibles en écriture pour PHP (généralement droits 775).
- Les fichiers CSV ne sont recalculés que si le fichier du championnat est plus récent que le CSV existant.
- En cas d'égalité, chaque tri applique : points, différence de buts, buts marqués, puis nom de l'équipe (A à Z).
- Les points de pénalité sont aussi calculés pour les championnats sans points négatifs (règle des 3 points). Tu peux exclure des saisons d'équipe précises via `config/history/exclude.txt`.
- Logo du championnat : les modèles `history_all` et `history_modern` n'affichent un logo que s'il est trouvé. La recherche porte successivement sur `his_logo`, le nom du dossier d'archive et le nom du fichier de championnat.
- `his_folder`, `his_liga`, `his_ligen` et `his_template` sont vérifiés (pas de `..`, uniquement des modèles existants) ; les tableaux dans l'URL sont ignorés.

---

## 7. Téléchargement

- [History sur GitHub](https://github.com/liga-manager-online/lmo_addon_history/releases/latest)

---

## 8. Historique des versions

**1.7.4**

- PHP 8.4 : `fgetcsv()` avec le paramètre `$escape`, plus d'avis dans le journal d'erreurs.

**1.7.3**

- Modèle `history_modern` : la barre de titre est aussi large que le tableau.

**1.7.2**

- Points de pénalité aussi pour les championnats avec la règle des 3 points ; les saisons d'équipe peuvent être exclues du classement.

**1.7.1**

- Les équipes avec une seule saison affichent 0 au lieu de champs vides pour les points de pénalité et la différence.

**1.7.0**

- Nouveau modèle `history_modern`, logo du championnat via `his_logo`, bon intitulé de colonne « Équipe ».

**1.6.0**

- Fonctionne avec le LMO actuel et PHP 8, vérification des paramètres, règle d'égalité uniforme, cache CSV, HTML5/UTF-8, modèles adaptatifs.
