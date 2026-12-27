# Personal Inflation Pressure Predictor (PIPP)

Estimate a household's exposure to price changes from income, expenses and savings opportunities. The dashboard compares the submitted budget with a savings scenario and shows which features contributed to the estimate.

[Hosted demo](https://personal-inflation-pressure-predictor.onrender.com/ui/)

## Run locally

```sh
git clone https://github.com/tx-zendr/Personal-Inflation-Pressure-Predictor-PIPP-.git
cd Personal-Inflation-Pressure-Predictor-PIPP-/backend
python -m venv venv
```

Activate the environment with `venv\Scripts\Activate.ps1` in PowerShell or `source venv/bin/activate` on macOS or Linux. Then run the following commands.

```sh
python -m pip install -r requirements.txt
python -m uvicorn main:app --host 127.0.0.1 --port 8000
```

Open [the dashboard](http://127.0.0.1:8000/ui/). Check [model health](http://127.0.0.1:8000/health) and use [the API docs](http://127.0.0.1:8000/docs) to try `POST /predict`.

The dashboard uses the same server for the UI and API. If the API is unreachable, the browser can show a heuristic estimate. Confirm that the API is online when comparing model predictions.

## How to interpret the output

Enter income and expenses in rupees for the same period. The backend converts expenses to shares of income, runs the saved XGBoost pipeline and uses SHAP to attribute contributions. The [training notebook](backend/main_ppp.ipynb) documents the model. The [API](backend/main.py) loads `backend/model.joblib` on startup.

The model uses synthetic data. Treat the results as a budget simulation, not an official inflation measure or a personal financial forecast.
