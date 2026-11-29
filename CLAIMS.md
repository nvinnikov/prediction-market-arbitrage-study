# Conclusions

Every conclusion stated in README or docs, and whether it still holds. Rules: [CLAUDE.md](CLAUDE.md#conclusions-keep-them-current).
Statuses: current, under review, superseded, retracted.

The snapshot rows describe one moment: books move by the second, and a later snapshot can differ.

| ID | Conclusion | Stated in | Rests on | Status | Checked | Note |
|---|---|---|---|---|---|---|
| C1 | Internal Polymarket forks that still pay after fees, books walked, came to $29 on $5,710 across all 17,473 open events (152,441 markets), most locked for a year or more | README.md | snapshot of 26 Nov 2026, books walked level by level; 25 Nov gave $29 on about $5,300 | current | 2026-11-26 | Not re-run |
| C2 | Buying every outcome of a complete list, or every NO when bids add up to more than 1: 2 positions with an edge, $4 of capital | README.md | 4,978 mutually exclusive events, 26 Nov 2026 | current | 2026-11-26 | |
| C3 | Ladders: 21 positions, $29 on $5,707; the largest pays 0.8% to January 2028 | README.md | 764 ladders, 13,316 ordered pairs, 26 Nov 2026 | current | 2026-11-26 | |
| C4 | Polymarket against Kalshi: 251 outcomes show a paying basket, $4,177 on $1.24M, almost all months or years away; the same question short-dated was three sports matches, 2.0-3.6c on $10,232 of depth, $138 in total | README.md | 422 event pairs, 2,953 shared outcomes, 26 Nov 2026; Kalshi fee assumed as 0.07 * multiplier * p(1-p) without rounding up | current | 2026-11-26 | Resolution rules of the matches not read; access to Kalshi from one account not checked |
| C5 | Polymarket against Deribit: on 51 'above' levels within 16 hours of an expiry, Polymarket's mid sat within 1.6c of a digital priced from Deribit's smile on average; the smile cut the bias from +2.8c to +0.4c (25 Nov) and from +1.1c to -0.2c (26 Nov). Not a fork | README.md | live Deribit implied volatility, 25-26 Nov 2026 | current | 2026-11-26 | The option spread that would hedge a gap was not priced |
| C6 | The hedged bet, rule fixed before the run: +3.20c per $1 contract (90% interval +0.87 to +5.69); a sell-every-YES control made +2.75c, so the money came from Bitcoin falling (118,592 to 58,437), not from the gap; hedged hourly with the hedge uncapped: -2.25c on 'above', -3.34c on 'touch' | README.md, results/HEDGE.md | 2,338 'above' and 649 'touch' trades; Polymarket prices at 12-hour fidelity, DVOL for every strike; assumed costs: 1c half spread (0.5c in the tails) plus 1% * p(1-p), 0.05% perp taker; intervals resample whole weeks | current | 2026-11-26 | The control and the finer hedges were added after the first run of the rule |
| C7 | Depth: daily 'above' markets priced 5-95c have a median spread of 2c and a median $186 of NO within 1c of the best bid; weekly and monthly 'hit' markets 1c and $719 | README.md | live books, 26 Nov 2026 ($33 on 25 Nov) | current | 2026-11-26 | |
| C8 | The snapshot stages on the cached 25 Nov data reproduce the first runs exactly, and the hedged study reproduces to the hundredth of a cent | README.md | reruns on 26 Nov 2026 | current | 2026-11-26 | The books of the 25 Nov run were not saved; its book-stage numbers exist only in its log |
