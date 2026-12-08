# Data format

Parquet, zstd, partitioned `data/{table}/year=YYYY/month=MM/*.parquet`. Timestamps in IST (bar start time). Store raw values as returned; compute indicators at load time. Keep NULLs, do not fill gaps.

| Table | Columns |
|---|---|
| spot | ts, open, high, low, close |
| vix | ts, open, high, low, close |
| futures | ts, contract_expiry, open, high, low, close, volume, oi |
| options | ts, expiry, expiry_code (1 near, 2 next), dte, is_expiry_day, strike, atm_offset (-12..+12), atm_strike, opt_type (CE/PE), open, high, low, close, volume, oi, iv, spot |
| meta/expiries | expiry, weekday, is_holiday_adjusted |
| meta/lot_sizes | effective_from, effective_to, lot_size |

Unique key for options: (ts, expiry, strike, opt_type). Sort by expiry, strike, opt_type, ts. Fetch +/-12 strikes around ATM for both expiry codes.
