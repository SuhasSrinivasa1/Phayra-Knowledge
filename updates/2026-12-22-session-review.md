# Phayra Mac research review · 22 December 2026

**Status** · Evidence through the 17:44 IST review. The [16:06 aggregate](2026-12-22-1606-lab.md) remains a separate historical snapshot. This review adds session diagnostics and proposed tests. No release, strategy change, execution or profitability claim follows from these results.

## What the session established

The private export identifies v10.1.13. Its 1,129 recorded observation verdicts across 64 symbols agree with an offline replay of the [archived source](https://github.com/SuhasSrinivasa1/Multify/tree/2cfc66a47635accfa3955649a04790776724f183/desktop/releases/v10.1.13) using the saved features and pattern labels. This checks gate logic, without independently validating the upstream quotes or every input calculation. Of those observations, 237 passed at least one strategy gate. The 48 recorded alerts map to 41 observations and 25 symbols. Retain all 12 repeats and count only the first alert per symbol, strategy and day in the primary table. Results across strategies can depend on the same underlying price path.

| Strategy | Alerts | First | Covered at 30 min | Reached +0.50% | Target first | Stop first | Neither | Covered at 60 min |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Live Momentum | 28 | 20 | 13 | 9 | 3 | 1 | 9 | 10 |
| Working Range | 10 | 6 | 4 | 3 | 2 | 1 | 1 | 3 |
| Candles | 10 | 10 | 6 | 0 | 0 | 0 | 6 | 3 |

The middle four outcome columns use only the 30-minute covered subset. +0.50% is an overlapping diagnostic through the first sampled exit or horizon, whichever occurs first. The other three columns are mutually exclusive. The reference is the alert's recorded last price. The common target is approximately 1.1161%, with 1% stop distance in Range and 2% in the other strategies. These are shadow thresholds. No executable fill is established.

- The monitor requires symbol-specific price receipts within 180 seconds of each end and gaps at most 240 seconds apart. All ten pre-noon first alerts had an interior gap over 240 seconds. The 23 covered first alerts came from 17 symbols, all after noon. Omit unresolved cases from rate denominators and publish coverage by time.
- All 130 completed evaluation sweeps flagged the 17 December instrument list as stale. Seven master requests returned HTTP 403 and four last-price requests returned HTTP 429. Median and 90th-percentile completed scan durations were 94.09 and 269.66 seconds. Investigate refresh and lawful data access before raising traffic. Protect execution and reconciliation capacity.
- The separate next-session summary reported 20 technical candidates, zero equity records, zero institutional records and zero news candidates. Historical news exists. Treat missing context as unknown.

## Sensitivity to entry and price sampling

For each of the 36 first alerts there were five complete five-minute bars starting at the next boundary and ending inside the 30-minute window. This covers 25 minutes and omits the partial bars on both edges. On exactly these bars compare the same thresholds anchored to different prices. Counts are target first / stop first / neither. Gap stops are included in the stop count. There was no bar with unresolved first touch in this cohort.

| Strategy | Alert price | Next open | Next open plus 5 bp |
|---|---:|---:|---:|
| Live Momentum | 7 / 1 / 12 | 3 / 2 / 15 | 3 / 3 / 14 |
| Working Range | 1 / 3 / 2 | 1 / 3 / 2 | 0 / 5 / 1 |
| Candles | 1 / 0 / 9 | 1 / 1 / 8 | 1 / 1 / 8 |

Both sampled Range target cases became modeled stops at next open plus 5 bp. In one, changing the reference to the next open alone changed target first to stop first on the same bars. In the other, the sampled target came after the last complete bar and the assumed entry slippage changed the bar result from neither to stop. These comparisons isolate sensitivity to the observation window and the reference. Keep sampled prices, modeled entries and any verified fills in separate records. Never use excursions after a simulated exit as pre-exit features.

## Three proposed comparisons

1. **Live Momentum** · Six of the nine +0.50% cases failed to reach the sampled target. Four of those six were below the reference at the last sample. Compare current volume relative to the preceding 20 bars with relative volume for the same clock slot over prior sessions. Test index and sector relative strength, breadth, spread and extension above VWAP individually before combining them. Measure how often early gains persist.
2. **Working Range** · The current RSI and EMA requirements select strong continuation. All six first symbols also had a Momentum alert at some point during this session. Compare the baseline to a pullback followed by a reclaim. At the decision timestamp record remaining room to known resistance, spread, delay and movement since qualification in ATR units. Keep the existing target/ATR ≤ 0.75 variant exploratory. Its separate published forward 30-minute row contains just four modeled entries across 29 matched opportunities in three days. Do not combine those candidate counts with this alert cohort.
3. **Candles** · Eight bullish engulfing patterns and two bullish hammers qualified twice using the same completed 15-minute candle. Five alerts were below the pattern high. Compare each pattern separately against a later completed five-minute close above the high, then test volume and a retest separately. Measure lost opportunities and entry delay as well as first touches. A repeated scan can confirm persistence without confirming a new candle.

## Model and evidence design

The diagnostic model responded successfully. Of 18 recorded research cycles, 13 failed reference validation, four had JSON decoding errors and one reported an HTTP error. Zero research hypotheses were saved. The lab retained 24 designs, zero tagged as local model proposals. The 24 definitions in the earlier public aggregate all use the Range baseline. These results establish a working inference path and a gap in validated research. They establish no weight update.

- Keep reference checking mandatory. Supply a small packet for one strategy and market state at a time. Restrict reference fields to the supplied IDs, bind quotes to verified excerpts in code, verify claim relevance and log failure stages. Separate source discovery IDs from evidence IDs. Allow an explicit abstention.
- Preserve the as-of issuer mapping, filing revision, exchange dissemination time and first verified ingestion time. Use the later timestamp for eligibility. Compute sector-appropriate financial ratios, technical features, breadth, trend, volatility, liquidity and event status deterministically. Carry missing, stale and conflicting evidence separately. For Indian exchange disclosures see [NSE financial results](https://www.nseindia.com/companies-listing/corporate-filings-financial-results) and [announcements](https://www.nseindia.com/companies-listing/corporate-filings-announcements). For schema constraints see [Ollama structured outputs](https://docs.ollama.com/capabilities/structured-outputs).
- Maintain independent baselines and matched controls for each strategy. Preserve accepted, rejected, repeated, censored and ambiguous cases. Store setup, market context, feature version, hypothesis, counterexamples, coverage, costs, uncertainty and invalidation reason. Retrieve earlier eligible cases only. Model output is an explanation or a falsifiable proposal.
- Lock comparisons before evaluating later dates. Group by day and symbol, avoid overlapping training and test windows, report misses, cost sensitivity and adverse outcomes by market state. The 20-day and 100-match milestones trigger review only. Require independent validation in every claimed state and abstain on unknown or unsupported conditions.

**Source map** · Under desktop/consolidated, see live_research.py and consolidated.py for gates and confirmation, outcome_monitor.py for sampled coverage, experiment_runner.py for bar paths, research_governance.py for reference checks, autonomous_lab.py for design scope and next_session.py for equity context. See the [earlier replay limitations](../audit/2026-12-22/website/research.md).

**Boundary** · Research only. Preserve Android history, Fixed 40, Forecast, Alpha-only execution and protection, read-only Beta, GTT, stop-loss and order reconciliation. Private evidence stays outside this repository.
