# Évaluation des Performances du Modèle

## Résultats Généraux
- **Exactitude globale** : 87.93%
- **Score F1 (pondéré)** : 0.8777
- **Vitesse d'analyse** : moins d'1ms pour 50 commentaires

## Résultats Détaillés par Catégorie

| Sentiment | Précision | Rappel | Score F1 | Échantillons |
|-----------|-----------|--------|----------|--------------|
| Négatif | 0.84 | 0.75 | 0.79 | 1647 |
| Neutre | 0.89 | 0.95 | 0.92 | 2529 |
| Positif | 0.89 | 0.89 | 0.89 | 3145 |

## Tableau de Confusion
```
           Prédiction
         Nég  Neu  Pos
Réel Nég  1228  141  278
Réel Neu    54 2403   72
Réel Pos   186  153 2806
```

## Configuration du Modèle
- Paramètre C: 10
- Régularisation: l2
- Optimiseur: lbfgs
- Itérations max: 200

## Données d'Entraînement
- Nombre total de commentaires : 36,602
- Répartition Train/Test : 80/20
- Distribution des classes : 43% positifs, 34.5% neutres, 22.5% négatifs