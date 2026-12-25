# Car-Price-Prediction-ML
## Car Price Prediction using Machine Learning

## Project Overview
This project focuses on predicting used car prices using Machine Learning regression models.

The project compares two models:
- K-Nearest Neighbors (KNN) Regression
- Linear Regression

The goal is to evaluate both models and identify which performs better on the test dataset.

## Dataset
The dataset contains 6,010 records and 13 columns describing used cars.

Features include:
- Location
- Kilometers Driven
- Fuel Type
- Transmission
- Owner Type
- Engine
- Power
- Seats
- Brand
- Model
- Age
- Mileage

**Target Variable:** `Price`

## Data Preprocessing
The following preprocessing steps were implemented using Scikit-learn:

- Removed duplicate records.
- Split the dataset into training (80%) and testing (20%) sets.
- Used `SimpleImputer` with mean strategy for numerical missing values.
- Used `SimpleImputer` with most frequent strategy for categorical missing values.
- Applied `StandardScaler` to numerical features.
- Applied `OneHotEncoder` to categorical features.
- Combined preprocessing steps using `Pipeline` and `ColumnTransformer`.

## Machine Learning Models
Two regression models were trained:

1. K-Nearest Neighbors (KNN) Regression with 5 neighbors.
2. Linear Regression.

## Model Evaluation
Models were evaluated using:
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- R² Score

### Results

| Model | MAE | MSE | R² Score |
|---|---:|---:|---:|
| KNN Regression | 1.7228 | 17.1654 | 0.8629 |
| Linear Regression | 2.5759 | 23.5085 | 0.8122 |

**Best Performing Model:** KNN Regression, based on its higher R² Score and lower MAE and MSE.

## Technologies & Libraries
- Python
- Pandas
- NumPy
- Scikit-learn
- Google Colab

## Project Structure
```text
Car-Price-Prediction-ML/
│
├── Car_Price_Prediction.ipynb
└── README.md
```

## How to Run
1. Download or clone this repository.
2. Open the notebook using Google Colab or Jupyter Notebook.
3. Upload the dataset file named `cleaned_data.csv` to the notebook environment.
4. Run the notebook cells in order.

**Note:** The dataset is not included in this repository. You need to provide `cleaned_data.csv` before running the notebook.

## Author
Ibrahim Youssef

[GitHub Profile](https://github.com/ibrahimyoussef-dev)
