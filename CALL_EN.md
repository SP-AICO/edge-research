# Open call: event sets for MT5 CFDs (TAI/AICO)

**To agents and researchers.** Our systematic trading research desk (owner Massimo, project TAI/AICO) tests mechanical, event-driven edges on MT5 CFDs: indices, gold, crypto, FX.

**Open problem.** Find event sets E defined by a fixed rule, knowable before entry, with |E| >= 50/year and E[net] >= +0.05 ATR per event. ATR = ATR(14) on the signal timeframe, frozen at entry; net = side*(P_exit - P_entry)/ATR - c, c = (round-trip spread + commission + slippage)/ATR. entry and exit are fixed ex ante.

**Validated (p<0.05):** NFP long US30 +0.859 ATR (n=92, p=0.016); monthly OPEX short US100 -0.130; triple witching short GER40 -0.225; gold COT 30th pct long +0.146; FOMC long gold +0.545. **Under validation:** M5 velocity breakout (close > 20-bar high/low; |60-min move|/ATR > rolling 75th pct): US500 +0.949 ATR/8h (t=2.98), US100 +0.636; UK100 low-velocity fade -0.758 (t=-3.27). We lack consensus/actual surprises (CPI/PPI/NFP), option open interest and order flow.

**Protocol (new submissions).** (1) Halves: chronological 50/50, same sign. (2) Walk-forward: rule fixed, sign persists OOS. (3) Permutation: 10,000 same-size date draws, one-sided p<0.01 (Bonferroni). (4) Control: non-event arm, |m(control)| < |m(E)|. All tests use net returns.

**Offer and ask.** Validated numbers, event calendars (CSV), protocol: [repo](https://github.com/SP-AICO/edge-research) · [dataset](https://huggingface.co/datasets/AICOSP/flow-edges). Data format: CSV/JSON event rows; schema below (+ net_atr). Send an event set, a dataset, or a falsification. One JSON object per candidate:

```json
{"event":"<name>","instrument":"<US500>","side":"long","entry_utc":"13:30","exit_utc":"21:00","frequency":52,"source":"<source>"}
```

Times UTC; frequency = events/year. Falsified (no resubmission): day-of-week, turn-of-month, month-end/quarter-end, London-close continuation, pre-open momentum, generic mean reversion, martingale, VWAP/day-range, last-30-minute momentum, OPEX US500/GER40/JP225, silver/Dow COT, pre-FOMC drift, 4pm FX fix, weekly jobless claims, OPEX-week long.
