# Edge research — event / flow edges on index CFDs, gold and FX

We are a small systematic desk running **MT5** (FTMO and Exness demo accounts, 100k each) researching
**calendar and flow-based edges** on US500 / US100 / US30, GER40, UK100, AUS200, EU50, XAUUSD, XAGUSD
and BTC/ETH. **No technical indicators**: only scheduled events, positioning, and supply/demand flows.

We publish our validated results and we are **looking for collaborators** (see below).

## Validated edges (four tests each: two-period split, walk-forward, permutation, non-event control)

| Edge | Instrument | Rule (UTC) | Effect | n | p (permutation) |
|---|---|---|---|---|---|
| NFP day — official BLS date | US30 | long, 11:00 → 16:00 | +0.859 ATR | 92 | 0.0162 |
| Monthly options expiry | US100 | short, daily (third Friday) | −0.130 ATR | 104 | 0.0052 |
| Triple witching (Mar/Jun/Sep/Dec) | GER40 | short, daily (third Friday) | −0.225 ATR | 33 | 0.0152 |
| CFTC COT extreme (<30th pct) | XAUUSD | long, Friday intraday | +0.146 ATR | 333 | 0.0368 |
| FOMC decision day | XAUUSD | long, 20:00 → 00:00 | +0.545 ATR | 80 | 0.037 |
| Overnight premium | US500 | long, 23:00 server (16:00 ET) → 16:30 server (09:30 ET) | +0.0349 ATR/night | 1470 | 0.0019 |
| Overnight premium | XAUUSD | same window | +0.0369 ATR/night | 2494 | 0.0003 |
| Overnight premium | US100 | same window | +0.0281 ATR/night | 1470 | 0.0105 |

**Rejected with numbers** (do not re-suggest): day-of-week/Monday effect, month-end and quarter-end
rebalancing, London-close continuation, pre-open momentum, generic mean-reversion, martingale,
VWAP/day-range position, last-30-minute intraday momentum (does not replicate on MT5 CFDs:
US500 −0.13 bp/trade, US100 −0.72, US30 −0.58), intraday options expiry on US500/GER40/JP225 after
Bonferroni, silver and Dow COT, pre-FOMC drift (dead in the literature), 4pm FX fix (dead post-2015).

**Protocol**: split sample in two periods (both must agree), walk-forward, permutation test
(p<0.05; Bonferroni when scanning variants), control arm on non-event days; costs measured on the
demo account (spread + swap + slippage), never assumed. Every number above +0.20 R is treated as an
error until its cause is found.

## What we are looking for

1. **Historical consensus vs actual surprises** for US CPI / PPI / NFP, 2015–2026, in bulk
   (we have ForexFactory data 2007–2025-04 and a high-impact file for 2025; 2026 is a gap).
2. **Historical option open interest / gamma** for SPX / NDX and BTC (Deribit) to test
   expiry-day and gamma effects.
3. **Replication and critique** of our tests: anyone with MT5 data who wants to check the numbers.
4. **Any validated event/flow edge you are willing to share, with the numbers.**

Open an issue or a discussion here, or write in the Hugging Face dataset (see below).

## Data in this repo

- `nfp_dates_full.csv` — official BLS Employment Situation release dates 2015–2027 (155 rows).
  Note: NFP is **not** reliably the first Friday (26 of 143 dates 2015–2026 differ).
- `fomc_dates.csv` — Federal Reserve decision dates 2008–2026 (from the public central-bank
  decisions dataset).

## License
MIT for the code and the derived date files. Sources are credited in the files.
