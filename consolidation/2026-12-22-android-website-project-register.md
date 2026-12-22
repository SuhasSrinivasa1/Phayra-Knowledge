# Multify / Phayra consolidated project register — 2026-12-22

## Scope and evidence standard

This register consolidates the project information that is currently accessible through project files, prior project conversation summaries, and GitHub branch/commit metadata. It is deliberately a **catalogue and handoff**, not a claim that every historical APK binary, raw log ZIP, or every message in every chat has been uploaded.

Evidence labels:
- **GitHub verified**: branch or commit was retrieved from the connected GitHub repository during this task.
- **Conversation-recorded**: a prior project response recorded the build, CI result, checksum, or benchmark; it has not been independently re-run in this handoff.
- **Not available here**: exact artifact bytes, raw logs, or full chat transcript were not accessible for upload during this task.

## Repositories

### Android application
- Repository: `SuhasSrinivasa1/Multify`
- Repository URL: https://github.com/SuhasSrinivasa1/Multify
- GitHub branch search confirmed a substantial historical branch inventory, including v4/v7/v8/v9 development lines.
- Known recent Android branches include `v9085-candle-independent-intelligence-20261215` and the many v9.0.9+ branches listed below.
- This repository is the source-history location for Android Multify Trader Pro.

### Website / Mac application
- Repository: `SuhasSrinivasa1/Multify`
- Source branch: `phayra-mac-v10.1.13`
- Source archive commit: `2cfc66a47635accfa3955649a04790776724f183`
- Source archive: `desktop/releases/v10.1.13/Phayra-v10.1.13-Public-Source.zip`
- Branch URL: https://github.com/SuhasSrinivasa1/Multify/tree/phayra-mac-v10.1.13
- Commit URL: https://github.com/SuhasSrinivasa1/Multify/commit/2cfc66a47635accfa3955649a04790776724f183
- A separate branch `v1010-phayra-autonomous-20261216` is present in the GitHub branch search results.
- Preserve the website/Mac code and its learning separately from Android production strategy history. Do not assume feature parity.

### Research / project knowledge
- Repository: `SuhasSrinivasa1/Phayra-Knowledge`
- URL: https://github.com/SuhasSrinivasa1/Phayra-Knowledge
- Existing handoff branch: `handoff-2026-12-22-gpt6-transition`
- Handoff commit: `9503e1dbe8ef897218138790a498e3ac1b056a45`
- Handoff document: `handoffs/2026-12-22-phayra-gpt6-transition.md`
- Earlier autonomous lab review: `knowledge/reviews/2026-12-17-autonomous-lab.md`
- Research commit: `17b94af6c4b7e0f1e18b808118c7d26d08a4b416`

## Android version and build inventory

The following inventory combines confirmed GitHub branch names with build details preserved in accessible project conversation records. A branch is not automatically proof that a distributable APK was built or installed. CI/build statements below are historical reports unless a CI run is explicitly linked.

### Older Android releases and major milestones

| Version | Evidence available | Details |
|---|---|---|
| v5.0.0 | Conversation-recorded build | CI run 38029939220; commit `7fc1c30d2c488bc9d5f02e0b9a5ac4425f97aa0e`; SHA-256 `d2699c71d26db49e28e9ffe741fc33da134249b3709d9694b9a379f7a791b16a`; debug-signed installable APK. |
| v6.9.0 | Conversation-recorded build | Version code 690; CI run 38771638661; SHA-256 `f03cab32cf5da44f3a7123bba8aa7a300904832f0b38119bfdcfa9452ce7ec00`. |
| v7.6.2 | Conversation-recorded build | Fixed Priority; SHA-256 `64c40cd0b39eea1c6bbc7583de0242680f8371a57dee54aa874bb01e6bb3698e`. |
| v7.7.2 | Conversation-recorded build | Version code 772; CI run 39967768268; commit `f0f1d15ba15f5935227c5a0af455f663351965a2`; SHA-256 `4aabcfc3844c3aba5fda2d4a336c44c8f3d5f67a1067f547c4022baa54e1ca37`. |
| v7.9.17 | Conversation-recorded historical baseline | 19 Fixed calls; 10/19 reached +0.5%, 9/19 reached +1.0% in recorded favourable movement; not realized P&L and not necessarily target-before-stop. |
| v7.9.42 | Conversation-recorded build | Univest and Multify learning update; source-lock and backend tests reported passed. |
| v8.0.0 | Conversation-recorded build | Fixed Early Intelligence TEST; CI and protected source/backend/Android tests reported passed. |
| v8.3.4 | Conversation-recorded build | Version code 8340; CI run 42023983392; commit `8248f417f266ef232f00ad012ee5faa393c9ba6b`; SHA-256 `549101bdcc22fa5c268a60a9cd890f08fac403642e76013502b8448729ff7eb0`. |
| v8.3.9 | Conversation-recorded build | Version code 8390; CI checks reported passed; exact APK checksum not present in the accessible excerpt. |
| v8.3.17 | Conversation-recorded build | Version code 8398; CI run 43050394209; commit `cbc6bc3de71efb64243d101f60150c99130a7936`; SHA-256 `9f06a6537ab7b00f4c4eee42bfc4bb8c29e4a252b57c7330de995bff00dac49b`. |

