# Entertainment Success: Predicting, Classifying and Recommending Movies

## Business question
What drives movie success, and can we predict it before release?

## Data
[TMDB 5000 Movie Dataset (Kaggle)](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata). 3,229 movies after cleaning.

## What I did
1. Cleaned the data: handled missing budgets and revenues, parsed dates and genres.
2. Predicted revenue with linear regression and random forest (R-squared: 0.38 and 0.37).
3. Classified hit vs flop (revenue at least 2x budget) at 60% accuracy using only pre-release information.
4. Built a content-based movie recommender using TF-IDF and cosine similarity.

## Key findings
- Budget was the strongest driver of both revenue and hit or flop.
- Animation, Adventure and Family movies earn the most on average, and summer and holiday releases earn the most.
- The models explain about 37% of revenue differences, which suggests factors like cast, director and marketing also matter a lot.

## Charts
![Overview charts](charts_overview.png)
![Feature importance](feature_importance.png)

## Tools
Python, pandas, scikit-learn, matplotlib, Jupyter Notebook
