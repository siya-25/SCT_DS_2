## Titanic EDA (Data Cleaning + Exploratory Analysis)

This project performs data cleaning and exploratory data analysis (EDA) on the Titanic dataset (loaded via seaborn). It generates cleaned data, summary statistics, and visualizations.

### Contents
- `titanic_eda.ipynb`: end-to-end notebook (load → clean → EDA → export)
- `data/`: generated CSV outputs
  - `titanic_raw.csv`: raw dataset exported from seaborn
  - `titanic_cleaned.csv`: cleaned dataset with engineered features
  - `group_stats_by_pclass.csv`: grouped summary stats
- `plots/`: saved PNG charts
  - `univariate.png`, `survival_groups.png`, `crosstab_*.png`, `correlation.png`

### Environment
- Python 3.10+
- Recommended packages: `pandas`, `numpy`, `seaborn`, `matplotlib`, `jupyter`, `nbconvert`

Install (pip):
```bash
pip install pandas numpy seaborn matplotlib jupyter nbconvert
```

### Run the analysis
From the project root (`task 2`):

1) Execute the notebook non-interactively (reproduces all outputs):
```bash
jupyter nbconvert --to notebook --execute --inplace "titanic_eda.ipynb" --ExecutePreprocessor.timeout=600
```

2) Or open the notebook and run cells top-to-bottom:
```bash
jupyter notebook titanic_eda.ipynb
```

Outputs will appear in:
- `data/` (CSV files)
- `plots/` (PNG charts)

### What the cleaning does
- Handles missing values for `age`, `fare`, `embarked`
- Creates `has_cabin` indicator (from `cabin` or `deck` availability)
- Converts types where appropriate
- Engineers features: `family_size`, `is_alone`, and `title`
- One-hot encodes selected categoricals (e.g., sex, embarked, title)

### What the EDA covers
- Univariate distributions for key numeric/categorical fields
- Survival rates by passenger class, sex, and `is_alone`
- Crosstabs/heatmaps for class/sex and survival relationships
- Correlation heatmap across numeric/dummy features

### Exported artifacts
- Cleaned dataset: `data/titanic_cleaned.csv`
- Grouped stats: `data/group_stats_by_pclass.csv`
- Plots: `plots/*.png`

### (Optional) Version control and PR
Initialize git, create a feature branch, and push:
```bash
git init
git checkout -b eda-titanic
git add .
git commit -m "Add Titanic EDA: cleaning, plots, and outputs"
git remote add origin https://github.com/<you>/<repo>.git
git push -u origin eda-titanic
```
Open a Pull Request on GitHub (or use GitHub CLI):
```bash
gh pr create --fill --base main --head eda-titanic
```

### Notes
- Plots are saved automatically when running the notebook.
- If `sex_Male` or some dummy columns are absent, plots gracefully skip them.


