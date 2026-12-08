# Ranking Kepler Transit Signals with Machine Learning

A reproducible student project on prioritizing possible exoplanet signals for follow-up review. It compares two gradient boosting models on the same held-out Kepler stars to measure how much pipeline diagnostics help beyond basic transit and stellar measurements.

- [English technical report](report.pdf)
- [Executed Jupyter notebook](kepler_transit_classification.ipynb)
- [Frozen NASA archive exports](kepler_dr25_data.zip)

## Results

The cohort contains 6,696 labeled signals from 5,829 stars. Stars are disjoint across the training, validation, and test splits. The primary metric is average precision (AP) for the `CONFIRMED` label.

| Model | Validation AP | Test AP |
| --- | ---: | ---: |
| Constant score | 0.3976 | 0.3988 |
| Logistic regression | 0.9084 | 0.9455 |
| Default gradient boosting | 0.9903 | 0.9904 |
| Tuned boosting, physical features | 0.9342 | 0.9075 |
| Tuned boosting, all features | **0.9928** | **0.9925** |

At a score threshold of 0.5, the final model selected 395 of 406 confirmed signals and 15 false positives. The report covers loss curves, group bootstrap intervals, SHAP attributions, and four individual test errors.

The evaluation covers resolved labels from Kepler DR25 and reuses the test split from the earlier coursework. Using these scores for new candidates requires independent validation. The coursework used AI assistance for code development, translation, and documentation.

## Reproduce the notebook

Use Python 3.12. From the repository directory, install the dependencies and open the notebook in a Jupyter environment using that Python installation.

```sh
python -m pip install -r requirements.txt
```

Keep `kepler_dr25_data.zip` beside the notebook. Restart the kernel and run all cells. Output charts are written to `kepler_final_figures/`. The notebook verifies the exact SHA-256 digest of each bundled CSV. It can also request the selected columns from the archive if the ZIP is absent, but the frozen exports are the reproducible input if the live catalog changes.

## Data and references

The bundled ZIP contains selected-column TAP exports from `q1_q17_dr25_koi` and `q1_q17_dr25_tce`, retrieved on November 24, 2026. `SOURCE.txt` in the ZIP documents the exact queries and attribution. This project uses the NASA Exoplanet Archive, operated by Caltech under a NASA contract within the Exoplanet Exploration Program. [Archive reference](https://doi.org/10.3847/PSJ/ade3c2) · [Kepler DR25 catalog paper](https://doi.org/10.3847/1538-4365/aab4f9) · [Archive TAP documentation](https://exoplanetarchive.ipac.caltech.edu/docs/TAP/usingTAP.html)
