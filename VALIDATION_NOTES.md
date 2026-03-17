# Validation Notes

The main validation lesson in this lab is separation of concerns:

- train on training data
- tune on validation folds
- evaluate on the held-out test set once

Pipelines help enforce that preprocessing is learned only from the training fold and then applied consistently to validation and test data.
