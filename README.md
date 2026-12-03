# AquaVision AI

**A Software-Based Predictive Water Management and Decision-Support Platform**

AquaVision AI is a software-only project that combines historical reservoir data, machine learning, a separate water-quality anomaly detector, weather information, and an interactive dashboard to support water-resource monitoring and planning.

## Project information

- **Project:** B.Tech Computer Science mini project
- **Team:** Uday Kale, Jenn Ryan, Abhinu Krishnan
- **Validated reservoir forecasting case study:** K.R. Sagara (KRS) Dam
- **Frontend:** React, TypeScript, Vite
- **Backend:** Python, FastAPI
- **Machine learning:** XGBoost and scikit-learn Isolation Forest
- **Weather source:** Open-Meteo API

## Team members

| Name | University ID |
|---|---|
| Uday Kale | 20231CSE0221 |
| Jenn Ryan | 20231CSE0239 |
| Abhinu Krishnan | 20231CSE014 |

## Main features

- Next-day reservoir water-level change forecasting for the KRS case study using XGBoost.
- Water-quality anomaly detection using Isolation Forest.
- Weather forecast information retrieved separately from Open-Meteo.
- Dashboard views for reservoir forecasts, weather, risk analytics, water quality, and what-if scenarios.
- A predefined, project-data-based explanation assistant in the dashboard.

## How the system works

1. Historical reservoir and separate water-quality datasets are prepared for model use.
2. The XGBoost model estimates the next-day change in reservoir water level.
3. The Isolation Forest model flags unusual water-quality observations.
4. FastAPI exposes prediction and dashboard endpoints.
5. The React frontend calls the backend and presents the results.

## Important scope and limitations

- The KRS dataset contains approximately 13,408 daily records from 1990 to 24 September 2026. The model's latest reservoir observation is historical; it must not be interpreted as a live sensor reading.
- The water-quality anomaly model was trained using a separate Khadakwasla dataset with 23 observations. These measurements are not KRS measurements.
- Weather information is obtained separately from Open-Meteo; rainfall is not an input feature in the current XGBoost model.
- Hemavathy, Kabini, Harangi, and Bhadra are demonstration options using predefined prototype data, not independently trained/live forecasts.
- The risk category is a rule-based prototype indicator, not an official dam-safety warning.
- The explanation assistant uses predefined explanations. It does not calculate SHAP values or call an external large language model.
- The project does not currently use physical IoT sensors.

## Run locally

### Backend

From the repository root, create and activate a Python virtual environment, install the dependencies, then run:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m uvicorn backend.main:app --reload
```

The backend health endpoint is available at `http://127.0.0.1:8000/health`.

### Frontend

In a second terminal:

```powershell
cd frontend
npm install
npm run dev
```

Open the local URL printed by Vite (usually `http://localhost:5173`).

## Repository structure

- `frontend/` — React + TypeScript + Vite application
- `backend/` — FastAPI application and backend services
- `models/` — model training scripts and model documentation
- `datasets/` — dataset documentation and approved project data
- `docs/` — architecture and project documentation

Final presentation, project report, and research paper will be added under `docs/` after they are finalized.

## Disclaimer

AquaVision AI is an academic prototype and decision-support demonstration. It is not a certified hydrological forecasting service, water-quality laboratory, or official dam-warning system.
