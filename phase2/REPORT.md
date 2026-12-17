# XAGUSD PHASE II - DATA RECEIPT & DIGEST

Run: phase2_digest.py (python 3.12.14) at 2026-12-17 10:12:45 UTC. Input dir: `/workspace/XAGUSD`. Files found: 6.

## MANIFEST

| file | bytes | md5 | rows | first bar | last bar | tf | claimed | actual | symbol |
|---|---|---|---|---|---|---|---|---|---|
| CCMonthCapture XAGUSD D1 20261125-20261203.csv | 384 | 68d6bcd7d895a72901d3ee83d57f3437 | 7 | 2026-11-25 22:00:00 | 2026-12-03 22:00:00 | d1 | 2026 | 2026-11-25 22:00:00 .. 2026-12-03 22:00:00 | XAGUSD |
| CCMonthCapture XAGUSD h1 20190424-20261130.csv | 2340528 | 90503c9e494e5afe42d1a9b2a573bce7 | 44492 | 2019-04-24 16:00:00 | 2026-11-30 06:00:00 | h1 | 2019-2026 | 2019-04-24 16:00:00 .. 2026-11-30 06:00:00 | XAGUSD |
| CCMonthCapture XAGUSD h4 20200609-20261203.csv | 534810 | b2d4fc51f2fed0cce26814800f0b2486 | 10042 | 2020-06-09 09:00:00 | 2026-12-03 22:00:00 | h4 | 2020-2026 | 2020-06-09 09:00:00 .. 2026-12-03 22:00:00 | XAGUSD |
| CCMonthCapture XAGUSD t100 20261125-20261203.csv | 571445 | f6a8edb66eb59be8a7bbeab638f6de20 | 11083 | 2026-11-25 00:00:08 | 2026-12-03 23:59:37 | t100 | 2026 | 2026-11-25 00:00:08 .. 2026-12-03 23:59:37 | XAGUSD |
| CCMonthCapture XAGUSD t750 20210101-20261216.csv | 7315756 | 1354054dd89f9f6193c05158b61b8f26 | 141774 | 2021-01-03 23:02:27 | 2026-12-16 23:58:13 | t750 | 2021-2026 | 2021-01-03 23:02:27 .. 2026-12-16 23:58:13 | XAGUSD |
| CCMonthCapture XAGUSD t750 20261125-20261203.csv | 76185 | 97536a7f8ae5e80ceecb86b6c664afe5 | 1477 | 2026-11-25 00:05:12 | 2026-12-03 23:45:01 | t750 | 2026 | 2026-11-25 00:05:12 .. 2026-12-03 23:45:01 | XAGUSD |

- **d1**: 7 rows (1 file), 2026-11-25 22:00:00 .. 2026-12-03 22:00:00; overlap 0/0 identical, 0 conflicts.
- **h1**: 44492 rows (1 file), 2019-04-24 16:00:00 .. 2026-11-30 06:00:00; overlap 0/0 identical, 0 conflicts.
- **h4**: 10042 rows (1 file), 2020-06-09 09:00:00 .. 2026-12-03 22:00:00; overlap 0/0 identical, 0 conflicts.
- **t100**: 11083 rows (1 file), 2026-11-25 00:00:08 .. 2026-12-03 23:59:37; overlap 0/0 identical, 0 conflicts.
- **t750**: 141774 rows (2 files), 2021-01-03 23:02:27 .. 2026-12-16 23:58:13; overlap 1477/1477 identical, 0 conflicts.

## FORMAT

- CCMonthCapture XAGUSD D1 20261125-20261203.csv: 7 fields date,time,O,H,L,C,V confirmed
- CCMonthCapture XAGUSD h1 20190424-20261130.csv: 7 fields date,time,O,H,L,C,V confirmed
- CCMonthCapture XAGUSD h4 20200609-20261203.csv: 7 fields date,time,O,H,L,C,V confirmed
- CCMonthCapture XAGUSD t100 20261125-20261203.csv: 7 fields date,time,O,H,L,C,V confirmed
- CCMonthCapture XAGUSD t750 20210101-20261216.csv: 7 fields date,time,O,H,L,C,V confirmed
- CCMonthCapture XAGUSD t750 20261125-20261203.csv: 7 fields date,time,O,H,L,C,V confirmed

## INTEGRITY

- **d1**: wrong-field-count 0; OHLC violations 0; duplicate ts 0; non-monotonic 0; zero-range 0; zero-volume 0.
- **h1**: wrong-field-count 0; OHLC violations 0; duplicate ts 0; non-monotonic 0; zero-range 0; zero-volume 0.
- **h4**: wrong-field-count 0; OHLC violations 0; duplicate ts 0; non-monotonic 0; zero-range 0; zero-volume 0.
- **t100**: wrong-field-count 0; OHLC violations 0; duplicate ts 0; non-monotonic 0; zero-range 0; zero-volume 0.
- **t750**: wrong-field-count 0; OHLC violations 0; duplicate ts 0; non-monotonic 0; zero-range 0; zero-volume 0.

## GAPS & SEAMS

Timezone evidence (finest timeframe t100): UTC: session-open days (first bar after a >6h gap) start at 21:00-23:59 in 100% of cases; the 21/22 split flips with US DST (EDT/EST), matching the 21:00/22:00 UTC session boundary (histogram in receipt.json).
- d1 (thr 60.0h): weekend 1, holiday 0, UNEXPLAINED 0.
- h1 (thr 6.0h): weekend 392, holiday 6, UNEXPLAINED 1.
- h4 (thr 10.0h): weekend 338, holiday 4, UNEXPLAINED 0.
- t100 (thr 6.0h): weekend 1, holiday 0, UNEXPLAINED 0.
- t750 (thr 6.0h): weekend 309, holiday 15, UNEXPLAINED 0.
  - UNEXPLAINED 2020-12-31 18:00:00 -> 2021-02-01 00:00:00 (750.0h)
