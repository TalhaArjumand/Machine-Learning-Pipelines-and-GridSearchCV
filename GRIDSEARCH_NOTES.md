# GridSearch Notes

`GridSearchCV` is most useful when:

- preprocessing must be repeated consistently across folds
- you want to compare several hyperparameter combinations
- you need a reproducible search instead of manual tuning

In this lab, the search tunes:

- `pca__n_components`
- `knn__n_neighbors`

The key idea is that the pipeline itself is searched, not just the classifier in isolation.
