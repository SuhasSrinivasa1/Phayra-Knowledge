# NSE is the only permitted execution venue

**Standing user decision · 28 December 2026 · Multify Trader Pro and Phayra**

Every order the project submits must use the National Stock Exchange of India (NSE). This applies to every strategy and both platforms, including entries, sales, targets, protective orders, square-offs, retries and replacements. Never route to BSE or another exchange, even when the NSE instrument is unavailable or the broker rejects a request. Preserve this rule in future releases.

If the NSE identity or eligibility cannot be verified, block the new order and surface the reason. Keep existing protection intact. Reconcile outstanding orders by their original broker identifiers and flag unresolved positions for review. Never cancel existing protection merely to enforce a venue change. Alpha retains exclusive execution and protection authority. Beta stays read-only. The venue rule does not authorize live trading.

BSE disclosures, company announcements, research, calendars and issuer mapping may continue. A BSE listing or identifier never grants permission to route an order there.

## Phayra Mac v10.1.30 verification

The checked ZIP matches the installed checksum in the user's log. In `desktop/consolidated`, `live_research.parse_master` and `alpha_groww._instrument_rows` restrict the current instrument universe to NSE CASH EQ. Both entry and exit paths in `mac_alpha.py` call `alpha_groww.Groww.place`, which sets `exchange='NSE'` on every submitted order. The current Working Range implementation uses CASH MIS limit orders. Reconciliation checks the exchange on broker order details, and cancellation references the existing broker order ID.

Five additional offline checks used the matching release files with synthetic responses and external connections disabled. They verified the buy and sell request bodies, entry through target and timed exit including a replacement, rejection without a venue fallback, a BSE order-detail mismatch that blocked further requests, and exclusion of BSE-only instruments. No real order was submitted. No trading code or Android build was changed. This check covers Mac v10.1.30. It does not certify historical Android builds.

## Release acceptance

- Inspect every new or changed path that can submit an order. Verify the outgoing venue in tests for each order kind, including any protective or replacement order.
- Test an NSE rejection, an unavailable NSE instrument, a BSE-only listing, a dual listing and mismatched broker details. Require zero non-NSE submissions.
- Check that broker reconciliation and holding protection remain active. Keep research feeds and execution routing independent.
