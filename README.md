# 🏠 House Price Prediction Using Machine Learning

A Machine Learning-based web application that predicts house prices based on housing and area-related features. This project trains and compares multiple regression algorithms and integrates the trained models into a Flask web application.

## 📌 Project Overview

The goal of this project is to predict house prices using different Machine Learning regression algorithms.

The application allows users to:

* Enter housing and area details
* Select a Machine Learning regression model
* Predict the estimated house price
* View and compare model evaluation results

## ✨ Features

* Trains and compares **13 regression models**
* Predicts house prices using user-provided inputs
* Interactive Flask-based web application
* Model selection through the web interface
* Model evaluation using multiple performance metrics
* Saves trained models using Pickle
* Displays model evaluation results in the web application

## 🤖 Machine Learning Models

The following regression algorithms are implemented:

1. Linear Regression
2. Huber Regression (Robust Regression)
3. Ridge Regression
4. Lasso Regression
5. Elastic Net
6. Polynomial Regression
7. SGD Regressor
8. Artificial Neural Network (ANN)
9. Random Forest Regressor
10. Support Vector Regression (SVR)
11. LightGBM Regressor
12. XGBoost Regressor
13. K-Nearest Neighbors Regressor (KNN)

## 📊 Dataset Features

The model uses the following input features:

| Feature                      | Description                             |
| ---------------------------- | --------------------------------------- |
| Avg. Area Income             | Average income of residents in the area |
| Avg. Area House Age          | Average age of houses in the area       |
| Avg. Area Number of Rooms    | Average number of rooms                 |
| Avg. Area Number of Bedrooms | Average number of bedrooms              |
| Area Population              | Population of the area                  |

### Target Variable

`Price` — The house price to be predicted.

The `Address` column is excluded from model training.

## 🛠️ Technologies Used

* Python
* Pandas
* Scikit-learn
* XGBoost
* LightGBM
* Flask
* HTML
* Bootstrap
* Pickle

## 📂 Project Structure

```text
House_Price_prediction/
│
├── app.py
├── model.py
├── USA_Housing.csv
├── model_evaluation_results.csv
│
├── LinearRegression.pkl
├── RobustRegression.pkl
├── RidgeRegression.pkl
├── LassoRegression.pkl
├── ElasticNet.pkl
├── PolynomialRegression.pkl
├── SGDRegressor.pkl
├── ANN.pkl
├── RandomForest.pkl
├── SVM.pkl
├── LGBM.pkl
├── XGBoost.pkl
├── KNN.pkl
│
└── templates/
    ├── index.html
    ├── model.html
    └── results.html
```

## ⚙️ Project Workflow

```text
USA Housing Dataset
        ↓
Data Preprocessing
        ↓
Feature and Target Selection
        ↓
Train-Test Split (80% / 20%)
        ↓
Train 13 Regression Models
        ↓
Evaluate Models
        ↓
Save Trained Models as .pkl Files
        ↓
Load Models into Flask Application
        ↓
User Enters Housing Details
        ↓
User Selects a Regression Model
        ↓
Predict House Price
        ↓
Display Prediction Result
```

## 📈 Model Evaluation Metrics

The models are evaluated using:

### Mean Squared Error (MSE)

Measures the average squared difference between actual and predicted values.

**Lower values indicate better performance.**

### Mean Absolute Error (MAE)

Measures the average absolute difference between actual and predicted prices.

**Lower values indicate better performance.**

### R² Score

Measures how well the model explains the variation in house prices.

**A value closer to 1 generally indicates better performance.**

## 🚀 How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/dhilleswar07/House_Price_prediction.git
cd House_Price_prediction
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

### 3. Activate the Virtual Environment

#### Windows

```bash
.venv\Scripts\activate
```

### 4. Install Required Libraries

```bash
pip install pandas scikit-learn flask xgboost lightgbm
```

### 5. Update the Dataset Path

In `model.py`, replace the local absolute dataset path with:

```python
data = pd.read_csv("USA_Housing.csv")
```

This makes the project portable across different computers.

### 6. Train the Models

```bash
python model.py
```

This will:

* Train all regression models
* Generate `.pkl` model files
* Create `model_evaluation_results.csv`

### 7. Run the Flask Application

```bash
python app.py
```

### 8. Open the Application

Open the local Flask address shown in the terminal, usually:

```text
http://127.0.0.1:5000
```

## 🌐 Web Application Pages

### Home Page

Users can enter housing information and select a Machine Learning model.

### Prediction Result Page

Displays:

* Selected model name
* Predicted house price

### Model Evaluation Page

Displays the performance results of all trained regression models.

## 🔮 Future Improvements

* Add feature scaling using Machine Learning pipelines
* Automatically select the best-performing model
* Improve the user interface
* Add data visualization and model comparison charts
* Format predicted prices for better readability
* Add input validation
* Deploy the application online
* Add Docker support

## 👨‍💻 Author

**Dhilleswar Jogi**

Interested in:

* Data Science
* Machine Learning
* Artificial Intelligence
* Generative AI
* Agentic AI

## ⭐ Support

If you find this project useful, consider giving the repository a ⭐.

Contributions, suggestions, and feedback are welcome.
