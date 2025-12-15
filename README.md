# House_Price_Prediction
Built an end-to-end house price prediction system using LightGBM with automated preprocessing and a Streamlit web app for real-time price estimation.

🚀 Features
📊 Structured data preprocessing with pipelines
⚙️ Automatic scaling & categorical encoding
🌲 LightGBM regression model
📉 RMSLE evaluation metric
💾 Saved ML pipeline for reuse
🖥️ Interactive Streamlit web interface
💰 Real-time house price prediction
🧠 Robust handling of unseen categorical values

🛠️ Tech Stack
Python
Pandas / NumPy
Scikit-learn
LightGBM
Joblib
Streamlit

📁 Project Structure
house-price-prediction/
│
├── House Price India.csv
├── train_model.py
├── app.py
├── house_price_pipeline.pkl
├── requirements.txt
└── README.md

📊 Dataset Overview
Target Variable: Price
Feature Types:
Numerical features (bedrooms, area, floors, year, distance, etc.)
Categorical features (waterfront presence, postal code)

Example Features Used
number of bedrooms
number of bathrooms
living area
lot area
number of floors
number of views
condition of the house
grade of the house
Built Year
Renovation Year
Distance from the airport
waterfront present
Postal Code

⚙️ Data Preprocessing Pipeline
Numerical Features
StandardScaler
Categorical Features
OneHotEncoder (handle_unknown='ignore')
ColumnTransformer
Scikit-learn Pipeline for full automation

🧠 Model Details
Algorithm: LightGBM Regressor
Objective: Regression
Random State: 42

Evaluation Metric: RMSLE (Root Mean Squared Log Error)

🖥️ Streamlit Web App
Features
User-friendly input form
Real-time prediction
Currency-formatted output
Robust backend ML pipeline

UI Inputs Include:
Bedrooms & bathrooms
Living & lot area
House condition & grade
Distance from airport
Waterfront availability
Postal code

🖥️ Streamlit Web App
Features
User-friendly input form
Real-time prediction
Currency-formatted output
Robust backend ML pipeline

UI Inputs Include:
Bedrooms & bathrooms
Living & lot area
House condition & grade
Distance from airport
Waterfront availability
Postal code

🔮 Future Enhancements:
📊 Feature importance visualization
📈 Model comparison (XGBoost, CatBoost)
🗺️ Location-based price heatmaps
☁️ Cloud deployment (AWS / Azure)
🔍 Hyperparameter tuning
📉 Confidence intervals for predictions
