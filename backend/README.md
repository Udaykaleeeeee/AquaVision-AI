# AquaVision AI — Backend

The backend uses **Python and FastAPI** to expose the project's machine-learning predictions and dashboard data to the React frontend.

## Main endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Backend health check |
| POST | `/predict-anomaly` | Detect unusual water-quality observations |
| GET | `/reservoir-forecast` | Return the KRS next-day water-level forecast |
| GET | `/weather-forecast` | Retrieve weather forecast information |
| GET | `/dashboard-summary` | Combine reservoir and weather summary data |

## Run locally

Run from the repository root:

```powershell
python -m uvicorn backend.main:app --reload
```

The API is normally available at `http://127.0.0.1:8000`. The interactive API documentation is normally at `http://127.0.0.1:8000/docs`.

Install dependencies using the root `requirements.txt`.

## Model and data notes

- Reservoir forecasting uses the XGBoost model and the KRS historical reservoir dataset.
- Water-quality anomaly detection uses an Isolation Forest model and its fitted scaler.
- Weather information is fetched separately from Open-Meteo.
- The risk indicator is rule-based and intended only for prototype decision support.

This project does not currently receive physical IoT sensor readings and is not an official dam-warning service.
