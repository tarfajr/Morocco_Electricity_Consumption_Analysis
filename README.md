# Statistical and Time-Series Analysis of Electricity Consumption in Morocco

**AnalystLab Africa - Experience Lab Internship Programme | Week 5 | Track 2: Data Science**
**Author:** Solomon Buba Tarfa

## What this project does
It studies one year (1 Jan - 30 Dec 2017) of electricity consumption readings taken every 10 minutes in three zones, together with temperature, humidity and wind speed. It uses statistics (SciPy) and time-series methods (Statsmodels) and draws interactive charts (Plotly).

## Files in this folder
| File / folder | What it is |
|---|---|
| `Morocco_Electricity_Consumption_Analysis.ipynb` | Main notebook. Covers Tasks 1 to 6, with simple-English notes and a comment on every line of code. |
| `electricity_analysis.py` | The same analysis as a Python script. |
| `Week5_Data_Science_Report_Solomon_Buba_Tarfa.pdf` | Professional data science report (Task 6). |
| `requirements.txt` | Libraries needed. |
| `outputs/` | Saved statistical tables (CSV): descriptive statistics, normality and outliers, hourly / weekday / monthly patterns, decomposition strength, correlations, cleaned hourly dataset. Running the notebook or script recreates them. |
| `report_figures/` | Static charts used in the PDF report. |
| `README.md` | This file. |

The interactive Plotly charts are saved as HTML files in `outputs/figures/` when you run the notebook or the script.

## Libraries
Python 3.9 or newer, and:
- **Pandas, NumPy** - tables and maths
- **SciPy** - descriptive statistics, correlations and statistical tests
- **Statsmodels** - time-series decomposition, autocorrelation, regression, Durbin-Watson
- **Plotly** - interactive charts
- **Matplotlib** - supporting plots
- **IPython / Jupyter** - to run the notebook

## How to reproduce the analysis
1. **Install the libraries** (a virtual environment is recommended):
   ```
   pip install -r requirements.txt
   ```
2. **Put the data files anywhere on your computer.** The two files are `powerconsumption.csv` and `powerconsumption_datadictionary.csv`.
3. **Set the file paths.** In the notebook, open the cell called *"1.1 Load the data"* and replace the two texts that start with `PASTE_PATH...` with the real paths, for example:
   ```python
   df = pd.read_csv(r"C:\Users\YourName\Downloads\powerconsumption.csv", encoding="utf-8-sig")
   data_dict = pd.read_csv(r"C:\Users\YourName\Downloads\powerconsumption_datadictionary.csv", encoding="utf-8-sig")
   ```
   (In the `.py` script, edit the same two lines.)
4. **Run it.**
   - Notebook: `jupyter notebook`, open the `.ipynb`, then **Kernel > Restart & Run All**.
   - Script: `python electricity_analysis.py` (charts are only saved, not opened, because `SHOW_FIGURES = False` in the script).
5. Results appear in a new `outputs/` folder next to where you run it.

## Method in short
1. Check the data (size, types, missing values, duplicates, 10-minute gaps, impossible values).
2. Descriptive statistics, normality tests and outlier checks for the three zones.
3. Aggregate to **hourly** (daily cycle, decomposition) and **daily** (weekly and monthly patterns) averages.
4. Additive decomposition (period 24 on hourly data, period 7 on daily data) and autocorrelation.
5. Spearman (main) and Pearson correlation with temperature, humidity and wind speed; Kruskal-Wallis across temperature groups; removing the daily cycle; regression with Durbin-Watson.
6. Zone comparison with Friedman, Wilcoxon (Bonferroni) and Levene tests.

## Important notes and assumptions
- **Consumption unit.** The data dictionary says kWh, but readings every 10 minutes with values around 32,000 behave like a **power level**, not like energy used in 10 minutes. The 10-minute readings are therefore **not summed** into total energy; averages and patterns are compared instead. If an energy figure is needed and the readings are average kW, energy per 10-minute step = reading x 10/60 hours. Please confirm the unit with the data owner.
- **Diffuse flow columns.** The dictionary says they measure emission gases, but the data is near zero at night and peaks at midday, like sunlight. Their meaning is uncertain, so they are **not used for conclusions**.
- **Date format.** `Datetime` is month/day/year (for example `1/1/2017 0:00`).
- **One year only.** A yearly cycle cannot be confirmed. Correlations are associations, not proof of cause.
- **Data coverage.** The file ends on 30 Dec 2017 23:50 (31 Dec is not included).
