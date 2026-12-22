# How many bikes will riders rent each hour?

[Kamal Mohamed](https://orcid.org/0009-0001-2673-0250) · Time series · LightGBM

[Analysis and forecasting notebook](bike-demand.ipynb) · [Monthly results](task3_per_window.csv) · [Errors by forecast horizon](task3_by_horizon.csv)

The analysis covers hourly Capital Bikeshare demand, weather, calendar effects and differences between casual and registered riders. Overdispersion motivates negative binomial regression. The forecasting model uses LightGBM on log-transformed counts.

At the end of day 20 each month, the model predicts the rest of that month using information available at the forecast origin. The comparison uses the same 5,919 observed hours in 24 windows. Missing hours are excluded.

| Method | MAE (rentals/hour) | RMSE | RMSLE |
| --- | ---: | ---: | ---: |
| Weekly repeat | 57.04 | 98.66 | 0.6379 |
| LightGBM | **53.77** | **84.97** | **0.5344** |

Mean absolute error fell by **5.7%**. The model beat the baseline in 15 of 24 windows. The larger reduction in RMSE suggests that avoiding large misses accounts for some of the benefit. The model still underestimated demand by 4.09 rentals per hour on average.

**Limits.** The configuration was developed using this dataset. A useful next test would freeze the pipeline and evaluate a new year, reporting peak-hour underprediction separately. These are system-wide rental counts, so the model cannot recommend individual station capacity.


Across the 759 hours with at least 400 observed rentals, LightGBM had higher MAE than weekly repeat (110.68 versus 96.29). This retrospective subset highlights the risk of underpredicting peaks. Overall metrics were recalculated from saved predictions.

## Run locally

Use a fresh Python 3.11 environment and install dependencies with `python -m pip install -r requirements.txt`. Review the setup cells, which can install packages.

**Bike demand** uses Hadi Fanaee-T’s [UCI Bike Sharing dataset](https://doi.org/10.24432/C5W894) (CC BY 4.0). The notebook downloads the archive if `data/hour.csv` is missing.

Start `jupyter lab` in this directory and run the notebook in order. Set `P1_RUN_MODE=smoke` before launching for a pipeline check. The default is `full`. Tables summarize the original experiments. The cleaned notebook omits stored outputs and was syntax-checked without retraining.
