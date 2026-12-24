# Génération d’un emploi du temps universitaire par algorithme génétique

TP réalisé avec **Python** et **DEAP** pour générer automatiquement un emploi du temps respectant un ensemble de contraintes.

**Auteure :** Kifane Amel

## Problème

- 6 séances : 3 modules (Algorithmique, Bases de données, Réseaux informatiques) × 2 groupes (G1, G2)
- 3 enseignants : E1, E2, E3
- 2 salles : S1, S2
- 5 créneaux : dimanche et lundi (08:00-10:00, 10:00-12:00), mardi (08:00-10:00)

## Contraintes

| Type | Contrainte | Pénalité |
|---|---|---|
| Dure | Un enseignant a deux séances sur le même créneau | 10 |
| Dure | Un groupe a deux séances sur le même créneau | 10 |
| Dure | Une salle reçoit deux séances sur le même créneau | 10 |
| Souple | Préférence horaire d’un enseignant non respectée | 1 |
| Souple | Chaque séance d’un groupe au-delà de la première dans une journée | 1 |

## Algorithme

**Chromosome :** une liste de 6 entiers entre 0 et 9, un par séance. `gene // 2` donne le créneau et `gene % 2` la salle.

**Fitness (à minimiser) :** `10 × conflits durs + pénalités souples`

| Paramètre | Valeur |
|---|---|
| Taille de la population | 300 |
| Sélection | Tournoi (taille 3) |
| Croisement | Deux points (probabilité 0,8) |
| Mutation | Uniforme entière (probabilité 0,2 par individu, 0,15 par gène) |
| Élitisme | La meilleure solution remplace la plus mauvaise |
| Arrêt | Fitness = 0 ou 500 générations |
| Graine aléatoire | 42 |

## Exécution

### Google Colab

1. Ouvrir `Algorithme_Genetique_Emploi_du_Temps.ipynb` dans Google Colab.
2. Installer DEAP :

```
!pip install deap
```

3. Exécuter le code.

### En local

Télécharger le notebook, puis :

```bash
pip install deap notebook
jupyter notebook Algorithme_Genetique_Emploi_du_Temps.ipynb
```

## Résultat

Best Fitness: 0.0
Generations: 2

| Module | Groupe | Enseignant | Jour | Horaire | Salle |
|---|---|---|---|---|---|
| Algorithmique | G1 | E1 | Lundi | 08:00-10:00 | S1 |
| Algorithmique | G2 | E1 | Mardi | 08:00-10:00 | S1 |
| Bases de données | G1 | E2 | Dimanche | 08:00-10:00 | S1 |
| Bases de données | G2 | E2 | Dimanche | 10:00-12:00 | S1 |
| Réseaux informatiques | G1 | E3 | Mardi | 08:00-10:00 | S2 |
| Réseaux informatiques | G2 | E3 | Lundi | 10:00-12:00 | S1 |

La solution obtenue ne présente aucune violation des contraintes définies.
