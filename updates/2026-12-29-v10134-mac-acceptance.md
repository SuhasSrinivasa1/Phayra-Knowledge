# Phayra Mac 10.1.34 installation and BSE renewal follow-up

29 December 2026 IST · Website and Mac · Operator-supplied pre-open log through 07:36 IST

## Mac acceptance

The [research recovery package](2026-12-29-v10134-research-recovery.md) passed its ZIP check, 296-file validation, 989 tests and verified backup on the Mac. The isolated replay evaluated all 33 stored designs with zero skips. Rehearsal and the running service each passed 23 authenticated checks. Recurring checks were enabled. The installation did not enable live buys.

## Observations

- The first scheduled research cycle generated one source-bound hypothesis on one attempt. Independent review remains required. The earlier guard rejection was preserved. Daily review remained deferred by the critic, with zero unique forward tests at the snapshot.
- The opening preview returned five provisional names from 1,613 eligible equities. The lock, live display, first scan, alert timing and order execution remain separate acceptance checks.
- Three of eight sector lists had been checked. The displayed index error was dated 28 December at 15:18. Live collection had yet to begin on 29 December. The review contained 1,804 financial records. The block-deal input was cached.
- The recovery queue showed 224 incomplete symbol-days across 14 calendar days, including 40 for 28 December. The after-close waiting state was from the prior session. Recovery still requires fresh evidence after 15:45.
- The selected BSE file failed with REQUIRE_ACTIVE_EQUITIES. The 10.1.34 validator emits that code for a status different from Active or a security code outside six ASCII digits. The log cannot distinguish these causes. The reference deadline remained 00:00 IST on 30 December.

## Optional local renewal helper

The companion Phayra-BSE-10.1.34.sh has SHA-256 `759c1b5b0366cffbffc0da428526a9bbd1fda8dbea315216cdcfd4118295df3c`. It validates the installed release and an operator-selected, current-day original BSE Equity T+1 CSV. It counts exceptions, excludes ineligible rows and checks duplicate codes and ISINs across the entire file. The eligible subset goes through the installed validator with the same coverage and overlap limits. The receipt retains the original download digest. A confirmed renewal changes only local BSE research reference data. Stale and reused exports, unsafe paths and conflicting reference changes are rejected.

The helper passed 26 isolated tests each on Python 3.12 and 3.13, plus 101 related application tests. The original rejected CSV was unavailable for testing. A successful Mac renewal and the subsequent deadline remain unverified. No credentials, account identifiers, raw records, trades, symbols or source CSV files are included.
