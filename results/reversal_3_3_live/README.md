# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-11 09:50:05 EST`
Last processed slot: `manage_1000`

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

- Cash: `$85,210.80`
- Equity: `$85,210.80`
- Realized PnL: `$75,210.80`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-11)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
  CTSH           85.19               27            0.94              0.41         62.49                36.89         0.503          pass              0.338             11.9                           0.229               -2.11             -0.100                                 ok            True                  False
  NVDA           67.57               37            0.33              0.29        125.44               125.96         0.785          pass              0.513             84.8                           0.429              -16.71             -2.389 downtrend_blocked_slope_and_streak           False                  False
    ZS           84.44               45            0.15              0.27        262.21                97.90         0.647          pass              0.665             93.8                           0.599                9.37              0.666                                 ok           False                  False
  COST          100.00                4            0.45              3.36       1064.88                16.15         0.638          pass              0.654             63.4                           0.375               -3.31             -0.194           downtrend_blocked_streak           False                  False
  CRWD           87.23               47            0.10              0.17        234.50                87.90         0.592          pass              0.737             95.0                           0.592                7.89              0.527                                 ok           False                  False
  SNPS           73.91               23            1.60              4.94        440.25                64.24         0.575          pass              0.237             31.0                           0.267                3.63              0.328                                 ok           False                  False
  CSCO           79.49               39            0.05              0.04        116.06                57.42         0.556          pass              0.538             96.5                           0.595               19.56              2.160                                 ok           False                  False
  INTU           80.49               41            0.09              0.18        279.23                59.37         0.551          pass              0.554             95.3                           0.814                2.62              0.385                                 ok           False                  False
  CDNS           83.78               37            0.43              0.90        296.94                57.44         0.546          pass              0.512             58.9                           0.381               -2.59             -0.287 downtrend_blocked_slope_and_streak           False                  False
 CMCSA           91.18               34            0.30              0.06         26.26                39.32         0.527          pass              0.651             46.7                           0.316                0.46              0.454                                 ok           False                  False
  ODFL           95.65               23            1.12              1.32        168.19                34.84         0.526          pass              0.606             22.2                           0.244               -5.04             -0.608            downtrend_blocked_slope           False                  False
   TRI           90.91               33            0.46              0.34        106.24                41.28         0.526          pass              0.554             19.0                           0.289               -5.21             -0.089                                 ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            detail
2026-12-11T09:20:05.228888-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         {'saved': 91, 'empty': 2}
2026-12-10T11:25:02.537870-05:00 early_entry_1125 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-10T10:55:01.586877-05:00 early_entry_1055 early_entry_shadow {"contract_symbol": "CEG270115C00240000", "current_drop_pct": 0.92, "early_entry_score": 0.766, "early_reclaim_pct": 72.3, "entry_ask": 14.6, "entry_bid": 14.0, "entry_mode": "early", "entry_option_price": 14.3, "hypothetical_budget": 42605.4, "hypothetical_contracts": 29, "matched_signals": 37, "option_liquidity_status": "ok", "option_open_interest": 632.0, "option_spread_pct": 4.2, "option_volume": 57.0, "reason": "shadow_mode_no_order", "recovery_stability_score": 0.839, "shadow_only": true, "success_rate": 91.89, "ticker": "CEG", "timing_score": 0.521, "top_candidates": [{"current_drop_pct": 0.92, "early_entry_score": 0.766, "early_reclaim_pct": 72.3, "matched_signals": 37, "recovery_stability_score": 0.839, "success_rate": 91.89, "ticker": "CEG", "timing_score": 0.521, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": true}
2026-12-10T10:55:01.586877-05:00      manage_1100               exit                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"asset_type": "option", "contract_symbol": "NXPI270115C00250000", "fill_price": 17.685, "pnl": -4716.0, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "NXPI"}
2026-12-10T10:55:01.586877-05:00      manage_1100               exit                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                {"asset_type": "option", "contract_symbol": "AMGN270115C00490000", "fill_price": 13.725, "pnl": -4727.5, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "AMGN"}
2026-12-10T00:00:05.769183-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         {'saved': 91, 'empty': 2}
2026-12-09T11:40:01.733034-05:00 early_entry_1140 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-09T11:00:53.730668-05:00 early_entry_1100 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-09T00:00:05.940724-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         {'saved': 91, 'empty': 2}
2026-12-08T15:10:04.471114-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   {"reason": "already_processed"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261211095005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261211095005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261211095005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261211095005)

</details>
