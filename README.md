# movie-ratings-predctions
Comparing PMF, Random Forest and XGBoost for movie rating prediction on MovieLens 32M, with leakage-free features and a per-user chronological split.

# Machine Learning Models for Movie Rating Prediction

Code for the paper "Machine Learning Models for Movie Rating Prediction: A
Comparative Study on the MovieLens 32M Dataset" by Emmanuel Friday Nwankwo
and I. O. Ude.

## What this project does
Compares Probabilistic Matrix Factorisation (PMF), Random Forest and XGBoost
for predicting the rating a user gives a movie, against an overall-mean
benchmark.

- Data: MovieLens 32M, user-level sample of 12,833 users (2,072,552 ratings)
- Split: each user's ratings ordered by time, 80% train / 10% validation / 10% test
- Features: user, movie and user-genre averages (shrunk, leave-one-out on
  training rows), counts, tenure and movie metadata, built from training data only
- Metrics: RMSE, MAE and R²

## Results (test set, 208,013 ratings)
| Model | RMSE | MAE | R² |
|---|---|---|---|
| Overall mean | 1.0562 | 0.8263 | -0.0046 |
| Random Forest | 0.8669 | 0.6546 | 0.3233 |
| XGBoost | 0.8580 | 0.6488 | 0.3371 |
| PMF | 0.9539 | 0.7027 | 0.1807 |

Models use fixed settings with no hyperparameter search. Differences between
models were not tested for statistical significance.

## Files
- `movie_ratings_predictions.ipynb`: the full analysis and experiments

## How to run
1. Download MovieLens 32M from https://grouplens.org/datasets/movielens/32m/
   and place the files where the notebook expects them.
2. Install: `pip install pandas numpy scipy scikit-learn xgboost matplotlib`
3. Open the notebook and run all cells. A fixed seed (42) is used.

## Data
The dataset is not included. It is published by GroupLens Research
(Harper and Konstan, 2015).

## Citation
If you use this code, please cite the paper (details to be added after
publication).
