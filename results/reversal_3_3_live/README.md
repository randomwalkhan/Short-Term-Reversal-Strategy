# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-18 15:10:06 EST`
Last processed slot: `entry_1500`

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

- Cash: `$40,438.65`
- Equity: `$73,926.15`
- Realized PnL: `$63,151.15`
- Unrealized PnL: `$775.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode        instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
    MU     option         option MU270129C00800000       2026-12-18                   0      5     32712.5                 33487.5        65.42          66.97      801.24         802.4          bid_ask_mid                      66.97                bid_ask_mid                    True           775.0                   2.37         81.82               11              6.81         59.03           59.96                 125.49                 126.0          349.0               0.05                      ok
```

## Today's Closed Trades (2026-12-18)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
    MU           81.82               11            6.61             39.80        842.75               125.49         0.556          pass              0.232             40.4                           0.606               10.43              1.872                                 ok            True                  False
  SOXL           65.79               38            0.21              0.06         45.07               286.31         0.971          pass              0.578             98.0                           0.818               17.82              1.784                                 ok           False                  False
  MPWR           76.19               42            0.04              0.38       1539.81               117.65         0.752          pass              0.573             99.1                           0.830               14.91              1.289                                 ok           False                  False
  AMAT           66.67               39            0.27              0.62        326.31                98.03         0.686          pass              0.545             94.4                           0.831                1.27             -0.089                                 ok           False                  False
  MRVL           74.29               35            1.84              2.27        175.71               110.35         0.659          pass              0.398             55.0                           0.496               14.17              1.457                                 ok           False                  False
  LRCX           74.19               31            1.88              2.63        198.52                99.21         0.655          pass              0.397             63.8                           0.581               -0.31             -0.124                                 ok           False                  False
  INTC           65.12               43            0.44              0.18         58.51               100.12         0.641          pass              0.537             90.9                           0.733               -0.30             -0.144                                 ok           False                  False
   STX           69.23               26            3.47             15.31        624.22               113.39         0.635          pass              0.303             44.3                           0.515               12.11              1.510                                 ok           False                  False
  MSTR           70.21               47            0.60              0.24         58.70               112.33         0.634          pass              0.537             91.1                           0.588               -9.24             -1.770 downtrend_blocked_slope_and_streak           False                  False
  DXCM           88.89               45            0.07              0.04         79.48                72.69         0.612          pass              0.782             94.5                           0.563                9.55              0.552                                 ok           False                  False
  INSM           85.71               42            0.06              0.07        170.27                81.18         0.595          pass              0.569             52.5                           0.478               -0.17             -0.027                                 ok           False                  False
   WDC           76.19               21            4.79             12.74        374.57               107.88         0.570          pass              0.230             33.3                           0.414               14.63              1.956                                 ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                             detail
2026-12-18T15:10:06.154997-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                    {"reason": "already_processed"}
2026-12-18T15:05:04.875388-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                    {"reason": "already_processed"}
2026-12-18T15:00:05.676509-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                    {"reason": "already_processed"}
2026-12-18T14:55:04.754111-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                    {"reason": "already_processed"}
2026-12-18T14:50:05.861464-05:00       entry_1500              entry {"allocated_cash": 32712.5, "asset_type": "option", "contract_symbol": "MU270129C00800000", "contracts": 5, "early_entry_score": 0.225, "entry_mode": "regular", "entry_option_price": 65.425, "execution_mode": "option", "matched_signals": 11, "option_liquidity_status": "ok", "option_open_interest": 126.0, "option_spread_pct": 5.12, "option_volume": 349.0, "success_rate": 81.82, "ticker": "MU", "timing_score": 0.545}
2026-12-18T14:50:05.861464-05:00       entry_1500     timing_overlay                                                                                                                                                                                                                                                                                                                       {"status": "cached", "threshold": 0.5, "trade_date_et": "2026-12-18", "training_samples": 6095, "window": 5}
2026-12-18T12:00:05.578057-05:00 early_entry_1200 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:55:04.573546-05:00 early_entry_1155 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:50:05.529625-05:00 early_entry_1150 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-18T11:45:04.428203-05:00 early_entry_1145 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261218151006)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261218151006)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261218151006)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261218151006)

</details>
