# Chicago Socioeconomics: SQL + Python (SQLite)

Analyze selected socioeconomic indicators in Chicago using **SQLite** (SQL) and **Python**.

## What’s inside
- **Notebook:** `notebooks/DB0201EN-Week3-1-4-Analyzing-SQLite-v2.ipynb`
- **Database:** `data/socioeconomic.db` (loaded from City of Chicago open data)
- **Figures:** `outputs/figures/income_vs_hardship.png`

## Dataset
Chicago open data (2008–2012). Downloaded via:
https://data.cityofchicago.org/resource/jcxq-k9xf.csv

Fields include:
- `community_area_name`, `percent_households_below_poverty`, `per_capita_income_`, `hardship_index`, etc.

## How to run locally
```bash
# 1) Create & activate a virtual environment (Windows PowerShell)
python -m venv .venv
.venv\Scripts\activate

# 2) Install requirements
pip install -r requirements.txt

# 3) Open the notebook in VS Code (or Jupyter) and run
# Make sure the relative paths point to data/socioeconomic.db
