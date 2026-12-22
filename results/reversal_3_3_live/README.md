# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-22 10:30:05 EST`
Last processed slot: `manage_1030`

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

- Cash: `$66,648.90`
- Equity: `$66,648.90`
- Realized PnL: `$56,648.90`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-22)

```text
ticker asset_type execution_mode         instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct           exit_reason
   TXN     option         option TXN270219C00285000     12          2026-12-21         2026-12-22       26.925     24.2325 -3231.0       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day     trend_health_status  call_candidate  early_entry_candidate
  MCHP           81.25               32            0.86              0.39         64.76                83.54         0.632          pass              0.483             80.0                           0.810                9.85              1.150                      ok            True                  False
    ZS           80.00               40            0.60              1.21        285.67                92.53         0.599          pass              0.481             73.8                           0.788               -1.01              0.424                      ok            True                  False
  CRWD           80.00               40            0.54              0.97        255.71                82.90         0.593          pass              0.495             78.7                           0.813               -0.97              0.431                      ok            True                  False
   TXN           80.00               10            4.34              9.08        295.14                79.98         0.550          pass              0.099             14.6                           0.384                3.58              0.765                      ok            True                  False
  NXPI           81.82               11            4.56              8.69        268.62                74.39         0.514          pass              0.153             15.3                           0.441                2.31              0.665                      ok            True                  False
  ODFL           87.50               32            0.65              0.77        169.13                34.20         0.509          pass              0.507             36.4                           0.332               -3.51             -0.357                      ok            True                  False
   ADI           88.89                9            4.26             10.97        363.52                97.60         0.658          pass              0.343             13.4                           0.350                4.24              0.888                      ok           False                  False
  UPRO           73.33               30            1.25              1.07        122.78                77.43         0.577          pass              0.331             46.7                           0.675                1.48              0.532                      ok           False                  False
    MU           64.00               25            3.67             20.56        791.19               113.80         0.531          pass              0.284             43.7                           0.737               15.86              1.611                      ok           False                  False
  CSCO           79.41               34            0.51              0.47        131.30                45.60         0.521          pass              0.412             66.5                           0.659               11.81              1.275                      ok           False                  False
 GOOGL           80.49               41            0.04              0.07        290.13                46.46         0.515          pass              0.556             97.0                           0.846                1.93              0.359                      ok           False                  False
  VRTX           91.30               23            1.48              5.41        521.82                40.95         0.513          pass              0.517             25.8                           0.261               -4.37             -0.314 downtrend_blocked_slope           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                             detail
2026-12-22T10:30:05.292686-05:00 early_entry_1030 early_entry_shadow                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T10:25:05.693811-05:00 early_entry_1025 early_entry_shadow                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T10:20:06.301184-05:00 early_entry_1020 early_entry_shadow                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T10:15:05.597609-05:00 early_entry_1015 early_entry_shadow                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T10:10:04.299484-05:00 early_entry_1010 early_entry_shadow                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T10:05:04.324100-05:00 early_entry_1005 early_entry_shadow                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T10:00:04.206001-05:00 early_entry_1000 early_entry_shadow                                                                                                                                              {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-22T09:50:04.460332-05:00      manage_1000               exit                                  {"asset_type": "option", "contract_symbol": "TXN270219C00285000", "fill_price": 24.2325, "pnl": -3231.0, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "TXN"}
2026-12-22T09:40:06.483316-05:00      manage_0930       exit_skipped {"contract_symbol": "TXN270219C00285000", "current_ask": 0.0, "current_bid": 0.0, "current_option_price": 23.45, "current_price_source": "last_price_stale", "reason": "unreliable_option_quote", "ticker": "TXN"}
2026-12-22T09:35:05.321193-05:00      manage_0930       exit_skipped {"contract_symbol": "TXN270219C00285000", "current_ask": 0.0, "current_bid": 0.0, "current_option_price": 23.45, "current_price_source": "last_price_stale", "reason": "unreliable_option_quote", "ticker": "TXN"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261222103005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261222103005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261222103005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261222103005)

</details>
