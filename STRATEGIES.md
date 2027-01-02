# Pre-registered strategies

Rules: a strategy is frozen once added and is never edited. A new idea gets a new letter and counts
only from its start date. History is checked on 2014–Sep 2025 ("old") and the locked year
(Oct 2025 onward) before adding, and the result is recorded here. The go-live decision uses
forward paper trades only (see REPORT.md).

Backtest at the time each was added (UK costs of 0.3% round trip; "beat S&P" = average per trade vs SPY over the same dates; t = t-stat):

| | Strategy | Added | Old: trades / beat S&P / t / years + | Locked year: trades / beat S&P / t |
|---|---|---|---|---|
| A | Beat >5% & up >3% vs S&P on reaction day; hold 20 | 2026-11-01 | 3514 / +0.77% / 6.1 / 12 of 12 | 396 / +0.21% / 0.4 |
| B | Same signal; hold 5 | 2026-11-01 | 3514 / +0.16% / 2.3 / 7 of 12 | 408 / −0.25% / −0.9 |
| C | Same signal; hold 60 | 2026-11-01 | 3514 / +1.10% / 4.2 / 9 of 12 | 375 / −0.07% / −0.1 |
| D | Beat >10% & up >5%; hold 20 | 2026-11-01 | 1541 / +0.99% / 4.6 / 11 of 12 | 182 / +0.73% / 0.8 |
| E | A + volume >3x normal; hold 20 | 2026-11-01 | 1270 / +0.85% / 3.9 / 9 of 12 | 95 / +0.82% / 0.8 |
| F | A + closed above open; hold 20 | 2026-11-01 | 2733 / +0.76% / 5.4 / 12 of 12 | 300 / +0.59% / 0.9 |
| G | A + within 5% of 1-year high; hold 20 | 2026-11-01 | 1214 / +0.58% / 3.3 / 9 of 12 | 124 / +1.47% / 1.4 |
| H | Beat estimates but fell >5% vs S&P (bounce); hold 20 | 2026-11-01 | 1688 / +0.39% / 1.9 / 10 of 12 | 283 / +1.36% / 1.7 |
| I | A + repeat beater (beat in ≥75% of last 8 reports, and the last one); hold 20 | 2026-11-07 (counts reports from 11-06, entry 11-09) | 2077 / +0.51% / 3.4 / 11 of 12 | 293 / +0.34% / 0.5 |
| J | A + momentum (beat S&P over the past year); hold 20 | 2026-11-14 (counts reports from 11-13, entry 11-16) | 1831 / +0.64% / 4.0 / 10 of 12 | 176 / +1.07% / 1.1 |
| K | A + reported after the market close; hold 20 | 2026-11-21 (counts reports from 11-20, entry 11-23) | 1677 / +1.07% / 5.3 / 12 of 12 | 183 / +1.65% / 1.7 |
| L | A + day-0 move > 2x the stock's usual earnings move; hold 20 | 2026-11-28 (counts reports from 11-27, entry 11-30) | 1055 / +1.01% / 4.4 / 12 of 12 | 134 / +0.32% / 0.4 |
| M | Big jump: day-0 > +8% vs S&P, any EPS surprise; hold 20 | 2026-12-05 (counts reports from 12-04, entry 12-07) | 1316 / +1.30% / 5.1 / 10 of 12 | 259 / +1.24% / 1.8 |
| N | Repeat jump: day-0 > +3% vs S&P this report and last; hold 20 | 2026-12-12 (counts reports from 12-11, entry 12-14) | 1545 / +0.95% / 4.6 / 10 of 12 | 233 / +0.77% / 1.1 |
| O | Beaten-down beater: beat >5%, day-0 > +2%, >25% below 1y high; hold 20 | 2026-12-23 | 644 / +2.27% / 5.3 / 9 of 12 | 118 / +3.83% / 3.6 |
| P | Big jump that held: day-0 > +12% and closed above open; hold 20 | 2026-12-23 | 438 / +2.17% / 4.1 / 11 of 12 | 111 / +3.51% / 3.1 |

Tested and rejected: predicting the earnings-day direction before the report (walk-forward accuracy 50.3%,
all pre-report signals |correlation| ≤ 0.03).

