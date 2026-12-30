# Phayra Mac 10.1.38 · Trailing exit and Working Range audit

Prepared from the verified 10.1.37-alpha-controls source. Recorded on 30 December 2026 IST for the research period ending 29 December. Package verification is complete in isolation. Mac installation, Groww order permissions, broker acceptance of live changes, fills and local model execution remain unverified.

## Scope of the approved change

The latest instruction supersedes target-only exits for new Alpha automatic and manual intraday buys across the four independently authorized feeds. Every live switch starts off. Alpha remains the sole NSE CASH MIS order and exit owner. No change to Android, Beta, Fixed 40-factor scoring, Forecast, Working Range selection, confirmation, entry prices, budgets or GTT management.

After Alpha knows the terminal average fill it starts a local trail at a gain of at least 0.60%. A fresh trade at or below 99.90% of the highest observed price after activation triggers an attempt to reprice the same outstanding target sell to a checked bid. The threshold rounds down to the next valid tick. There is no initial stop. The original sell can fill before activation or before the change. Price-only modification uses Groww's documented order/modify endpoint. Market data use the NSE CASH quote. See https://groww.in/trade-api/docs/curl/orders and https://groww.in/trade-api/docs/curl/live-data.

Order identity, account, remaining exposure, held inventory, overlapping orders and quote quality must be reconciled. A persisted pending transition blocks a blind retry. Review any uncertain response or unfilled revised limit. Entry disablement leaves exit supervision running. The original 15:10 timed close path takes priority. The Mac must be running and connected. Missed prices, gaps and unfilled limits remain real risks. No broker-held stop or guaranteed execution. Never revert versions with an unresolved position.

## Research register

Six overlapping export files across three end dates yielded 95 distinct alerts from eight sessions. Repeated export rows were removed. Stock-day repeats within the live app remain in the all-alert analysis. The first six dates have stale or undated universes. Two days have partial coverage. Data quality precludes a clean production comparison.

- Median time from preceding qualification to publication was 97.587 seconds. The price declined for 62 of 95 alerts during that interval. The wait includes discovery and two-stage confirmation. No screen delivery or order latency inferred.
- 76 complete 30-minute sampled paths, 35 target touches, 27 target before downside, 28 downside before target and 21 neither. The downside reference is analytical. A 0.60% move from publication was sampled on 46 covered alerts. These paths cannot reconstruct actual fills, a narrow trailing stop or returns.
- Detailed timing from one historical session attributes 67.4% of combined confirmation wait to discovery. Four stock-day pairs have coverage both from first pass and from publication. Test earlier watch visibility and sweep timing without changing qualification.
- The 2,187 exploratory filter combinations yielded 901 distinct alert sets. Every apparent perfect score had five or fewer covered alerts. The 120-second / prior-high distance / VWAP trial kept 15 of 27 target-first cases and missed 12. Do not promote.
- Unresolved research items include missing index coverage, historical candle recovery, partial coverage and data rejects. Verify time attribution on the full retained history.

The optional isolated Working Range lab exports pseudonymous closed-session timing and coverage. It can register an hourly local Ollama review from 18:00 to before 07:30 IST. Missing or unresolved local exposure blocks the job. The model can abstain or select a constrained research comparison. Prospective results use later eligible sessions and remain subject to independent review. There is no model-driven release or trading authority.

## Verification record

- Source manifest has 316 entries. The standalone patch reproduced the package byte for byte from the previous source.
- 1,165 offline tests passed separately on Python 3.12 and 3.13. Synthetic broker tests include the four automatic and manual paths, partial fills, precision, failed readback, duplicate prevention, inventory conflicts, stop and restart, and timed exit.
- The v10.1.38 verifier passed 25 authenticated loopback checks on each of v10.1.36, v10.1.37 and v10.1.38 with background jobs disabled. The archived export integration test preserved original database bytes. No live orders were used.
- Mac ZIP SHA-256 `a2a80119df285df9a5e87bd218bf9b0eb36b562014d561825654f538aa2caf18`
- Manifest SHA-256 `859151c497aacecd406c2f2afb9ae639155e9bac42d1815141fcf7b9547ba507`
- Incremental patch SHA-256 `1c1ee3732a8580da55782d6d2ceee90a2fbf117a5226dc92f7f7850e9521223d`

Only aggregate findings and release references are recorded here. Raw data and review files stay private.
