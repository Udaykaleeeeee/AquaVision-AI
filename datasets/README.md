# AquaVision AI — Dataset Documentation

The project uses separate datasets for reservoir forecasting and water-quality anomaly detection. They must not be described as if they came from the same reservoir.

## KRS reservoir dataset

- **Case study:** K.R. Sagara (KRS) Dam.
- **Coverage:** Approximately 13,408 daily records, 1990 to 24 September 2026.
- **Use:** Historical reservoir-level, inflow, and outflow information for next-day water-level-change forecasting.
- **Latest observation in the current integrated model:** 24 September 2026.

## Khadakwasla water-quality dataset

- **Coverage:** 23 observations.
- **Use:** Training and demonstration of the Isolation Forest anomaly detector.
- **Important:** These water-quality observations are a separate dataset and are not KRS water-quality measurements.

## Weather information

Weather forecast information is retrieved separately from the Open-Meteo API for the KRS location. It is not part of the reservoir model's current training feature set.

## Data handling and attribution

Before publishing dataset files, verify the source, license, redistribution permission, and any attribution requirements. If a dataset cannot be redistributed, publish its source citation, access instructions, schema, and preprocessing notes instead of the raw data.

Do not upload credentials, private data, or files that you are not permitted to redistribute.
