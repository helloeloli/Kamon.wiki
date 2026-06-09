

![usecase](uploads/ac3207ae3ef7526d1257ef013b1d3d45/usecase.png)

## USE CASE 1 — Créer une partie

### Informations générales

| Champ | Description |
|------|------------|
| USE CASE | Créer une partie |
| Pré-conditions | L’application est lancée. Le joueur est sur le menu principal. |
| Conditions de Fin Réussie | La partie est lancée et l’écran de jeu s’affiche. |
| Conditions de Fin Échouée | Le joueur quitte l’écran de création et retourne au menu principal. |
| Niveau | Tâche Primaire |
| Acteur Principal | Joueur |
| Acteur Secondaire | Aucun |

### Scénario Principal

| Pas | Actions / Description |
|----|----------------------|
| 1 | Le joueur clique sur Nouvelle partie depuis le menu principal |
| 2 | L’écran de création de partie s’affiche avec des valeurs par défaut (Joueur 1 / Joueur 2, couleurs noir/blanc) |
| 3 | Le joueur clique sur Jouer |
| 4 | L’application initialise la partie |
| 5 | L’écran de jeu s’affiche |

### Variantes / Extensions

| Pas | Action variante |
|----|----------------|
| 2a | Le joueur modifie les noms des joueurs |
| 2b | Le joueur change les couleurs des joueurs |
| 2c | Le joueur active l’option jouer contre ordinateur |
| 3a | Le joueur clique sur la flèche retour → retour au menu principal |

---

## USE CASE 2 — Jouer une partie

### Informations générales

| Champ | Description |
|------|------------|
| USE CASE | Jouer une partie |
| Pré-conditions | Une partie a été créée ou reprise depuis l’historique/menu continuer. |
| Conditions de Fin Réussie | La partie se termine et le résultat est affiché. |
| Conditions de Fin Échouée | Le joueur quitte la partie avant la fin. |
| Niveau | Tâche Primaire |
| Acteur Principal | Joueur |
| Acteur Secondaire | IA (si mode solo) |

### Scénario Principal

| Pas | Actions / Description |
|----|----------------------|
| 1 | L’écran de jeu s’affiche avec le plateau de Kamon |
| 2 | L’application indique quel joueur doit jouer |
| 3 | Le joueur réalise son tour |
| 4 | Le tour passe au joueur suivant |
| 5 | Les tours s’enchaînent jusqu’à la fin de la partie |
| 6 | L’application détecte la fin de partie |
| 7 | Le résultat (gagnant ou match nul) est affiché |

### Variantes / Extensions

| Pas | Action variante |
|----|----------------|
| 3a | Si mode solo : l’IA calcule et joue son tour |
| 4a | Le joueur met la partie en pause |
| 4b | Le joueur quitte la partie |
| 7a | Le joueur choisit de rejouer une partie |