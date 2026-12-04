# Bookmaker Market Calibration — First Pass
Date: 2026-12-04

## Data retrieval
Both GitHub Actions downloads completed successfully (run attempt 2):
- `football-data-65-csvs.zip`: 65 top-five league-season CSVs, 23,497 match rows.
- `secondary-football-data.zip`: 65 secondary-league CSVs, 17,909 match rows (65 CSVs; archive also contains a non-CSV report file).
- Combined: 130 league-season CSVs, 41,406 rows.
- Pinnacle closing 1X2 prices (`PSCH/PSCD/PSCA`) were complete and valid for 41,138 matches (268 rows lacked a complete usable trio).
- Bet365 closing 1X2 prices (`B365CH/B365CD/B365CA`) were available for 19,134 matches across 60 files.

## First descriptive test: market favourite
For each match with complete Pinnacle closing prices:
1. Convert each decimal price to raw implied probability (1/odds).
2. Normalize the three probabilities by their sum to remove the 1X2 overround.
3. Select the outcome with the highest normalized probability as the market favourite.
4. Compare its average implied probability with its actual win rate.
5. Calculate flat-stake return at the recorded Pinnacle closing price.

Results (n=41,138):
- Mean Pinnacle 1X2 overround: 2.74%.
- Mean normalized favourite probability: 53.21%.
- Actual favourite win rate: 53.99%.
- Flat-stake favourite ROI at Pinnacle closing prices: -1.51%.
- Top-five leagues: n=23,485; favourite win rate 54.04%; mean implied probability 53.22%; ROI -1.04%.
- Secondary leagues: n=17,653; favourite win rate 53.91%; mean implied probability 53.19%; ROI -2.13%.

Bet365 closing-price subset (n=19,134):
- Mean overround: 5.97%.
- Mean normalized favourite probability: 53.08%.
- Actual favourite win rate: 54.22%.
- Flat-stake favourite ROI at Bet365 closing prices: -3.96%.

## Preliminary interpretation
- The favourite wins a little more often than its normalized market probability in this sample, but blindly backing favourites still loses money at closing prices.
- Pinnacle closing prices show a smaller overround and a smaller favourite-only loss than the Bet365 closing-price subset. This is descriptive, not proof that one bookmaker is always better.
- This is not yet a profitable strategy or evidence of exploitable mispricing. The calibration difference needs uncertainty intervals, season-by-season and league-by-league robustness checks, and a chronological holdout test.
- Correct-score odds are not included in these datasets, so the seven-shortest-correct-scores method cannot be backtested from these files.

## Next tests
1. Add confidence intervals and calibration curves for home/draw/away and favourite probability bands.
2. Break down by league and season; hold out the latest seasons for out-of-sample checks.
3. Test whether any systematic favourite/underdog or home/draw/away bias survives after realistic prices and sample-size controls.
4. Compare Pinnacle closing prices with Bet365 closing prices on the same matches.
5. Investigate independent pre-match features only after establishing a robust market baseline.

Important: parsing used permissive CSV handling for malformed rows; before finalizing the backtest, reconcile parsed row counts and missing/invalid odds with the source CSVs and workflow validation logs.
