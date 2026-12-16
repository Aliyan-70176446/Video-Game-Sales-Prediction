# Video Game Global Sales Prediction

A lightweight machine-learning regression application that estimates historical global video-game sales (in millions of units) from platform, release year, genre, and publisher.

## Team
- Syed Rayyan Gilani — SAP ID: 70176570 — BSAI-5A
- Aliyan Tanveer Baig — SAP ID: 70176446 — BSAI-5A

## Project contents
- `data/vgsales.csv` — supplied dataset (add this file before training; see note below).
- `notebooks/Video_Game_Sales_Prediction_Original.ipynb` — original analysis notebook (not included in this GitHub push).
- `backend/train_model.py` — preprocessing, model training and evaluation.
- `backend/app.py` — FastAPI prediction backend.
- `frontend/` — responsive HTML, CSS and JavaScript interface.
- `models/metrics.json` — held-out evaluation metrics.
- `requirements.txt` — Python dependencies.

## Modelling scope
This is a regression project, not customer-churn classification. The target is `Global_Sales` (millions of units). Inputs are `Platform`, `Year`, `Genre`, and `Publisher`. `Rank` and regional sales are excluded to avoid target leakage. The game title is not a predictor.

The dataset has 16,598 rows and 11 columns. Missing years and publishers are imputed in the fitted preprocessing pipeline. The target is log-transformed for training and converted back to millions for prediction. Models compared include Ridge Regression, Random Forest, Extra Trees and a median baseline.

## Evaluation
Random Forest was selected. Held-out test results: MAE 0.4741, RMSE 1.9755 and R² 0.0711. This R² is low; the four metadata features explain only a limited portion of sales variation. These results do not guarantee performance on future game releases.

## Setup on Windows
1. Put `vgsales.csv` in the `data/` folder.
2. Run:

```bat
py -m venv .venv
.venv\\Scripts\\activate
py -m pip install -r requirements.txt
py backend\\train_model.py
py -m uvicorn backend.app:app --host 127.0.0.1 --port 8000
```

3. Open http://127.0.0.1:8000.

You can also run `run_app.bat` from the project folder.

## API
- `GET /api/health`
- `GET /api/options`
- `GET /api/metrics`
- `POST /api/predict`
- `POST /api/predict-batch` (up to 100 records)

Example request: `{"platform":"Wii","year":2010,"genre":"Sports","publisher":"Nintendo"}`

## Dataset and model assets
The ZIP supplied for this task contains the CSV dataset and a trained Joblib model. The GitHub upload currently includes the source code and metrics; the CSV, trained model, notebook and proposal PDF are not yet committed. Add `data/vgsales.csv` from the supplied ZIP, then run the training command to regenerate `models/sales_model.joblib`.

## Limitations
The model does not include marketing spend, review scores, franchise popularity, pricing or competition data. It is an academic demonstration, not a dependable commercial forecasting system. A regression task should be evaluated with MAE, RMSE and R², not classification accuracy.