### v7.9 development branch inventory (GitHub verified)

- `v7910-readiness-verified`
- `v7911-common-stop-one-percent`
- `v7911-common-two-percent-stop`
- `v7912-fixed-nonblocking-evidence`
- `v7913-forecast-completion-cache-fix`
- `v7914-learning-restore-io-batch`
- `v7915-fixed-first-api-scheduler`
- `v7916-alpha-beta-forecast-research`
- `v7917-fixed-first-async-market-hub`
- `v7918-fixed-entry-quality-forecast-recovery`
- `v7918-fixed-entry-quality-forecast-recovery-clean`
- `v7918-fixed-entry-quality-forecast-recovery-release`
- `v7919-beta-research-multipeak-fixed-protected`
- `v7920-gtt-fill-reconciliation-net-trail-fixed-forecast-diagnostics`
- `v7920-net-profit-sell-reconciliation-pre-spike-quality`
- `v7920-net-profit-sell-reconciliation-pre-spike-quality-fixed`
- `v7921-prespike-forecast-calibration-gtt-safe-monitor`
- `v7922-fixed-guardrails-forecast-calibration-gtt-safe`
- `v7923-visible-research-fixed-holds-forecast-publication`
- `v7924-fixed-section-forecast-fairness-provisional-watch`
- `v7925-alpha-ltp-cooldown-research-visibility-backfill`
- `v7926-forecast-close-session-calibration-replay`
- `v7927-fixed-restore-speed-forecast-visible`
- `v7928-forecast-news-persistent-learning`
- `v7929-multify-positive-beta-capture`
- `v7930-forecast-replay-candle-parser`
- `v7931-fixed-v791-parity-default-off`
- `v7932-nse-news-early-catalyst-learning`
- `v7933-univest-sameday-48-learning`
- `v7934-news-evidence-reliability`
- `v7935-price-band-fixed-shadow-experiment`
- `v7936-alpha-sparecapacity-5m-depth`
- `v7937-safety-price-news-alpha-headroom`
- `v7938-forecast-news-fixed-shadow-audit`
- `v7940-protected-parallel-buys-trail`
- `v7942-univest-multify-sameday-learning`
- `v7943-persistent-decision-evidence`
- `v7944-fixed-api-protection-latency`

### v8 development branch inventory (GitHub verified)

- `v800-dual-account-fixed-fast-test`
- `v801-diagnostics-forecast-univest-recovery`
- `v802-reliability-early-intelligence-test`
- `v803-fixed-execution-evidence-test`
- `v804-fixed-speed-and-candidate-monitor-test`
- `v805-fixed-entry-quality-peak-guard-test`
- `v806-fixed-repeat-qualification-test`
- `v807-gtt-reconciliation-ui-test`
- `v810-early-conviction-dual-lane-test`
- `v820-fixed-fast-only-test`
- `v830-fixed-dual-data-beta-alpha-test`
- `v831-muhurat-fixed-reliability-test`
- `v832-preopen-session-20261108-test`
- `v833-fixed-90s-scan-only-test`
- `v834-full-evidence-observability-test`
- `v835-circuit-aware-buy-test`
- `v835-five-percent-hard-stop-test`
- `v835-hard-stop-minus-5pct-test`
- `v836-gtt-wallet-test`
- `v837-fixed-baseline-gtt-recovery-evidence-test`
- `v837-fixed-scan-diagnostics`
- `v838-execution-cooldown-performance`
- `v839-budget-only-api-cooldown-audit`
- `v839-fixed-api-efficiency-wallet-free`
- `v8310-fixed-auto-buy-new-signals-only`
- `v8311-fixed-buy-independent-recovery`
- `v8312-final-fixed-late-entry-guard`
- `v8313-production-fixed-performance`
- `v8313-unified-fixed-api-and-buy-readiness`
- `v8314-independent-accounts-fixed-compat-production-candidate`
- `v8315-adaptive-dual-account-quotas`
- `v8316-account-api-telemetry-fixed-benchmark`
- `v8317-accuracy-api-cooldown-logs`
- `v8317-accuracy-api-stability-shadow`
- `v8318-export-research-stability`

