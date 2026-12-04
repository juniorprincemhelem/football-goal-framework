# Opponent-Adjusted Attack/Defence Poisson Model — First Holdout Test
Date: 2026-12-04

## Research question
Can a pre-match model that estimates each team's attacking and defensive strength from previous goals, adjusted implicitly for opponent strength, improve on closing bookmaker probabilities?

## Data and correction
- Source: the repository's 130 football-data CSVs.
- Parsed 41,317 matches from seasons 2012/13–2024/25 across 10 leagues.
- The 2024/25 CSVs had a missing `Div` field in the downloaded files; league identifiers were recovered from the filenames, not inferred from results.
- Validation period: 2019/20–2021/22.
- Holdout period: 2022/23–2024/25.
- 9,610 holdout matches had complete Pinnacle closing 1X2 prices.
- The O/U 2.5 average closing-price subset contains 9,610 holdout matches.

## Model design
A sequential independent-Poisson goals model:
- Each team has separate attack and defence ratings.
- Expected home goals = the league's expanding historical home-goal average multiplied by the home attack rating and the away defence rating.
- Expected away goals are calculated analogously.
- Team ratings are updated after matches using the difference between actual and expected goals.
- Ratings are shrunk toward league average, and partially regressed between seasons.
- Matches on the same date are all predicted before any results from that date are used.
- Only earlier results contribute to each prediction.
- The score distribution generates 1X2 and Over/Under 2.5 probabilities.

This is a deliberately compact online rating model, not a full hierarchical xG model. It does not use lineups, injuries, player ratings, shots, or timestamped odds movement.

## Parameter selection
A small parameter comparison was started on the validation period. The tested settings included learning rates 0.015 and 0.03, rating shrinkage 0.0005, and offseason retention 0.5 or 0.8. Among the completed settings, the best validation 1X2 log loss was achieved by:
- Learning rate: 0.03
- Per-appearance rating shrinkage: 0.0005
- Offseason rating retention: 0.8

This is preliminary tuning, not an exhaustive hyperparameter search. The untouched holdout was not used to choose these settings.

## 1X2 results
Holdout, same 9,610 matches with valid Pinnacle closing prices:

| Model | Log loss (lower better) | Multiclass Brier (lower better) | Accuracy |
|---|---:|---:|---:|
| Pinnacle normalized closing probabilities | 0.95156 | 0.56423 | 55.19% |
| Opponent-adjusted Poisson model | 0.97752 | 0.58142 | 53.49% |

The independent model was materially worse than the closing market on all three measures.

A logistic combination of the model probabilities and market probabilities was also trained on the validation period. On holdout it did not improve the market-only log loss (best tested combination approximately 0.95174 versus 0.95156 for the market). The model's contribution did not add useful information beyond the market in this test.

## Over/Under 2.5 results
Holdout, 9,610 matches with both average closing O/U prices:

| Approach | Log loss | Brier |
|---|---:|---:|
| Normalized average closing O/U probabilities | 0.66982 | 0.23860 |
| Independent Poisson model | 0.68049 | 0.24360 |
| Validation-trained market + model calibration | 0.66955 | 0.23848 |

The combined calibration's numerical improvement is extremely small. Its fitted coefficient on the independent model signal was negative, meaning the model signal was slightly harmful rather than helpful after controlling for the market. This is not evidence of a usable edge.

## Betting-selection diagnostic
Using the independent model's estimated probabilities against Pinnacle closing prices, selections with positive estimated EV were numerous but performed very poorly:
- 1X2: 9,160 selections at estimated EV >= 0; flat-stake ROI approximately -12.3%.
- O/U 2.5: 6,483 selections at estimated EV >= 0; flat-stake ROI approximately -7.4%.

These are diagnostic results, not proposed betting rules. The model is miscalibrated enough that its raw EV estimates should not be trusted.

## Verdict
**Failed as a standalone model. No betting strategy passed.**

Opponent-adjusted goals are more principled than raw last-five form, but this simple online Poisson implementation still does not beat closing prices. The market remains the stronger baseline. Do not use these ratings to select bets or claim value.

## What changes next
1. Improve the goal model with stronger shrinkage and a proper regularized likelihood fit rather than hand-set online updates.
2. Add team-strength persistence across seasons with explicit promotion/relegation and squad-change handling.
3. Test whether expected-goals proxies from shots/SOT or other richer match statistics add information beyond closing odds, with strict chronological validation.
4. Keep the 2024/25 holdout untouched until a new model is fully specified.
5. Continue investigating correct-score price sources separately; these CSVs do not contain correct-score odds.

## Reproducibility caveats
- The small validation parameter comparison was interrupted before all planned combinations completed. The selected setting is the best among completed candidates only.
- The model uses match goals rather than player-level or shot-based expected goals.
- Match-level uncertainty intervals and league/season clustering adjustments have not yet been computed.
- Historical average closing prices may not be available to every bettor at the recorded price.