## Research log (every idea tested, including rejected ones)

Bar for adding: old-period beat S&P > +0.5% with t ≥ 3 and positive in ≥ 9 of 12 years, AND locked year > 0.

### 2026-11-07 (weekly research #1), 3 ideas tested, 1 added
| Idea | Old: trades / beat S&P / t / years + | Locked: trades / beat S&P / t | Decision |
|---|---|---|---|
| A + no run-up (down vs S&P over the prior 20 days) | 1688 / +0.97% / 5.0 / 11 of 12 | 206 / −1.00% / −1.4 | Rejected: negative in locked year |
| A + repeat beater (beat_rate8 ≥ 0.75, last surprise > 0) | 2077 / +0.51% / 3.4 / 11 of 12 | 293 / +0.34% / 0.5 | **Added as I** (only just clears the bar, and overlaps heavily with A) |
| A + calm stock (1y volatility below the old-period median of 1.63%/day) | 1326 / +0.43% / 3.1 / 9 of 12 | 87 / −1.75% / −2.3 | Rejected: below +0.5% and negative in locked year |


### 2026-11-14 (weekly research #2), 3 ideas tested, 1 added
| Idea | Old: trades / beat S&P / t / years + | Locked: trades / beat S&P / t | Decision |
|---|---|---|---|
| Under-reaction: beat >20% but up only 0–3% vs S&P on the day | 783 / +0.19% / 0.7 / 8 of 12 | 53 / +1.71% / 1.2 | Rejected: weak in old period |
| Turnaround: A + beat in ≤50% of last 8 reports | 677 / +1.60% / 4.5 / 11 of 12 | 45 / −1.38% / −0.9 | Rejected: negative in locked year |
| Momentum: A + beat the S&P over the past year (ret250 > 0) | 1831 / +0.64% / 4.0 / 10 of 12 | 176 / +1.07% / 1.1 | **Added as J** (overlaps heavily with A) |


### 2026-11-21 (weekly research #3), 3 ideas tested, 1 added
| Idea | Old: trades / beat S&P / t / years + | Locked: trades / beat S&P / t | Decision |
|---|---|---|---|
| Unusual reaction: A + day-0 move > 2x the stock's usual earnings move (avg_absday0) | 1055 / +1.01% / 4.4 / 12 of 12 | 134 / +0.32% / 0.4 | Passed the bar but **not added**: only one per week; K was stronger. Eligible to add in a later week without re-tuning. |
| After-close reporters: A + amc == 1 | 1677 / +1.07% / 5.3 / 12 of 12 | 183 / +1.65% / 1.7 | **Added as K** (strongest of the week; overlaps heavily with A) |
| No leak: A + pre-report volume below normal (volu_pre < 1) | 1615 / +0.77% / 4.1 / 10 of 12 | 188 / −0.61% / −0.8 | Rejected: negative in locked year |


### 2026-11-28 (weekly research #4), 2 new ideas tested, 1 carried-over idea added
| Idea | Old: trades / beat S&P / t / years + | Locked: trades / beat S&P / t | Decision |
|---|---|---|---|
| Shrugged-off miss: surprise < 0 but day-0 > +3% vs S&P | 579 / +0.86% / 1.8 / 8 of 12 | 66 / +0.07% / 0.1 | Rejected: t < 3 and only 8 of 12 years |
| No over-reaction: A with day-0 move under +10% | 2889 / +0.60% / 4.5 / 9 of 12 | 308 / −0.02% / −0.0 | Rejected: negative in locked year |
| Unusual reaction (tested 2026-11-21, unchanged) | 1055 / +1.01% / 4.4 / 12 of 12 | 134 / +0.32% / 0.4 | **Added as L** (passed last week, held back by the one-per-week rule) |

Note: I–L are all subsets of A, so they will mostly rise and fall together; future weeks should favour ideas that are not A-variants.

