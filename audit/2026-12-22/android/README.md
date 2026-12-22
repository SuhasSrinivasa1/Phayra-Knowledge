# Android Multify Trader Pro

The reference for the current audit is the [v10.1.0 Android TEST tree](https://github.com/SuhasSrinivasa1/Multify/tree/204496cd253eae52bc795e1cc4700cdf2112b173). It is a research descendant, not an accepted production release. The root app of [main](https://github.com/SuhasSrinivasa1/Multify/tree/c07a99b6cb85e3adc4e35e88bb558e38e83130e5) still declares v7.7.3. The [v9.0.71 strategy snapshot](https://github.com/SuhasSrinivasa1/Multify/tree/0ac46360b4522b120c1808f4873c8d2377992e0e) and the older Fixed contract remain independently addressable.

## Release inventory

[Versions](versions.csv) distinguishes actual Android manifest versions from source declarations, notes and companion applications. [Branch-to-build matches](branch-builds.csv) distinguish a signed package at a tip, a historical package on a branch and no signed match. Labels and numbers alone are ambiguous. A signature pass does not certify CI success, provenance, trust, installation, parity or suitability for trading.

| Track or era | Evidence |
|---|---|
| September and v4 | Earlier project playbook described NSE notification-driven long/short research, costs, shadow replay and abstention. It is historical design context. [Ten reconstructed early archives](early-sources.csv) include three distinct v4.0.0 payloads and two v4.3.0 payloads. Three archives also exist in Git bootstrap data. v4.2.0 has a release note only in this audit. |
| v5 and v6 | New long/short and Forecast design, then execution telemetry, GTT reconciliation, adaptive trailing and learning tiers. Recovered v5.0.0 and v6.9.0 APK identities. Earlier sizing and stop proposals have no current authority. |
| v7 | Canonical Fixed reference v7.4.1. Fixed priority, learning and delivery changes at v7.6.2 and v7.7.2–3. v7.9.17 is a historical outcome benchmark. v7.9.18–44 explored quality, finalization, pacing, repeated signals, publication, news and reconciliation. |
| v8 | Early Intelligence experiments and independent accounts, quota and performance work. Parallel v8.3.13 lines have different parents and entry handling. v8.3.17 introduced measurable source drift from the original Fixed files. v8.3.24–28 preserve timeframe research, single-worker attribution and stop-policy history. |
| v9.0.0–16 | Validation, dual-window admission, category recovery, fresh execution reads, evidence and protection. v9.0.9 is the requested lower bound for full raw session reconstruction. |
| v9.0.17–32 | Working Range evolved from manual research to separately gated AutoBuy, range and momentum constraints and a separate exit. Manual routing and MIS candidates require their own evidence. |
| v9.0.33–62 | Low screens, UI naming, institutional classification, historical repair, news, portfolio research, diagnostics and Alpha-default operation. Labels changed while Android continued. |
| v9.0.63–71 | UI, evidence continuity, publication attribution, section outcomes, P0–P3 shadow research and Daily Top Five. |
| v9.0.72–77 branch labels | Learning, replay, locks and governance. All six branch tips still declare v9.0.71. They are not six established APK versions. |
| v9.0.78–87 | Preview, scheduling, Candle and news research, swing alerts, timing reliability, historical context and two different v9.0.87 portfolio branches. v9.0.80 lacks a retained signed APK. |
| v10.0.0–9 and v10.1.0 | Android research overlays for clarity, continuity, morning auth, portfolio, display, timing, Alpha-only research, directional arbitration, idle reads, combined evidence and desktop integration. This track does not establish a v10.1.13 Android binary. |

## Independently checked packages

- 245 Trader Pro version numbers are represented. 232 have a signature-verified APK in the available CI evidence, including 23 also distributed in releases. Twelve have source evidence only. v4.2.0 is a note. The two Fixed Lite versions and QuickBuy are separate. Six earlier saved Multify-and-Univest binaries belong to a different Android package and stay outside these counts.
- Trader Pro has **1,171 distinct signed APKs and 136 unsigned builds**. QuickBuy adds one signed APK. Across both, 1,308 unique APK byte sequences appear in 1,332 GitHub file references. Each verified unique APK has a distinct certificate fingerprint in this capture. No signer continuity may be presumed. Never uninstall to work around a mismatch.
- [APK ledger](../inventory/apk-files.csv) records the manifest package, code, full name, SHA-256, verification result, signature scheme, SHA-256 certificate fingerprint, origin, Git reference and CI conclusion. Verification used Android apksigner 35.0.2 and read the binary manifest without installing or building. The 136 unsigned release outputs failed signature verification and were explicitly named unsigned. Installed state is unknown for every row.
- [Source ZIP ledger](../inventory/source-zips.csv) records 799 references to 393 distinct CRC-checked archives, 387 Android and six desktop. ZIP identity comes from bytes. Android declarations were read from the enclosed app build file. A root Gradle declaration can differ from CI-materialized code. The separate Mac public source and [Git-encoded sources](../inventory/embedded-archives.csv) are outside this count.
- [Archive checks](../inventory/archive-checks.csv) cover 1,187/1,187 Actions ZIPs, 23,859,325,200 bytes, each matching GitHub's wrapper SHA-256. 1,172 contained a signed APK, 15 contained no APK. Every release APK and all 23 release source ZIPs match CI payloads by digest. [Nine historical hash assertions](historical-checks.csv) were all matched to signed bytes. The saved v8.3.4 binary duplicates artifact 13412404526.
- [Verification jobs](../inventory/job-checks.csv) cover all artifact-bearing failures and selected milestones. 53 signed outputs are attached to failed runs. For v9.0.34 and v10.0.1, .2 and .3, the only signed output evidence came from failed runs. A passing build job and a failing emulator job can coexist. Retain both outcomes.
- [Run 49878506047](https://github.com/SuhasSrinivasa1/Multify/actions/runs/49878506047) passed verify and emulator-smoke. Its artifact 17038136350 contains code 10100, version 10.1.0-autonomous-research-TEST-debug. The debug package has its own suffix. An emulator pass grants no live authority.

## Corrections to release labels

The [release provenance table](../inventory/release-provenance.csv) joins each release APK to CI using its binary SHA-256. Fourteen tag commits match the observed CI head and ten differ. Different commits can include identical runtime content. Check diffs before drawing that conclusion.

**Block the v7.3.0-labelled release as a v7.3.0 rollback.** The [tag](https://github.com/SuhasSrinivasa1/Multify/tree/0da44cc97b63fe2a6522abed3bb189be72a03f6e) declares v7.3.0. Release asset 665812775 and its source ZIP identify v7.5.8, code 758. The signed APK matches artifact 12425094125 from [run 39778072537](https://github.com/SuhasSrinivasa1/Multify/actions/runs/39778072537) at 540c36b19c224af349f4962fc5a9011499be7dbf. Check the separate manifest-confirmed v7.3.0 CI builds in the ledger.

The [493 APK](../inventory/apk-label-conflicts.csv) and [423 source ZIP](../inventory/zip-label-conflicts.csv) conflicting label references count occurrences, including repeat release references. The check compares the first three-part number in the member path with the manifest or enclosed Gradle version when both exist. Missing labels are not treated as matches. Build metadata, signed bytes and runtime evidence are three different claims.

**Retention.** Private recovery copies group selected APK and source ZIP payloads by SHA-256 with a reverse index. The public tables contain no binary payloads. Ancillary CI logs, keys and private account data are excluded. Preserve the original upstream metadata and do not use potentially exposed historical signing identities for a new build without owner review.
