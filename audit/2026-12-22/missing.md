# Evidence requested from the owner

Please provide the items below privately, in original form where possible. Use a private, access-controlled archive. Never supply API secrets, token files, passwords, seed values, private signing keys, account credentials or unrelated conversations. Redact sensitive documents or use stable pseudonyms for joins. No upload to either public repository.

## Priority 1 — original trading evidence

- **All retained Android raw exports from v9.0.9 onward**, including intermediate and same-day repeat copies. Look for MultifyTraderPro-logs-*.zip, Phayra-YYYY-MM-DD-daily-diagnostics.zip, Phayra-YYYY-MM-DD-research-backup.zip, Phayra-YYYY-MM-DD-daily-backup.zip and unrenamed equivalents. The [version request list](evidence/collection-request.csv) is a search checklist. Do not create empty exports for versions never installed or used.
- Specifically recover v9.0.9–20 including .11 through about 10:58, v9.0.21–23 for November 20, MultifyTraderPro-v9.0.24-Deduplicated-Full-Replay-20261120.zip, the .39/.40 Beta traces, .51 overnight, November 25–26 and the December 11, 14, 15 and 16 intervals. Include Phayra-P3-Working-Range-Replay-2026-12-11.zip, the December 15 gap between 10:41:29 and 12:50:45 IST if captured and the December 16 diagnostics copy labelled (2). Known hashes below resolve duplicates.
- Include complete portable backups of suhas_shree_eod_research_v1.db, equity_pe_research_v1.db, large_watch_learning_v1.db, adaptive_low_research_v1.db and single_low_research_v1.db plus the Daily Top Five and strategy journals. Supply a consistent backup or offline snapshot with corresponding outstanding SQLite WAL files if applicable. Expect a schema and row-count report, integrity check and test restore. A live database file alone may omit recent writes.
- Supply redacted tradebook, contract notes and charges, order histories, pending and partial fills, GTT create/status/modify/cancel history, child SELLs and end-of-day holdings. Prioritize the v9.0.11 issue, November 20 closed trade and any overnight protection incident. Include stable anonymized join keys and provider times. Do not share live credentials.
- For each available market day include scan IDs, PRIMARY/SECONDARY and reject rows, price receipt and exchange timestamps, publication and notification, fresh Alpha quote, latency and request traces with safe headers, actual order and protection chronology. Include complete point-in-time 5m and 15m candles and finer paths for touch ordering. Unknown coverage must remain unknown.

| Prior original | Known size or entries | Reference SHA-256 from prior evidence, awaiting bytes |
|---|---|---|
| MultifyTraderPro-logs-v7.4.1-forecast-gtt-autobuy-debug-20261021-190239.zip | Fixed contract | d807204a6d5d71a69f45ef4d21d7ef63063b85b56d401a6795e8f265a9f393fe |
| Phayra-2026-12-11-daily-diagnostics.zip | 10,085,113 bytes, 52 entries | 43f1f3b6eb00439ef28a90eb1f09efa144f90b46fc6b6f071952071ef7e62f2f |
| Phayra-2026-12-11-research-backup.zip | 16,840,222 bytes, 60 entries | cea99b2addbf4ae174d1526fe4fa7957c08228d18a553d241fd2eddba8cbdfec |
| Dec 15 morning v9.0.81 | 55 entries | 0c7fc6d30039a262279876910486b20818537b517ed377e47dc93d11c36386bd |
| Dec 15 afternoon v9.0.83 | 56 entries | 9af06a4622176d6e3d150ec2459dce2fceeae5336b7e3bbb419eb704ab506b45 |

### Other exact filenames found in the historical sources

Please look for these original archives in addition to the items above. A name is a search hint. Keep renamed or numbered copies until their bytes have been compared.

