# Android implementation, decisions and safety

[Source root](https://github.com/SuhasSrinivasa1/Multify/tree/204496cd253eae52bc795e1cc4700cdf2112b173/app/src/main/java/com/multify/traderpro) for the paths below. [Learning manifest](learning-manifest.csv) pins original governance, changes, experiment tables, fixtures and all 28 source notes by SHA-256. [Open issues](open-issues.csv) preserves all 21 issues, including seven P0 items. No issue is closed by this audit.

## What is frozen

The current owner direction freezes the Fixed 40 factors, completed 15-minute production inputs, PRIMARY confirmation, original target and SELL/trailing policy, and freezes Forecast. Do not edit, rebaseline or build without explicit permission. Preserve the original Working Range comparison. New challengers have no order authority.

**Current lock passed. Exact historical parity remains unresolved.** At 204496cd the read-only strategy checker passed its 365-file scope. The governance checker reported 21 artifacts, 21 issues, 40 expressions, 57 variant/horizon rows and five synthetic replay cases. The v10.1.0 workflow's Fixed region and Settings comparison against fbdd99fa7ced8d18f1d41675ff97664b287db7e5 passed. None of these compares every dependency to the original v7.4.1 behavior.

[Legacy lock comparison](fixed-lineage.csv) uses the legacy workflow's inclusive marker and trailing newline rule. Eight of 12 Fixed entries match the original manifest. Four differ. One of five older v7.7.2 input-manifest entries matches. The original manifests are preserved.

| Difference | Verified interpretation |
|---|---|
| FixedLocalStrategyEngine.kt | [3fcbea32](https://github.com/SuhasSrinivasa1/Multify/commit/3fcbea325a301404fcc5664b1f3a0f11bcb35cc7) changed time parsing, completed candles, session VWAP and opening range. [658011dd](https://github.com/SuhasSrinivasa1/Multify/commit/658011dd93c5c19cbe19b9fb8ad857cb2226078c) changed the RSI vote. Above 75 with non-rising or unavailable slope the later file applies −0.30 before the trend case. The older file checked trend first and otherwise applied −0.18 above 75. |
| FixedForecastQualityPolicy.kt | [e1eca597](https://github.com/SuhasSrinivasa1/Multify/commit/e1eca5972f5696c83a92791105b6a892176473ae) rejects missing or non-finite spread instead of substituting zero. Both engine and quality files already had these differences in v9.0.71 and are byte-identical between that snapshot and the checked v10.1.0 tree. |
| FixedRecommendationStore.kt | Event-ID replacement, archive reads, observation price and immediate display are among changes versus the earlier file. A repeated symbol can represent a new event. |
| TradingRepository.kt protected region | Differs from the legacy manifest. The v9.0.71 to v10.1.0 regional diff is one added sweep completion timestamp argument in passive equity pulse capture. Do not infer identical end-to-end behavior merely from unchanged vote code. |
| Input dependencies | Hot data cache, API factory, API definitions and budget policy differ from the v7.7.2 manifest. FixedScanPerformancePolicy matches. |

The canonical contract still names [ca0eecaf](https://github.com/SuhasSrinivasa1/Multify/tree/ca0eecaf63d2cc3500e11fd73f8de9bf2d87e39f), the October 21 reference export, 107 learning calls, 1.1161043030113955% target reference and a strict price floor above ₹100. Resolve the intended golden reference with the owner before any equivalence claim. Preserve both sides and compare timestamped frozen fixtures. No automatic revert.

## Runtime map and unresolved exposure

| Path | Verified source behavior and acceptance question |
|---|---|
| Compose, TraderViewModel, TradingEngineService, workers and data/repository/TradingRepository.kt | UI and workers share repository state. Fixed builds verified history at 15 minutes around line 5514. Validate worker exclusivity, timing, recovery, feature provenance, publication and quote age on a device. |
| data/network/GrowwApiFactory.kt and BetaReadOnlyInterceptor.kt | Distinct Alpha/Beta clients and wire audits. Beta permits GET for live data, historical candles and user detail plus a token-authentication POST. No trading or inventory route is allowed by this interceptor. The shorthand “GET only” is incomplete. Alpha exclusively executes and protects. |
| engine/HardStopLossPolicy.kt and SteppedTrailingPolicy.kt | Common CNC long stop −2% from actual average fill. Arm at +0.55%, protect +0.50%, second trigger +0.75% protects +0.60%, then +0.10 percentage point steps. Do not substitute the older +0.65% illustration or promise execution at the trigger. |
| engine/WorkingRangeCandidatePolicy.kt, WorkingRangeEntryMomentumPolicy.kt and WorkingRangeExitPolicy.kt | RSI ≥75, RVOL ≥1, green volume ≥0.80, acceleration −0.50 to 30, target ≤1.60 ATR, ≥38 minutes left, age ≤36 minutes, drift ≤1.60%, two distinct confirmations within five minutes plus alignment/slope checks. Separate entry gates and −1% full-exit stop. No common profitable ratchet. Preserve the benchmark. |
| engine/GttProtectionReadinessPolicy.kt, BuyGttConflictPolicy.kt and TradingRepository.kt | Verified requires an identified server-side hard/trailing GTT, ACTIVE or OPEN. Null/missing is unverified. Critical alerts and triggered-child reconciliation exist around lines 13051 and 13757. Exercise actual unknown IDs, delayed fills, cancellation, insufficient shares and restarts before acceptance. |
| Forecast and research routes | forecastLiveUnlocked returns true at line 4145. The guard at 8351 alone cannot enforce its stated five sessions. Settings and safety checks exist at 8435–8456. Frozen does not prove disabled. Univest ENTRY calls a Fixed-toggle route at 6878/6962. Working Range has a separate order policy around 8881/8921. Manual MIS short exists at 9782. All are code capabilities only. Leave toggles untouched pending owner review. |
| Persistence and data recovery | Room, preferences, journals and dedicated research stores carry different state. TradingRepository.kt lines 15664–65 and 16391–94 distinguish daily diagnostics from portable DB backup. Reconcile external holdings independently of a zero app-owned count. |

## Incident register

- **Historical parallel BUY review.** A global lock, deferred GTT, a shared activity flag and monitoring without verified protection were reported risks. Preserve per-symbol coordination, atomic cash and exposure reservation and protection priority. Historical evidence does not close any current failure path.
- **v9.0.11.** A prior note reports an actual stop before a later hypothetical recovery. A subsequent signal was generated at 10:21:08, published at 10:23:41, a cycle selected another candidate at 10:23:42, and notification followed at 10:23:50. Treat this as a scheduling investigation. Duplicate local state and polling of a cancelled GTT after zero broker quantity require order, fill and child-order evidence. No proof of a rejected second BUY.
- **November 20.** One reported closed loss, two extended confirmations without verified BUYs and a later signing mismatch. Retain the broker-summary category separately from simulations. Require contract notes for cost reconciliation.
- **November 24–26 and December 11.** Authentication and exchange archive denials, installation with zero previous sessions versus 23 previously observed, zero-byte export risk and five empty research databases. Never uninstall or clear data before an independently verified restore.
- **December 15–16.** A target predating publication by 34 seconds invalidated a later target claim. A subsequent idle-period note counted 83 skips labelled verified empty while the underlying flag was false. This does not establish safe empty inventory. No live protection success rate can be derived from zero tracked holdings.

See [decision provenance](../evidence/decisions.md) and [release criteria](../acceptance.md) before development.
