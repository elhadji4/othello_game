# Othello (Reversi) — Jeu en console en Python

## Description

Implémentation du jeu d'**Othello / Reversi** en Python, jouable dans la
console : plateau 8×8, règles classiques (encadrer les pions adverses pour les
retourner), score et détection du vainqueur. Deux bots intégrés jouent l'un
contre l'autre dans la boucle principale.

Le code source se trouve dans le sous-dossier `Othello-master/` (copie d'un
zip GitHub, conservée telle quelle) :

- `Othello-master/OthelloFinal.py` : tout le jeu (421 lignes, bibliothèque
  standard uniquement).
- `Othello-master/LICENSE.md` : licence.

## Contenu du code

- `Board` : le plateau (création, affichage, pions initiaux, légalité des
  coups, retournement des pions).
- `Tile` : une case du plateau.
- `Game` : déroulement de la partie (placement des pions, changement de
  joueur, score, vainqueur).
- `Ma_bot` et `CrotoBotEz` : deux bots avec des heuristiques différentes
  (nombre de pions retournés, contrôle du centre et des coins, cases à éviter).

## Installation

Aucune dépendance externe : Python 3 et sa bibliothèque standard suffisent.

## Utilisation

```bash
python Othello-master/OthelloFinal.py
```

Le script lance une partie **bot contre bot** et affiche le plateau dans la
console. Pour jouer soi-même, les lignes commentées dans la boucle principale
(« changer ici user par bot pour jouer ») permettent de remplacer un bot par
une saisie clavier des coordonnées.

## Technologies

- Python 3 (bibliothèque standard : `random`)

## Problèmes connus (documentés, non corrigés)

- **`Ma_bot.check_valid_moves` — variable `total_flips` non définie** : les
  blocs `elif` situés après la boucle principale de la méthode font
  `total_flips += 2` et `total_flips += 3` (bonus pour les cases centrales),
  mais `total_flips` n'est défini nulle part dans la fonction. Si cette
  branche est atteinte (aucun coup retourné avant, compteur ≤ 10), le bot
  lève un `NameError`. Ces blocs réutilisent en outre `x_pos` / `y_pos` après
  la fin de la boucle qui les définit. Correction non appliquée : c'est de la
  logique métier du bot, qui demande une refonte réfléchie plutôt qu'un
  correctif mécanique.
- **`CrotoBotEz.check_valid_moves` — méthode testée sans être appelée** :
  `if(board.is_tile_empty):` teste l'objet méthode (toujours vrai) au lieu
  d'appeler `board.is_tile_empty(x, y)` ; le test de case vide ne filtre donc
  rien. Pas de plantage, mais heuristique faussée. Non corrigé (logique
  métier).
- **Structure** : tout le projet est dans le sous-dossier `Othello-master/`
  au lieu de la racine du dépôt. La remontée à la racine n'a pas été faite :
  elle reste à décider.
