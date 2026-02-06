# Fake News Detector (Flask + ML)

A small Flask web app that predicts whether a news headline is fake or real using a pre‑trained TF‑IDF + Logistic Regression model. It also fetches related articles from NewsAPI and GDELT for quick context.

## What’s in this repo
- `app.py` Flask app that loads `best_model.pkl` + `vectorizer.pkl` and serves the UI
- `templates/index.html` single‑page UI (headline input + prediction + related links)
- `train_model.py` training script to rebuild the model and vectorizer
- `train.csv`, `Fake.csv`, `True.csv` training datasets
- `best_model.pkl`, `vectorizer.pkl` saved model artifacts

## How it works
1. A headline is submitted via the form at `/`.
2. The app vectorizes the input using the saved TF‑IDF vectorizer.
3. The model predicts `1` for Fake and `0` for Real.
4. The app fetches related articles from:
   - NewsAPI (`/v2/everything`)
   - GDELT (`/api/v2/doc/doc`)
5. The UI displays the prediction and up to 5 deduplicated related links.

## Requirements
Python 3.9+ recommended.

Key Python packages:
- `flask`
- `requests`
- `joblib`
- `scikit-learn`
- `pandas` (training)
- `nltk` (training)

If you plan to train the model, you’ll also need NLTK stopwords:
```powershell
python - << 'PY'
import nltk
nltk.download('stopwords')
PY
```

## Setup
1. Create and activate a virtual environment (recommended).
2. Install dependencies.

Example:
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install flask requests joblib scikit-learn pandas nltk
```

## Run the app
```powershell
python app.py
```

Then open `http://127.0.0.1:5000` in your browser.

## Train / rebuild the model
Training uses `train.csv`, `Fake.csv`, and `True.csv` and writes `best_model.pkl` + `vectorizer.pkl`.

```powershell
python train_model.py
```

Notes:
- The script uses `GridSearchCV` over Logistic Regression hyperparameters.
- It concatenates datasets, stems text, and trains on headline text.

## Configuration
`app.py` contains a hard‑coded NewsAPI key:
```python
NEWS_API_KEY = '...'
```
If you’re using this for anything beyond local demos, move that key to an environment variable (for example `NEWS_API_KEY`) and read it in at runtime.

## API behavior
- NewsAPI: uses the first five words of the input text to form a query.
- GDELT: same query, `mode=artlist`, `maxrecords=5`.
- Results are deduplicated by article title.

## Project structure
```
.
├── app.py
├── train_model.py
├── templates/
│   └── index.html
├── train.csv
├── Fake.csv
├── True.csv
├── best_model.pkl
└── vectorizer.pkl
```

## Caveats
- The classifier is only as good as its training data and preprocessing.
- NewsAPI requires a valid key and may enforce rate limits.
- GDELT can be noisy for very short or ambiguous queries.

## Next steps (optional)
- Add a `requirements.txt`.
- Move API keys to environment variables.
- Add a `/health` endpoint and basic tests.
