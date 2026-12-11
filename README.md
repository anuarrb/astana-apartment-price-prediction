# Astana Apartment Price Prediction

## Project Overview

This project focuses on analyzing apartment listings in Astana, Kazakhstan, and building machine learning models to predict apartment prices.

The goal is to understand which features influence apartment prices and develop models that can estimate prices based on apartment characteristics.

## Dataset

The dataset contains approximately 18,388 apartment listings and 27 columns.

It includes information such as:
- Number of rooms
- Total apartment area
- Kitchen area
- Floor and total number of floors
- Year of construction
- Building type
- District
- Apartment condition
- Apartment price in KZT

## Technologies and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

### 1. Data Cleaning
- Loaded the apartment listings dataset.
- Checked missing values and duplicate records.
- Prepared the data for analysis.

### 2. Exploratory Data Analysis (EDA)
- Analyzed numerical and categorical features.
- Explored relationships between apartment characteristics and prices.
- Created visualizations to understand the data.

### 3. Data Preprocessing
- Separated features (X) and target variable (y).
- Split the dataset into training and testing sets.
- Handled missing numerical and categorical values.
- Applied StandardScaler to numerical features.
- Applied OneHotEncoder to categorical features.

### 4. Model Training

Two regression algorithms are being explored:

- Linear Regression
- Random Forest Regressor

### 5. Hyperparameter Tuning

Used GridSearchCV to find suitable Random Forest parameters:

- `n_estimators`
- `min_samples_split`
- `max_depth`

### 6. Model Evaluation

Evaluated model performance using:
- R² Score
- Negative Mean Squared Error (during cross-validation)

## Project Structure

```text
astana-apartment-price-prediction/
│
├── data/
│   └── listings.csv
│
├── notebooks/
│   └── apartment_price_prediction.ipynb
│
├── README.md
└── requirements.txt
```

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/astana-apartment-price-prediction.git
```

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

## Project Status

In Progress

The project is currently focused on data preprocessing, model training, and hyperparameter tuning.

## Author

Created as a personal machine learning and data analysis project.