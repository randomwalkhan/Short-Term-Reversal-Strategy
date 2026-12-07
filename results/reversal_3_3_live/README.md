# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-07 15:35:05 EST`
Last processed slot: `manage_1530`

## Active Configuration

- Universe: `qqq_plus_leverage_etfs` (`qqq_only_filtered + SOXL + UPRO + DRAM`)
- Lookback window: `60d`
- Minimum current drop: `> 0.5%`
- Recovery target: `70% of the signal-day drop`
- Success-rate gate: `>= 80%`
- Matched-signal gate: `>= 10`
- Positioning: `50%` target allocation per new entry, up to `2` concurrent tickers
- Entry scan: `3:00 PM ET`
- Early-entry mode: `shadow-only`; `10:00 AM-12:00 PM ET` 5-minute scans still log candidates when `early_entry_score >= 0.67`, success rate `>= 88%`, matched signals `>= 30`, early reclaim `>= 60%`, and recovery stability `>= 0.55`, but they do not open positions
- Exit scans: `9:30 AM ET` and every `30` minutes through `4:00 PM ET`; off-hours `5-minute` checkpoints continue mark-to-market updates for open positions, while any legacy share positions still held from older versions continue extended-hours take-profit and stop loss scans until flat
- Live exit ladder: `+15% / +15% / -10%`
- Option entry liquidity gate: `open interest >= 110`, `volume >= 20`, `spread <= 14%`
- Option exit safety: stale option `lastPrice` may be shown for mark-to-market, but take-profit / stop-loss triggers require an executable quote from bid/ask or bid
- Entry timing overlay: short-window technical-indicator score using a `5d` feature window; only trade when `timing_score >= 0.50`
- Trend-health gate: block candidates in a short-term down channel when 10d return <= `-1.5%` and either log-slope <= `-0.25%/day` below the 10d lookback average or lower-close streak >= `4`
- No-trade rule: if the option is unavailable or fails the liquidity gate, skip the signal rather than falling back into shares
- Extended-hours handling: open option positions continue to refresh their paper marks on off-hours checkpoints; legacy share positions, if any, can still trigger take-profit fills at the target price and stop loss exits at the current visible quote
- Practical live-paper adjustment: entries use the current option mark price; regular-session stop-loss exits book the planned stop level, with no intraday future path otherwise assumed
- Chart views: `Overall / 1D / 1W / 1M`, default open panel is `Overall`

## Portfolio Snapshot

- Cash: `$47,379.30`
- Equity: `$98,296.80`
- Realized PnL: `$84,654.30`
- Unrealized PnL: `$3,642.50`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode          instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
  AMGN     option         option AMGN270115C00490000       2026-12-07                   0     31     47275.0                 50917.5        15.25          16.42      480.35        481.44          bid_ask_mid                      16.42                bid_ask_mid                    True          3642.5                    7.7         100.0               13              1.03         31.83           32.35                  30.47                1596.0           46.0               0.09                      ok
```

## Today's Closed Trades (2026-12-07)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
   TXN           80.00               10            3.20              6.31        279.48                79.57         0.653          pass              0.094              9.4                           0.264                3.57              0.540                  ok            True                  False
  AMGN          100.00               16            0.86              2.92        484.10                30.47         0.596          pass              0.662             54.2                           0.697               10.45              0.791                  ok            True                  False
  NXPI           83.33               12            3.42              6.42        265.85                70.15         0.548          pass              0.209             17.3                           0.369               10.32              1.321                  ok            True                  False
   HON           94.44               18            1.30              2.12        231.83                30.83         0.541          pass              0.513              6.8                           0.196                8.03              0.780                  ok            True                  False
  CDNS           82.76               29            1.29              2.64        291.49                55.19         0.541          pass              0.395             46.7                           0.400                2.58              0.161                  ok            True                  False
   CSX          100.00               19            0.94              0.34         52.21                25.33         0.539          pass              0.555             13.6                           0.247                5.93              0.664                  ok            True                  False
  PANW           86.36               22            2.94              9.60        462.50                75.37         0.529          pass              0.408             35.2                           0.430               31.92              3.308                  ok            True                  False
  PCAR           84.62               13            1.89              1.50        113.05                31.86         0.528          pass              0.218              7.3                           0.195                9.14              0.894                  ok            True                  False
   WDC           81.25               16            5.77             12.74        310.18               103.61         0.506          pass              0.210             28.8                           0.597               13.97              1.762                  ok            True                  False
  CTAS           95.00               20            0.82              1.28        221.83                17.98         0.501          pass              0.613             32.2                           0.420                0.25             -0.150                  ok            True                  False
  MPWR           65.22               23            2.68             25.09       1328.99               123.35         0.727          pass              0.269             36.5                           0.448               14.17              1.532                  ok           False                  False
   ADI           75.00               12            3.05              7.46        345.79               100.98         0.726          pass              0.109              7.6                           0.246               -2.19              0.197                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                                                                                                                                                                                 detail
2026-12-07T15:10:05.146621-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                        {"reason": "already_processed"}
2026-12-07T15:05:05.051293-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                        {"reason": "already_processed"}
2026-12-07T15:00:05.732971-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                        {"reason": "already_processed"}
2026-12-07T14:55:05.564660-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                        {"reason": "already_processed"}
2026-12-07T14:50:04.261173-05:00       entry_1500                   entry {"allocated_cash": 47275.0, "asset_type": "option", "contract_symbol": "AMGN270115C00490000", "contracts": 31, "early_entry_score": 0.616, "entry_mode": "regular", "entry_option_price": 15.25, "execution_mode": "option", "matched_signals": 13, "option_liquidity_status": "ok", "option_open_interest": 1596.0, "option_spread_pct": 9.18, "option_volume": 46.0, "success_rate": 100.0, "ticker": "AMGN", "timing_score": 0.604}
2026-12-07T14:50:04.261173-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                                              {"early_entry_score": 0.108, "option_liquidity_status": "low_volume", "option_open_interest": 306.0, "option_spread_pct": 10.71, "option_volume": 5.0, "reason": "no_trade_low_option_liquidity", "ticker": "TXN", "timing_score": 0.661}
2026-12-07T14:50:04.261173-05:00       entry_1500          timing_overlay                                                                                                                                                                                                                                                                                                                           {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-07", "training_samples": 6154, "window": 5}
2026-12-07T12:00:06.030210-05:00 early_entry_1200      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T11:55:03.914709-05:00 early_entry_1155      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-07T11:50:05.876578-05:00 early_entry_1150      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261207153505)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261207153505)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261207153505)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261207153505)

</details>
