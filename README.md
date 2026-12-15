# Multi-Linear Regression: Superstore Sales

This Jupyter notebook fits a multiple linear regression model to predict sales from the **Sample - Superstore** dataset. It uses two input features, `Quantity` and `Discount`, to predict `Sales`.

## Contents

- [Requirements](#requirements)
- [Dataset](#dataset)
- [Workflow](#workflow)
- [Results](#results)
- [Observations](#observations)
- [How to Run](#how-to-run)

## Requirements

- Python 3
- pandas
- scikit-learn
- matplotlib
- Jupyter Notebook or VS Code with the Jupyter extension

Install the dependencies with:

```bash
pip install pandas scikit-learn matplotlib jupyter
```

## Dataset

The notebook reads `Sample - Superstore.csv`, which must be in the same folder as the notebook. The file is loaded with `encoding='latin1'`.

- **Rows:** 9,994
- **Columns:** 21, including order, shipping, customer, location, product, and financial fields
- **Missing values:** none

The columns used by the model are:

| Column     | Role       | Description                          |
|------------|------------|--------------------------------------|
| `Quantity` | Feature    | Number of units in the order line    |
| `Discount` | Feature    | Discount applied, as a fraction (0 to 1) |
| `Sales`    | Target     | Sales amount for the order line      |

## Workflow

1. **Load the data** with `pandas.read_csv`, then inspect it with `head()`, `info()`, `describe()`, `shape`, and `dtypes`.
2. **Check for missing values** with `isnull().sum()`. None were found.
3. **Select the variables.** `x` contains `Quantity` and `Discount`, and `y` contains `Sales`.
4. **Split the data** into training and test sets with `train_test_split`, using an 80/20 split and `random_state=42`. This gives 7,995 training rows and 1,999 test rows.
5. **Train the model** with `LinearRegression` by calling `fit` on the training data.
6. **Predict** on the test set with `predict`, then compare the first 20 predictions.
7. **Evaluate** with Mean Squared Error and R² score.
8. **Visualise** actual against predicted sales in a scatter plot.

## Results

The model was fitted on the training data and evaluated on the test data.

| Metric | Value |
|--------|-------|
| Coefficient for `Quantity` | 52.74 |
| Coefficient for `Discount` | -128.73 |
| Intercept | 46.95 |
| Mean Squared Error | 569,282.57 |
| R² Score | 0.036 |

The fitted equation is:

```
Sales ≈ 46.95 + 52.74 × Quantity − 128.73 × Discount
```

## Observations

- **The model fits poorly.** An R² of 0.036 means the two features explain only about 4% of the variance in sales. Predictions are often far from the actual values.
- **Discount reduces predicted sales** and Quantity increases it, which matches the intuition behind the data.
- **Sales depends on more than these two features.** Product category, sub-category, and region probably matter a great deal. Adding them as encoded features would likely improve the fit.
- **Sales has a long right tail.** A few very large orders pull the average up, so a log transform of `Sales` might help.

## How to Run

1. Place `Sample - Superstore.csv` and `multi_linear_regression.ipynb` in the same folder.
2. Open the notebook in Jupyter or VS Code.
3. Select **Run All**, or run the cells in order from top to bottom.

Run the cells in order. Cell 14 must run before the prediction and evaluation cells, because they depend on the fitted `model`.

## Notes

- Cell 13 instantiates `LinearRegression` without fitting it. Cell 14 contains the actual fit, so cell 13 can be removed.
- Cell 16 builds the `comparison` DataFrame, which is used by the cell that prints the first 10 rows.
