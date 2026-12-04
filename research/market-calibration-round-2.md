# Market Calibration Research — Round 2
Date: 2026-12-04

## Data and reproducibility
- Source: 130 league-season CSVs from football-data.co.uk archives downloaded by the repository's two GitHub Actions workflows.
- Parsed match rows: 41,406.
- Matches with valid Pinnacle closing 1X2 odds (PSCH/PSCD/PSCA) and a full-time result: 41,138.
- Seasons: 2012/13 through 2024/25.
- Markets: home win, draw, away win.
- Probabilities: reciprocal closing odds normalized by the sum of the three reciprocals (removes the 1X2 overround).
- Favourite: outcome with the highest normalized probability.
- Flat-stake ROI: profit per 1 unit staked at the recorded Pinnacle closing price.
- Chronological split: development 2012/13–2021/22 (31,528 matches); holdout 2022/23–2024/25 (9,610 matches). Holdout was not used to define the probability bands.

## Main result: favourite-only baseline
| Sample | Matches | Mean normalized favourite probability | Favourite win rate | Flat-stake ROI |
|---|---:|---:|---:|---:|
| Development | 31,528 | 53.15% | 53.62% | -2.00% |
| Holdout | 9,610 | 53.40% | 55.19% | +0.10% |
| All | 41,138 | 53.21% | 53.99% | -1.51% |

A simple match-level bootstrap gives approximate 95% ROI intervals:
- All seasons: -2.47% to -0.58%.
- Development: -3.08% to -0.94%.
- Holdout: -1.85% to +2.03%.

Interpretation: favourite-only betting loses over the full dataset. In the three-season holdout it is essentially break-even; the interval is wide and includes both a loss and a modest profit. This is not evidence of a durable edge.

## Favourite probability bands
| Normalized favourite probability | Development n | Development ROI | Holdout n | Holdout ROI |
|---|---:|---:|---:|---:|
| 30–40% | 5,462 | -5.19% | 1,596 | -0.54% |
| 40–50% | 10,316 | -1.24% | 3,032 | -1.01% |
| 50–60% | 6,723 | -2.70% | 2,241 | +2.04% |
| 60–70% | 4,690 | -1.82% | 1,353 | -0.36% |
| 70–75% | 1,635 | +3.19% | 533 | +2.88% |
| 75–80% | 1,236 | +0.18% | 420 | +0.14% |
| 80–90% | 1,361 | -0.68% | 408 | -2.19% |
| 90–100% | 105 | +3.51% | 27 | +1.85% |

The 50–60% and 70–75% holdout bands look mildly positive, but neither is statistically persuasive. Approximate 95% match-bootstrap ROI intervals:
- 50–60% band (n=2,241): -1.65% to +5.67%.
- 70–75% band (n=533): -1.90% to +7.64%.

These bands are descriptive slices, not strategies. They were examined after seeing the data, so selecting one because it is positive would introduce multiple-testing bias.

## Home / draw / away holdout baselines
| Outcome backed in every match | Actual hit rate | Mean normalized market probability | ROI |
|---|---:|---:|---:|
| Home | 44.19% | 44.27% | -5.60% |
| Draw | 24.93% | 24.65% | -2.49% |
| Away | 30.87% | 31.08% | -8.99% |

These are not recommended strategies; they show that always backing one outcome category does not overcome the price.

## What this says so far
1. The closing market is a strong baseline. Favourite hit rate alone is misleading; price determines profitability.
2. There is no validated profitable favourite-probability band yet.
3. Apparent positive slices are small/uncertain and require a genuinely pre-specified test on later data.
4. Match-level bootstrap intervals do not adjust for clustering by league, season or team and should be treated as approximate.
5. The correct-score top-seven method remains untestable with this dataset because correct-score prices are absent.

## Next research steps
1. Compare Pinnacle and Bet365 closing odds on exactly the same matches; test whether best-price selection changes ROI.
2. Test probability calibration by home/draw/away and favourite/underdog status with proper reliability metrics.
3. Check whether any candidate pattern repeats across leagues and individual seasons, with minimum sample sizes and uncertainty intervals.
4. Only after a pattern is specified, test it on an untouched later season or prospective odds log.
5. Do not promote a rule based on in-sample ROI or a single positive subgroup.
