# Medical Cost Estimation Using Linear Regression

A regression project that estimates individual medical insurance charges from demographic and lifestyle features. The notebook applies a log transformation to the target, trains a Linear Regression model, and converts predictions back to the original charge scale.

## Dataset

- Source: [Kaggle — Medical Cost Personal Dataset](https://www.kaggle.com/datasets/mirichoi0218/insurance)
- Records: 1,338
- Target: `charges`
- Features: age, sex, BMI, number of children, smoking status, and region.

## Workflow

1. Inspect the data and explore distributions and relationships.
2. Transform the skewed target using `log(charges)`.
3. Encode categorical variables: binary encoding for sex and smoking status, and one-hot encoding for region.
4. Split the data into training and test sets.
5. Fit Linear Regression to the transformed target.
6. Apply the inverse exponential transformation to return predictions to the original charge scale.

## Reported test-set performance

| Metric | Value |
|---|---:|
| MAE | $3,888.77 |
| RMSE | $7,815.31 |
| R² | 0.6066 |

These are the values documented in the project README. Confirm that the notebook's current evaluation cell reproduces them before using them in a formal portfolio or report.

## Visual analysis

The notebook includes correlation analysis, boxplots for outlier inspection, and an actual-versus-predicted comparison.

## Technology

Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, and Jupyter Notebook.

## Reproduce

1. Clone the repository.
2. Install the dependencies.
3. Download the dataset from the linked source and place it at the path expected by the notebook.
4. Run the notebook from top to bottom.

## Limitations

This is an educational regression model trained on a historical public dataset. It is not a medical assessment, an insurer quote, or a validated pricing model. Predictions can reflect limitations and biases in the training data.

## Author

Janisha S · [GitHub](https://github.com/Janisha2005) · [LinkedIn](https://www.linkedin.com/in/s-janisha) · [Portfolio](https://janisha2005.github.io/Janisha-S-Portfolio/)
