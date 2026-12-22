# Source, release and build inventory

This snapshot covers SuhasSrinivasa1/Multify and SuhasSrinivasa1/Phayra-Knowledge as retrieved on 22 December 2026. All Git objects were checked with git fsck. These are the references GitHub advertised at capture time. Deleted, unreachable and private device history can be absent.

## What the counts mean

| Evidence | Count | Interpretation |
|---|---:|---|
| [Branches](branches.csv) | 262 | 258 distinct tips. Each of four pairs shares its tip. Counts by branch name and by exact SHA answer different questions. |
| [Source commits](commits.csv) | 3,576 | 3,444 reachable from heads or tags, 132 additional via [275 pull refs](pull-refs.csv). Parents preserve ancestry, including merge commits. |
| [Root app Gradle blobs](gradle.csv) | 252 | 248 distinct declared version strings. Patches applied during CI can change package or version. Blank fields mean unavailable at that path. |
| [Tags](tags.csv) | 24 | All 24 have a release. Includes QuickBuy, which is a companion. |
| [Release assets](release-assets.csv) | 114 | Downloaded and SHA-256 matched against GitHub. Includes 24 APKs, 23 source ZIPs and verification files. Use the tag SHA as provenance, not proof of reproducible builds. |
| [Pull requests](pulls.csv) | 142 | 133 open, 9 closed including 6 merged. 16 comments on eight PRs. The issue collection contained the same 142 PRs. A merge SHA on an open PR can be a synthetic test merge. |
| [CI runs and attempts](ci-runs.csv) | 2,422 runs | 1,339 successful, 1,041 failed, 42 cancelled by latest conclusion. Three preceding failed attempts are separate rows, 2,425 attempts total. All 1,461 distinct run head SHAs resolved locally. |
| [CI archives](ci-artifacts.csv) | 1,187 | One archive per listed artifact-bearing run. 697 distinct run head SHAs. ZIP digests identify wrappers. Artifacts may only contain tests. Expiration timestamps are UTC. |
| [Knowledge commits](knowledge-commits.csv) | 51 | Both pre-audit branches. Original handoff tip e4c47feae3db39cd80ca86f9dbae943f7ac5c743, main e697ee04c90136f7d0f374ad2493d86203c2ee4d. Later checkpoints are in this branch's Git log. |

## How to trace an entry

Use the full commit SHA in [Multify](https://github.com/SuhasSrinivasa1/Multify) with /commit/SHA or /tree/SHA. Use /pull/NUMBER, /actions/runs/RUN_ID and /actions/runs/RUN_ID/artifacts/ARTIFACT_ID for GitHub records. Join CI archives to runs on run_id and choose the relevant attempt using timestamps. The artifact API does not explicitly bind an attempt. Never join on the display label alone. A CI head is a provenance reference. Older jobs could materialize other source, patches or retained inputs.

The Gradle columns describe the root app/build.gradle.kts only. The Mac archive branch inherits an older Android tree. [Desktop tree IDs](../website/desktop-trees.csv) identify distinct desktop directories. [Embedded archives](embedded-archives.csv) preserve three CRC-tested source ZIPs plus incomplete intermediate states. Hashes for fragments cover concatenated encoded bytes, not reconstructed archives. GitHub releases and Actions are separate channels.

Source and CI evidence cannot certify installation, account mode, protection, fills or suitability for live trading. Keep signing material, private diagnostics, device state and model text outside this public repository.

## Branch status and evidence recovered from earlier trees

All 189 names in the handoff register were present. The [status map](branch-status.csv) adds 73 names. 203 tips by branch name are reachable from the Android TEST reference, 19 from the Mac archive reference, with 17 in both. 57 are in neither ancestry. These figures include the reference commits. A shared ancestor does not prove that a change survived. Among Android and comparable shared roots, 104 branch names have a peer at a different tip with the same numeric Gradle declaration. Some build-only branches inherit that declaration unchanged.

Across all 262 names there are 223 with a signed package at the exact tip, four with only earlier branch-name evidence, 34 with no signed match and one website archive. The [branch build table](../android/branch-builds.csv) and [release map](release-provenance.csv) resolve the distinction. Labels for research, candidate, test and preview reflect explicit words in the branch, root version or pull title. An explicit supersession such as PR 83 is marked separately. Other ancestry is retained without guessing a release state. The separate tag, matching CI head and signer fields are authoritative over labels. No production acceptance is inferred.

[Historical documents](historical-documents.csv) cover .md, .MD, .txt, .json, .jsonl, .csv, .tsv, .log, .gitsha, .sha256, .rst and .pdf paths in the two pre-audit histories. [Build receipts](build-receipts.csv) recover the former latest-build.json revisions. [Historical payloads](historical-payloads.csv) cover committed Android assets and Base64 files. Both hash columns are SHA-256 over bytes at the stage indicated. A decoded Base64 fragment has no completeness guarantee. [Additional history](../evidence/recovered-history.md) explains overlaps, missing seeds and transfer corrections.

## Published checksum files

The [release file checks](release-verification.csv) compare each available checksum list, signing-certificate report and package report with independently inspected bytes. All 23 APK digests in published lists match. Seven additional entries name unsigned files omitted from the release. Each was located in the corresponding CI archive by filename and SHA-256. All 22 published certificate reports and all 22 package ID, version code and version name reports agree with the inspected APKs. v7.1.0 has no such sidecar files and QuickBuy has only a checksum. A consistent package report can still describe the wrong version for its tag.
