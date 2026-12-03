# AquaVision AI — Machine Learning Models

The current implementation uses two machine-learning models for separate tasks.

## 1. Reservoir water-level forecasting

- **Algorithm:** XGBoost regression.
- **Case study:** K.R. Sagara (KRS) Dam.
- **Target:** Next-day change in water level (in feet).
- **Forecast calculation:** Add the predicted change to the latest available water level.
- **Input features:** Current and lagged water level, inflow/outflow, net flow, rolling level averages, month, and day of year.
- Weather rainfall is not currently an input feature to this model.

## 2. Water-quality anomaly detection

- **Algorithm:** Isolation Forest from scikit-learn.
- **Training data:** A separate Khadakwasla water-quality dataset containing 23 observations.
- **Purpose:** Flag observations that differ from learned patterns.
- An anomaly flag indicates an unusual reading; it does not by itself prove contamination.

## Model artifacts used by the backend

The backend loads these artifacts from `backend/models/`:

- `water_level_model_v2.pkl`
- `water_quality_anomaly_model.pkl`
- `water_quality_scaler.pkl`

The reservoir training script is `models/water_level_forecast_v2.py`.

## Reproducibility

Keep the training scripts, preprocessing steps, feature definitions, dependency versions, and dataset source documentation together. Do not publish private, restricted, or unlicensed datasets.

## Limitations

The water-quality dataset is small, only KRS is used for the validated reservoir forecasting case study, and model outputs are academic prototype results rather than operational warnings.