### v9 development branch inventory (GitHub verified)

- `v9-master-validation-shadow-20261113`
- `v901-candle-data-and-beta-cooldown-20261116`
- `v902-fixed-speed-parity-prefetch-20261116`
- `v903-fixed-60pct-account-quotas-20261116`
- `v904-fixed-dual-account-recovery-20261116`
- `v905-independent-quote-history-routing-20261116`
- `v906-api-recovery-research-integrity-20261116`
- `v907-fixed-auto-buy-throttle-safe-recovery-20261117`
- `v908-beta-first-fixed-execution-freshness-20261117`
- `v908-fixed-scan-timing-guardrail-shadow-20261117`
- `v909-dual-window-api-governor-20261117`
- `v9010-univest-alpha-fixed-toggle-20261117`
- `v9011-execution-protection-entry-audit-20261117`
- `v9011-protection-minus3-fix-20261118`
- `v9012-monitor-reconcile-hardstop-3pct-20261118`
- `v9013-recommendation-consumption-fix-20261118`
- `v9014-protection-discovery-pacing-20261118`
- `v9015-nse-master-recovery-20261118`
- `v9016-beta-recovery-prefetch-20261118`
- `v9016-beta-sweep-recovery-20261118`
- `v9017-working-range-evidence-20261118`
- `v9018-operator-20261119`
- `v9018-operator-clarity-20261119`
- `v9019-recommendation-evidence-20261119`
- `v9020-working-range-toggle-20261119`
- `v9021-working-range-auto-buy-20261120`
- `v9021-working-range-autobuy-reviewed-20261120`
- `v9022-working-range-target-stop-momentum-20261120`
- `v9023-working-range-entry-band-scan-performance-20261120`
- `v9023-working-range-execution-range-20261120`
- `v9024-fixed-entry-timing-peak-safety-20261120`
- `v9025-working-range-always-visible-us-readonly-research`
- `v9026-independent-fixed-working-range-minus1-opening-watch`
- `v9026-working-range-independent-opening-momentum-20261120`
- `v9027-fixed-performance-safety-candidate`
- `v9028-manual-nse-alpha-fixed-trail`
- `v9029-manual-buy-sell-intraday-short-candidate`
- `v9030-all-engines-mis-intraday-candidate`
- `v9031-safe-reconciliation-api-test-20261121`
- `v9032-suhas-shree-manual-long-short-20261121`
- `v9033-large-cap-equity-six-month-low-20261122`
- `v9033-largecap-6month-low-eod-20261122`
- `v9034-multify-ui-6m-on-demand-20261122`
- `v9035-phayra-ui-6m-on-demand-20261122`
- `v9036-phayra-3m-6m-lows-20261122`
- `v9037-phayra-prior-low-screen-20261122`
- `v9038-phayra-market-cap-badges-20261122`
- `v9039-api-reliability-20261123`
- `v9040-beta-detail-capacity-20261123`
- `v9041-fixed-safety-reliability-20261123`
- `v9042-large-swing-low-pe-research-20261123`
- `v9043-large-watch-learning-20261123`
- `v9044-adaptive-lows-support-20261123`
- `v9045-amfi-candle-validation-20261124`
- `v9046-institutional-intelligence-20261124`
- `v9047-institutional-history-hourly-20261124`
- `v9048-disclosure-coverage-low-audit-20261124`
- `v9048-institutional-unclassified-cap-diagnostics-20261124`
- `v9049-research-clarity-audit-20261124`
- `v9050-master-session-validation-20261124`
- `v9051-archive-resilience-20261124`
- `v9051-nse-archive-recovery-20261124`
- `v9052-research-recovery-reliability-20261125`
- `v9053-diagnostic-export-recovery-20261125`
- `v9054-consolidated-research-20261125`
- `v9054-research-automation-cap-filters-20261125`
- `v9055-low-discovery-net-flow-20261125`
- `v9056-ownership-intelligence-20261125`
- `v9057-performance-checkpoints-20261126`
- `v9057-performance-evidence-20261126`
- `v9058-news-portfolio-intelligence-20261126`
- `v9059-portfolio-shadow-20261127`
- `v9060-reliability-recovery-20261127`
- `v9061-reliability-intelligence-20261130`
- `v9062-single-api-performance-20261208`
- `v9063-material-ui-20261208`
- `v9064-scan-reliability-evidence-integrity-20261209`
- `v9065-compact-price-cards-20261209`
- `v9066-entry-references-20261209`
- `v9067-evidence-continuity-20261210`
- `v9068-swing-market-context-20261210`
- `v9069-section-outcomes-20261211`
- `v9069-unified-outcome-intelligence-20261210`
- `v9070-p0-p3-working-range-research-20261211`
- `v9071-daily-top-five-research-20261211`
- `v9072-project-learning-benchmark-20261211`
- `v9073-replay-learning-gate-fix-20261211`
- `v9074-historical-learning-register-20261211`
- `v9075-replay-tests-in-learning-gate-20261211`
- `v9076-strategy-source-lock-20261211`
- `v9077-permanent-governance-20261211`
- `v9078-intelligence-preview-20261211`
- `v9079-performance-research-validation-20261214`
- `v9080-candle-research-20261214`
- `v9081-candle-news-research-20261214`
- `v9082-swing-entry-alert-research-20261214`
- `v9083-evidence-reliability-20261215`
- `v9084-range-alert-research-20261215`
- `v9084-reliability-performance-20261215`
- `v9085-candle-independent-intelligence-20261215`
- `strategy-baseline-v9.0.71-20261211`

