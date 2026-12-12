# Betting on Rotten Tomatoes Scores

ORCA E2500 · The Prediction Market Challenge · [Your name] and Amira

We bet on the Rotten Tomatoes scores of three December 2026 movies (ZERO A.D., Avengers: Doomsday, Dune: Part Three) on Kalshi and Polymarket. We use the first ~60 critic reviews to simulate each movie's final Tomatometer, adjusted for the average drop we measured on 20 past movies, and bet only when our probability beats the market price by at least 10 points.

## Files

| File | What it is |
| --- | --- |
| `rt_model.ipynb` | All code: drift, backtest, live probabilities, bet sizing, results |
| `data/past_movies.csv` | 20 past movies: review-day and final scores, with a source link for every number |
| `data/bets.csv` | Our 5 bets: one row per bet, outcomes added as markets settle |

## How to run

Open `rt_model.ipynb` in Jupyter and run the cells in order. It needs only `numpy` and `pandas`. Parts 1–2 reproduce our backtest. Parts 3–4 are run on each bet day with that day's review counts and market prices. Part 5 reads `data/bets.csv` after the markets settle.

## Data sources

- **Review-day scores:** entertainment news reports from the day each review embargo lifted (first report with at least 60 reviews). Links in the `early_source` column.
- **Final scores:** each movie's Rotten Tomatoes page. Links in the `final_source` column. These are current scores, not the Monday-after-release snapshot Kalshi settles on.

## AI use

AI gathered the past-movie data, drafted the code and drafted the report. We set the rules, checked rows against their sources, ran and read the code, and approved every bet. Details are in the report.
