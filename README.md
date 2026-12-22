# Betting on Rotten Tomatoes Scores and Box Office
ORCA E2500 final project · Amira Bhore and Clara Dean

We built models to forecast Rotten Tomatoes scores and opening-weekend box office for
*Avengers: Doomsday* and *Dune: Part Three*, compared them with live Kalshi and Polymarket
prices, and bet where our probability differed from the market.

## Results
| Measure | Value |
|---|---|
| Starting bankroll | $1,000 |
| Staked | $205 (held $795 in cash) |
| Final bankroll | $1,089.18 |
| Actual P&L | +$89.18 |
| Expected P&L | +$27.44 |
| Our Brier score | 0.028 |
| Market's Brier on the same bets | 0.056 |
| Always guessing 50% | 0.25 |

## Our five bets
| # | Event | Market | Bet | Entry price | Stake | Our probability | Expected P&L | Final value | Result | P&L | Brier |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Dune: Part Three critic score | Kalshi | NO on Above 77 | 61¢ | $100 | 74.6% | +$22.30 | 77% | Won | +$63.93 | 0.065 |
| 2 | Avengers: Doomsday critic score | Kalshi | NO on Above 45 | 78¢ | $75 | 82.3% | +$4.13 | 40% | Won | +$21.15 | 0.031 |
| 3 | Avengers: Doomsday opening weekend | Polymarket | NO on $340–360M | 72¢ | $10 | 78.9% | +$0.96 | $365M | Won | +$3.89 | 0.045 |
| 4 | Dune: Part Three audience score | Polymarket | YES on 85+ | 99¢ | $10 | 99.5% | +$0.05 | 90% | Won | +$0.10 | 0.000 |
| 5 | Avengers: Doomsday audience score | Polymarket | NO on 95+ | 99¢ | $10 | 99.0% | $0.00 | 83% | Won | +$0.10 | 0.000 |
| | Total | | | | $205 | | +$27.44 | | 5 of 5 | +$89.18 | 0.028 (avg) |

A winning bet pays the stake divided by the entry price. Expected P&L = stake × probability / price − stake.
Brier per bet = (our probability − outcome)^2, where outcome = 1 if our side won; the score is the average over the five bets.

## How to run
Download the repo and open `rt_model.ipynb` in Jupyter or Google Colab, with all files in the
same folder. Run all cells top to bottom (Python 3, numpy, pandas, scipy, matplotlib).
Part 5 reproduces the results above from `bets.csv`. The simulations are random, so re-running gives values within a few tenths of a point of those we emailed (e.g., Bet 1 gives 74.8% against the emailed 74.6%); the report uses the emailed values.

## Files
| File | What it is |
|---|---|
| `rt_model.ipynb` | All code: critic model and backtest (Parts 1–3), staking rule (Part 4), results (Part 5), box office (Part 6), audience score (Part 7) |
| `past_movies.csv` | 20 past films' review-day and final Tomatometer scores, with sources |
| `past_openings.csv` | 20 past openings: Thursday previews, opening day, weekend, with sources |
| `bets.csv` | Our five bets, prices, stakes, probabilities and outcomes |
| `source_check.csv` | The 12 weakest-sourced entries, each checked by hand against its link |
| `BOX_OFFICE_NOTES.md` | Notes behind the box office bet |
| `fig1_backtest.png`, `fig2_doomsday.png`, `doomsday_decision.png` | Report Figures 1 and 2 and the Doomsday decision chart (re-running the notebook saves copies to a `figures/` folder) |

Full method and validation are in our report.
