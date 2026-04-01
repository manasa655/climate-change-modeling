# 🌍 Climate Change Prediction using Machine Learning

## 🚀 Overview

This project analyzes historical climate data to understand trends and predict future temperature changes using machine learning models.

## 🎯 Problem Statement

Climate change is causing a steady increase in global temperatures and environmental instability.
The goal of this project is to model past climate data and predict future temperature trends based on key factors like CO2 levels and time.

## 📊 Dataset

* Historical climate dataset (temperature, CO2 levels, year, etc.)
* Data was cleaned and preprocessed before modeling

## ⚙️ Models Used

* Linear Regression
* Random Forest
* XGBoost

## 📈 Results

* Best Model:Random Forest
* MAE: 0.63
* R² Score: 0.9988
* RMSE: 1.61

## Model Comparison
* Linear Regression performed poorly (R² = -263), indicating it could not capture the relationship in data
* Random Forest performed significantly better due to its ability to model non-linear patterns

## 🔍 Key Insights

* Temperature shows a consistent upward trend over years
* CO2 levels have a strong positive correlation with temperature
* Model predicts continued increase in global temperature

## 🛠️ Tech Stack

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib / Seaborn

## ▶️ How to Run

pip install -r requirements.txt
python your_script_name.py

## 📁 Project Structure

* data/ → dataset
* src/ → code
* models/ → trained models (if any)

## 📸 Visualizations

<img width="830" height="328" alt="image" src="https://github.com/user-attachments/assets/45ff08c3-cb27-4306-903e-a66aa808be8b" />

