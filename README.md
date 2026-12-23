# aayushguptatt-cpu-square-one
IITG.AI square one task submission repository
Name:Aayush Gupta
Roll no. 260102204
The objective of this project was to predict the Elo ratings of chess players using their game moves, results and time controls.

We began by cleaning the dataset, handling missing values, correcting inconsistent entries, validating move sequences and removing rating outliers. Exploratory data analysis revealed a strong correlation between White and Black Elo ratings, motivating us to predict the average rating of each game.

We engineered chess-specific features representing opening preferences, piece development, castling behaviour, material imbalance, tactical awareness, king safety, pawn structure and move predictability. We also used target encoding and historical move statistics to capture relationships between playing patterns and player strength while minimizing data leakage.

Several machine learning models were evaluated throughout the project. For the final solution, we selected XGBoost and CatBoost, optimized their hyperparameters using GridSearchCV and combined their predictions through an equally weighted ensemble.
Final Results
Model	Validation MAE
XGBoost	156.8749
CatBoost	157.4459
Final Ensemble	156.5535
The final models were retrained on 141,921 labelled games to generate predictions for 7,366 test games, producing 14,732 individual player rating predictions.
