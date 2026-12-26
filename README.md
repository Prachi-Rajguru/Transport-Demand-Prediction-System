# 🚌 Intercity Transport Demand Prediction

An end-to-end machine learning pipeline and interactive web dashboard that forecasts intercity seat demand, expected occupancy, and optimal fleet allocation based on route, vehicle type, and departure schedule.

## Key Features
- **Cyclical Time Encoding:** Uses sine/cosine transformations for departure hours and days of the week to capture periodic rush-hour and weekend patterns.
- **Leak-Free ML Pipeline:** Chronological 80/20 train-test split with `ColumnTransformer` (`StandardScaler` + `OneHotEncoder`) bundled with a tuned **LightGBM** regressor.
- **Operations Dashboard:** Built with Gradio to provide real-time seat predictions, fleet sizing recommendations (Surge / Moderate / Low), and a 24-hour route demand curve.

## Project Structure
```text
Transport-Demand-Prediction/
├── models/
│   └── best_tdp_model.joblib
├── notebooks/
│   └── transport_demand_prediction.ipynb
├── app.py
├── requirements.txt
└── README.md

Images of Working Gradio dashboard
<img width="1920" height="1080" alt="Screenshot 2026-12-26 224313" src="https://github.com/user-attachments/assets/602aa19d-02d7-4d78-b6c6-4bf13c0918dd" />
<img width="1920" height="1080" alt="Screenshot 2026-12-26 223704" src="https://github.com/user-attachments/assets/0c1bdbde-6ab9-40ae-8ef7-8467d82ee507" />

