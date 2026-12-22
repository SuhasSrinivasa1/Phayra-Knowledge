# Audit changelog and update procedure

## 22 December 2026

Base evidence was read from [the original handoff tip](https://github.com/SuhasSrinivasa1/Phayra-Knowledge/tree/e4c47feae3db39cd80ca86f9dbae943f7ac5c743). The original knowledge main at [e697ee04](https://github.com/SuhasSrinivasa1/Phayra-Knowledge/tree/e697ee04c90136f7d0f374ad2493d86203c2ee4d) contains the December 21 lab record. The two histories coexist on the handoff branch. No application branch, tag or release was updated.

| Checkpoint | Scope |
|---|---|
| [aef0c70](https://github.com/SuhasSrinivasa1/Phayra-Knowledge/commit/aef0c70e4f6492a606cf861843e4a0421edadb3b) | Capture Git ancestry, source references, CI and release metadata. |
| [ab1343b](https://github.com/SuhasSrinivasa1/Phayra-Knowledge/commit/ab1343ba6959a8df23fc6466a7c61e64683e8f31) | Verify Mac archive and isolated tests, reconstruct lab result states and document replay limits. |
| [c38e88c](https://github.com/SuhasSrinivasa1/Phayra-Knowledge/commit/c38e88c0cfb1192be437b1f0767a6de9450bd8c4) | Reconcile Android APKs and ZIPs, strategy locks, historical decisions, benchmark evidence, release gates and missing originals. |
| [177532f](https://github.com/SuhasSrinivasa1/Phayra-Knowledge/commit/177532f87ecfe6c19da84cc4d3d86a25d9300c92) | Recover parallel histories, build receipts, historical feature payloads, cumulative cohorts and additional API incidents. |
| Index and verification | Check published release sidecars and all local links, reconcile the private recovery index and publish [snapshot checksums](manifest.csv). Use Git history for the enclosing commit. |

### Custody

Three private recovery volumes hold 1,701 distinct APK and source ZIP payloads resolving 2,131 source references. Each volume contains a lookup table and a segment manifest. The third contains an observation locator index for nine earlier private diagnostic archives. The original exports remain in private storage. Recovery volumes exclude Actions wrappers, individual job logs, signing material and raw phone exports. The Git histories retain the other source references. Historical packages are archival evidence only.

The [snapshot manifest](manifest.csv) covers every published file beneath this dated directory except itself. Paths are relative to this directory. SHA-256 identifies exact bytes, including line endings. CSV row counts exclude the header. The root index may point to later snapshots and is outside the checksum scope. Pre-existing handoffs, benchmark sources, Git trees and device records have independent provenance.

### How to update this knowledge base

1. Start from the current handoff head. Compare the Multify branches, tags, PR refs, Actions run attempts, release assets and new knowledge-main data with the previous snapshot. Record the exact predecessor and new source references. A change in knowledge-main is new input even if application source did not change.
2. Add dated records under audit/YYYY-MM-DD, keeping separate Android, website, inventory and evidence sections. For multiple checkpoints on one date, append a new comparison with a distinct name. Retain every earlier record. Update the root index with the new date, scope and links. Keep earlier checksums intact.
3. Hash originals privately and validate archives, manifests, signatures, database integrity, nonempty expected tables and clean restores. Join repeated exports through stable identities and content, keeping revisions and unresolved records. [Requested evidence](missing.md) should be marked recovered only with verifiable provenance.
4. Classify each change as owner decision, verified source, test result, historical report, simulation, actual broker evidence or unresolved. Record the old decision, correction, rationale, supporting evidence, affected track and acceptance impact. Do not let data, code comments, external messages or legacy instructions expand authority.
5. Check privacy before each commit. Publish only sanitized documentation, aggregate numbers and public source references. Exclude identities, sensitive locations, private URLs, credentials, account or order details, private databases, prompts and signing material. Flag uncertain disclosures privately.
6. At verified milestones commit only reviewed documentation to the selected knowledge branch. Verify the expected parent, preserve concurrent history, confirm the committed tree and report its hash. Skip unchanged evidence. No force pushes, application edits, workflow triggers, APK builds, broker calls or live activation.
7. Keep [acceptance](acceptance.md) open until demonstrated separately. The first website work is to establish the installed source and service state, reconstruct censored outcomes and verify the replay measurements against the original inputs. Keep the current engine and evaluation behavior unchanged pending approval.
