## Linear Regression (Jupyter Notebook Template)

This repo is a small, notebook-first template you can use to **train, evaluate, and save a Linear Regression model** (scikit-learn).

### Project structure

- **`notebooks/`**: Jupyter notebooks (start here)
- **`src/`**: small reusable helpers used by notebooks
- **`data/`**: input datasets (CSV). Kept out of git by default
- **`models/`**: saved trained models (joblib). Kept out of git by default
- **`reports/`**: plots/exports. Kept out of git by default

### Quickstart

Create and activate an environment, install deps, start Jupyter:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

Open:
- **`notebooks/01_linear_regression_template.ipynb`**

### Using your own dataset (CSV)

Put your dataset at:
- `data/your_data.csv`

Then in the notebook, set:
- `CSV_PATH = "../data/your_data.csv"`
- `TARGET_COL = "your_target_column_name"`

If the CSV isn’t found, the notebook will generate a **synthetic regression dataset** so you can run end-to-end immediately.


