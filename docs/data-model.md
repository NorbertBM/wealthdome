# Data model – collection `tracker`

All documents live in one collection, `tracker`. The research engine (scheduled Claude task) writes them; the app reads them.

| Document id | Written by | Content |
|---|---|---|
| `r_<Monday>` | Sunday run | Weekly report: recap, macro, calendar (German time), sectors, sources |
| `mkt_<Friday>` | Sunday run | Market table of 26 ETFs (returns vs IVV, 50/200-day, signals) – feeds the "Dome Shield" market mode |
| `pf_<Friday>` | Sunday run | Dome Portfolio snapshot: prices (EUR), weekly return, positions, catalysts, actions |
| `sw_<date>` | Sunday run / `SCOPE: SWING SCAN` | Swing-trade setups and rejected names |
| `an_<TICKER>` | `SCOPE: ANALYZE <TICKER>` | Dome stock analysis: quality gate, doubling test, signals, scores |
| `in_<TICKER>` | `SCOPE: INSPECT <TICKER>` | Stock inspection deck: collapse, foundation, walls, cracks, repair cost, verdict (score /5), speaker notes, `history` of earlier calls, 90-day `check` |
| `portfolio` | the owner | Holdings (quantities, themes) and cash |
| `rules` | the owner | Limits: maxStock, maxTheme, maxSpec, minCash, maxCash, blackoutDays, tranches, weeklyAlarm |
| `upd` | the app | Timestamps of pending requests (analyze / inspect) |

## Inspection scorecard rules

- Every call is checked 90 days after its `asOf` date against the S&P 500 (`spx` at the call vs `check.spx`).
- **Repair** is right if the stock beat the S&P 500, **Condemned** is right if it trailed it, **Watch** is right if it stayed within ±10 pp.
- Score = sum of five parts (foundation, walls, cracks, price, management), each 0 / 0.5 / 1.
- Re-inspecting a stock moves the current call into `history`; old calls are never deleted, the wrong ones included.
