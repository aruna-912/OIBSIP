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

## Algorithm
**Linear Regression** is used to learn a relationship between the selected property features and the numerical target, `SalePrice`.

The notebook splits the data into 80% training data and 20% testing data, using `random_state=42`.

## Notebook Workflow
1. Import the required libraries.
2. Load and inspect `house_prices_practice.csv`.
3. Check dataset structure, missing values, and duplicates.
4. Explore sale-price distribution.
5. Visualize relationships between sale price and selected property features.
6. Set `X` to the input features after dropping `Id` and `SalePrice`.
7. Set `y` to `SalePrice`.
8. Split the data into training and testing sets.
9. Train the Linear Regression model.
10. Generate predictions for the test data.
11. Evaluate performance using MAE, MSE, RMSE, and R².
12. Plot actual versus predicted prices and residuals.
13. Compare actual and predicted values.
14. Examine model coefficients.
15. Predict the price of a sample house.

## Evaluation Metrics
- **MAE (Mean Absolute Error):** Average absolute difference between actual and predicted prices.
- **MSE (Mean Squared Error):** Average squared prediction error.
- **RMSE (Root Mean Squared Error):** Square root of MSE, expressed in the target's units.
- **R² Score:** Indicates how much of the variation in sale price is explained by the model.

## How to Run
1. Install Python and Jupyter Notebook.
2. Install the required packages:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```

3. Keep `Oasis_Infobyte_Task2_House_Price_Prediction.ipynb` and `house_prices_practice.csv` in the same directory.
4. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `Oasis_Infobyte_Task2_House_Price_Prediction.ipynb` and run the cells from top to bottom.

## Outputs
The notebook generates exploratory plots, model predictions, MAE/MSE/RMSE/R² evaluation values, actual-versus-predicted and residual plots, a comparison table, coefficient analysis, and a sample-house price prediction.

## Notes
- This is a regression project because `SalePrice` is a continuous numerical target.
- The sample-house prediction requires the input columns and order to match the model's training features. If the dataset contains additional features beyond those shown in the sample input, construct the sample row with all required columns before calling `model.predict()`.
- Run notebook cells in order so that the trained model and required variables are available.