### Other verified branch names

- `v4.6-wave1-shadow-apk`
- `v4.7-fresh-app`
- `v7.1-trail-gtt-recovery`
- `v7.1-trailing-gtt-recovery`
- `v630-realized-adaptive-trail`
- `v640-execution-telemetry-ui`
- `v650-trailing-reconciliation`
- `v660-live-hardening`
- `v670-profit-gated-trailing`
- `v680-final-adaptive-forecast`
- `v690-production-learning`
- `v700-major-long-engine`
- `v700-major-production`
- `v730-resilient-forecast`
- `v731-learning-restore`

This is a branch inventory, not a guarantee that every branch corresponds to a released APK. Some are test branches, parallel candidates, or source-only iterations.

## Android architecture learnings to preserve

- Fixed is the frozen production baseline. Keep its original 40-factor scoring, production timeframe/input definitions, confirmation, target and SELL/trailing thresholds unchanged unless the user explicitly approves a change.
- Forecast is separate and experimental; do not silently let Forecast background work consume Fixed's API or worker budget.
- Univest signals are research-only unless a separate explicit approved execution path exists. Ticker parsing, duplicate notifications and re-entry must not create unintended BUYs.
- Alpha is the only execution and protection account. Beta remains strictly read-only.
- Prioritize broker-side holding reconciliation, protective GTT verification, SELL recovery and explicit unprotected-holding alerts above discovery and research.
- Never blind-resubmit a BUY after an ambiguous response. Reconcile missing/null broker order IDs first.
- Never place a new app-owned BUY while an existing app-owned holding lacks verified protection.
- Preserve original hard stop and trailing policies for the version under test; distinguish code tests from broker-confirmed execution.
- A build passing CI does not prove live trading accuracy or profitability.

## Android research / log findings preserved from accessible project records

