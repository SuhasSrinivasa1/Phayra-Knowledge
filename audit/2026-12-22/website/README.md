# Phayra website and Mac research

**Current source reference** is [2cfc66a4](https://github.com/SuhasSrinivasa1/Multify/tree/2cfc66a47635accfa3955649a04790776724f183/desktop/releases/v10.1.13) on phayra-mac-v10.1.13. This is an archive release. The Android files inherited by that branch do not define the latest trading application. The Mac has no live order mandate.

## Provenance and verification

| Object | Result on 22 December 2026 |
|---|---|
| Phayra-v10.1.13-Public-Source.zip | 474,122 bytes. SHA-256 72035f02415b5d42aaa7a0af9f29ffcc7e17af96e33e4fbc39adc81ee2710810 matched the release note and independently decoded transfer copy. ZIP CRC passed. |
| [Archive contents](source-files.csv) | All 182 manifest entries matched. The 183rd member is the manifest. The full installer is different. Release-note-only SHA-256 72570883bfc192b708b18e9782d2e80813f92f074c0c826ff56b91055db0c83d remains unverified. |
| [Fresh regression](tests.csv) | 169/169 Python unittest cases passed in an isolated Linux Python 3.12.16 environment, discovery from desktop/consolidated with an empty temporary home and external connections blocked. No Android build or broker call. |
| [Fresh HTTP smoke test](routes.csv) | Started the archive's request handler on ephemeral loopback with a synthetic home and scheduled threads suppressed. All 47 tested paths returned 401 without credentials and 200 with local fixture authentication. Includes /live, /range, /next-session and /autonomous-lab. This checks access and response generation, not data quality. |
| Lab storage fixture | Two model-free calls with empty observations created 22 seed designs, one distinct stored run and zero model attempts. This proves local persistence and duplicate suppression on the fixture only. |
| Mac | December 20 authenticated route successes and rejected old credential are reports in the [transition note](../../../handoffs/2026-12-22-phayra-gpt6-transition.md). No post-rotation process evidence, installed-tree comparison, feed verification, production DB or local model run was available. |

## History and capability boundaries

[18 desktop trees](desktop-trees.csv) cover work alongside Android. See the [first consolidated research line](https://github.com/SuhasSrinivasa1/Multify/tree/a53340ce684363210a17146ab209bb19dd1375f4/desktop/consolidated) and [mixed v10.1.0 source](https://github.com/SuhasSrinivasa1/Multify/tree/204496cd253eae52bc795e1cc4700cdf2112b173/desktop/consolidated). The v10.1.13 ZIP contains dated change records. They establish reported evolution, not independent binaries for each interim version.

| Line | Evidence and decision |
|---|---|
| Studio and workstation, December 16 | Historical benchmarks, seven IST slots, authenticated workstation, Alpha-only read access, daily diagnostics and sanitized knowledge sync. |
| v10.1.0 | Android research test and separately packaged Phayra desktop. Evidence graph, Android ZIP imports, contextual learning, institutional and EOD adapters, model benchmarks, constrained engineering and candidate training helpers. |
| v10.1.3–4 | Web authentication recovery, stock-only cards, detailed research moved off stock views. |
| v10.1.5–6 | Candidate failure isolation and adaptive diagnostics. The v10.1.6 note records 2,109 requests and 32 sweeps yet zero evaluations, with 53 missing-book and 49 history-gap rejections among 120 audit rows. This is a coverage failure, not a negative market signal. |
| v10.1.7–9 | Notification retention, evidence and mentor experiments, unattended research. External mentor activity is paused, Groq deferred. |
| v10.1.10–11 | Local intelligence and resilient autonomy. A scheduled job or process heartbeat does not establish successful inference. |
| v10.1.13 | Bounded autonomous lab, time-aware formula comparison, next-session watchlist, evidence-backed research prompts and public aggregate sync. |
| Unresolved version gaps | No discrete v10.1.1, .2 or .12 release established. Recover interim source packages if they existed. Preserve the [change-note index](learning-manifest.csv) and [64 archived items with audit clarifications](features.csv). |

## Implementation map

Paths are relative to desktop/consolidated in the verified ZIP. The member manifest above pins every file.

| Responsibility | Evidence | Limit |
|---|---|---|
| HTTP and service | intelligence.py main, lines 378–533, workstation.py, recommendation_ui.py, ui_shell.py | Loopback host and Basic authentication checks. Paper settings only. No trade endpoint found. LaunchAgent and independent observer require Mac verification. |
| Ingestion | intelligence.py ingest, evidence.py, research_archive.py, consolidated.py | Local inbox, SQLite and source-aware ingestion. Transfer from Android requires explicit exports. No evidence of automatic real-time synchronization. |
| Market feeds | market_probe.py PATHS and request, live_research.py Scanner, adaptive_health.py and drought_guard.py | Probe permits GET for detail, LTP, quote and history. Validate the instrument master, provider credentials, nonempty coverage and timestamps independently. Authentication is distinct from trading. |
| Selection | strategy_runtime.py allocate, live_research.py gates at 283–288, consolidated.py range_candidate, autonomous_lab.py android_features and point_in_time | Bounded momentum, Range and Candle shadow lanes. Mac base requires price above 100, spread at most 40 bps, VWAP distance 0–4 ATR, target at most 2 ATR and 38 minutes left. A formula comparison alone cannot reproduce Android discovery, inputs, confirmation or execution. |
| Data and news | next_session.py, data_sources.py, local_web.py, workstation.py | Watchlist and research questions. Imported numeric flow or valuation data needs independent provenance. No verified live FII/DII, Equity, CFI, Frozen Forecast or Fixed engine parity. |
| Outcomes | experiment_runner.py, outcome_monitor.py, replay.py, autonomous_lab.py | Preserve original publication, candidate-gate and sampled-path cohorts separately. See the [replay audit](research.md). |
| Models | benchmark.py, research_governance.py, autonomous_lab.py lines 145–173, knowledge_lab.py | Local schema-limited proposals, fixed evaluator, sqlite persistence and aggregate publishing. Maximum 64 designs, up to three proposals per attempt and four attempts a day outside market hours. No arbitrary generated strategy execution. |
| Training | fine_tune.py prepare, train_candidate and prepare_and_train. See intelligence.py fine_tune handling | A gated candidate helper exists. Service reports training paused. No observed active training, weights, held-out model improvement or promotion. |
| Recovery | external_watchdog.py, unattended.py, operations.py, upgrade_mac.py | Verify restart budget, restore, nonempty scans, model state and backups on the actual Mac. Reaching an HTTP page is insufficient. |

**Permission boundary.** Research, ingest and comparison remain isolated. Fixed, Forecast and CFI require an approved port, dependency map, original input definitions and golden tests. No activation, new live orders or automatic promotion.
