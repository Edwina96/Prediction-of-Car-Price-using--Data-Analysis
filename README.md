# 🚗 Car Price Prediction using Data Analysis

Predicting the market value of used cars by leveraging Exploratory Data Analysis (EDA) and Machine Learning techniques.

## 📋 Project Overview
This project focuses on analyzing automotive datasets (like [CarDekho](https://github.com/sumit0072/Car-Price-Prediction-Project)) to identify key factors that influence vehicle pricing. By building a predictive model, we aim to provide accurate price estimates to assist buyers and sellers in making informed decisions.

## 🛠️ Tech Stack
*   **Language**: Python
*   **Libraries**: 
    *   **Data Manipulation**: Pandas, NumPy
    *   **Visualization**: Matplotlib, Seaborn, Plotly
    *   **Machine Learning**: Scikit-Learn (Linear Regression, Random Forest, XGBoost)
*   **Deployment**: Streamlit or Flask (optional)

## 📊 Dataset Description
The model is trained on features including:
*   **Car Name/Brand**: Manufacturer and model.
*   **Year**: Manufacturing year (Age of the car).
*   **Kilometers Driven**: Total distance traveled.
*   **Fuel Type**: Petrol, Diesel, CNG, LPG, or Electric.
*   **Transmission**: Manual or Automatic.
*   **Owner Type**: Number of previous owners.
*   **Present Price**: Original ex-showroom price.

## 🚀 Workflow
1.  **Data Cleaning**: Handling missing values, removing duplicates, and standardizing categorical labels.
2.  **Exploratory Data Analysis (EDA)**: Visualizing correlations, such as how mileage affects price or which brands hold value best.
3.  **Feature Engineering**: Converting categorical data into numerical formats and creating new features like 'Age of Car'.
4.  **Model Building**: Training various regression models like **Random Forest Regressor** and **Linear Regression**.
5.  **Evaluation**: Measuring performance using metrics like **R-squared (R²)** and **Mean Absolute Error (MAE)**.


## 📈 Key Insights
*   **Age Factor**: Newer cars have a significantly higher selling price compared to older models.
*   **Mileage Impact**: A negative correlation exists between kilometers driven and market value.
*   **Fuel Type**: Diesel variants often command higher resale prices in specific markets