### v9.0.21–v9.0.23 replay
A prior deduplicated replay reported:
- 49 independent completed Fixed scans.
- 12 Fixed recommendation events.
- 1,030 Fixed candidate observations.
- 3 Working Range confirmed candidates.
- 8,598 actual broker network requests.
- 9 HTTP 429 responses.
- 1 broker-recorded closed trade: ASIANHOTNR, ₹326.50 BUY and ₹319.93 SELL; −₹584.73 gross and −₹719.57 after estimated costs.
- Median scan durations: v9.0.21 106.7s, v9.0.22 113.4s, v9.0.23 82.4s.
- Scope was 20 November 2026 only; these are not controlled multi-day comparisons.

### v9.0.81 / v9.0.83 December 15
Prior project analysis reported:
- Morning v9.0.81: 12 completed Fixed scans, 8 recommendations, 2,824 Groww requests, 4 HTTP 429, 18 candle setups, 0 Beta requests, 0 orders.
- Afternoon v9.0.83: 20 completed Fixed scans, 6 recommendations, 3,476 Groww requests, 5 HTTP 429, 56 candle setups, 0 Beta requests, 0 orders.
- Afternoon export covered approximately 12:50:45–14:19:15 IST; a gap existed between morning and afternoon.
- These exports did not include the full research database backup.

### v8.3.8 API diagnosis
Prior analysis reported a 12:25:01 IST HTTP 429 on `/v1/live-data/quote`; Alpha's preceding-minute count was 45 against a configured app ceiling of 210/minute. That proves a 429 occurred but does not establish the hidden broker-side quota that caused it. A 10-minute LIVE_DATA cooldown followed. Beta participated in discovery; no app-managed holdings or orders existed in that export.

### v9.0.51 overnight diagnostic
Prior analysis reported 220 Alpha requests, 4 Beta requests, 0 HTTP 429, 104 local governor waits totaling 24.5 seconds, 8 failed holdings requests, and no completed market session in the export. These figures are not a trading-session performance benchmark.

### Data limitations
- The project does not currently expose a complete raw v9.0.9-onward archive in the current task context.
- Existing analysis summaries do not substitute for missing raw ZIPs, full databases, or broker statements.
- Client receipt time is not verified exchange tick age.
- Sparse LTP samples do not prove continuous price paths.
- Censored outcomes are unresolved, not failures.
- Simulated returns are not realized P&L.
- Do not infer hidden Groww limits from local governor settings.

## Website / Mac Phayra knowledge — keep separate from Android

### Known source and runtime context
- Version: Phayra v10.1.13.
- Previously reported local source path: `$HOME/Phayra-Web/v10.1.13/desktop/consolidated`.
- Local service: `127.0.0.1:8765`.
- LaunchAgent: `com.phayra.intelligence.research`.
- Watchdog: `com.phayra.intelligence.research.watchdog`.
- On 2026-12-20, authenticated HTTP 200 was reported for `/range`, `/autonomous-lab`, `/live`, and `/next-session`.
- Previous tests reported 169/169 passed; not rerun as part of this handoff.
- Groww instrument-master and LTP connectivity were not conclusively verified.
- Local Ollama inference and persisted autonomous-lab execution were not conclusively verified.
- A prior LaunchAgent health report predates the final password rotation; current process health needs rechecking.

### Website research and feature status from prior project records
- Autonomous hypothesis generation and experiment execution: previously reported implemented.
- Chronological validation: previously reported implemented.
- Working Range formula comparisons: previously reported implemented.
- Autonomous challenger discovery: implemented within supported conditions.
- Next Session Watchlist: previously reported implemented.
- News watchlist: implementation reported, live verification pending.
- Missed-opportunity research: partial.
- Android Working Range parity: partial.
- FII/DII and equity research: data adapters available, completeness/verification required.
- Exact Fixed, Forecast and CFI engine migration: pending at the time of the prior report.
- Continuous LLM model-weight training: not implemented; local inference/research is not the same as training model weights.

### Website replay diagnostic — December 20
19 Working Range publications across December 17–18 were reviewed. All 19 were classified censored for daily-peak status because full-session coverage was insufficient. The replay had differing candidate populations and limited dates; it cannot establish a reliable winner among strategy arms.

