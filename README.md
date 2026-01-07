# Spam Email Classification System

Production-ready machine learning pipeline to classify emails as **Spam** or **Ham** with a Streamlit dashboard for quick testing and batch scoring.

## What You Get
- **End-to-end pipeline**: data ingestion, cleaning, vectorization, model training, and prediction.
- **Multiple algorithms**: SVM, Logistic Regression, Decision Tree, Random Forest (auto-selects the best performer).
- **Interactive UI**: Streamlit app for single email checks and `.mbox` batch uploads.
- **Artifacts & logging**: trained models/vectorizers in `outputs/`, run logs in `logs/`.

## Tech Stack
- Python 3.10+
- Streamlit, scikit-learn, pandas, NumPy, BeautifulSoup4
- Dependency management: `uv` (recommended) or `pip`

## Project Structure
```
├── app.py                  # Streamlit UI entrypoint
├── main.py                 # (Optional) CLI entrypoint
├── requirements.txt        # Dependencies
├── src/
│   ├── components/         # Ingestion, transformation modules
│   ├── pipeline/           # Training and prediction pipelines
│   ├── config/             # Config dataclasses and defaults
│   └── utils/              # Logging, helpers
├── data/                   # Input datasets
├── outputs/                # Trained models & vectorizers
└── logs/                   # Execution logs
```

## Quick Start
### 1) Setup
```bash
git clone <repository_url>
cd Spam-Email-Detection
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 2) Launch the UI
```bash
streamlit run app.py
```
- **Single Email**: paste email text → get Spam/Ham + confidence.
- **Batch Upload**: upload `.mbox` → download CSV with predictions.

### 3) Retrain (optional)
```bash
# Place dataset at: data/dataset/dataset.csv
python -m src.pipeline.training_pipeline
```
Artifacts land in `outputs/` (model + vectorizer). Update paths in `src/config/config.py` if you relocate them.

## Configuration
Tune `src/config/config.py` for:
- Model hyperparameters / grid search ranges
- Train/validation split and CV folds
- Input/output locations for data and artifacts

## How It Works (high level)
1. **Ingestion**: load raw emails (CSV/mbox) → normalize text fields.
2. **Preprocessing**: clean HTML, tokenize, and vectorize.
3. **Training**: evaluate supported models with cross-validation; pick the best.
4. **Inference**: apply saved model/vectorizer to new text (UI or batch).

## Notes & Tips
- Use `.mbox` for bulk email archives; CSV is fine for tabular text.
- Keep `outputs/` versioned if you retrain frequently.
- For offline usage, pre-download NLTK/BS4 dependencies if added later.

## Contributing
1. Fork and create a feature branch.
2. Add tests/notes for new behaviors.
3. Submit a PR describing changes and verification steps.

## License
MIT License. See `LICENSE`.