- holiday gaps by name: Christmas x8; New Year's Day x7; MLK Day x3; Independence Day x2; Thanksgiving x2; Labor Day x1; Memorial Day x1; Juneteenth x1
- hole map **d1**: 1 zero-bar days: 2026-11-27
- hole map **h1**: 30 zero-bar days: 2021-01-03..2021-01-08, 2021-01-10..2021-01-15 ... (full map in receipt.json)
- hole map **h4**: 4 zero-bar days: 2022-12-25, 2023-01-01 ... (full map in receipt.json)
- hole map **t100**: 0 zero-bar days: 
- hole map **t750**: 19 zero-bar days: 2021-07-25, 2021-12-12 ... (full map in receipt.json)
- weekend seams: 1015 total across timeframes, mean |drift| 0.22%, worst 5:
  - [h4] 2021-01-29 18:00:00 -> 2021-01-31 22:00:00 close 26.99100 reopen 28.36100 drift +1.37000 (5.08%)
  - [h1] 2026-01-30 21:00:00 -> 2026-02-01 23:00:00 close 84.93800 reopen 80.95300 drift -3.98500 (-4.69%)
  - [h4] 2026-01-30 18:00:00 -> 2026-02-01 22:00:00 close 84.93800 reopen 80.95300 drift -3.98500 (-4.69%)
  - [h1] 2026-04-10 20:00:00 -> 2026-04-12 22:00:00 close 75.90500 reopen 73.60000 drift -2.30500 (-3.04%)
  - [h4] 2026-04-10 17:00:00 -> 2026-04-12 21:00:00 close 75.90500 reopen 73.60000 drift -2.30500 (-3.04%)

## BAD TICKS

- **d1**: 7 flagged bars (wick x7; delta_close x5). Full rows in anomalies.csv.
- **h1**: 860 flagged bars (delta_close x709; wick x525; C x6; H x3). Full rows in anomalies.csv.
- **h4**: 1078 flagged bars (delta_close x818; wick x787; C x2; H x1). Full rows in anomalies.csv.
- **t100**: 0 flagged bars (). Full rows in anomalies.csv.
- **t750**: 200 flagged bars (delta_close x170; wick x96; H x2). Full rows in anomalies.csv.

## CROSS-VALIDATION

- same-timeframe overlaps: t750 1477/1477 identical
- daily H/L t100 vs d1, printed-day: 7 days, H match 0 (0.0%), L match 0 (0.0%)
- daily H/L t100 vs d1, session-day: 7 days, H match 6 (85.7%), L match 6 (85.7%)
- daily H/L t100 vs h4, printed-day: 8 days, H match 0, L match 1
- daily H/L t100 vs h4, session-day: 8 days, H match 1, L match 4
- daily H/L h4 vs d1, session-day: 6 days, H match 3 (50.0%), L match 1 (16.7%) - h4 grid is offset from the d1 day stamp, both readings reported

## CALIBRATION DIGEST

(per-year tables shown for 2021+; full history incl. pre-2021 in receipt.json. Cost tiers for XAGUSD: base 0.0200, stress 0.0500 per unit = 2.00000/5.00000 pips, as % of avg bar range.)

### d1 (reference bars/day ~n/a; ref ticks/day ~n/a (no tick file this run))

- d1: cross-validation/synthetic frame; per-year table and 2021+ stats in receipt.json.

### h1 (reference bars/day ~n/a; ref ticks/day ~n/a (no tick file this run))

- h1: cross-validation/synthetic frame; per-year table and 2021+ stats in receipt.json.

### h4 (reference bars/day ~n/a; ref ticks/day ~n/a (no tick file this run))

- h4: cross-validation/synthetic frame; per-year table and 2021+ stats in receipt.json.

### t100 (reference bars/day ~n/a; ref ticks/day ~n/a (no tick file this run))

| year | bars | days | bars/day | ticks/day | min/bar | avg rng | med rng | avg rng % | base % | stress % |
|---|---|---|---|---|---|---|---|---|---|---|
| 2026 | 11083 | 8 | 1385.4 | 138538.0 | 0.68 | 0.05401 | 0.048 | 0.13 | 37.03 | 92.57 |

- hourly bar density (00-24, printed hours): 00:441 01:833 02:737 03:546 04:315 05:590 06:655 07:392 08:458 09:402 10:385 11:375 12:440 13:742 14:732 15:715 16:582 17:438 18:360 19:298 20:281 21:115 23:251
- dead hours: 22; top hours: 01,13,02,14,15,06
### t750 (reference bars/day ~n/a; ref ticks/day ~n/a (no tick file this run))

- t750: cross-validation/synthetic frame; per-year table and 2021+ stats in receipt.json.


## PHASE II READINESS

- t500 ABSENT: MA layer not runnable; t500 exports required.
- t100 2026-11-25..2026-12-03: entry layer READY (11083 bars), but faithful-transpose cells NOT runnable - t500 MA layer absent, t500 exports required.
- not present in this run: t300, t500. t300 would be derivable from t100 (groups of 3, phase calibrated by sweep) if t100 present; t750 from t1 ticks (groups of 750) where tick coverage exists; neither is derivable from a coarser bar file alone.
- present extra timeframes enabling cross-validation: t750, h4, d1. NOT present in this run: t300.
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
