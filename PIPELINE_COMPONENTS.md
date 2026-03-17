# Pipeline Components

This lab uses three stages:

1. `StandardScaler`
   standardizes numeric features
2. `PCA`
   compresses the feature space before classification
3. `KNeighborsClassifier`
   predicts labels from local neighborhood structure

Using these stages in one pipeline prevents the steps from drifting apart across experiments.
