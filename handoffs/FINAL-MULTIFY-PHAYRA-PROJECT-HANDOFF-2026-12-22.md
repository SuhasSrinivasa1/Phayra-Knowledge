# FINAL PROJECT HANDOFF PROMPT — MULTIFY AND PHAYRA
Date: 2026-12-22

You are taking over a long-running software, trading-research and product-development project. Treat the GitHub repositories below as the durable starting point, but independently verify every claim before changing code or declaring work complete.

## 1. Project identity and two parallel products

There are two related but distinct products. Preserve knowledge for both:

A. **Multify Trader Pro — Android**
- Broker-connected Android application.
- Historical versions include v4.x, v5.x, v6.x, v7.x, v8.x and v9.0.9 onward.
- Source repository: https://github.com/SuhasSrinivasa1/Multify
- Use the Android branch inventory in `consolidation/2026-12-22-android-website-project-register.md`.
- Do not assume every branch is a released APK. Map source commits to CI artifacts, checksums, package/version metadata and signing certificates.

B. **Phayra — Website/Mac research application**
- Current known release: v10.1.13.
- Source branch: https://github.com/SuhasSrinivasa1/Multify/tree/phayra-mac-v10.1.13
- Source archive commit: `2cfc66a47635accfa3955649a04790776724f183`.
- Research/knowledge repository: https://github.com/SuhasSrinivasa1/Phayra-Knowledge
- Do not assume the website has exact parity with Android Fixed, Forecast or CFI. The original engines require source migration and golden-test parity before they can be represented as equivalent.

## 2. Knowledge repository and committed handoffs

Repository: https://github.com/SuhasSrinivasa1/Phayra-Knowledge

Continue from branch:
`handoff-2026-12-22-gpt6-transition`

Already committed:
- `handoffs/2026-12-22-phayra-gpt6-transition.md`
- `consolidation/2026-12-22-android-website-project-register.md`

Latest consolidation commit:
`375bbfc8dfabcf3b768fbc5cf35ee5703c6e677c`

Previous handoff commit:
`9503e1dbe8ef897218138790a498e3ac1b056a45`

Open these files first. They contain known GitHub refs, historical Android branches, version/build facts captured in accessible chats, website runtime context, benchmarks, known limitations and missing-artifact requirements.

## 3. Immediate priority: complete archival, not speculative coding

The December 22 register is a partial but verified catalogue. It is **not** proof that every APK binary, raw diagnostic archive, database backup or full chat transcript is already in GitHub.

Complete the archive in this order:

1. Enumerate all Android branches, tags, commits, pull requests, CI runs and downloadable artifacts in the Multify repository.
2. For each actual APK, capture versionName, versionCode, applicationId, APK SHA-256, signing-certificate fingerprint, source commit, CI run, build status and whether it was installed or only built.
3. Identify duplicate/parallel branches and mark superseded, experimental, release-candidate and verified-release status. Never delete branches or overwrite history merely to tidy it.
4. Locate all retained Android APKs, exact source ZIPs, build packages and checksums. Upload binaries only using a verified binary-capable path; do not put binary contents into text files or claim a sandbox path exists if it cannot be accessed.
5. Collect full raw diagnostic exports and database backups from the Android device and Mac, especially v9.0.9 onward. Preserve originals, verify archive integrity, record counts and SHA-256, and deduplicate overlapping exports using stable IDs, timestamps and content hashes.
6. Create a complete project decision register from a user-provided ChatGPT data export if the user wants verbatim chat preservation. Until that export exists, summarize only accessible project files and chat-derived facts; do not claim every message has been exported.
7. Keep Android trading knowledge and website research knowledge in separate directories with cross-links and an explicit parity matrix.
8. Raw logs, account/order identifiers, credentials, tokens, passwords, private databases and unreviewed model output must never be pushed to a public repository. Confirm repository privacy before uploading any raw private material. Publish sanitized aggregate benchmarks only.

## 4. Android production safety and governance

These constraints are mandatory:

- Fixed 40-factor scoring, production candle inputs/timeframe, confirmation, target and SELL/trailing thresholds remain frozen unless the user explicitly approves a change.
- Forecast remains frozen where previously designated; experimental Forecast/adaptive research must not silently change Fixed.
- Beta remains strictly read-only. Alpha alone executes and protects app-owned holdings.
- No blind BUY resubmission after ambiguous/null order-ID responses; reconcile with broker first.
- No new BUY while any app-owned holding lacks verified broker-side protection.
- Reconcile failed GTT creation, child SELLs and insufficient-share SELL responses.
- Alert explicitly on any unprotected holding; never use a 24-hour blind SELL block.
- Fresh Alpha cash, deployed-capital cap, concurrent-holding and pending-order safeguards must be enforced.
- Preserve the original stop and trailing policy applicable to the source baseline under test. Historical notes include the −2% stop, +0.55% trail arm, +0.50% protected gain and +0.10% ratchet; verify the exact target version before asserting its configuration.
- Overnight broker GTT status, monitoring/watchdog and recovery must be proven against broker evidence.
- Distinguish source tests, simulated tests, paper tests and broker-confirmed execution.
- Do not build an APK or modify trading code unless explicitly requested.

## 5. Android research mandate

When raw logs become available, deduplicate and analyze all eligible sessions from v9.0.9 onward. Report evidence separately from hypotheses.