| Dates | Filenames |
|---|---|
| Oct 19–21 | MultifyTraderPro-logs-v7.1.0-trailing-gtt-recovery-debug-20261019-104424.zip, MultifyTraderPro-logs-v7.2.0-marketwide-forecast-debug-20261019-221846.zip, MultifyTraderPro-logs-v7.3.2-resilient-forecast-health-debug-20261021-115148.zip |
| Nov 16–17 | MultifyTraderPro-logs-v9.0.3-fixed-60pct-account-quota-test-debug-20261116-120912.zip, MultifyTraderPro-logs-v9.0.4-fixed-independent-recovery-test-debug-20261116-134612.zip, plus Nov 17 exports at about 10:18, 12:11 and 13:04 IST |
| Nov 19 | MultifyTraderPro-logs-v9.0.17-working-range-evidence-debug-20261119-105440.zip and MultifyTraderPro-logs-v9.0.18-operator-clarity-debug-20261119-135934.zip |
| Nov 20 | MultifyTraderPro-logs-v9.0.20-working-range-debug-20261120-102011.zip, along with the later replay and its contributing originals |
| Nov 23 | Phayra-v9036-eod-largecap-diagnostics (3).zip, earlier copies and the actual v9.0.40 export if any. The (3) manifest was reported to identify v9.0.39. |
| Dec 16 | Phayra-2026-12-16-daily-diagnostics (2).zip and every different morning or afternoon capture |

Please include redacted protection and execution statements for Nov 9, 12, 19 and the early Nov 20 window, plus the Nov 12 v8.3.18–20 exports. See [overlap and incident notes](evidence/recovered-history.md). Earlier project sources also reference Multify-TraderPro-v4.5.0-live-gateway-source.zip, Phayra-Alpha-Mac.zip and Phayra-Desktop-v10.1.0.zip. If separately distributed, supply the originals or SHA-256 to distinguish them from Git and CI. Include any retained complete .ci-v781 input and v7.5.1 secondary history seed if separately available. Do not send any key material or files containing credentials.

## Priority 2 — active Mac

- The installed v10.1.13 source-only file hash list and changes from the pinned archive. The full installer associated with SHA-256 72570883bfc192b708b18e9782d2e80813f92f074c0c826ff56b91055db0c83d and any retained interim v10.1.x sources, especially evidence for .1, .2 and .12 if these builds existed.
- Consistent research exports of live-research-v1.sqlite3, autonomous-lab.sqlite3, evidence.sqlite3 and intelligence.sqlite3. Include operations, recommendation, evaluation, candidate rejection, next-session and outcomes histories. Include the original 19 December 17–18 publications, complete full-session paths, cost configuration, same-bar ambiguity evidence and December 20 replay inputs and outputs.
- Redacted post-password-rotation health checks for com.phayra.intelligence.research and its watchdog, latest scan timings, instrument-master and failed LTP diagnostics, latest local regression output, Ollama installed/running model metadata, sanitized run IDs, model attempts and persistence counts. No passwords or free-form prompts.

## Priority 3 — provenance and earlier history

- Project-only ChatGPT export with dates, roles, decisions, attachments and original filenames. Include superseded variants and approvals, particularly the v8.3.17 RSI/quality changes, trading routes and the intended immutable baseline. The 28 notes are excerpts. Supply the missing source attachments as files where possible.
- Original APKs if built for v4.0.0, 4.1.0, 4.2.0, 4.3.0, 4.4.0, 7.8.0, 9.0.27–32, 9.0.80 and Fixed Lite 1.0.0/1.0.1. Recover exact source for v4.2.0, and distinct source ZIPs, private CI receipts and checksum records for every distribution without a matched package. Confirm any version distributed outside Git, especially repeated labels and replaced APKs. The six v9.0.72–77 branch labels still declare v9.0.71.
- Please include the [17 original archive attachments](evidence/attachment-requests.csv) or their recorded SHA-256 values if available. The source hash counts are distinct CI and release ZIPs with matching names or versions. For example, thirteen different ZIPs share the v8.0.0 exact-source filename. A source candidate does not authenticate an old chat attachment or a complete verified bundle.
- Installation evidence for each phone or Mac release, including the actual version, package, certificate fingerprint, installed file hash and date. Provide the intended v7.3.0 release provenance if retained. Never send a signing key.
- Original October 19 v7.1.0 and v7.2.0 and October 21 v7.3.2 exports referenced in embedded learning, October 30 v7.9.17/18/23, and earlier v8.3.8/.9/.11/.17 originals. Keep private historical archives even when some rows overlap. Archived notes and derived assets do not establish full raw coverage.

## Ingest protocol

Hash immutable originals before inspection. Record device, app version, export clock, member names and hashes, CRC, row counts and clock ranges. Index each source occurrence and retain divergent payload revisions separately. Join events on stable source ID, account pseudonym, timestamp, phase and content. Do not collapse by ticker/day. Record clock gaps explicitly. Keep real fills separate from simulation. Preserve rejected and unknown cases. Publish only reviewed aggregates and a new dated comparison after deduplication and restore checks.
