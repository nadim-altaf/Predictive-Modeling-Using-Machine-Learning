# Predictive Modeling Using Machine Learning

Predicts whether a breast tumour is malignant or benign, comparing three supervised learning models. This is a learning project, not a diagnostic tool.

## Results (114 test samples)
| Model | Accuracy | Recall (malignant) | F1 | ROC AUC |
|---|---|---|---|---|
| Logistic Regression (selected) | 96.5% | 92.9% | 0.951 | 0.996 |
| Random Forest | 96.5% | 90.5% | 0.950 | 0.994 |
| Decision Tree | 91.2% | 81.0% | 0.872 | 0.877 |

The model was selected by cross-validation on the training data. Recall matters here, because it shows how many malignant cases are caught.

## Example output
Images of the notebook's printed results.

**Model comparison**

<img src="screenshots/model_comparison.png" alt="Model comparison" width="600">

**Sample predictions**

<img src="screenshots/example_predictions.png" alt="Sample predictions" width="500">

## Charts
<img src="confusion_matrices.png" alt="Confusion matrices" width="600">

<img src="roc_curves.png" alt="ROC curves" width="600">

<img src="feature_importance.png" alt="Feature importance" width="600">


## Run
Open `predictive_modeling.ipynb` in Google Colab or VS Code and run all cells.

## Data
Breast Cancer Wisconsin (Diagnostic), loaded from Scikit-learn.

## Improved final model
Logistic Regression was tuned, and its decision threshold was chosen on training data (0.31 instead of 0.50).

| Test result | Default threshold | Chosen threshold |
|---|---|---|
| Accuracy | 96.5% | 98.2% |
| Recall (malignant) | 92.9% | 97.6% |
| Missed malignant cases | 3 | 1 |
| False alarms | 1 | 1 |

The test set is small, so these differences come from only two samples. The saved model is in `model.joblib`.

<img src="final_confusion_matrix.png" alt="Final confusion matrix" width="600">

