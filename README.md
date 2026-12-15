# Weather, Air Quality and ED Visits in Illinois

CHIME-in Illinois team project, Fall 2026.

We study how weather and air quality relate to emergency department (ED) visits for:

- Fire and smoke inhalation
- Drug overdose
- Opioid overdose

## Team

| Name | Role | Analysis |
|---|---|---|
| Smruti Singh | Co-lead | Fire/smoke inhalation and drug overdose |
| Sharon Park | Co-lead | Opioid overdose |

Faculty mentor: Biraj Neupane

## Notebooks

| Notebook | Level | What it does |
|---|---|---|
| `updatedanalysis.ipynb` | ZCTA by week | Joins ED and climate data, adds 1 and 2 week weather lags, compares seven regression models, checks 2025 data |
| `opioid_overdose_weather_models.ipynb` | County by day | Linear, logistic, boosting and Poisson models using weather and air quality |

## Data

The data is restricted and **not included** in this repository. You need approved access to the NCSA cluster.

Base folder: `/projects/illinois/ovcri/ncsa/cs2018/idph-ch-datasets`

| Path under the base folder | Contents |
|---|---|
| `essence/syndromic/` | ESSENCE syndromic ED data |
| `read_only/climate/metrics/` | Daily ZCTA climate metrics |
| `climate/ERA5/` | ERA5 weather data |
| `climate/interpolated_aqi_il_2017-24/` | Interpolated air quality data |

The opioid notebook also needs `opioid_daily_panel.csv`, a county by day table of visit counts.

## Setup

```bash
pip install duckdb pandas numpy scikit-learn statsmodels xgboost matplotlib pyarrow fastparquet
```

## How to run

1. Open the notebooks in Jupyter on the NCSA cluster.
2. In `updatedanalysis.ipynb`, change the output paths under `/home/smrutis3/` to your own directory.
3. For the opioid analysis, place `opioid_daily_panel.csv` in the notebook's folder.
4. Run the cells from top to bottom.

## Main findings

- **Drug overdose:** best R² of 0.69 on 2023–2024. How much of this comes from weather rather than location is not yet tested.
- **Fire/smoke inhalation:** no meaningful predictive skill (best R² of 0.04).
- **Opioid overdose:** adding weather did not meaningfully improve predictions. Some extreme weather and air quality days showed small associations.

These results are exploratory. They show associations, not causes.

## Known issues

- Every 2018 record is duplicated in the ESSENCE master file. The opioid analysis corrects for this; `updatedanalysis.ipynb` does not yet.
- The code that builds `opioid_daily_panel.csv` is not in the repository yet.
- The week of 2024-12-30 appears twice in the 2025 test data, which affects early lag values.

## Before you commit

Do not commit data files, patient-level records or credentials. **Clear all notebook outputs** first, because they can contain patient-level rows.
