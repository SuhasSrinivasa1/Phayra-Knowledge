# Phayra project handoff — 2026-12-22

## Purpose

Portable handoff for continuing Phayra / Multify work in a new ChatGPT project or model. This is a sanitized research and operations summary, not a source-code release or proof of profitability.

## GitHub repositories and known refs

### Application source
- Repository: `SuhasSrinivasa1/Multify`
- Branch: `phayra-mac-v10.1.13`
- Verified source-archive commit: `2cfc66a47635accfa3955649a04790776724f183`
- Commit message: Archive verified Phayra v10.1.13 public source and manifest
- Public source archive path: `desktop/releases/v10.1.13/Phayra-v10.1.13-Public-Source.zip`
- Commit URL: https://github.com/SuhasSrinivasa1/Multify/commit/2cfc66a47635accfa3955649a04790776724f183
- Branch URL: https://github.com/SuhasSrinivasa1/Multify/tree/phayra-mac-v10.1.13

### Research / learning repository
- Repository: `SuhasSrinivasa1/Phayra-Knowledge`
- Default branch: `main`
- Earlier research commit: `17b94af6c4b7e0f1e18b808118c7d26d08a4b416`
- Earlier comparison-group commit: `0de67eb6dc1da572e72ecfb10e01bbb90a79bc93`
- Earlier research review: `knowledge/reviews/2026-12-17-autonomous-lab.md`
- Earlier commit URL: https://github.com/SuhasSrinivasa1/Phayra-Knowledge/commit/17b94af6c4b7e0f1e18b808118c7d26d08a4b416

## Current application context

- Mac/Web application: Phayra v10.1.13, local path previously reported as `$HOME/Phayra-Web/v10.1.13/desktop/consolidated`.
- Local web service: `127.0.0.1:8765`.
- LaunchAgent label: `com.phayra.intelligence.research`.
- Watchdog label: `com.phayra.intelligence.research.watchdog`.
- Website username: `admin`. Never store or publish the password.
- On 2026-12-20, the user verified authenticated HTTP 200 for `/range`, `/autonomous-lab`, `/live`, and `/next-session`; old password was rejected with HTTP 401 after the final password rotation. Browser screenshot subsequently showed the Working Range page loaded.
- Caffeinate was running at the last supplied process check. This prevents sleep only; it does not prove that scans or LLM research are running.
- A previous test run reported 169/169 tests passed. This is a reported historical result, not a fresh test run for this handoff.
- A previous LaunchAgent diagnostic showed the main process listening on 127.0.0.1:8765 and the watchdog loaded. Later password rotation restarted the service; no post-reset process health report was supplied.
- Groww connectivity was not conclusively verified. Earlier diagnostics mentioned instrument-master failure and seven failed LTP requests; obtain fresh, sanitized endpoint diagnostics before assuming recovery.
- Local LLM runtime status was not conclusively captured in the latest pasted output. Verify `ollama list`, `ollama ps`, and the Phayra autonomous-lab execution record on the Mac.

## Working Range replay — 2026-12-20 diagnostic

Observed publication count: **19** across only **2026-12-17 and 2026-12-18**.

Daily peak classification:
- `CENSORED`: 19
- No publication had sufficient verified full-session coverage to establish whether it occurred after the daily peak.
- Therefore the claim that Working Range systematically selects stocks after their daily peak is **not established** by this dataset.

Replay summaries (percent returns are simulated net percentages; do not interpret as realized P&L):

| Strategy | Horizon (min) | n | Matched | Censored | Targets | Mean simulated net % |
|---|---:|---:|---:|---:|---:|---:|
| LONG_EARLY | 30 | 9 | 4 | 5 | 0 | -0.126078 |
| LONG_EARLY | 60 | 9 | 3 | 6 | 1 | -0.406043 |
| LONG_PULLBACK | 30 | 13 | 9 | 4 | 2 | -0.167969 |
| LONG_PULLBACK | 60 | 13 | 6 | 7 | 0 | -0.734119 |
| ORIGINAL_PUBLICATION | 30 | 19 | 16 | 3 | 6 | -0.303594 |
| ORIGINAL_PUBLICATION | 60 | 19 | 15 | 4 | 6 | -0.364284 |

