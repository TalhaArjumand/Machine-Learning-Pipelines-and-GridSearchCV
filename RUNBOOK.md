# Runbook

## Create a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Launch the notebook

```bash
jupyter notebook
```

Open `ML-Pipelines-and-GridSearchCV-v1.ipynb` and run the notebook from top to bottom.

## Expected Workflow

- load the Iris dataset
- create a scaler + PCA + KNN pipeline
- split training and test data
- fit the base pipeline and inspect the confusion matrix
- define a cross-validation strategy
- tune the pipeline with `GridSearchCV`
- evaluate the tuned model on the held-out test set
