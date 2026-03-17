# Learning Summary

## What This Lab Covers

- end-to-end machine learning pipelines
- safe preprocessing inside a pipeline
- confusion-matrix-based evaluation
- hyperparameter tuning with `GridSearchCV`
- stratified cross-validation for classification

## Main Takeaways

- Pipelines keep preprocessing and modeling steps together.
- `GridSearchCV` tunes hyperparameters without manually leaking validation logic.
- `StratifiedKFold` preserves class balance in each fold.
- Final test evaluation should happen after tuning is complete.
