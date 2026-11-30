# XAGUSD PHASE II - DATA RECEIPT & DIGEST

Run: phase2_digest.py (python 3.12.14) at 2026-11-30 07:29:18 UTC. Input dir: `/workspace/XAGUSD`. Files found: 1.

## MANIFEST

| file | bytes | md5 | rows | first bar | last bar | tf | claimed | actual | symbol |
|---|---|---|---|---|---|---|---|---|---|
| CCMonthCapture XAGUSD h1 20190424-20261130.csv | 2340528 | 90503c9e494e5afe42d1a9b2a573bce7 | 44492 | 2019-04-24 16:00:00 | 2026-11-30 06:00:00 | h1 | 2019-2026 | 2019-04-24 16:00:00 .. 2026-11-30 06:00:00 | XAGUSD |

- **h1**: 44492 rows (1 file), 2019-04-24 16:00:00 .. 2026-11-30 06:00:00; overlap 0/0 identical, 0 conflicts.

## FORMAT

- CCMonthCapture XAGUSD h1 20190424-20261130.csv: 7 fields date,time,O,H,L,C,V confirmed

## INTEGRITY

- **h1**: wrong-field-count 0; OHLC violations 0; duplicate ts 0; non-monotonic 0; zero-range 0; zero-volume 0.

## GAPS & SEAMS

Timezone evidence (finest timeframe h1): UTC: session-open days (first bar after a >6h gap) start at 21:00-23:59 in 99% of cases; the 21/22 split flips with US DST (EDT/EST), matching the 21:00/22:00 UTC session boundary (histogram in receipt.json).
- h1 (thr 6.0h): weekend 392, holiday 6, UNEXPLAINED 1.
  - UNEXPLAINED 2020-12-31 18:00:00 -> 2021-02-01 00:00:00 (750.0h)
- holiday gaps by name: Christmas x3; New Year's Day x3
- hole map **h1**: 30 zero-bar days: 2021-01-03..2021-01-08, 2021-01-10..2021-01-15 ... (full map in receipt.json)
- weekend seams: 383 total across timeframes, mean |drift| 0.30%, worst 5:
  - [h1] 2026-01-30 21:00:00 -> 2026-02-01 23:00:00 close 84.93800 reopen 80.95300 drift -3.98500 (-4.69%)
  - [h1] 2026-04-10 20:00:00 -> 2026-04-12 22:00:00 close 75.90500 reopen 73.60000 drift -2.30500 (-3.04%)
  - [h1] 2020-03-13 20:00:00 -> 2020-03-15 22:00:00 close 14.74800 reopen 15.12900 drift +0.38100 (2.58%)
  - [h1] 2026-07-24 20:00:00 -> 2026-07-26 22:00:00 close 58.19100 reopen 59.58600 drift +1.39500 (2.40%)
  - [h1] 2026-01-23 21:00:00 -> 2026-01-25 23:00:00 close 103.23200 reopen 105.67700 drift +2.44500 (2.37%)

## BAD TICKS

- **h1**: 860 flagged bars (delta_close x709; wick x525; C x6; H x3). Full rows in anomalies.csv.

## CROSS-VALIDATION

- same-timeframe overlaps: no same-timeframe overlaps (one file per timeframe)
- no cross-timeframe checks possible.

## CALIBRATION DIGEST

(per-year tables shown for 2021+; full history incl. pre-2021 in receipt.json. Cost tiers for XAGUSD: base 0.0200, stress 0.0500 per unit = 2.00000/5.00000 pips, as % of avg bar range.)

### h1 (reference bars/day ~n/a; ref ticks/day ~n/a (no tick file this run))

- h1: cross-validation/synthetic frame; per-year table and 2021+ stats in receipt.json.


## PHASE II READINESS

