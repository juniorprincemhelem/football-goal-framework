# Over/Under 2.5 Market Test
Date: 2026-12-04

## Data coverage
- Both average closing prices for Over 2.5 and Under 2.5 (Avg>2.5 / Avg<2.5) were available for 19,133 matches before intersecting with the valid Pinnacle 1X2 sample.
- Paired analysis with valid Pinnacle 1X2 prices: 19,131 matches.
- Coverage is concentrated in seasons 2019/20–2024/25.
- Development: 2019/20–2021/22 (9,521 matches).
- Holdout: 2022/23–2024/25 (9,610 matches).
- The two-way implied probabilities were normalized by their sum to remove the over/under margin.

## Market favourite results
| Period | Matches | Over 2.5 actual rate | Market favourite hit rate | Favourite ROI | Mean O/U margin |
|---|---:|---:|---:|---:|---:|
| Development | 9,521 | 52.63% | 58.50% | -3.32% | 5.46% |
| Holdout | 9,610 | 54.25% | 58.44% | -3.61% | 5.42% |

Always backing Over 2.5 in the holdout returned -4.23%; always backing Under 2.5 returned -7.14%. The market favourite performed better than either fixed side, but still lost.

## Probability quality on holdout
| Approach | Log loss (lower better) | Brier (lower better) | Accuracy |
|---|---:|---:|---:|
| Normalized O/U market probability | 0.66982 | 0.23860 | 58.44% |
| Previous-five form model only | 0.68444 | 0.24569 | 55.12% |
| Market-only logistic recalibration | 0.66952 | 0.23846 | 58.54% |
| Market + previous-five form + Elo | 0.66992 | 0.23865 | 58.50% |

The simple form/Elo features did not improve the market probabilities. Market-only recalibration made a negligible improvement; adding form features made the scores slightly worse.

## Value-selection check
Using the market-only recalibration, we calculated estimated expected return for Over and Under at the recorded closing odds. No holdout match produced a non-negative estimated edge for either side. Therefore, the model did not generate a bet under a zero-edge threshold.

## Conclusion
The O/U 2.5 closing market is a strong benchmark. A simple recent-form/Elo model does not beat it, and the market favourite still loses after the margin. No O/U strategy passed the test.

## Caveats
- Average closing odds are not guaranteed to be available to every customer at the quoted price.
- Only the 2019/20–2024/25 period has consistent O/U closing-price coverage in these files.
- The feature model is deliberately simple and should not be mistaken for a complete team-strength or expected-goals model.
- Do not infer an exploitable edge from hit rate alone.
