# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-03 10:20:05 EST`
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

- Cash: `$89,541.80`
- Equity: `$89,541.80`
- Realized PnL: `$79,541.80`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-03)

```text
ticker asset_type execution_mode         instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct           exit_reason
   APP     option         option APP270115C00420000     12          2026-12-02         2026-12-03         36.7       33.03 -4404.0       -10.0 stop_loss_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score   timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day trend_health_status  call_candidate  early_entry_candidate
  UPRO           83.33               30            1.18              1.05        127.20                95.64         0.717            pass              0.505             70.3                           0.710                0.60              0.945                  ok            True                  False
  ABNB           85.71               21            1.65              2.13        183.41                56.95         0.599            pass              0.408             40.6                           0.310                0.59              0.552                  ok            True                  False
   CSX          100.00               20            0.87              0.32         52.44                28.22         0.568            pass              0.608             28.1                           0.271                1.82              0.521                  ok            True                  False
  PYPL          100.00               16            1.61              0.66         58.71                36.83         0.551            pass              0.628             44.4                           0.623                0.26              0.655                  ok            True                  False
  IDXX          100.00               10            2.21             11.14        716.15                33.45         0.545            pass              0.526             23.9                           0.390                0.94              0.403                  ok            True                  False
  AMZN           80.00               15            2.02              3.72        260.88                45.41         0.534            pass              0.168             27.2                           0.513               -3.95              0.086                  ok            True                  False
  ODFL           83.33               12            2.23              2.87        182.84                37.39         0.523            pass              0.265             36.8                           0.304                2.94              0.660                  ok            True                  False
   KHC           94.12               17            1.86              0.33         25.41                34.42         0.516            pass              0.501              8.7                           0.279               -1.43              0.012                  ok            True                  False
  VRTX           93.33               30            0.92              3.47        538.38                40.09         0.512            pass              0.712             57.2                           0.398               -0.29              0.023                  ok            True                  False
  MDLZ          100.00               20            0.96              0.45         66.77                18.27         0.503            pass              0.607             29.9                           0.493               -0.38              0.091                  ok            True                  False
  GEHC           88.89               18            1.46              0.85         82.95                32.26         0.500            pass              0.455             38.1                           0.497               -1.86              0.146                  ok            True                  False
   ROP           84.21               19            1.23              4.22        486.69                26.92         0.500 below_threshold              0.414             63.8                           0.663                2.46              0.547                  ok            True                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      detail
2026-12-03T10:20:05.634426-05:00 early_entry_1020 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-03T10:15:05.631293-05:00 early_entry_1015 early_entry_shadow                                                                                                                                                                                                                                                       {"contract_symbol": "HON270115C00230000", "current_drop_pct": 0.68, "early_entry_score": 0.731, "early_reclaim_pct": 62.6, "entry_ask": 13.2, "entry_bid": 11.6, "entry_mode": "early", "entry_option_price": 12.4, "hypothetical_budget": 44770.9, "hypothetical_contracts": 36, "matched_signals": 30, "option_liquidity_status": "low_volume", "option_open_interest": 1316.0, "option_spread_pct": 12.9, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.666, "shadow_only": true, "success_rate": 93.33, "ticker": "HON", "timing_score": 0.537, "top_candidates": [{"current_drop_pct": 0.68, "early_entry_score": 0.731, "early_reclaim_pct": 62.6, "matched_signals": 30, "recovery_stability_score": 0.666, "success_rate": 93.33, "ticker": "HON", "timing_score": 0.537, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-03T10:10:05.937607-05:00 early_entry_1010 early_entry_shadow {"contract_symbol": "GEHC270115C00082500", "current_drop_pct": 0.78, "early_entry_score": 0.76, "early_reclaim_pct": 67.0, "entry_ask": 3.6, "entry_bid": 2.65, "entry_mode": "early", "entry_option_price": 3.125, "hypothetical_budget": 44770.9, "hypothetical_contracts": 143, "matched_signals": 32, "option_liquidity_status": "low_volume,wide_spread", "option_open_interest": 430.0, "option_spread_pct": 30.4, "option_volume": 3.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.789, "shadow_only": true, "success_rate": 93.75, "ticker": "GEHC", "timing_score": 0.458, "top_candidates": [{"current_drop_pct": 0.78, "early_entry_score": 0.76, "early_reclaim_pct": 67.0, "matched_signals": 32, "recovery_stability_score": 0.789, "success_rate": 93.75, "ticker": "GEHC", "timing_score": 0.458, "trend_health_status": "ok"}, {"current_drop_pct": 0.54, "early_entry_score": 0.675, "early_reclaim_pct": 66.7, "matched_signals": 32, "recovery_stability_score": 0.684, "success_rate": 90.62, "ticker": "WMT", "timing_score": 0.451, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-03T10:05:05.609224-05:00 early_entry_1005 early_entry_shadow                                                                                                                                                                                                                                             {"contract_symbol": "HON270115C00240000", "current_drop_pct": 0.51, "early_entry_score": 0.815, "early_reclaim_pct": 71.7, "entry_ask": 7.4, "entry_bid": 6.3, "entry_mode": "early", "entry_option_price": 6.85, "hypothetical_budget": 44770.9, "hypothetical_contracts": 65, "matched_signals": 35, "option_liquidity_status": "low_volume,wide_spread", "option_open_interest": 643.0, "option_spread_pct": 16.06, "option_volume": 1.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.775, "shadow_only": true, "success_rate": 94.29, "ticker": "HON", "timing_score": 0.517, "top_candidates": [{"current_drop_pct": 0.51, "early_entry_score": 0.815, "early_reclaim_pct": 71.7, "matched_signals": 35, "recovery_stability_score": 0.775, "success_rate": 94.29, "ticker": "HON", "timing_score": 0.517, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-03T10:00:04.712726-05:00 early_entry_1000 early_entry_shadow               {"contract_symbol": "HON270115C00230000", "current_drop_pct": 0.55, "early_entry_score": 0.775, "early_reclaim_pct": 69.5, "entry_ask": 12.8, "entry_bid": 11.6, "entry_mode": "early", "entry_option_price": 12.2, "hypothetical_budget": 44770.9, "hypothetical_contracts": 36, "matched_signals": 32, "option_liquidity_status": "low_volume", "option_open_interest": 1316.0, "option_spread_pct": 9.84, "option_volume": 3.0, "reason": "shadow_option_failed_liquidity", "recovery_stability_score": 0.727, "shadow_only": true, "success_rate": 93.75, "ticker": "HON", "timing_score": 0.533, "top_candidates": [{"current_drop_pct": 0.55, "early_entry_score": 0.775, "early_reclaim_pct": 69.5, "matched_signals": 32, "recovery_stability_score": 0.727, "success_rate": 93.75, "ticker": "HON", "timing_score": 0.533, "trend_health_status": "ok"}, {"current_drop_pct": 0.8, "early_entry_score": 0.697, "early_reclaim_pct": 72.5, "matched_signals": 44, "recovery_stability_score": 0.82, "success_rate": 88.64, "ticker": "DASH", "timing_score": 0.489, "trend_health_status": "ok"}], "trend_health_status": "ok", "would_enter": false}
2026-12-03T09:50:05.684627-05:00      manage_1000               exit                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"asset_type": "option", "contract_symbol": "APP270115C00420000", "fill_price": 33.03, "pnl": -4404.0, "reason": "stop_loss_hit_at_scan", "return_pct": -10.0, "ticker": "APP"}
2026-12-03T00:00:05.629144-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   {'saved': 91, 'empty': 2}
2026-12-02T15:10:05.412600-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"reason": "already_processed"}
2026-12-02T15:05:05.443249-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"reason": "already_processed"}
2026-12-02T15:00:06.290104-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             {"reason": "already_processed"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261203102005)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261203102005)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261203102005)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261203102005)

</details>
