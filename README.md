# house-price-predictions
# California House Price Prediction

Predicting the median house value of California districts
with machine learning.

## Data
California Housing dataset from scikit-learn (20,640 districts, 8 features).

## Models and results
Mean absolute error on the same test set (lower is better):

| Model             | Error  | In dollars |
|-------------------|--------|------------|
| Linear regression | 0.533  | ~$53,300   |
| Random forest     | 0.328  | ~$32,800   |
| Gradient boosting | 0.307  | ~$30,700   |

The gradient boosting model also uses two new features.

## Feature engineering
I added BedroomRatio and RoomsPerPerson. In 5-fold cross-validation,
the error went from 0.317 to 0.313, a small improvement.

## What I learned
- Tree-based models were much more accurate than linear regression here.
- How to test models on unseen data and use cross-validation.

## How to run
Open the notebook in Google Colab and run all cells from top to bottom.

## На русском
Предсказание стоимости домов в Калифорнии. Лучший результат
показал градиентный бустинг.
