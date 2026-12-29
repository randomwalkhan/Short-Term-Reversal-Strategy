# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-29 12:22:13 EST`
Last processed slot: `manage_1230`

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

- Cash: `$74,488.90`
- Equity: `$74,488.90`
- Realized PnL: `$64,488.90`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-29)

```text
ticker asset_type execution_mode          instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price    pnl  return_pct                  exit_reason
  CRWD     option         option CRWD270219C00260000     16          2026-12-28         2026-12-29       21.275        24.6 5320.0   15.628672 take_profit_day1_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  MCHP           82.35               34            0.63              0.30         67.91                66.05         0.627          pass              0.461             58.7                           0.549               19.33              1.921                  ok            True                  False
   TXN           91.89               37            0.52              1.07        294.73                53.74         0.579          pass              0.754             66.2                           0.557               12.15              1.186                  ok            True                   True
   APP           94.59               37            0.71              2.49        497.99                60.48         0.577          pass              0.786             52.9                           0.532               14.72              1.662                  ok            True                  False
  QCOM           83.33               36            0.67              0.77        164.08                57.12         0.577          pass              0.320              0.0                             NaN               10.08              0.918                  ok            True                  False
   ADI           94.59               37            0.75              1.89        361.62                55.72         0.570          pass              0.782             51.9                           0.552               10.06              0.982                  ok            True                  False
  TTWO           85.19               27            1.23              1.82        209.42                51.95         0.551          pass              0.334              8.9                           0.216               -1.21              0.176                  ok            True                  False
   AEP           83.33               18            0.80              0.71        126.59                20.60         0.548          pass              0.292             31.5                           0.626                2.50              0.433                  ok            True                  False
  VRSK           92.86               28            0.59              0.89        214.62                28.12         0.542          pass              0.525              2.7                           0.084                1.13              0.377                  ok            True                  False
   TRI           84.00               25            0.77              0.55        101.96                35.57         0.542          pass              0.295             11.2                           0.178               -2.68              0.087                  ok            True                  False
  MSFT           85.71               35            0.62              2.01        462.87                38.13         0.524          pass              0.389              5.7                           0.142                7.63              1.045                  ok            True                  False
  META           85.29               34            0.59              3.03        727.81                36.94         0.505          pass              0.440             29.6                           0.257                9.96              1.125                  ok            True                  False
  SOXL           64.52               31            4.33              1.20         38.98               192.85         0.770          pass              0.279             20.8                           0.299               23.02              1.772                  ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot              event_type                                                                                                                                                                                                                                                                                                                                                                                                                                detail
2026-12-29T11:33:45.619654-05:00 early_entry_1130      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-29T11:33:45.619654-05:00      manage_1130                    exit                                                                                                                                                                                                                                                {"asset_type": "option", "contract_symbol": "CRWD270219C00260000", "fill_price": 24.6, "pnl": 5320.0, "reason": "take_profit_day1_hit_at_scan", "return_pct": 15.63, "ticker": "CRWD"}
2026-12-29T11:17:11.536191-05:00 early_entry_1115      early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                 {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-29T00:00:04.741565-05:00     data_refresh            data_refresh                                                                                                                                                                                                                                                                                                                                                                                                             {'saved': 91, 'empty': 2}
2026-12-28T15:10:04.512654-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                       {"reason": "already_processed"}
2026-12-28T15:05:06.528822-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                       {"reason": "already_processed"}
2026-12-28T15:00:04.613307-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                       {"reason": "already_processed"}
2026-12-28T14:55:05.483211-05:00       entry_1500            slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                       {"reason": "already_processed"}
2026-12-28T14:50:05.511263-05:00       entry_1500                   entry {"allocated_cash": 34040.0, "asset_type": "option", "contract_symbol": "CRWD270219C00260000", "contracts": 16, "early_entry_score": 0.502, "entry_mode": "regular", "entry_option_price": 21.275, "execution_mode": "option", "matched_signals": 40, "option_liquidity_status": "ok", "option_open_interest": 1499.0, "option_spread_pct": 4.0, "option_volume": 146.0, "success_rate": 80.0, "ticker": "CRWD", "timing_score": 0.62}
2026-12-28T14:50:05.511263-05:00       entry_1500 entry_candidate_skipped                                                                                                                                                                                              {"early_entry_score": 0.524, "option_liquidity_status": "low_volume", "option_open_interest": 110.0, "option_spread_pct": 7.54, "option_volume": 3.0, "reason": "no_trade_low_option_liquidity", "ticker": "WDC", "timing_score": 0.628}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261229122213)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261229122213)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261229122213)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261229122213)

</details>
