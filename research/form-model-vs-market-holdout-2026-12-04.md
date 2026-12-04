# Independent Pre-Match Form Model vs Closing Market
Date: 2026-12-04

## Research question
Can a simple independent model built from each team's previous five matches improve on Pinnacle closing 1X2 probabilities, and can its estimated edges produce profitable bets?

## Leakage controls and split
- Match data: 41,317 rows with parsed dates and full-time scores; 41,138 had valid Pinnacle closing 1X2 prices.
- Features were computed chronologically within each league. For every match, only matches completed on earlier calendar dates were included. Results from other fixtures on the same date were not allowed to leak into features.
- Team features: previous-five overall goals for/against, points and goal difference; previous-five home-only records for the home team; previous-five away-only records for the away team.
- A separate Elo rating feature was updated chronologically, with same-day results applied only after that day's features were created.
- Development: 2012/13–2021/22 (31,528 priced matches).
- Untouched holdout: 2022/23–2024/25 (9,610 priced matches).
- Multiclass logistic regression was fit on development seasons only. The holdout was used only for evaluation.

## Holdout probability quality
| Model | Log loss (lower better) | Multiclass Brier (lower better) | Accuracy |
|---|---:|---:|---:|
| Pinnacle normalized closing probabilities | 0.95156 | 0.56423 | 55.19% |
| Previous-five form model only | 1.00891 | 0.60309 | 51.09% |
| Previous-five form + Elo only | 0.97238 | 0.57836 | 53.68% |
| Pinnacle market + form + Elo | 0.95122 | 0.56407 | 54.84% |
| Pinnacle market-only logistic recalibration | 0.95058 | 0.56373 | 55.10% |

The market-only recalibration marginally improved probability scores over normalized raw market probabilities. Adding the form/Elo features did not improve on market-only recalibration. The form-only models were materially worse than the market baseline.

Accuracy is not the main objective here; log loss and Brier score assess the quality of the full probability distribution.

## Betting test: market-only recalibration
A simple rule was fixed before examining holdout returns: for each match, select the outcome with the largest estimated expected-return edge (model probability × Pinnacle odds − 1), and bet only when that estimated edge is at least zero.

Holdout result:
- Bets: 335 of 9,610 matches (3.49%).
- Actual hit rate: 39.40%.
- Flat-stake ROI: -9.90%.

This is a failed test, not a betting recommendation. The selected set was small, and a probability model that barely improves log loss can still be poor at identifying individual positive-EV bets.

## Conclusion
This simple recent-form/Elo model does not beat the closing market. Combining it with market odds adds no useful improvement in this holdout. The apparent small probability-calibration gain from market-only recalibration did not translate into profitable selections.

No strategy has passed our standard. Do not promote this model or the 0-EV threshold rule.

## Next research direction
Move from generic recent form to matchup-specific and team-strength features that may contain information not already reflected in closing prices. Candidate tests include:
1. Home/away attack and defence strength estimated with a hierarchical or regularized goal model.
2. Expected-goals / total-goals market calibration, where the CSV coverage permits.
3. League-specific effects tested with strict chronological holdouts.
4. Odds movement and closing-line value, but only where timestamped opening and closing prices are both available.
