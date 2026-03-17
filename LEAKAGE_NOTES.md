# Leakage Notes

This lab reduces leakage risk by placing preprocessing and model steps inside one pipeline.

## Why That Matters

- scaling should be fit on training data only
- PCA should be fit on training data only
- validation folds should not influence training-fold preprocessing

`GridSearchCV` over a pipeline is much safer than tuning preprocessing and the model separately by hand.
