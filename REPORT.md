# Event-study report

Generated 2026-12-05 14:54 UTC. Data from 2026-11-18 23:14 UTC to 2026-12-05 13:51 UTC (398.6 h).

## Data coverage

- Launches by status: {'late': 279, 'observed': 52642, 'tiny': 40155}
- Observed by class: {'memecoin_confirmed': 12744, 'memecoin_probable': 17276, 'not_memecoin': 329, 'unknown': 22293}
- Detection delay (observed): median 95 s, p90 177 s
- Snapshots taken: 490984, missed (collector not running or late): 18521, pool gone: 2
- Cost probes: 63704; safety reports: 52110
- Stream polls: 16474; polls without overlap (possible missed pools): 544
- Quiet periods over 15 minutes: 9 totalling 39.9 h (2026-11-21 22:19 UTC to 2026-11-21 22:36 UTC, 2026-11-25 20:33 UTC to 2026-11-25 20:49 UTC, 2026-11-25 23:45 UTC to 2026-11-26 00:28 UTC, 2026-11-26 04:43 UTC to 2026-11-26 05:02 UTC, 2026-11-28 13:42 UTC to 2026-11-29 07:36 UTC ...)

## Price-source cross-check

- 210822 snapshots carry both prices; 14.8% disagree by more than 10%.

## Pre-registered tests (population: 29896 memecoin graduates, weeks: 2026-W47, 2026-W48, 2026-W49)

| id | claim | sample | needed | result |
|---|---|---|---|---|
| H1 | median net return of buying at 24 h (exit 48 h) is negative | 20852 | 300 | passes (p = 0.000, Holm 0.000) |
| H2 | gated entry at 15 min (exit 6 h) has positive median and beats the unconditional set | 8916 | 300 | does not pass (p = 1.000, Holm 1.000) |
| H3 | insider-flagged launches have a higher share of net returns <= -50% | 24248 | 300 | does not pass (p = 1.000, Holm 1.000) |
| H4 | launches failing the sell gate have a higher share of un-sellable outcomes | 24248 | 300 | passes (p = 0.000, Holm 0.000) |
| H5 | entry at 6 h after a 50-70% fall from the early peak has a positive median (exit 24 h) | 703 | 300 | does not pass (p = 1.000, Holm 1.000) |

Launches excluded from each cell before any statistic (a large 'no_probe' or 'incomplete' count means a collection problem, not a market result):

- H2: ok 24286, not_enterable 1970, no_probe 2108, no_entry 325, incomplete 1207
- H1: ok 20852, not_enterable 3577, no_probe 994, no_entry 2485, incomplete 1988
- H5: ok 21639, not_enterable 3754, no_probe 1435, no_entry 1401, incomplete 1667

Go to paper trading (needs two separate passing weeks): **{'H1': True, 'H2': False, 'H3': False, 'H4': True, 'H5': False}**

- H1 desc: n=20852, median -100.0%, trimmed mean -88.7%, share <= -50%: 80%
- H2 desc: n=8916, median -100.0%, trimmed mean -94.3%, share <= -50%: 85%
- H2 desc_baseline: n=24286, median -100.0%, trimmed mean -95.9%, share <= -50%: 87%
- H3 desc_flagged: n=10771, median -100.0%, trimmed mean -91.9%, share <= -50%: 83%
- H3 desc_clean: n=13477, median -100.0%, trimmed mean -98.7%, share <= -50%: 90%
- H4 desc_pass: n=13007, median -100.0%, trimmed mean -87.9%, share <= -50%: 80%
- H4 desc_fail: n=11241, median -100.0%, trimmed mean -100.0%, share <= -50%: 94%
- H5 desc: n=703, median -100.0%, trimmed mean -77.2%, share <= -50%: 70%
- H5 desc_baseline: n=21639, median -100.0%, trimmed mean -89.1%, share <= -50%: 80%

Results below the pre-registered minimum sample are descriptive only and say nothing about the claims.

## Paper trading, rule set R1 (H7, forward, exploratory)

- Bankroll $5.00 -> equity $0.59 (net -4.41 USD); closed trades 6, open 0, skipped at the fresh sell gate 1.
- Win rate 17%, mean -0.735 USD per trade (95% bootstrap interval -2.102 to +1.186), median -1.305, best trade +3.28 USD (100% of all gains), max drawdown 5.19 USD.
- Exit reasons: {'trail': 2, 'liq_drop_unsellable': 2, 'liq_drop': 2}. Evidence level: not enough trades (fewer than 30): no statement about an edge.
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
