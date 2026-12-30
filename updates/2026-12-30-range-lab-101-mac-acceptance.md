# Range Lab 1.0.1 · First accepted Mac model decision

30 December 2026 IST. This updates the [Range Lab 1.0.1 package record](2026-12-30-range-lab-101.md). The Mac transcript confirms the package checksum, all file checks, 35 offline tests, preservation of the original reviewer and successful installation. The manually requested run started at 07:19:45 and reported REGISTERED_FOR_FUTURE_REVIEW at 07:20:06. The earlier UNSUPPORTED_MODEL_REPLY was retained from version 1.0.0. The counts distinguish three built-in questions and one first accepted model selection. An unattended run of 1.0.1 remains to be observed.

## Research question

The model chose below025 plus trade2 and flagged COVERAGE_LOSS. On the first confirmed alert for each stock and day, require a price more than 0.25% under the sampled high over the prior 15 minutes, with sufficient prior coverage, and a reported last-trade age no greater than 2 seconds. This is a research filter on published observations. It leaves scanner timing and the live strategy unchanged. The displayed status does not specify which study endpoint the model selected.

## Retrospective checks

Recomputed using the 1.0.1 evaluator and cross-checked against the private export's first-alert grid for 17–29 December. Target first means a sampled target before the analytical downside reference within a covered 30-minute path. Price declines at five minutes use a separate coverage check.

| Selection | Alerts | 30 min covered | Target first | Downside first | Neither | Lower at 5 min |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Unchanged | 72 | 60 | 23 | 23 | 14 | 39/66 |
| Below prior high only | 39 | 36 | 17 | 12 | 7 | 21/38 |
| Both conditions | 19 | 17 | 9 | 5 | 3 | 13/19 |

The model selection excluded 53 of the 72 first alerts and 14 of 23 observed target-first cases. It retained only three of 14 first alerts published from 09:30 to before 10:00 IST. Only the 29 December session passed all archived day-level checks. All four selected first alerts on that date were lower at five minutes. These historic counts overlap the material used for selection. They do not establish an improvement or reflect orders, fills or returns.

## Decision

Keep the candidate in prospective research. Zero eligible future observations at registration was expected. A later unflagged session and dated first alerts are required. The review threshold remains 100 covered qualifying observations across at least 20 eligible dates. The local model cannot change execution rules. No production, Android, trading or model configuration change was made during this review.
