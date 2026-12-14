# Weather-related component faults and daily outage prediction in a hot-arid electricity distribution network: evidence from Muscat, Oman

**Author:** Ayat Saif Al Sariri (ID 156028)
**Course:** COMP6601 Programming for Data Scientists, Sultan Qaboos University, Fall 2026
**Supervisor:** Dr. Hamza Zidoum, Department of Computer Science, Sultan Qaboos University

This repository holds the code for the COMP6601 course project. The study links unplanned outages in the low-voltage distribution network of Muscat (Nama Electricity Distribution Company, January 2023 to August 2026) to daily weather, and asks which network components fail more on hot, humid, rainy or dusty days.

## Research questions

- **RQ1.** How do daily outage counts and faults differ between seasons, districts and component types?
- **RQ2.** What weather regimes does k-means clustering find in the five districts, and how do outages differ between them?
- **RQ3.** Within the same month, which weather variables are associated with faults of each component (meter panel, service cable, feeder pillar, LV underground cable, MV network)?
- **RQ4.** How well can the number of outages per district per day be predicted, first with observed weather and then with day-ahead forecasts?

## Methods in short

- Daily table of outages per district, joined to ERA5 weather and CAMS air quality from Open-Meteo.
- k-means weather regimes (mild, hot-dry, rainy), refit in each evaluation.
- Negative binomial models per component with year-month fixed effects, clustered standard errors and Holm correction. Hypotheses were written before fitting and checked again on 2025-2026.
- Prediction with a calendar baseline, a negative binomial model and a random forest (min_samples_leaf tuned on 2024). Trained on 2023-2024, tested on 2025; trained on 2023-2025, tested on January-August 2026. Day-block bootstrap intervals.
- Second test with ECMWF IFS day-ahead forecasts from the Open-Meteo Previous Runs API, with no retraining.

## Repository contents

| File | What it is |
|---|---|
| `COMP6601_Muscat_Outages_Weather.ipynb` | The full analysis notebook (data preparation, RQ1-RQ4, figures and tables) |
| `requirements.txt` | Python packages used |
| `README.md` | This file |

## Data

The outage records belong to Nama Electricity Distribution Company and were provided for academic use only. They are **not included** in this repository and cannot be shared. Notebook outputs that show records have been cleared.

Weather data is public and is downloaded by the notebook from:

- Open-Meteo Historical Weather API (ERA5): https://open-meteo.com/en/docs/historical-weather-api
- Open-Meteo Air Quality API (CAMS): https://open-meteo.com/en/docs/air-quality-api
- Open-Meteo Previous Runs API (day-ahead forecasts): https://open-meteo.com/en/docs/previous-runs-api

## How to run

1. Install Python 3.10 or newer, then run `pip install -r requirements.txt`.
2. Place the outage register file in the same folder as the notebook (it is not provided here).
3. Open the notebook and run all cells in order. The weather downloads need an internet connection.

## Citation

If you use this code, please cite:

A. S. Al Sariri, Weather-related component faults and daily outage prediction in a hot-arid electricity distribution network: evidence from Muscat, Oman, COMP6601 project report, Sultan Qaboos University, 2026. Code: https://github.com/s156028/COMP6601-PROJECT

## Acknowledgements

Thanks to Nama Electricity Distribution Company for access to the outage records, and to Dr. Hamza Zidoum for guidance during the course.