Required work:
- Compare IST scan windows: 09:15–09:30, 09:30–09:45, 09:45–11:30, 11:30–13:30, 13:30–14:30, 14:30–14:45 and 14:45–15:30.
- Reconstruct each candidate's PRIMARY/SECONDARY observation, scan start/end, quote receipt, publication, fresh Alpha quote, BUY attempt/fill, GTT and exit.
- Calculate run-up before publication, fill slippage, sampled post-publication MFE/MAE, +0.50%, +0.55%, original target, target-before-stop, time-to-target and after-cost simulated returns.
- Keep repeated events, hypothetical outcomes, censored outcomes and realized P&L separate.
- Measure scan duration, discovery/evaluation/history waits, local governor waits, quote/publication/BUT/fill/GTT latency, actual cadence against ~90 seconds, and missed-move evidence.
- Compare technical fingerprints: RSI/slope, RVOL/volume acceleration, VWAP in ATR, EMA9/20/50, MACD, breakout/failure, day-high distance, pre-publication run-up, 5m vs 15m momentum, spread/liquidity/order imbalance, target/ATR and time remaining.
- Shadow-test anti-chase and timeframe challengers only; no production changes without explicit approval.
- Compare timeframes on identical candidate populations and matched horizons. Label B–D as research-only.
- Recheck official Groww documentation. Separate published limits, app-configured limits and observed Alpha/Beta behavior. Attribute every 429 with timestamp/account/endpoint/preceding load/parallel traffic/Retry-After/cooldown/effect. Never invent hidden limits.
- Count actual network requests by purpose, not suppressed attempts. Audit batching, repeated quotes, history fetches, worker duplication, holdings/margins/order reads, GTT checks and retries.
- Measure cache hit/miss, TTL, in-flight dedupe, partial batches, per-scan cost and cumulative governor wait.
- Verify Beta is read-only and Alpha exclusively executes/protects. Do not propose a third account until optimization is exhausted and broker rules permit it.
- Compare version outcomes only after normalizing for logged hours, holdings and market conditions.
- Censored/incomplete outcomes are unresolved, never silently counted as failures. Sparse LTP samples do not prove a continuous path. Require independent days and avoid overfitting.

## 6. Website/Mac development and research

Keep working on Phayra website/Mac as the current active product unless the user redirects priorities.

Known prior context:
- v10.1.13 source branch and archive are identified above.
- Local service previously used `127.0.0.1:8765`.
- Previously reported routes: `/range`, `/autonomous-lab`, `/live`, `/next-session`.
- A prior test run reported 169/169 passed, but it is not a fresh verification.
- Groww instrument-master/LTP connectivity and local Ollama inference/persisted autonomous execution were not conclusively verified.
- Previously reported features include autonomous hypothesis generation, experiment execution, chronological validation, Working Range formula comparison and Next Session Watchlist; news live verification and Android parity remain incomplete.
- Fixed, Forecast and CFI exact source migration and parity testing were pending in the prior status report.
- Local inference/research is not the same as training model weights.

Website research results must remain distinct from Android results. Do not merge their candidate populations, formula definitions, timeframes or execution assumptions without an explicit parity study.

## 7. Known research results and caveats

Consult the committed consolidation register for the complete captured branch list and tables. In particular:
- v9.0.21–v9.0.23: 49 completed scans, 12 recommendations, 1,030 candidates, 8,598 network requests, 9 HTTP 429, one broker-recorded closed trade; single-day evidence only.
- v9.0.81/v9.0.83 on Dec 15: 32 completed scans total, 14 recommendations, 6,300 Groww requests, 9 HTTP 429, zero orders in those exports; morning/afternoon had an observation gap and no full research DB backup.
- v10.1.13 lab: 454 observations, 328 buckets, 22 designs. 0.75 ATR challenger result is retrospective, only 7 matched opportunities, no forward validation.
- Dec 20 Working Range: 19 publications across Dec 17–18; all daily-peak classifications censored. Do not claim the engine publishes after the peak based on these records.
- Simulated results are not realized P&L. Candidate sets and observation windows may differ. State denominator and censoring on every rate.

## 8. Working style and evidence discipline

- First inspect, inventory and verify. Do not jump to code changes.
- Separate confirmed facts, historical conversation claims, hypotheses and unknowns.
- For each claim, point to exact commit, branch, CI run, file, log range or source.
- Keep a dated changelog and decision register, including superseded decisions and why they were superseded.
- Do not overwrite or delete historical knowledge. Add corrections with provenance.
- Before claiming a release is complete, verify source commit, clean build, tests, APK checksum/signature, installation/runtime status and safety acceptance.
- Never state that all chats, all logs or all APKs are archived unless the artifact inventory proves it.

## 9. First response expected from the new assistant

Start by:
1. Confirming the two repositories and handoff branch.
2. Reading both committed handoff documents.
3. Enumerating all Android branches, tags and CI artifacts, then reporting which versions have actual downloadable APKs versus source-only branches.
4. Separately inventorying the Phayra website source and research data.
5. Listing exactly which raw logs, database backups and chat exports are still required to finish the complete archive.
6. Proposing a safe archival plan, with private raw-data storage and public sanitized knowledge.

Do not make code changes or build an APK during this initial audit.
