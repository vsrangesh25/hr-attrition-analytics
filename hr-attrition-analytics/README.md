# HR Attrition Analytics

End-to-end analysis (and optional modeling) of employee attrition using the IBM HR Analytics dataset. This repo contains the original notebook you shared, a cleaned project structure, and everything needed to reproduce the work.

## Dataset

- File: `data/WA_Fn-UseC_-HR-Employee-Attrition.csv`
- Rows: 1470
- Columns: 35
- Likely target column: `Attrition`

> Source: Public IBM HR Analytics employee attrition dataset (commonly used for classification/EDA demos).

## Project Structure

```
hr-attrition-analytics/
├─ data/
│  └─ WA_Fn-UseC_-HR-Employee-Attrition.csv
├─ notebooks/
│  └─ HR_ANALYTICS.ipynb
├─ src/
├─ models/
├─ reports/
├─ requirements.txt
├─ LICENSE
└─ .gitignore
```

- **notebooks/** – your exploratory and modeling notebook(s).
- **data/** – raw dataset (avoid committing very large or private data in real projects).
- **src/** – put any reusable Python modules (feature engineering, training scripts) here.
- **models/** – trained model artifacts (ignored by git by default).
- **reports/** – figures/outputs for presentations.

## Quickstart

1. **Clone** or download this repo locally.
2. **Create a virtual environment** (recommended):
   ```bash
   # Windows (PowerShell)
   python -m venv .venv
   .venv\Scripts\activate
   # macOS/Linux
   python3 -m venv .venv
   source .venv/bin/activate
   ```
3. **Install dependencies**:
   ```bash
   pip install --upgrade pip
   pip install -r requirements.txt
   ```
4. **Open the notebook**:
   ```bash
   jupyter notebook notebooks/HR_ANALYTICS.ipynb
   ```

## Reproduce the Analysis

- Review data loading/EDA in `notebooks/HR_ANALYTICS.ipynb`.
- Add/adjust feature engineering and model training as needed (e.g., Logistic Regression, RandomForest, XGBoost).
- Track metrics such as accuracy, ROC-AUC, precision/recall, F1, and confusion matrix.

## Next Steps (Suggestions)

- Move reusable code (preprocessing, training, evaluation) into `src/`.
- Add a `train.py` to run end-to-end training from the command line.
- Save trained models under `models/` and log metrics/artifacts.
- Create a simple dashboard (Streamlit/Gradio) for predictions.
- Add unit tests and CI workflow (e.g., GitHub Actions) for basic checks.

## License

MIT — see `LICENSE` for details.

## Acknowledgments

- IBM HR Analytics Employee Attrition & Performance dataset.
