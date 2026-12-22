# Website research and replay audit

## Corrections to historical interpretation

The [December 17 review](../../../knowledge/reviews/2026-12-17-autonomous-lab.md) describes 454 observations, 328 distinct observation buckets and 22 designs with zero forward days at that time. The tested archive uses a day, symbol and 15-minute bucket in prepare. Its evaluator uses the first eligible symbol per day per comparison and horizon, requires a complete 5-minute path, labels dates after registration as forward, and gives no-entry opportunities a zero return. The 90-day loader is capped at 100,000 observations. Raw counts and timestamps from the original installation are still missing.

Four public lab snapshots contain **312 rows and 142 distinct row states across 24 design definitions**. [Cohorts](lab-cohorts.csv) and [all unique result states](lab-results.csv) retain every origin and original zero-based row number. The December 17 saved aggregate normalizes to the same ff86ea8975a8 record. Its formatting differs. Never add snapshot totals, horizons or design arms together. Day and matched maxima below are per result. Forward is a source label. Independence and model origin cannot be certified without the registration database and event rows.

| Commit date | Forward groups | Maximum days | Maximum matched | Source |
|---|---:|---:|---:|---|
| Dec 17 | 0 | — | — | [0de67eb](https://github.com/SuhasSrinivasa1/Phayra-Knowledge/commit/0de67eb6dc1da572e72ecfb10e01bbb90a79bc93) |
| Dec 19 | 44 | 1 | 9 | [d2dfde6](https://github.com/SuhasSrinivasa1/Phayra-Knowledge/commit/d2dfde6c1b82b5834e9c20cc13993236cc569320) |
| Dec 20 | 44 | 1 | 9 | [f01c1ba](https://github.com/SuhasSrinivasa1/Phayra-Knowledge/commit/f01c1ba7a3fa510ce7cb4a66724db5caeb7d197b) |
| Dec 21 | 48 | 2 | 25 | [e697ee0](https://github.com/SuhasSrinivasa1/Phayra-Knowledge/commit/e697ee04c90136f7d0f374ad2493d86203c2ee4d) |

For the Range target/ATR ≤0.75 gate at 30 minutes, the initial exploratory report contained 7 matched opportunities and 3 challenger entries. Simulated net per opportunity was +0.370948% versus +0.031336% baseline. The December 21 snapshot contains 22 forward-labelled opportunities across 2 days, 2 challenger entries and 20 abstentions. Its means were +0.078686% versus −0.361817% baseline. Assumptions in experiment_runner.py are 20 bps round trip and 5 bps slippage on each side. The public rows omit unknown and censored counts. No model quality, causal advantage or realized result follows. No result meets the 20-day and 100-matched-opportunity review floor.

The [December 20 publication replay](../../../handoffs/2026-12-22-phayra-gpt6-transition.md) is separate. All 19 daily-peak classifications on December 17–18 were censored. At 30/60 minutes the original population matched 16/19 and 15/19, Early 4/9 and 3/9, Pullback 9/13 and 6/13. Short Exhaustion coverage and exact costs for that replay remain unverified. Differing populations, sparse observations and missing daily paths prevent ranking strategies or diagnosing late publication.

## Reproduced limitations in v10.1.13

1. **Post-exit excursion leakage.** experiment_runner.py simulate at lines 47–60 stops its exit loop but computes excursions, path end and +0.50/+0.55 flags over the full remaining sequence. In a synthetic test using one-percent thresholds, the first OHLC bar (100, 100.2, 98, 99) hit the stop. A later bar (99, 115, 98, 110) still raised reported favorable excursion to 14.94253% and both flags turned true. This does not show a corresponding bug in exit-price arithmetic. Report open-position excursions and post-exit moves separately. The exit bar itself can be ambiguous.
2. **Same-bar ambiguity.** A single (100, 102, 98, 100) bar with the same fixture thresholds produced AMBIGUOUS_ASSUME_STOP. experiment_runner.py line 167, autonomous_lab.py line 141 and replay.py line 193 fold this assumption into stops. Preserve it as a stress scenario. Primary first-touch analysis must keep unresolved bars separate unless finer evidence orders the touches.
3. **Clock and sample differences.** outcome_monitor.py assess uses the whole receipt-sample horizon. Keep it as a horizon metric. Distinguish receipt from exchange time and publication from first eligible observation. A candidate replay cannot establish actual fills or the outcome of unobserved opportunities.

These tests used synthetic local data. No source changes were made. Before a validation rerun, secure the raw bars, eligibility failures, model registration dates, original publications, horizon maturity, direction and cost assumptions. Use identical eligible populations for Original, Long Early, Long Pullback and Short Exhaustion. Preserve zero candidates, missing paths, ties and post-exit movements as distinct states.
