# Fatal Police Shootings in the US, 2015–2024

<img src="https://nationalaffairs.com/storage/app/resized/fc4/d75/c45/Snider_resized_fc4d75c45af1715dfd1f27431a55bfe24bf525ad.jpg" height=500>

Exploratory analysis of 10,430 fatal police shooting records from The Washington Post's Fatal Force database, combined with U.S. Census population and socioeconomic data. The project is descriptive: it finds patterns and associations, not causes.

## Research Questions

- How have counts and population-adjusted rates changed over time and across states?
- What do the age and racial distributions look like?
- Are state rates associated with income, education and poverty?

## Key Findings

- Yearly incidents rose from 995 (2015) to 1,175 (2024); the national rate went from about 0.310 to 0.345 per 100,000.
- California, Texas and Florida had the highest counts; New Mexico (1.039) and Alaska (0.937) had the highest population-adjusted rates.
- The 26–35 age group had the most records (about 32.5%).
- Native American (0.634) and Black (0.613) groups had the highest average annual rates per 100,000.
- Income and education correlated negatively with state rates and poverty positively, but the regression (R² = 0.178) found no significant predictors.

  View Project Research: https://github.com/zionchn/data-science-projects/blob/main/deaths-involving-police-in-US/Fatal_Police_Shootings_Project_Report.docx

## Data Sources

- [Washington Post Fatal Force](https://github.com/washingtonpost/data-police-shootings)
- U.S. Census Bureau [population estimates](https://www.census.gov/programs-surveys/popest.html) and [2024 ACS 5-year data](https://www.census.gov/data/developers/data-sets/acs-5year.html) (via the Census API)

Local files are in `dataset-files/`.

## Methodology

Cleaned the data and merged it with state-year populations (51 jurisdictions × 10 years). Calculated rates per 100,000, compared states and racial groups, then ran Pearson/Spearman correlations and a multiple regression (HC3 robust errors) with VIF and sensitivity checks.

## Installation

Requires Python 3.10+ and a free [Census API key](https://api.census.gov/data/key_signup.html).

```bash
python -m venv .venv && source .venv/bin/activate
python -m pip install pandas numpy matplotlib seaborn statsmodels scikit-learn requests python-dotenv openpyxl jupyter
echo "CENSUS_API_KEY=your_key_here" > .env
```

Open `police-involved-deaths.ipynb` and choose **Run All**.

## Limitations

- Covers only fatal shootings by on-duty officers, with missing race data in some records.
- Census vintages and racial categories don't match the incident data exactly.
- 2024 socioeconomic data is compared to a 2015–2024 average, with only 51 observations.
- Correlation is not causation, and state-level patterns don't describe individuals.
