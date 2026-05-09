# Head-Brain Linear Regression

This repository contains a machine learning notebook that explores linear regression on a head size and brain weight dataset using both a manual implementation and `scikit-learn`.

## Contents

- `headbrain_linear_regression.ipynb`: Jupyter notebook covering data loading, manual regression coefficient calculation, regression plotting, and a `scikit-learn` comparison.

## Project Overview

The notebook uses a dataset with `Head Size(cm^3)` and `Brain Weight(grams)` values and walks through a simple regression workflow:

- Load the dataset from `headbrain.csv`
- Extract input and target variables
- Compute the regression slope and intercept manually
- Plot the observed data and fitted regression line
- Attempt an R2 calculation manually
- Train a `LinearRegression` model using `scikit-learn`
- Compare the fitted model with library-based results

## Notebook Outputs

From the saved notebook output:

- Manual slope: `0.2634`
- Manual intercept: `325.5734`
- `scikit-learn` R2 score: `0.6393`

## Tech Stack

- Python
- Jupyter Notebook
- NumPy
- pandas
- matplotlib
- scikit-learn

## How to Run

1. Install the required Python libraries.
2. Make sure `headbrain.csv` is available in the same working directory as the notebook.
3. Open `headbrain_linear_regression.ipynb` in Jupyter Notebook or JupyterLab.
4. Run the cells in order.

A quick install command is:

```bash
pip install numpy pandas matplotlib scikit-learn jupyter
```

## Notes

- The notebook demonstrates both a from-scratch regression calculation and a library-based implementation.
- The dataset file `headbrain.csv` is referenced by the notebook but is not included in this repository.
- The manual R2 calculation cell in the saved notebook output appears to contain a formula issue, since the printed value is unrealistically large compared with the `scikit-learn` result.

## License

This project is licensed under the MIT License.