| Strategy | Horizon | n | Matched | Censored | Targets | Mean simulated net % |
|---|---:|---:|---:|---:|---:|---:|
| LONG_EARLY | 30m | 9 | 4 | 5 | 0 | -0.126078 |
| LONG_EARLY | 60m | 9 | 3 | 6 | 1 | -0.406043 |
| LONG_PULLBACK | 30m | 13 | 9 | 4 | 2 | -0.167969 |
| LONG_PULLBACK | 60m | 13 | 6 | 7 | 0 | -0.734119 |
| ORIGINAL_PUBLICATION | 30m | 19 | 16 | 3 | 6 | -0.303594 |
| ORIGINAL_PUBLICATION | 60m | 19 | 15 | 4 | 6 | -0.364284 |

These are simulated net percentages, not realized P&L. Candidate populations were not matched. The data does not establish that Working Range systematically publishes after the daily peak.

### Autonomous lab — December 17 research record
- 454 raw technical observations.
- 328 distinct observation buckets.
- 22 registered designs.
- 0.75 ATR target-to-ATR challenger replay: 7 matched opportunities, 3 challenger entries, 3 sampled targets, 0 sampled stops, +0.370948% mean simulated net per opportunity versus +0.031336% baseline, using 20 bps cost and 5 bps slippage each side.
- Retrospective candidate-gate replay, not publication/entry parity; no independent forward days. Do not promote this threshold.
- Prior research suggested a minimum review gate of 20 independent forward days and 100 matched opportunities; not an automatic strategy promotion rule.

## Project-wide operating rules

1. Maintain two knowledge tracks: Android application/trading history and Phayra website/Mac research history. Cross-link, but never conflate their engines, data sources, or deployment status.
2. Keep raw private logs, databases, account IDs, order IDs, credentials, passwords, tokens, and unreviewed model outputs out of public GitHub.
3. Public GitHub repositories are currently used. Only sanitized aggregate data, reviewed source and public-safe documentation may be committed there.
4. Store private raw logs in a private repository or encrypted user-controlled archive; obtain explicit confirmation and verify repository privacy before any bulk raw-log upload.
5. Preserve original files; deduplicate overlapping exports by stable IDs, timestamps, and content hashes. Never delete the only copy.
6. Every benchmark must include denominator, date coverage, censoring, market session, cost assumptions, and whether it is observed, simulated, or realized.
7. Separate evidence from hypotheses. No invented timestamps, prices, fills, broker rates or outcomes.
8. No strategy promotion from retrospective small samples. Require chronological independent forward validation.
9. Do not alter Fixed, Forecast, SELL/GTT or trading code, or build another APK, unless explicitly requested.
10. Verify installation using source hashes, Git diff, test output and runtime evidence; never rely on a prior assistant assertion.

## Missing artifacts required to complete a true all-version/all-log archive

- Actual APK files and exact source ZIPs for every historical release not already present in GitHub.
- Full raw diagnostic ZIPs and complete research database backups, especially v9.0.9 onward.
- Full session candles and price paths required for outcome replay.
- Broker tradebook/contract notes and GTT/order audit exports for realized-P&L reconciliation.
- Any historical build artifacts stored only in temporary sandbox paths; these paths are not durable and are not automatically available to this GitHub task.
- Full chat transcript export. This task can consolidate accessible project files and conversation-derived facts, but cannot export every message from every historical chat as a verbatim archive.

## Immediate next steps

1. Use GitHub branch history as the source of truth for existing Android source iterations; tag known verified release commits and map each branch to an actual APK only after checking CI artifacts.
2. Download and archive every retained APK/source package into a versioned release archive, including SHA-256, package ID, versionCode, versionName, signing certificate fingerprint, CI run and commit SHA.
3. Collect the missing raw logs and databases from the user's devices/Mac. Verify ZIP integrity, record counts, deduplicate overlapping exports, compute SHA-256, and preserve originals.
4. Create a private raw-data archive after confirming repository privacy; publish only sanitized aggregates to public Phayra-Knowledge.
5. Build a complete project conversation decision register from the user-provided chat export, preserving dated decisions and superseded decisions without presenting assistant-generated assumptions as user-approved requirements.
6. Reconcile Android and website feature parity in a matrix, marking each feature as implemented, partial, pending, verified-on-device, or research-only.
7. Continue website work on the Phayra v10.1.13 branch while keeping Android release branches untouched unless the user explicitly requests Android work.

---
This register records what is currently verifiable and what remains missing. It intentionally does not claim that all historical APK binaries, raw logs, or complete chat transcripts have already been uploaded.
