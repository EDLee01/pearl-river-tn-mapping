# Riverine total nitrogen model for the Pearl River Basin

This repository provides the code and data supporting model development and validation in the paper "High-resolution mapping reveals spatially heterogeneous environmental and socio-economic drivers governing riverine total nitrogen concentrations in the Pearl River Basin".

The notebook `tn_model_validation.ipynb` reproduces:

1. the random 80/20 split of the 2021–2023 data used to evaluate the Extra Trees model (validation R² = 0.92);
2. training of the final model on the full 2021–2023 dataset (28,182 daily records from 86 monitoring stations);
3. the validation results reported in Table 1 of the paper for 2024, 2020, and 2021–2023, covering daily values, monthly means, and annual means at stations used and not used in model development;
4. novelty detection using a One-Class SVM and the proportion of validation records within the applicability domain.

The notebook is saved with its outputs intact, allowing the results to be viewed without running it.

## Gridded TN estimates

Daily, monthly, and annual TN estimates at 4,658 points across the Pearl River Basin river network (2014–2023) are published on figshare: https://doi.org/10.6084/m9.figshare.35303884. The predictors for these points are omitted from this repository due to their file size (about 1.4 GB).

## How to run

The code was run using Python 3.10.

```bash
pip install -r requirements.txt
jupyter lab tn_model_validation.ipynb
```

To execute the entire notebook from the command line and save the outputs in place:

```bash
jupyter nbconvert --to notebook --execute --inplace tn_model_validation.ipynb
```

The notebook executes in about one minute on a desktop computer. Using the package versions specified in `requirements.txt` reproduces the results in Table 1 of the paper.

## Model

- Regression: `ExtraTreesRegressor(n_estimators=200, max_depth=30, random_state=42)` from scikit-learn, with hyperparameters selected via 5-fold grid search on the 80% training split.
- Novelty detection: The 12 predictors are standardized, and a `OneClassSVM(nu=0.1, kernel="rbf", gamma="scale")` is fitted to the training data. Records predicted as +1 fall within the applicability domain.
- Accuracy: R² denotes the squared Pearson correlation coefficient; NSE denotes the Nash–Sutcliffe efficiency (1 − SSE/SST); and RMSE and MAE are reported in mg/L. Monthly means are station-month averages with at least 5 daily values, and annual means are station-year averages with at least 10 daily values.

## Data

All files in `data/` are UTF-8 encoded CSV files structured with one row per station and day, covering 2020–2024 only. TN represents the daily mean total nitrogen concentration (mg/L) measured at automatic monitoring stations operated by the China National Environmental Monitoring Center.

| File | Rows | Stations | Content |
|---|---|---|---|
| `training_2021_2023.csv` | 28,182 | 86 | Training data for the final model, 2021–2023 |
| `validation_2024.csv` | 8,553 | 113 | Validation data, 2024 |
| `validation_2020.csv` | 3,199 | 111 | Validation data, 2020 |
| `validation_2021_2023_not_used.csv` | 9,309 | 27 | Stations not used in model development, 2021–2023 |

The validation files have been pre-screened as described in the paper: TN readings exceeding 30 mg/L and stations not located on a water surface were excluded, and only days with a nighttime light quality flag of 0 or 1 were retained (consistent with the training data).

### Stations

Stations are identified by anonymized IDs that remain consistent across all files.

- `S01`–`S86`: the 86 stations used in model development.
- `U01`–`U30`: stations not used in model development.

For validation, stations not used in model development are divided into two groups. Those located in the Han River and Yuegui River sub-basins are reported separately, as these rivers discharge independently into the sea and do not belong to the Pearl River system; Table 1 of the paper reports the remaining stations.

### Columns

| Column | Description |
|---|---|
| `station_id` | Anonymized station ID (see above) |
| `sub_basin` | Sub-basin of the station: Pearl River Delta, East River, North River, West River, Yuegui River, Han River, Hongshui River, Yu River, or North-south Pan River |
| `date` | Date (YYYY-MM-DD) |
| `TN` | Measured daily mean total nitrogen concentration (mg/L) |
| `DNB_BRDF_Corrected_NTL` | Nighttime light radiance at the station, VIIRS VNP46A2 (nW cm⁻² sr⁻¹) |
| `volumetric_soil_water_layer_4` | Volumetric soil water, layer 4 (100–289 cm), ERA5-Land (m³ m⁻³) |
| `potential_evaporation_sum` | Daily potential evaporation, ERA5-Land (m; negative values denote evaporation) |
| `leaf_area_index_high_vegetation` | Leaf area index of high vegetation, ERA5-Land (m² m⁻²) |
| `leaf_area_index_low_vegetation` | Leaf area index of low vegetation, ERA5-Land (m² m⁻²) |
| `surface_pressure` | Surface pressure, ERA5-Land (Pa) |
| `upstream1_<variable>` | The same six variables, area-weighted and averaged over the HydroBASINS level-8 sub-basin containing the station and the sub-basins draining directly into it |

The model uses 12 predictors in total: the six local variables and the six `upstream1_` variables.

## Repository contents

```
tn_model_validation.ipynb   model training, validation and novelty detection
data/                       input data (2020–2024)
requirements.txt            Python packages
```

## Paper

High-resolution mapping reveals spatially heterogeneous environmental and socio-economic drivers governing riverine total nitrogen concentrations in the Pearl River Basin.
