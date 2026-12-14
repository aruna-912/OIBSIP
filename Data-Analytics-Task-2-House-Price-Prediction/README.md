# House Price Prediction Using Linear Regression

## Project Overview
This project develops a supervised machine learning regression model to estimate house sale prices using property-related features. It uses the `house_prices_practice.csv` dataset and the Linear Regression algorithm.

## Objectives
- Load and inspect the house price dataset.
- Explore the distribution of house sale prices.
- Study the relationship between selected property features and sale price.
- Prepare input features and the target variable.
- Train a Linear Regression model.
- Predict house sale prices.
- Evaluate model performance using regression metrics.
- Examine prediction errors and model coefficients.

## Dataset
- **File required:** `house_prices_practice.csv`
- The notebook loads the file using `pd.read_csv("house_prices_practice.csv")`.
- **Target variable:** `SalePrice`
- **Excluded identifier:** `Id`
- **Input features:** All remaining columns after dropping `Id` and `SalePrice`.

The notebook specifically visualizes `SalePrice` against `GrLivArea`, `OverallQual`, and `GarageCars`. It also demonstrates a prediction for a sample house using features such as `OverallQual`, `GrLivArea`, `GarageCars`, `TotalBsmtSF`, `YearBuilt`, `FullBath`, `BedroomAbvGr`, and `LotArea`.

Place `house_prices_practice.csv` in the same folder as the notebook, or update the CSV path in the loading cell.

## Technologies and Libraries
- Python
- Jupyter Notebook
- pandas and NumPy
- Matplotlib and Seaborn
- scikit-learn
