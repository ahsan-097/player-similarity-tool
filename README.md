# Player Similarity Tool

An unsupervised scouting tool that finds the 10 most similar players to any of 2,070 players from Europe's top five soccer leagues. This was my M.S. Data Science capstone at DePaul University (June 2025).

**View the full notebook with charts:** https://ahsan-097.github.io/player-similarity-tool/

## How it works

1. **Data:** season statistics from Stathead for players with at least 30 full matches (30 x 90 minutes).
2. **Features:** 31 numeric features. 26 describe performance (such as goals, expected goals, key passes, progressive carries, tackles and interceptions), and 5 describe playing time (matches, 90s, starts, substitute appearances and unused substitute appearances).
3. **Preparation:** features are standardized, then reduced to two dimensions with Kernel PCA (RBF kernel, gamma 0.1).
4. **Clustering:** 10 configurations compared at k = 3 (Mean Shift picks its own number of clusters).
5. **Similarity search:** given a player, the tool returns the 10 nearest players by Euclidean distance in the reduced space.

## Results

| Model | Silhouette score |
|---|---|
| **K-Means (Euclidean)** | **0.528** |
| Spectral (RBF) | 0.527 |
| K-Medoids (p=3) | 0.526 |
| K-Medoids (p=4) | 0.523 |
| Hierarchical (Ward) | 0.509 |
| Mean Shift | 0.497 |
| Agglomerative (average, Manhattan) | 0.474 |
| Hierarchical (complete) | 0.447 |
| Spectral (nearest neighbors) | 0.437 |
| Hierarchical (single) | 0.299 |

The K-Medoids starting points are not seeded, so those two scores change slightly between runs.

Example: the closest matches for Cristiano Ronaldo include Joselu, Lautaro Martinez and Oliver McBurnie, all forwards.

## Limitations

- The top models score almost the same, so K-Means is best by a very small margin.
- Silhouette scores are measured in the 2D space, not on the original features.
- Playing-time features are included, so similarity reflects how much a player played as well as how they played. Removing them is the first change I would make.
- The search ignores position, so a forward can match with a midfielder.

## Files

- `index.html`: the notebook with all output
- `player_similarity.ipynb`: the code
- `report.pdf`: the written report

## Data

The data comes from [Stathead](https://stathead.com), a paid service, so it is not included here. To run the notebook, you need your own export saved as `master2.csv`.

## Requirements

Python 3.10 with pandas, numpy, scikit-learn, scipy, statsmodels, matplotlib and seaborn.