- t500 ABSENT: MA layer not runnable; t500 exports required.
- t100 entry layer ABSENT - faithful-transpose cells not yet runnable offline; t100 exports still required. t300/t750 cells are not derivable from t500 alone.
- not present in this run: t300, t500, t750. t300 would be derivable from t100 (groups of 3, phase calibrated by sweep) if t100 present; t750 from t1 ticks (groups of 750) where tick coverage exists; neither is derivable from a coarser bar file alone.
- No strategy backtest in this run - receipt and digest only; the strategy grid is a separate, later prompt.

## METHOD

- Tool: `phase2_digest.py` (python 3.12.14, stdlib only): `python3 phase2_digest.py <input_dir> [--instrument I --spread-base B --spread-stress S --pip P --synth-t500] [--out DIR]`; artifacts written next to the data; raw files read-only (in-memory copies).
- Parse: CSV, delimiter/header auto-detected; dates YYYY.MM.DD/YYYY-MM-DD/YYYY/MM/DD/YYYYMMDD; times HH:MM[:SS[.fff]]; bar files = 7 fields date,time,O,H,L,C,V (time,date auto-swapped); tick files = 4 fields date,time,bid,ask (ms timestamps) summarized as tick reference only. Bar timestamps are OPEN times, printed as-is; close-time = next bar open; last bar of each file open-ended.
- Symbol gate per file: median price outside the XAGUSD range (>=200) => SUSPECT wrong symbol, excluded from merge, both readings reported. Refs: XAUUSD ~1798->~4500s; GBPJPY ~124-220; EURUSD ~0.8-1.6.
- Merge per timeframe: dedupe by timestamp across files; overlaps compared bit-for-bit on printed OHLCV; conflicts reported with both readings (first file kept for stats, count disclosed). Integrity: field count != 7; H < max(O,C) or L > min(O,C); duplicate/non-monotonic timestamps; zero-range; zero-volume.
- Gap threshold per timeframe = max(6h, 2.5x median inter-bar gap). Class: weekend = Thu/Fri/Sat -> Sun/Mon 40-80h (intraday DST-adjusted 48-50h: 49h + Sun-Fri UTC offset, 4h EDT / 5h EST); holiday = span covers a computed US federal holiday 1998-2026 (Good Friday via computus, observance shifts, + 2025-01-09); else UNEXPLAINED (each listed). Hole map: zero-bar dates in [first,last] excl. Saturdays + listed holidays.
- Bad ticks (instrument-scaled, % of price): |dClose| > 1.5% of prev close (across_gap if gap > threshold), wick (H-L) > 2.5% of close, H or C == next session's reopen open (3dp) after such a gap (feed-contamination class). All flagged -> anomalies.csv; nothing deleted or fixed.
- Cross-validation: same-timeframe overlap equality; t500 = groups of 5 consecutive t100 (all 5 phases swept from file start, exact OHLCV + span); t300 = groups of 3; t100/t750 vs groups of 100/750 t1 ticks (mid and bid); daily H/L of finest frame vs h4/d1 under BOTH day definitions: printed date and DST-aware session day (open 22:00 UTC EDT / 23:00 UTC EST); --synth-t500 builds t500 from t100 groups of 5 phase 0, marked SYNTHETIC (on XAUUSD native t500 matched phase 3, 375380/375380 exact, so synthetic phase-0 grid is not bit-identical to the native chart).
- Digest: per-year bars/day, implied ticks/day = bars/day x tick size, median min/bar, avg/median range and % of close; cost ratio = spread / avg range (base 0.02, stress 0.05 per unit = 2.0/5.0 pips); hourly density on printed hours; Feb-Mar 2026 blowoff/crash metrics; weekend seam drift = reopen - prior close. Timezone: session-open first-bar hour histogram of finest timeframe vs the 21:00/22:00 UTC boundary (DST-shifting).
- Budget: REPORT.md hard-capped at 15 KB (long lists truncated here; full detail in receipt.json / anomalies.csv). Prices 3dp, percentages 2dp, timestamps full date+time as printed.
