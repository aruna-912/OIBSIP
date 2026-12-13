# Wine Quality Prediction

## Project Overview
This project uses machine learning classification to predict wine quality categories from physicochemical measurements in the WineQT dataset. The original `quality` score is converted into three classes:

- **Low:** quality score less than or equal to 5
- **Medium:** quality score equal to 6
- **High:** quality score greater than 6

Three classification algorithms are trained and compared: Random Forest, SGD Classifier, and Support Vector Classifier (SVC).

## Objectives
- Explore the WineQT dataset and understand its features.
- Examine the distribution of wine quality scores.
- Study correlations between chemical properties and quality.
- Convert numerical quality scores into Low, Medium, and High categories.
- Train and compare classification models.
- Identify the best-performing model based on test accuracy.

## Dataset
- **File required:** `WineQT.csv`
- **Target:** `quality_category` (created in the notebook)
- **Input features:** Chemical/physicochemical columns; `Id` and the original `quality` column are excluded from model input.
- The notebook reads the dataset using `pd.read_csv("WineQT.csv")`.

Place `WineQT.csv` in the same folder as the notebook, or update the CSV path in the loading cell.

## Technologies and Libraries
- Python
- Jupyter Notebook
- pandas and NumPy
- Matplotlib and Seaborn
- scikit-learn

## Models Used
1. Random Forest Classifier
2. SGD Classifier
3. Support Vector Classifier (SVC)

The notebook uses an 80/20 train-test split with `random_state=42` and stratifies the split by the target class. The Random Forest model is configured with 100 estimators.

## Notebook Workflow
1. Import libraries.
2. Load and inspect `WineQT.csv`.
3. Explore wine quality distribution.
4. Examine correlations between features and quality.
5. Create `quality_category` using the stated score ranges.
6. Separate input features and target labels.
7. Split the data into training and testing sets.
8. Train the three classifiers.
9. Evaluate and compare model accuracy.
10. Visualize the accuracy comparison and identify the best model.
11. Review Random Forest feature importance.

## How to Run
1. Install Python and Jupyter Notebook.
2. Install the required packages:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```

3. Keep `Wine_Quality_Prediction.ipynb` and `WineQT.csv` in the same directory.
4. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `Wine_Quality_Prediction.ipynb` and run the cells from top to bottom.

## Outputs
The notebook produces dataset summaries, plots, quality-category distributions, model accuracy values, a model comparison table, a confusion matrix/classification evaluation (where run in the notebook), and Random Forest feature-importance results.

## Notes
- Model accuracy depends on the dataset and train-test split.
- This is a classification project: the model predicts a quality category, not an exact numerical quality score.
- Run all notebook cells in order so that variables and trained models are defined before they are used.
