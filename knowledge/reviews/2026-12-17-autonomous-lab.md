# Phayra autonomous research learnings — 2026-12-17

Scope: one retrospective Mac research-only session; no orders, fills, realized profit or promotion. Frozen Android reference: 0ac46360b4522b120c1808f4873c8d2377992e0e. Fixed and Forecast are not ported to the Mac live scanner; preserve exact source and require golden tests before enabling.

- Original Working Range envelope and newer Mac feature calculations must remain separate comparators. The Android green-volume window is 10 candles (including equal closes); Mac uses 5 (strict up candles). RSI smoothing, EMA initialization and confirmation rules also differ.
- Prior session: 6 Working Range publications; 3 sampled target-first and 3 stop-first. Only 1 strict 30-minute sampled outcome; no strict 60-minute matched samples. Single day is not evidence of improved profitability.
- 33 of 35 publications across the implemented research strategies were carried over; this supports measuring confirmation and candidate follow-up without changing frozen gates.
- 0.75 target-to-ATR is an exploratory hypothesis, not a new live threshold. Test on independent future days with costs and matched horizons.
- v10.1.13 lab replay: 454 raw technical observations, 328 distinct observation buckets, 22 registered designs. Retrospective candidate-gate replay (not publication/entry parity) at 30 minutes for 0.75 ATR: 7 matched opportunities, 3 challenger entries, 3 sampled replay targets, 0 stops, +0.370948% mean simulated net per opportunity versus +0.031336% baseline, 20 bps cost and 5 bps slippage each side. No independent forward days. Do not promote this result.
- All news watchlists are research-only; exact issuer, trusted feed provenance and timestamps required. No stale entry price, target or stop. Aggregate institutional flows are market context, not stock-level institutional trades.
- Keep raw logs, broker credentials, account and order identifiers and unrestricted model output private. Publish only sanitized aggregates and reviewed source. Local design registry and results must preserve failed and censored experiments.
- Next validation: chronological forward holdout, at least 20 independent days and 100 matched opportunities before review (not automatic promotion). Prioritize exact Fixed/Forecast/CFI ports and verified institutional/equity source adapters.