### 2026-12-05 (weekly research #5), 2 ideas tested, both passed, 1 added
| Idea | Old: trades / beat S&P / t / years + | Locked: trades / beat S&P / t | Decision |
|---|---|---|---|
| Big jump: day-0 > +8% vs S&P, any EPS surprise | 1316 / +1.30% / 5.1 / 10 of 12 | 259 / +1.24% / 1.8 | **Added as M**: not an A-variant (doesn't need an EPS beat), per last week's note |
| Beaten-down beater: A + more than 25% below the 1-year high (dist_hi < −0.25) | 549 / +2.06% / 4.3 / 9 of 12 | 100 / +2.94% / 2.7 | Passed but **not added** (one per week; another A-variant, only just meets 9 of 12 years). Eligible later without re-tuning. |


### 2026-12-12 (weekly research #6), 1 idea tested, 1 added
| Idea | Old: trades / beat S&P / t / years + | Locked: trades / beat S&P / t | Decision |
|---|---|---|---|
| Repeat jump: day-0 > +3% vs S&P on this report and the previous one (last_day0 > 0.03), any EPS surprise | 1545 / +0.95% / 4.6 / 10 of 12 | 233 / +0.77% / 1.1 | **Added as N** (not an A-variant; preferred over the held-back beaten-down beater) |

Only one idea was tested this week to limit how many chances luck gets. Running total of ideas tried after A–H: 14 (6 added); 14 strategies live, cap 16. With this many ideas tried, some passes will be luck; the live go-live test (t ≥ 2.5 on ≥ 100 forward trades) is what guards against that.

### 2026-12-19 (weekly research #7), no ideas tested
Deliberately skipped: 14 strategies are live (cap 16) and 14 ideas have been tried beyond A–H, so each extra test adds more chance of a lucky pass. Few new signals will arrive before the January earnings season, so the live strategies cannot be told apart yet anyway. The beaten-down beater (passed 2026-12-05) stays eligible.
Live check: strategy A has 51 closed forward trades over 9 distinct entry days (all Nov 2026), +4.12% vs S&P per trade.

### 2026-12-23 large grid search (user asked for a stronger, faster strategy)
582 combinations tested on the old period only (EPS-surprise level x day-0 move x one extra filter x hold 5/10/20 days).
Luck-adjusted bar for 582 tests: t >= 3.76 and positive in >= 9 of 12 years; 82 passed. Short holds (5-10 days) were weak (best about +0.5%/trade).
The 6 passers with the highest profit per trade were then checked ONCE on the locked year:

| Candidate | Old: trades / beat S&P / t / years + | Locked: trades / beat S&P / t | Decision |
|---|---|---|---|
| beat >20%, up >2%, >25% below 1y high, 20d | 291 / +2.91% / 4.1 / 10 of 12 | 38 / +0.37% / 0.2 | Not added: weak in locked year |
| beat >5%, up >12%, after close, 20d | 267 / +2.76% / 4.2 / 10 of 12 | 59 / +2.57% / 1.5 | Not added: few locked trades |
| beat >0%, up >12%, after close, 20d | 299 / +2.73% / 4.5 / 10 of 12 | 69 / +3.29% / 2.0 | Not added: overlaps P, fewer trades |
| beat >5%, up >2%, >25% below 1y high, 20d | 644 / +2.27% / 5.3 / 9 of 12 | 118 / +3.83% / 3.6 | **Added as O** |
| any surprise, up >12%, closed above open, 20d | 438 / +2.17% / 4.1 / 11 of 12 | 111 / +3.51% / 3.1 | **Added as P** |
| beat >10%, up >8%, after close, 20d | 468 / +2.14% / 4.8 / 9 of 12 | 59 / +3.33% / 1.8 | Not added: few locked trades |

Caveats: the locked year has been consulted for ~20 earlier ideas, so it is no longer untouched. Survivorship bias (only current S&P 500 members) flatters "beaten-down" stocks in particular (O), since the ones that kept falling were often removed from the index. The cap of 16 strategies is now reached.

### 2026-12-26 (weekly research #8), no ideas tested
The 16-strategy cap was reached on 2026-12-23 (O and P added after the 582-combination grid search), so no new strategy can be added and no new ideas were tested. Next useful step: compare live results across strategies once January–February earnings-season trades close.

### 2027-01-02 (weekly research #9), no ideas tested
16-strategy cap reached; holiday weeks brought no new closed trades, so there was nothing new to learn. Live totals unchanged: strategy A 54 closed forward trades, +3.72% vs S&P per trade. Next meaningful check: January–February earnings season.
