# Darwin's Kitchen

### Cuisine Evolution: Copy-Mutate Models

This project simulates how a cuisine **evolves over time** using **copy-mutate models**. New recipes are created by copying an existing recipe and mutating its ingredients. The simulated cuisines are compared against a real cuisine of 9,987 food.com recipes and 7,337 ingredients. Three models of increasing realism test what it takes to reproduce the real recipe-size distribution and the heavy-tailed ingredient popularity (frequency–rank) curve.

> Course project: Computational Gastronomy (CGAS), Assignment 3 (Group 54). Uses the dataset from [PantryParser](https://github.com/Niischay7/PantryParser).

## The models

All three models share one evolution engine. It starts with 300 primordial recipes and an initial *Kitchen Basket* of 220 ingredients drawn from the *Nature Basket* of 7,337. Each epoch adds one new ingredient to the Kitchen Basket and new recipes are created by copy-mutate, for 7,117 epochs in total. Each model runs **10 independent instances** with fixed seeds.

| Model | Mutation rule |
|---|---|
| **Q1: Modification** | Copy a parent recipe and replace one ingredient with a random Kitchen Basket ingredient. |
| **Q2: + Addition / deletion** | Modify (p = 0.5), add (0.25) or delete (0.25) an ingredient; size bounded to 1–30. |
| **Q3: + Fitness** | Each ingredient has a fitness equal to its real popularity. Replacements happen only when the new ingredient is fitter, additions are fitness-proportional, and deletions remove the less fit ingredient. |

## Key results (mean over 10 instances)

| Model | Mean size | Size s.d. | Size TV distance ↓ | Zipf slope (top 100) | ρ(freq, real popularity) |
|---|---|---|---|---|---|
| Q1 modification | 9.00 | 0.00 | 0.89 | −0.18 | 0.00 |
| Q2 + add/delete | 9.04 | 1.31 | 0.46 | −0.20 | 0.00 |
| Q3 + fitness | 9.06 | 1.32 | 0.46 | −0.27 | **0.63** |
| Real cuisine | 8.61 | 3.49 | 0 | −0.85 | — |

**Takeaways**
- Modification alone keeps every recipe at exactly *s* = 9, so the size distribution is a single spike.
- Adding and deleting ingredients spreads the size distribution, which halves the TV distance.
- Without fitness, an ingredient's popularity depends on **when it entered the kitchen** (ρ ≈ −0.7 with entry order) and not on what it is.
- Fitness-based selection is the only rule that links model popularity to real popularity (ρ = 0.63) and steepens the Zipf slope. The real cuisine is still far more skewed than any of the models.

### Model comparison
![Q1 vs Q2 vs Q3](results/Q3/figures/Q3_comparison_Q1_Q2_Q3.png)

### Real cuisine statistics
![Real cuisine](results/Q1/figures/Q1_real_cuisine_statistics.png)

### Fitness model: one evolved cuisine vs the real one
![Q3 instance](results/Q3/figures/Q3_instance01_statistics.png)

### Evolution across epochs (fitness model)
![Q3 epochs](results/Q3/figures/Q3_instance01_epoch_evolution.png)

### What decides which ingredients become popular?
| Modification only (Q1) | With fitness (Q3) |
|---|---|
| ![](results/Q1/figures/Q1_instance01_popularity_drivers.png) | ![](results/Q3/figures/Q3_instance01_popularity_drivers.png) |

## Repository layout

```
Q1.ipynb  Q2.ipynb  Q3.ipynb      one notebook per model (code + outputs + observations)
data/                             (recipe_id, ingredient) mapping from Assignment 1
results/Qn/figures/               plots for each model
results/Qn/data/                  every evolved cuisine, epoch histories, parameters, summaries
DETAILS.md                        full parameter table, interpretation choices, re-run notes
```

## Running it

```bash
pip install numpy pandas scipy matplotlib jupyter
jupyter nbconvert --to notebook --execute --inplace Q1.ipynb
jupyter nbconvert --to notebook --execute --inplace Q2.ipynb
jupyter nbconvert --to notebook --execute --inplace Q3.ipynb   # reads Q1/Q2 results for the comparison
```

**Tech:** Python · NumPy · pandas · SciPy · matplotlib
