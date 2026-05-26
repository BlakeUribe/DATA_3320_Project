# DATA 3320 Forecast Project

## Getting Started

Please install pacakages, and activate enviroment. 

Run this, so we can ensure our pacakages are across all notebook
`python -m ipykernel install --user --name=data3320-env`

## Directory Structure

### data
- `SMD_Hourly_Data/`
	- Contains hourly SMD Excel files from 2019 to 2026 (e.g., `20xx_smd_hourly-1.xlsx`)
- `df_sema.csv`
	- Aggregated hourly dataset in CSV format
- `smd_hourly_combined.xlsx`
	- Combined hourly dataset with additional date-based breakdowns
- `weather_forecast.xlsx`
	- Weather prediction dataset used for forecasting inputs

### eda
- `eda.ipynb`
	- Exploratory Data Analysis notebook covering initial data investigation and insights

### models
- `quad_mod.ipynb`
	- Quadratic regression model notebook using second-degree polynomial features


### utils
- `cleaning.ipynb`
    - cleaning, breaking down date, and combining data 