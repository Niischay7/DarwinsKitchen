# Computational Gastronomy — Coding Assignment 3 (Group 54)

Copy-mutate models of cuisine evolution, run on the recipe data built in Assignment 1.

## Files

| Question | Notebook (code + outputs) | Results folder |
|---|---|---|
| Q1 — copy-mutate (modification) | `Q1.ipynb` | `results/Q1/` |
| Q2 — + addition & deletion | `Q2.ipynb` | `results/Q2/` |
| Q3 — + popularity-based fitness | `Q3.ipynb` | `results/Q3/` |

Each `results/Qn/` folder holds:

* `figures/Qn_real_cuisine_statistics.png`: recipe-size distribution and frequency-rank of the real data.
* `figures/Qn_instance01_statistics.png`: one evolved cuisine against the real one, plus cuisine growth and the KB/N_R ratio.
* `figures/Qn_instance01_epoch_evolution.png`: recipe-size and frequency-rank distributions at successive epochs.
* `figures/Qn_all_instances_statistics.png`: recipe-size distribution (mean ± s.d.) and normalised frequency-rank across 10 random instances.
* `figures/Qn_instance01_popularity_drivers.png`: model frequency against KB entry epoch and against real popularity.
* `data/`: every evolved cuisine, epoch histories, model parameters and summary tables. Q3 also has `Q3_ingredient_fitness.csv`, and `figures/Q3_comparison_Q1_Q2_Q3.png`.

## Data (Assignment 1)

`data/Q1c_recipe_ingredient_mapping.csv` is the (recipe_id, ingredient_name) mapping from Group 54's Assignment 1
(10,000 Food.com recipes, 7,337 unique ingredients). After removing duplicate recipes there are 9,987 unique recipes;
the mean recipe size is 8.61 (rounded s = 9), with sizes from 1 to 30.

## Model parameters (derived from the data)

| Parameter | Value |
|---|---|
| Nature Basket \|NB\| | 7,337 ingredients |
| Recipe size *s* (mean, rounded) | 9 |
| Primordial recipes N_R0 | 300 |
| KB-to-recipe ratio \|NB\|/N_R | 0.7347 (held constant) |
| Initial Kitchen Basket K0 = round(0.7347 × 300) | 220 |
| Epochs (one NB ingredient enters the KB per epoch) | 7,117 |
| Recipes per epoch (N_R − N_R0)/epochs | 1.361, rounded to the nearest integer = 1 (applied cumulatively so the final cuisine has 9,987 recipes) |
| Instances per model | 10 (seeds 2027–2036) |

Because |NB|/N_R is about 0.73 for this dataset, keeping the ratio constant makes K0 (220) comparable to N_R0 (300), not much smaller.

## Key results (mean over 10 instances)

| Model | Mean size | Size s.d. | Size TV distance | Zipf slope (top 100) | Freq-rank log-RMSE | ρ(freq, KB entry order) | ρ(freq, real popularity) |
|---|---|---|---|---|---|---|---|
| Q1 modification | 9.00 | 0.00 | 0.89 | −0.18 | 0.10 | −0.74 | 0.00 |
| Q2 + add/delete | 9.04 | 1.31 | 0.46 | −0.20 | 0.18 | −0.69 | 0.00 |
| Q3 + fitness | 9.06 | 1.32 | 0.46 | −0.27 | 0.34 | −0.40 | 0.63 |
| Real data | 8.61 | 3.49 | 0 | −0.85 | 0 | — | — |

Each notebook discusses these in its *Observations* section (numbers are computed from the run).

## Interpretation choices

* **Parent recipe (step 3).** Drawn from the whole evolving cuisine (`PARENT_POOL = 'current'`); set `'primordial'` to copy only from the t = 0 recipes.
* **Recipes are sets.** A KB ingredient already in the recipe is never inserted.
* **Q2 event probabilities.** Modification 0.5, addition 0.25, deletion 0.25. Recipe size is bounded by the real min/max (1–30).
* **Q3 fitness.** f(i) = fraction of real recipes containing i. Replacement happens only if the KB ingredient is fitter. Additions are fitness-proportional, and deletion removes the less fit of two random ingredients.

## Re-running

Python 3 with `numpy pandas scipy matplotlib jupyter`. Run Q1, then Q2, then Q3 (Q3's comparison reads the Q1 and Q2 results):

```
jupyter nbconvert --to notebook --execute --inplace Q1.ipynb
jupyter nbconvert --to notebook --execute --inplace Q2.ipynb
jupyter nbconvert --to notebook --execute --inplace Q3.ipynb
```

Runs are reproducible: fixed seeds.
