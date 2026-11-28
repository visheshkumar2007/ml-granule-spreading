# ML Prediction of Granule Spreading

Machine learning surrogate models that predict the final spread area and final spread length of granules from DEM (Discrete Element Method) simulation settings.

## Problem
DEM simulations of granule spreading are computationally expensive. This project trains ML models that predict the outcome directly from the simulation settings, without running the simulation.

## Data
- 359 DEM simulation runs (117 unique configurations), blade and roller spreaders
- 12 input settings: particle diameter, density, rolling and sliding friction, restitution, spreader velocity, rotation speed, gap width, spreader type, counter-rotation
- Targets: Final Area (m2) and Final Spread (m)
- The full dataset is not public. The results below were computed on the full dataset.

## Method
- EDA: distributions, correlations, parameter vs target plots
- Cleaning: removed duplicate runs and a constant column
- Validation: group-wise 5-fold cross-validation, where all runs of a configuration stay in the same fold, so the model is tested on unseen configurations
- Models: Ridge (baseline), Random Forest, XGBoost
- Interpretation: SHAP

## Results (0 to 300 RPM, group-wise CV)

| Target | Model | R2 | RMSE | MAPE |
|---|---|---|---|---|
| Final Area | Ridge | 0.901 | 0.0074 | 8.3% |
| Final Area | Random Forest | 0.939 | 0.0059 | 5.1% |
| Final Area | XGBoost | 0.943 | 0.0056 | 4.9% |
| Final Spread | Ridge | 0.867 | 0.0271 | 6.2% |
| Final Spread | Random Forest | 0.932 | 0.0193 | 3.7% |
| Final Spread | XGBoost | 0.938 | 0.0185 | 3.7% |

Spreader velocity, spreader type (blade or roller) and gap width are the dominant drivers. Density and restitution have almost no effect within the simulated ranges.

## Limitations
- Only 117 distinct configurations, and parameters were mostly varied one at a time
- 600 RPM has only two distinct configurations, so it could not be validated. The model is validated for 0 to 300 RPM only. Including 600 RPM, R2 drops to 0.71 (area) and 0.85 (spread)
- Predictions are reliable only inside the simulated parameter ranges

## Tools
Python, pandas, scikit-learn, XGBoost, SHAP, matplotlib, seaborn
