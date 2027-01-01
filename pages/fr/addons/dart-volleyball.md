# Patch fléchettes et volley-ball

1. [Configuration requise](#1-configuration-requise)
2. [Installation](#2-installation)
3. [Volley-ball](#3-volley-ball)
4. [Fléchettes](#4-flechettes)
5. [Téléchargement](#5-telechargement)

Le patch ajoute deux sports au LMO : le **volley-ball** avec les résultats en sets, les points de set et les points de jeu, et les **fléchettes** avec les legs, les matchs annulés et les matchs décisifs.

> **Remarque :** Le patch ne fait pas partie du paquet LMO, c'est un **téléchargement séparé** ([GitHub](https://github.com/liga-manager-online/lmo_patch_dart_volleyball)). Contrairement à un addon, il **remplace des fichiers du LMO**.

---

## 1. Configuration requise

- LMO version 4.2.0 ou supérieure
- PHP 8.2 ou supérieur, aucune autre extension

---

## 2. Installation

1. Sauvegarde ton répertoire LMO.
2. Copie le contenu du dossier `lmo/` dans le répertoire principal du LMO et écrase les fichiers existants, y compris dans `lang/`.
3. Crée une nouvelle ligue et choisis le **Sport** à la première étape. Pour les ligues existantes, tu le trouves dans les [paramètres de base](#edit-league/4-parametres-de-base).

Les ligues existantes continuent de fonctionner sans changement.

> **Important après chaque mise à jour du LMO :** Une mise à jour écrase les fichiers du patch. Réinstalle ensuite la version **actuelle** du patch. Une version plus ancienne peut supprimer à nouveau de nouvelles fonctions du LMO.

---

## 3. Volley-ball

Une ligue est considérée comme une ligue de volley-ball si le sport **Volleyball** est choisi ou si le nom de la ligue contient le mot « Volleyball ».

**Sets gagnants :** Dans les paramètres de base, tu choisis 3 (par défaut) ou 2 sets gagnants.

**Saisir les résultats :** Le champ du résultat reçoit le score en sets, par exemple `3:1`. Tu saisis les différents sets dans le champ de note, séparés par des virgules ou des points-virgules :

```
(25:23,25:18,23:25,27:25)
```

Le LMO en déduit les points de set et les points de jeu.

**Affichage du classement :** Il dépend d'un suffixe à la fin du nom de la ligue. Les visiteurs ne voient pas ce suffixe.

| Nom de la ligue | Affichage |
|---|---|
| `Volleyball Saison XY` | court |
| `Volleyball Saison XY -M` | moyen, avec points de 3P à 0P |
| `Volleyball Saison XY -X` | complet, avec tous les résultats de 3:0 à 0:3 |
| `Volleyball Saison XY -O` | ancien tri avec la différence au lieu du quotient |

**Points :** Tu définis comme d'habitude les points pour la victoire et la défaite dans les paramètres de base.

---

## 4. Fléchettes

Avec le sport **Dart**, l'éditeur de résultats propose en plus :

- les **legs** gagnés à domicile et à l'extérieur
- **matchs annulés, interrompus et reportés** avec l'affichage correspondant dans le calendrier
- un **match décisif** après la fin du match

---

## 5. Téléchargement

- [Patch fléchettes et volley-ball sur GitHub](https://github.com/liga-manager-online/lmo_patch_dart_volleyball)
