# Model Evaluation

## Metrics
- Mean Absolute Percentage Error (**MAPE**)
- Coefficient of Determination (**R²**)

| Model           | R² Score   | MAPE     |
|----------------|------------|----------|
| XGBoost        | **89.78%** | **11.75%** |
| Random Forest  | 88.95%     | 12.13%   |
| Neural Network | 69.00%     | 24.71%   |
| Linear, Lasso  | 45–55%     | 40–50%   |

## Notes
- Neural nets struggled likely due to lack of categorical embeddings.
- Final tuning of tree models improved results by 3–6%.
