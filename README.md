# LayoffLens

LayoffLens is an Artificial Neural Network (ANN)–focused analysis project exploring the **“Structural Shift” of 2025–2026**. Using a curated layoffs dataset enriched with context like **industry/sector**, **AI involvement**, and **workforce impact**, the project aims to study which roles may be at higher risk of displacement and which “boom roles” may emerge next.

This repository currently contains:
- A Jupyter notebook with the exploratory workflow: `layofflens.ipynb`
- The dataset used in the notebook: `tech_layoffs_2026_tracker.csv`

---

## What’s inside

### Notebook: `layofflens.ipynb`
The notebook currently:
- Loads and previews the dataset (`df.head()`, `df.tail()`)
- Checks for missing values (`df.isnull().sum()`)
- Inspects columns (`df.columns`)
- Demonstrates an initial feature-dropping step (example “useless features” list)

### Dataset: `tech_layoffs_2026_tracker.csv`
The dataset includes structured fields such as:
- Layoff event details: `company`, `layoff_date`, `jobs_cut`, `pct_workforce_cut`
- Company + context: `sector`, `country`, `hq_city`, `company_revenue_2025_bn`, `pre_layoff_headcount`
- AI + narrative signals: `ai_cited`, `reason_stated`, `roles_most_affected`, `replacement_roles`, `ceo_quote`
- Market reaction: `stock_change_day_pct`, `stock_reaction`
- Aggregations / labels: `month`, `quarter`, `region`, `layoff_size_category`
- Metadata: `verified_source`, `data_as_of`

---

## Getting started

### 1) Clone the repo
```bash
git clone https://github.com/25shivansh/LayoffLens.git
cd LayoffLens
```

### 2) Create an environment (recommended)
Using conda:
```bash
conda create -n layofflens python=3.11 -y
conda activate layofflens
```

Or using venv:
```bash
python -m venv .venv
# macOS/Linux
source .venv/bin/activate
# Windows (PowerShell)
.venv\Scripts\Activate.ps1
```

### 3) Install dependencies
The notebook imports:
- numpy
- pandas
- seaborn
- torch (PyTorch)

Install quickly with:
```bash
pip install numpy pandas seaborn torch jupyter
```

### 4) Run the notebook
```bash
jupyter notebook
```
Open `layofflens.ipynb`.

---

## Project goals (roadmap ideas)
If you continue building this into a full ANN prediction project, good next steps would be:
- Proper preprocessing pipeline (encoding categoricals, scaling numerics, train/test split)
- Define a prediction target (examples: `layoff_size_category`, `pct_workforce_cut` bucket, `ai_cited`, etc.)
- Baseline models + ANN model in PyTorch
- Evaluation metrics (accuracy/F1 for classification; MAE/RMSE for regression)
- Visualizations and a clear “insights” section (risk roles vs boom roles)

---

## Notes / data disclaimer
This project is for analysis and educational purposes. Layoff and AI-related fields may be based on reported sources and should be interpreted with appropriate caution.

---

## License
No license file is currently included. If you want this to be open-source, consider adding a license (MIT, Apache-2.0, etc.).
