# Phayra-Knowledge

**Multify Trader Pro and Phayra · 28 December 2026**

This is the project index on [handoff-2026-12-22-gpt6-transition](https://github.com/SuhasSrinivasa1/Phayra-Knowledge/tree/handoff-2026-12-22-gpt6-transition). The active development track is **Phayra website and Mac research**. Android retains its own version history, trading decisions, operating constraints and release gates. The current review covers accessible evidence. Android device history, full conversations and sustained live runtime checks remain open.

[Evidence still needed](audit/2026-12-22/missing.md) · [Acceptance and platform parity](audit/2026-12-22/acceptance.md) · [Dated changes and maintenance](audit/2026-12-22/changes.md) · [Snapshot checksums](audit/2026-12-22/manifest.csv)

**Standing order rule** · [All orders must use NSE. No BSE or other exchange fallback.](decisions/2026-12-28-nse-only-execution.md)

**Latest Mac patch** · [v10.1.31 · packaged, installation pending · daily checks, Trading Command Center and local learning](updates/2026-12-28-v10131-command.md)

**Previous Mac patch** · [v10.1.30 · installed · NSE financials and BSE reference renewal](updates/2026-12-28-v10130-exchanges.md#mac-installation-on-28-december-2026)

**Earlier Mac patch** · [v10.1.29 · installed · research evidence and coverage](updates/2026-12-28-v10129-evidence.md#mac-installation-on-28-december-2026)

**Earlier Mac patch** · [v10.1.28 · installed · daily research and event calendar · 28 December verification scheduled, live buys off](updates/2026-12-27-v10128-session-board.md#mac-installation-on-27-december-2026)

**Earlier Mac patch** · [v10.1.27 · installed · instrument download and Alpha verification passed · next session pending](updates/2026-12-27-v10127-instruments.md)

**Earlier Mac patch** · [v10.1.26 · installed · Alpha stopped at the public instrument download](updates/2026-12-27-v10126-alpha-margin.md)

**Earlier Mac patch** · [v10.1.25 · installed · session restored manually · cash check blocked by field mismatch](updates/2026-12-27-v10125-range-window.md)

**Earlier Mac patch** · [v10.1.24 TEST · installed and serving, live scan checks pending](updates/2026-12-23-v10124-startup-check.md)

**Previous attempt** · [v10.1.23 · Fixed, news, events and institutional disclosures · switch failed after successful backup and replay, previous service verified on 24 December](updates/2026-12-23-v10123-market-desk.md)

**Also included** · [v10.1.22 TEST · agent rejection diagnostics and document priority fix, Mac check pending](updates/2026-12-23-v10122-agent-review.md)

**Last confirmed Mac installation** · [v10.1.30 · 755 tests, 20 authenticated checks, 33 saved designs replayed](updates/2026-12-28-v10130-exchanges.md#mac-installation-on-28-december-2026)

[21–24 December research counts and morning Range evidence](updates/2026-12-27-v10128-session-board.md#weekly-evidence-from-the-mac)

**Earlier Mac verifications** · [v10.1.21 running · 7 authenticated checks on 24 December](updates/2026-12-23-v10124-startup-check.md#mac-preview-and-recovery-check-on-24-december-2026) · [v10.1.21 · 33 designs replayed, 251 research links across 200 equities](updates/2026-12-23-v10121-mac-recovery.md#mac-installation-on-23-december) · [Prior v10.1.19 installation](updates/2026-12-23-v10120-bse-research.md#mac-observations-on-v10119) · [Working Range replay history](updates/2026-12-22-v10116-range-replay.md)

**Pre-upgrade website evidence** · [22 December, 17:44 IST — session coverage, model results and strategy tests](updates/2026-12-22-session-review.md)

**Earlier website evidence** · [22 December, 16:06 IST — lab comparison and model verification](updates/2026-12-22-1606-lab.md)

## Start with the two independent histories

| | Phayra website and Mac | Android Multify Trader Pro |
|---|---|---|
| Reference | [v10.1.13 archive](https://github.com/SuhasSrinivasa1/Multify/tree/2cfc66a47635accfa3955649a04790776724f183/desktop/releases/v10.1.13) | [v10.1.0 TEST](https://github.com/SuhasSrinivasa1/Multify/tree/204496cd253eae52bc795e1cc4700cdf2112b173) and [v9.0.71 reference](https://github.com/SuhasSrinivasa1/Multify/tree/0ac46360b4522b120c1808f4873c8d2377992e0e) |
| History | [Versions and architecture](audit/2026-12-22/website/README.md) · [Desktop trees](audit/2026-12-22/website/desktop-trees.csv) | [Release history](audit/2026-12-22/android/README.md) · [Versions](audit/2026-12-22/android/versions.csv) · [Branch builds](audit/2026-12-22/android/branch-builds.csv) |
| Implementation | [Source hashes](audit/2026-12-22/website/source-files.csv) · [64 feature records](audit/2026-12-22/website/features.csv) | [Architecture, protection and incidents](audit/2026-12-22/android/architecture.md) · [Legacy lock comparison](audit/2026-12-22/android/fixed-lineage.csv) |
| Research | [Working Range, LLMs and replay](audit/2026-12-22/website/research.md) · [Experiment result states](audit/2026-12-22/website/lab-results.csv) | [Trading logs and benchmarks](audit/2026-12-22/android/benchmarks.md) · [IST windows](audit/2026-12-22/android/range-windows.csv) · [API incidents](audit/2026-12-22/android/rate-limit-events.csv) |
| Verification | [Regression cases](audit/2026-12-22/website/tests.csv) · [HTTP checks](audit/2026-12-22/website/routes.csv) | [Unresolved issues](audit/2026-12-22/android/open-issues.csv) · [CI jobs](audit/2026-12-22/inventory/job-checks.csv) · [Nine known hashes](audit/2026-12-22/android/historical-checks.csv) |

## What changes the next decision

1. **Keep live authority closed for this review.** Fixed 40-factor scoring, production inputs, confirmation, target and exit policy remain frozen. Forecast remains frozen. Alpha alone may execute and protect holdings. Beta is read-only. Preserve GTT, stop-loss, order reconciliation and protection before any new exposure. No code changes or APK builds without owner approval. New strategy work remains research-only.
2. **Establish the Mac baseline.** All 182 listed files matched. An isolated Linux run passed 169 tests and 47 authentication checks. The installed Mac, feeds, post-rotation service, database contents and actual model attempts need separate evidence. Fixed, Forecast and CFI parity is unproven.
3. **Resolve replay bias before comparing strategies.** A synthetic exit still allowed later prices to raise the recorded favorable excursion. A candle touching both barriers was assigned a stop. All 19 historical daily-peak classifications are censored. No test or simulation in this index establishes realized profitability.
4. **Keep both Android references.** The current 365-file checker passes. Four of 12 earlier Fixed lock entries differ, including RSI scoring and missing-spread handling. Review the intended baseline before any migration. No silent rebaseline or rollback.
5. **Use hashes to select packages.** The release labelled v7.3.0 delivers v7.5.8. Across CI, 53 signed outputs accompany failed runs. Package signature, successful workflow, installed identity and safe execution each require their own evidence.

## Trace the evidence

| Start here | Contents |
|---|---|
| [Repository inventory](audit/2026-12-22/inventory/README.md) | 262 names on 258 tips, 3,576 reachable commits, 142 pull requests, 24 tags and 24 releases. [Branch status and ancestry](audit/2026-12-22/inventory/branch-status.csv) include 73 names beyond the original register. |
| [Actions runs](audit/2026-12-22/inventory/ci-runs.csv) · [Artifacts](audit/2026-12-22/inventory/ci-artifacts.csv) · [Release evidence](audit/2026-12-22/inventory/release-provenance.csv) | 2,422 runs across 2,425 attempts. All 1,187 accessible CI archives and 114 release assets were checked against their published hashes. |
| [APK ledger](audit/2026-12-22/inventory/apk-files.csv) · [Source ZIPs](audit/2026-12-22/inventory/source-zips.csv) | 245 Trader Pro version numbers. 232 have signed evidence, 12 have only source and one has only a note. Across Trader Pro and QuickBuy, 1,308 different APKs and 393 Android or desktop ZIPs were preserved privately. Lite is tracked separately. |
| [Decisions and supersessions](audit/2026-12-22/evidence/decisions.md) · [Conversation sources](audit/2026-12-22/evidence/conversation-sources.csv) | 28 distinct source notes, PR decisions and historical claims. A full project chat export is outstanding. |
| [Recovered history](audit/2026-12-22/evidence/recovered-history.md) · [Original revisions](audit/2026-12-22/inventory/historical-documents.csv) | Earlier release evidence, alternate branches, overlapping sessions and 4,370 matching snapshot identities with richer historical feature data. |
| [Private export overlap](audit/2026-12-22/evidence/early-export-overlap.csv) · [Public JSON inventory](audit/2026-12-22/evidence/knowledge-files.csv) · [Hourly states](audit/2026-12-22/evidence/session-hour-states.csv) | Nine earlier ZIPs, 45 published JSON inputs and overlapping hourly and lab snapshots. Original v9.0.9 onward device ZIPs remain missing. Counts of requests, observations, publications, hypothetical outcomes and actual fills are separate. |

## Original handoff record

Read the [project register](consolidation/2026-12-22-android-website-project-register.md), [transition notes](handoffs/2026-12-22-phayra-gpt6-transition.md) and [final handoff](handoffs/FINAL-MULTIFY-PHAYRA-PROJECT-HANDOFF-2026-12-22.md) in order. Retain original evidence and add dated corrections. Keep private originals and unreviewed outputs outside public Git. Follow the [collection checklist](audit/2026-12-22/evidence/collection-request.csv) when adding new sessions.
