<h1 align="center">🚗 Used Car Price Prediction</h1>
<p align="center">
  The <b>Used Car Price Prediction System</b> is a machine learning web app built using <b>Streamlit</b> that predicts the selling price of a used car based on factors such as brand, model, year, mileage, fuel type, and transmission.<br>
  It helps buyers and sellers make informed, data-driven decisions in the automotive resale market.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.9-blue?logo=python">
  <img src="https://img.shields.io/badge/Streamlit-Web%20App-red?logo=streamlit">
  <img src="https://img.shields.io/badge/Scikit--Learn-ML%20Model-orange?logo=scikitlearn">
  <img src="https://img.shields.io/badge/Pandas-Data%20Processing-yellow?logo=pandas">
</p>

---

## ⚙️ Features

- 🧹 **Data Preprocessing:** Cleans dataset, handles missing values, and encodes categorical data.  
- 🤖 **Model Training:** Uses regression algorithms such as Linear Regression, Random Forest, and Decision Tree.  
- 📈 **Model Evaluation:** Measures accuracy using R² score, MSE, and MAE.  
- 🎨 **Interactive Streamlit UI:** Allows users to input car attributes and instantly get predicted prices.  
- 📊 **Data Visualization:** Displays EDA insights like price distribution and feature impact.  

---

## 🧠 Tech Stack

- **Language:** Python  
- **Framework:** Streamlit  
- **Libraries:** Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn  
- **Dataset Source:** Kaggle / Custom dataset  

---

## 🚀 How It Works

1. The dataset is imported, cleaned, and preprocessed.  
2. ML models are trained and evaluated using regression techniques.  
3. The best-performing model is saved using `pickle`.  
4. The Streamlit app loads the model and predicts prices based on user inputs.  
5. The web interface displays the estimated car price instantly.  

---
