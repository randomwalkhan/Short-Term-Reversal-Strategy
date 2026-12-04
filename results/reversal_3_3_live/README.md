# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-04 10:15:06 EST`
Last processed slot: `early_entry_1015`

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

- Cash: `$99,604.30`
- Equity: `$99,604.30`
- Realized PnL: `$89,604.30`
- Unrealized PnL: `$0.00`
- Open positions: `0`

## Open Positions

_None_

## Today's Closed Trades (2026-12-04)

```text
ticker asset_type execution_mode          instrument  units entry_trade_date_et exit_trade_date_et  entry_price  exit_price     pnl  return_pct                  exit_reason
  AMGN     option         option AMGN270115C00480000     23          2026-12-03         2026-12-04        19.25      23.625 10062.5   22.727273 take_profit_day1_hit_at_scan
```

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day     trend_health_status  call_candidate  early_entry_candidate
   ADI           90.00               10            3.88              9.94        361.63               108.26         0.690          pass              0.387             17.2                           0.217               -6.82              0.029                      ok            True                  False
    ZS           81.82               22            2.26              4.80        300.69                96.13         0.642          pass              0.277             28.0                           0.287               43.84              3.955                      ok            True                  False
  CRWD           81.48               27            1.90              3.62        270.07                87.35         0.582          pass              0.358             48.9                           0.292                9.44              1.680                      ok            True                  False
  ABNB           90.91               33            0.78              0.99        181.75                54.05         0.577          pass              0.662             53.4                           0.487                4.61              0.751                      ok            True                  False
   HON           93.33               30            0.63              1.05        236.87                36.92         0.514          pass              0.593             17.6                           0.232                8.25              1.014                      ok            True                  False
  ODFL           95.24               21            1.32              1.71        184.70                37.34         0.504          pass              0.611             29.1                           0.267                5.43              0.949                      ok            True                  False
  DXCM           84.00               25            1.45              0.73         71.23                73.35         0.625          pass              0.362             30.8                           0.279              -12.08             -0.895 downtrend_blocked_slope           False                  False
   TXN           87.50                8            3.82              7.87        291.26                88.12         0.618          pass              0.312             16.7                           0.204               -0.83              0.592                      ok           False                  False
  UPRO           72.73               11            3.82              3.42        126.24                93.65         0.607          pass              0.094              8.9                           0.112                4.18              1.261                      ok           False                  False
  QCOM           75.00               12            2.87              3.40        167.57                73.82         0.574          pass              0.185             38.2                           0.532                1.90              0.634                      ok           False                  False
  DRAM           88.89                9            7.11              2.22         43.62               138.07         0.570          pass              0.322              9.2                           0.165                7.73              2.021                      ok           False                  False
  CSCO           75.76               33            0.82              0.62        108.79                63.07         0.563          pass              0.393             61.1                           0.571               14.22              1.585                      ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                    detail
2026-12-04T10:15:06.242091-05:00 early_entry_1015 early_entry_shadow                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T10:10:04.904351-05:00 early_entry_1010 early_entry_shadow                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T10:05:06.049751-05:00 early_entry_1005 early_entry_shadow                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T10:00:04.918854-05:00 early_entry_1000 early_entry_shadow                                                                                                                     {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-04T09:50:05.940055-05:00      manage_1000               exit {"asset_type": "option", "contract_symbol": "AMGN270115C00480000", "fill_price": 23.625, "pnl": 10062.5, "reason": "take_profit_day1_hit_at_scan", "return_pct": 22.73, "ticker": "AMGN"}
2026-12-04T00:00:05.804720-05:00     data_refresh       data_refresh                                                                                                                                                                 {'saved': 91, 'empty': 2}
2026-12-03T15:10:04.725813-05:00       entry_1500       slot_skipped                                                                                                                                                           {"reason": "already_processed"}
2026-12-03T15:05:06.512504-05:00       entry_1500       slot_skipped                                                                                                                                                           {"reason": "already_processed"}
2026-12-03T15:00:05.002086-05:00       entry_1500       slot_skipped                                                                                                                                                           {"reason": "already_processed"}
2026-12-03T14:55:05.741920-05:00       entry_1500       slot_skipped                                                                                                                                                           {"reason": "already_processed"}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261204101506)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261204101506)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261204101506)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261204101506)

</details>