Limitations:
- Candidate populations differ across strategy arms; this is not a matched comparison.
- Five observed days may be incomplete; this replay specifically covered only two dates.
- Latest observations were not all confirmed calls.
- Censored outcomes must remain unresolved, not be counted as failures.
- Sparse LTP samples do not prove continuous intraday price paths.
- These are simulated outcomes, not broker fills, realized P&L, or a profitability claim.
- Do not infer a daily-peak effect from 19/19 censored observations.

## Earlier v10.1.13 autonomous-lab research record

The 2026-12-17 knowledge commit recorded:
- 454 raw technical observations.
- 328 distinct observation buckets.
- 22 registered research designs.
- A retrospective 30-minute 0.75 ATR target-to-ATR challenger replay: 7 matched opportunities, 3 challenger entries, 3 sampled replay targets, 0 stops, +0.370948% mean simulated net per opportunity versus +0.031336% baseline, with 20 bps cost and 5 bps slippage each side.
- This is retrospective candidate-gate replay, not publication/entry parity; no independent forward days were available. It must not be promoted as a live threshold.
- Earlier review recommended at least 20 independent forward days and 100 matched opportunities before a strategy-promotion review; this is a review threshold, not an automatic promotion rule.

## Architecture and safety constraints to preserve

- Keep Fixed 40-factor scoring, production 15-minute inputs, confirmation, target and SELL/trailing thresholds frozen unless the user explicitly approves a change.
- Keep Forecast frozen.
- Keep the original Working Range benchmark unchanged.
- Long Early, Long Pullback and Short Exhaustion remain research/shadow comparisons until independently validated.
- Beta remains read-only; Alpha is the only account permitted to execute/protect holdings in the separate Android trading architecture.
- Never publish Groww credentials, website passwords, tokens, account identifiers, order identifiers, private raw logs, or unreviewed model output.
- Do not commit local credential files such as `website-password.txt`, `credentials.local.json`, `research-auth.local.json`, Groww auth files, or raw private account data.
- No automatic strategy promotion. No new live orders from Mac/Web research.
- Do not modify code or build an APK unless explicitly requested.
- Before real-money activation, verify broker-side order reconciliation, GTT protection, no duplicate BUYs, no blind resubmission, insufficient-share SELL recovery, fresh funds checks, concurrency limits, and overnight protection.

## Known open issues / next work

1. Obtain complete, point-in-time full-session candles for the 19 Working Range publications; reconstruct actual daily highs and timestamped peak state.
2. Fix/verify replay MFE and MAE so only price movement before simulated exit contributes to open-trade excursions; report post-exit movement separately.
3. Reconcile ambiguous target/stop ordering within OHLC candles; label ambiguous bars unresolved rather than guessing.
4. Build matched-population comparisons for LONG_EARLY, LONG_PULLBACK, SHORT_EXHAUSTION and ORIGINAL_PUBLICATION at identical horizons and costs.
5. Validate short-side outcomes; zero candidates and missing outcomes must be explicit, not silently omitted.
6. Investigate publication-to-entry drift and distinguish client receipt time from verified exchange tick age.
7. Verify local LLM inference actually ran, what model was used, and whether hypotheses/results were persisted. An empty `ollama list` capture or `NOT_REQUESTED` replay state is not proof of autonomous learning.
8. Diagnose Groww instrument-master and LTP failures using timestamped, redacted logs. Do not invent hidden broker rate limits.
9. Re-run regression tests on the actual Mac installation after any patch; historical 169/169 is not a current run.
10. Keep research-only until sufficient independent forward evidence exists.

## New-project / new-model kickoff

Start the new project with this repository and handoff:
- Application source: https://github.com/SuhasSrinivasa1/Multify/tree/phayra-mac-v10.1.13
- Research history: https://github.com/SuhasSrinivasa1/Phayra-Knowledge
- Continue from the handoff branch/file created for 2026-12-22.
- First task: inspect the source archive and current Git history, compare it with the Mac-installed v10.1.13 source, then verify all current local status and research data before changing code.
- Do not assume any earlier assistant claim of a patch being installed is true unless confirmed by Git diff, local source hashes, test output, and runtime evidence.

---
This document contains only sanitized project metadata and aggregate research results supplied in the conversation or previously committed research notes. It does not contain credentials or raw account data.
