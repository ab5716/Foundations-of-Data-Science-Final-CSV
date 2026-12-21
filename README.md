# Betting on Rotten Tomatoes Scores and Box Office
ORCA E2500 final project · Amira Bhore and Clara Dean

We built models to forecast Rotten Tomatoes scores and opening-weekend box office for
*Avengers: Doomsday* and *Dune: Part Three*, compared them with live Kalshi and Polymarket
prices, and bet where our probability differed from the market.

## How to run
Download the repo and open `rt_model.ipynb` in Jupyter or Google Colab, with all files in the
same folder. Run all cells top to bottom (Python 3, numpy, pandas, scipy, matplotlib).
Random seeds are fixed, so the numbers match our report.

## Files
| File | What it is |
|---|---|
| `rt_model.ipynb` | All code: critic model and backtest (Parts 1–5), box office (Part 6), audience score (Part 7) |
| `past_movies.csv` | 20 past films' review-day and final Tomatometer scores, with sources |
| `past_openings.csv` | 20 past openings: Thursday previews, opening day, weekend, with sources |
| `bets.csv` | Our five bets, prices, stakes, probabilities and outcomes |
| `source_check.csv` | Rows checked by hand against their sources |
| `BOX_OFFICE_NOTES.md` | Notes behind the box office bet |
| `doomsday_decision.png` | Chart saved by the notebook |

## Results
Five bets, $205 staked, $795 held in cash. Actual P&L +$89.18 (expected +$27.31).
Brier score 0.029 (market prices on the same bets: 0.062). Full method and validation are in our report.
