# Top-7 Correct-Score Method — Prospective Tracking Protocol
Date registered: 2026-12-06

## Purpose
Prospectively evaluate the user's proposed top-7 shortest correct-score odds method without changing its rules after seeing results. This is an exploratory test, not a validated betting strategy.

## Frozen selection rules
1. Use the bookmaker's pre-kickoff Correct Score market.
2. Sort listed exact scorelines by decimal odds ascending (shortest first).
3. Select exactly the first seven scorelines. Exclude "Other" unless it is tied at rank 7; resolve ties consistently by retaining all tied scorelines and flagging the sample as non-standard.
4. Classify each selected scoreline by total goals:
   - Low: 0, 1 or 2 total goals.
   - High: 3 or more total goals.
5. Apply the supplied rules:
   - 4+ high-goal scorelines: Over 2.5 primary.
   - If 1:1 is ranked #1, test Over 1.5 / BTTS Yes as secondary alternatives; do not silently replace the primary rule.
   - 4+ low-goal scorelines: Under 3.5 primary.
   - Under 2.5 only if at least 5/7 are low and 1:1, 0:0 or 1:0 leads the ranking.
   - 1:1 ranked #1 or #2: record Double Chance / goal-line idea as a separate exploratory signal; it is not a defined side-selection rule until the side-selection logic is specified before kickoff.
   - 3–3 split or otherwise borderline: pass. If the user's example mentions 3 vs 3 with a seventh scoreline at 4 goals, record the actual seven and apply the stated no-bet rule.
   - No straight 1X2 bets.
6. Record all qualifying and non-qualifying matches, including passes. Never omit losses or retrospectively change the selected market.

## Required pre-match record for every fixture
- Match, competition, kickoff time and timezone.
- Bookmaker and timestamp of odds capture.
- Full correct-score list as displayed, including odds and any "Other" entry.
- Ranked top seven and the low/high classification.
- Rule triggered, selected market, and available odds.
- Independent team news / lineup status and any relevant context.
- Closing price if obtainable; note whether it differs from captured price.

## Outcomes and evaluation
Record final score, market result (win/loss/push), decimal odds, one-unit flat-stake return, and whether the selection was voided or unavailable.
Report results by market and rule, plus the full sample including passes.
Track hit rate, ROI, sample size, average odds, confidence intervals and calibration where probability estimates are available.
Do not treat a small hit rate as proof of value. Compare ROI against the market's implied probability and account for bookmaker margin.
Avoid parlays in the primary evaluation: score every leg as a separate one-unit single. Ticket outcomes can be reported separately.
Do not tune thresholds or market substitutions on the same sample used to claim success. Use a later untouched period for validation.

## Existing evidence supplied by user (not independently verified)
The user reports a 24-leg multiple (Ticket ID 978713, dated 2026-12-05) and aggregate results:
- Under 3.5: 5-0-0
- Double Chance X2: 1-0-0
- Over 2.5: 7-0-2
- BTTS Yes: 2-0-1
- Under 3.0: 1-1-0 (one win, one push)
- Goal-line / non-1X2 combined: 16-1-3
- Straight 1X2: 0-0-4
The reported categories sum to 24 selections, but the supplied summary does not include each match's exact top-seven odds, bookmaker, market price, or full scoreline. These figures are therefore provisional user-reported observations, not an independently auditable backtest. A 24-leg accumulator losing does not validate or invalidate each individual rule.

The user also reports screening 26 fixtures in three batches, but no complete per-match pre-match records or outcomes were supplied here. These are not counted as a validated prospective sample.

## Current status
No historical correct-score odds dataset has yet been established in the repository. Prospective tracking requires timestamped pre-kickoff screenshots or a complete odds export from the user's bookmaker. Do not reconstruct missing odds after kickoff.

## Decision standard
The method is not promoted unless it demonstrates positive flat-stake ROI at realistic obtainable prices, sufficient sample size, repeatability across competitions/time periods, and out-of-sample confirmation. "No bet" is an acceptable result.
