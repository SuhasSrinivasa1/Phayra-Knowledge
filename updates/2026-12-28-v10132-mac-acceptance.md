# Phayra Web and Mac v10.1.32 · 28 December 2026 after-close acceptance

This extends [the package record](2026-12-28-v10132-range-timing.md). Evidence comes from the operator's Mac output and the matching package implementation. Times use IST. The raw transcript stays private.

## Installed state

The Mac upgraded directly from 10.1.30-exchanges to 10.1.32-range-timing after the trading session. The .31 daytime preview never switched the service. The SHA-256 check succeeded, 288 source files validated and 905 tests passed on the Mac. The SQLite backup passed verification and all 33 stored designs replayed without skips. The isolated rehearsal and final service both passed 21 authenticated checks. The independent watchdog was installed. Recurring checks were saved and the local monitor was current. Live buys and mobile notifications were off. The local status reported no unresolved positions or orders. The read-only checks did not test live permissions, order placement or broker fills.

## Historical Working Range evidence

The retrospective review covers the earlier service on 28 December. The new timing changes had no live trading-session trial that day. Its empty reread counters cannot be used to judge recovery effectiveness.

- The entry window had 75 attempts, 28 evaluated, zero passes and zero publications. The first evaluation was at 09:51:06 and the first pass at 10:00:55.
- Of 2,825 full-session attempts, 1,732 reached evaluation, 247 stopped at history and 846 at quotes or features. These account for every attempt. The combined quote and feature category accounted for 77.4% of the 1,093 attempts that did not reach evaluation. It requires a breakdown before attributing causes.
- The 60 Range passes reconcile to 16 lacking a prior confirmation, 39 held by cooldown and five publications. No drift rejection or unexplained remainder. Median confirmation time was 101.582 seconds. All five were outside the entry window.
- Three of five sampled observations were positive near five minutes, three near 15 minutes and two near 30 minutes. The median changes were +0.080%, +1.155% and −0.724% respectively. The three positive 15-minute samples exceeded the unrounded 1.1161043% research target. No 30-minute sample was above that reference target. One publication moved from +1.317% near 15 minutes to −1.860% near 30 minutes. Another was already down 1.359% during confirmation and was down 2.234% from its confirmation reference near 30 minutes.
- The review takes the last qualifying observation at or within 90 seconds before each horizon. These are endpoint observations across five publications, with possible repeats. They do not prove any fill, first threshold reached, continuous path, profitability or optimal exit. Keep the strategy frozen. Measure pre-confirmation move and later giveback on future matched sessions.

## Remaining checks

The date and shape check in research_status.py accepted the instrument list. The stricter check in opening_check.local and study_tape.access also requires HTTPS origin and a matching symbol mapping digest. The monitor reported this check false and after-close candles waiting for the current master. This is consistent with the earlier manually supplied list. The exact failing field was not printed. Do not relabel or change the date on the file. The scheduled public prefetch runs from 08:15 on recognized sessions while the Mac is awake and connected. Confirm the results on the next session.

All three news feeds were fetched. The BSE identity list still had an active copy, with renewal due by 30 December 00:00 IST. Automated refresh reported that an official CSV was needed. The financial import showed 422 records, with five session alerts linked to financials across the review. No NIFTY 500 or sector coverage was recorded. Fixed awaits a current scan. The agent produced one unvalidated proposal. The separately recorded daily review was deferred by the critic, with one sealed day and zero unique forward tests. No strategy promotion or trading-code change was made.
