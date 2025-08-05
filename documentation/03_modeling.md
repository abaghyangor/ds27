# Model Building

## Models Tried
- ✅ XGBoost Regressor
- ✅ RandomForest Regressor
- ⚠️ Neural Network Regressor
- ❌ Linear Regression, Lasso, Elastic Net (discarded due to poor performance)

## Hyperparameter Tuning
Tuned:
- **max_depth**
- **n_estimators**
- **learning_rate** (for XGBoost)

Each model was tested across different **feature subsets** and **encoding strategies**.

## Final Feature Set
Used only features with high correlation + encoded variables from feature_engineering.
