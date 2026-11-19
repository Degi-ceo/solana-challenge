# Event-study report

Generated 2026-12-11 22:35 UTC. Data from 2026-11-18 23:14 UTC to 2026-12-10 11:23 UTC (516.2 h).

## Data coverage

- Launches by status: {'late': 279, 'observed': 66148, 'tiny': 52445}
- Observed by class: {'memecoin_confirmed': 17378, 'memecoin_probable': 23669, 'not_memecoin': 441, 'unknown': 24660}
- Detection delay (observed): median 95 s, p90 175 s
- Snapshots taken: 621749, missed (collector not running or late): 22193, pool gone: 2
- Cost probes: 85581; safety reports: 65584
- Stream polls: 21941; polls without overlap (possible missed pools): 717
- Quiet periods over 15 minutes: 12 totalling 41.3 h (2026-11-21 22:19 UTC to 2026-11-21 22:36 UTC, 2026-11-25 20:33 UTC to 2026-11-25 20:49 UTC, 2026-11-25 23:45 UTC to 2026-11-26 00:28 UTC, 2026-11-26 04:43 UTC to 2026-11-26 05:02 UTC, 2026-11-28 13:42 UTC to 2026-11-29 07:36 UTC ...)

## Price-source cross-check

- 296694 snapshots carry both prices; 15.6% disagree by more than 10%.

## Pre-registered tests (population: 40874 memecoin graduates, weeks: 2026-W47, 2026-W48, 2026-W49, 2026-W50)

| id | claim | sample | needed | result |
|---|---|---|---|---|
| H1 | median net return of buying at 24 h (exit 48 h) is negative | 30092 | 300 | passes (p = 0.000, Holm 0.000) |
| H2 | gated entry at 15 min (exit 6 h) has positive median and beats the unconditional set | 12282 | 300 | does not pass (p = 1.000, Holm 1.000) |
| H3 | insider-flagged launches have a higher share of net returns <= -50% | 34160 | 300 | does not pass (p = 1.000, Holm 1.000) |
| H4 | launches failing the sell gate have a higher share of un-sellable outcomes | 34160 | 300 | passes (p = 0.000, Holm 0.000) |
| H5 | entry at 6 h after a 50-70% fall from the early peak has a positive median (exit 24 h) | 975 | 300 | does not pass (p = 1.000, Holm 1.000) |

Launches excluded from each cell before any statistic (a large 'no_probe' or 'incomplete' count means a collection problem, not a market result):

- H2: ok 34224, not_enterable 2836, no_probe 2106, no_entry 363, incomplete 1345
- H1: ok 30092, not_enterable 5212, no_probe 994, no_entry 2754, incomplete 1822
- H5: ok 30713, not_enterable 5299, no_probe 1435, no_entry 1540, incomplete 1887

Go to paper trading (needs two separate passing weeks): **{'H1': True, 'H2': False, 'H3': False, 'H4': True, 'H5': False}**

- H1 desc: n=30092, median -100.0%, trimmed mean -89.6%, share <= -50%: 81%
- H2 desc: n=12282, median -100.0%, trimmed mean -94.5%, share <= -50%: 86%
- H2 desc_baseline: n=34224, median -100.0%, trimmed mean -97.1%, share <= -50%: 88%
- H3 desc_flagged: n=15934, median -100.0%, trimmed mean -94.8%, share <= -50%: 86%
- H3 desc_clean: n=18226, median -100.0%, trimmed mean -98.7%, share <= -50%: 90%
- H4 desc_pass: n=18022, median -100.0%, trimmed mean -88.9%, share <= -50%: 81%
- H4 desc_fail: n=16138, median -100.0%, trimmed mean -100.0%, share <= -50%: 95%
- H5 desc: n=975, median -100.0%, trimmed mean -75.3%, share <= -50%: 69%
- H5 desc_baseline: n=30713, median -100.0%, trimmed mean -90.5%, share <= -50%: 82%

Results below the pre-registered minimum sample are descriptive only and say nothing about the claims.

## Paper trading, rule set R1 (H7, forward, exploratory)

- Bankroll $5.00 -> equity $0.59 (net -4.41 USD); closed trades 6, open 0, skipped at the fresh sell gate 1.
- Win rate 17%, mean -0.735 USD per trade (95% bootstrap interval -2.102 to +1.186), median -1.305, best trade +3.28 USD (100% of all gains), max drawdown 5.19 USD.
- Exit reasons: {'trail': 2, 'liq_drop': 2, 'liq_drop_unsellable': 2}. Evidence level: not enough trades (fewer than 30): no statement about an edge.
  - AI / SOL: liq_drop_unsellable, -2.500 USD, held 0.7 h
  - AMD / SOL: liq_drop, -2.500 USD, held 0.4 h
  - Apocrycoin / SOL: trail, -0.077 USD, held 0.3 h
  - AudaCity / SOL: trail, -0.111 USD, held 0.2 h
  - NEX Ai / SOL: liq_drop, +3.280 USD, held 0.7 h
  - Green Cat / SOL: liq_drop_unsellable, -2.500 USD, held 0.6 h

## Caveats

- Observational data from public APIs; no trades were made. Quotes are not executed fills.
- Only pools listed by the data source are seen; detection delay is recorded per launch and the unit is the first observed pool per token.
- Prices come from GeckoTerminal; a second price from DexScreener is stored as a cross-check, never used in the primary tests.
- The analysis rules are in docs/PREREGISTRATION.md (amendments A1-A5). Anything not listed there is exploratory.
- Weeks with no collector running are gaps, recorded and never filled.
