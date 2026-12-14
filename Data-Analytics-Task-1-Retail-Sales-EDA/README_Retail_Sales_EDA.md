# Retail Sales Exploratory Data Analysis (EDA)

## Project Overview
This project performs exploratory data analysis on a retail sales dataset containing transaction, customer, product, regional, sales, cost, profit, shipping, return, satisfaction, and payment information. The analysis explores sales performance and patterns to support business understanding and decision-making.

## Objectives
- Inspect the retail dataset and its structure.
- Review descriptive statistics for numerical variables.
- Analyze monthly and quarterly net sales.
- Examine sales by customer segment, region, and product category.
- Identify top-selling products.
- Explore correlations among numerical variables.
- Investigate customer satisfaction, returns, and profit patterns.
- Present business recommendations based on the analysis.

## Dataset
- **File required:** `sales_data.csv`
- The notebook loads the file using `pd.read_csv("sales_data.csv")`.
- The notebook's initial inspection describes 15,000 transaction records and 22 original columns.
- `Order_Date` is converted to datetime and used to derive year, month, month name, and quarter.
- Sales measures used in the analysis include `Sales_INR`, `Discount_Amount_INR`, `Net_Sales_INR`, `Cost_INR`, and `Profit_INR`.

Place `sales_data.csv` in the same folder as the notebook, or update the CSV path in the loading cell.

## Technologies and Libraries
- Python
- Jupyter Notebook
- pandas and NumPy
- Matplotlib
- Seaborn

## Analysis Performed
1. Initial dataset inspection, including dimensions, columns, data types, missing values, and duplicates.
2. Descriptive statistics: mean, median, mode, and standard deviation for numerical columns.
3. Sales overview using gross sales, discounts, net sales, cost, and profit.
4. Monthly net sales analysis.
5. Quarterly net sales analysis.
6. Customer segment distribution and net sales by segment.
7. Regional sales analysis.
8. Top 10 products by quantity sold.
9. Net sales by product category.
10. Correlation heatmap for numerical variables.
11. Average net sales by customer satisfaction level.
12. Return analysis.
13. Profit analysis by product category.

## Key Observations Recorded in the Notebook
- The notebook reports no missing values and no duplicate records in the dataset.
- July 2025 is identified as the month with the highest net sales, while February 2025 is identified as the lowest.
- The notebook discusses customer segments, regional performance, product/category performance, correlations, satisfaction, returns, and category-level profit.
- Consult the notebook's generated tables and charts for the actual values and detailed comparisons.

## Business Recommendations
- Use monthly and quarterly sales patterns to plan inventory ahead of high-demand periods.
- Focus marketing and retention efforts on high-value customer segments and regions.
- Maintain availability of high-performing products and give appropriate attention to strong sales/profit categories.
- Monitor returns and customer satisfaction, and investigate unfavorable product or category patterns.

## How to Run
1. Install Python and Jupyter Notebook.
2. Install the required packages:

   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

3. Keep `Oasis_Infobyte_Task1_Retail_Sales_EDA.ipynb` and `sales_data.csv` in the same directory.
4. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `Oasis_Infobyte_Task1_Retail_Sales_EDA.ipynb` and run the cells from top to bottom.

## Outputs
The notebook generates descriptive-statistics tables, sales summaries, time-based sales analysis, segment/region/category/product comparisons, and visualizations including charts and a correlation heatmap. It ends with business recommendations and a conclusion.

## Notes
- This is an exploratory data analysis project; it does not train a predictive machine learning model.
- The observations in this README summarize the statements recorded in the notebook. Use the notebook outputs for exact numerical results.
