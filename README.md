# Machine Learning Pipelines and GridSearchCV

This repository contains the IBM lab notebook on building classification pipelines and tuning them with `GridSearchCV`.

## Contents

- `ML-Pipelines-and-GridSearchCV-v1.ipynb`: completed notebook with filled exercise cells
- `requirements.txt`: package versions used in the lab
- `RUNBOOK.md`: quick setup and execution instructions
- `LEARNING_SUMMARY.md`: compact summary of the lab
- `PIPELINES_TRADING_MAPPING.md`: pipeline and validation concepts mapped to an ICT/SMC-style trading system
- `EXERCISE_NOTES.md`: short notes on the completed notebook exercises
- `GRIDSEARCH_NOTES.md`: quick notes on hyperparameter tuning with `GridSearchCV`
- `VALIDATION_NOTES.md`: compact notes on validation discipline
- `LEAKAGE_NOTES.md`: notes on leakage prevention inside pipelines
- `PRACTICAL_APPLICATIONS.md`: where this workflow is used in practice
- `PIPELINE_COMPONENTS.md`: short description of the pipeline stages used in the lab
- `MODELING_PITFALLS.md`: common mistakes this workflow helps avoid
- `notes/`: unit-by-unit study notes

## Lab Goal

Build a clean preprocessing and modeling pipeline, then tune it with cross-validation without leaking evaluation data.

## Core Workflow

1. Load the Iris dataset.
2. Build a pipeline using `StandardScaler`, `PCA`, and `KNeighborsClassifier`.
3. Split the data into train and test sets.
4. Fit the base pipeline and evaluate it with a confusion matrix.
5. Define a parameter grid for PCA components and KNN neighbors.
6. Use `StratifiedKFold` with `GridSearchCV` to tune the pipeline.
7. Evaluate the tuned model on the held-out test set.


## Notes

- `notes/unit-1.md`: base pipeline construction and confusion-matrix evaluation
- `notes/unit-2.md`: hyperparameter tuning with cross-validation and final test evaluation
