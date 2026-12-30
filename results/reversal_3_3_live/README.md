# Reversal 3.5 Live Paper Test

Latest checkpoint (ET): `2026-12-30 10:15:04 EST`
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

- Cash: `$37,308.90`
- Equity: `$73,883.90`
- Realized PnL: `$64,488.90`
- Unrealized PnL: `$-605.00`
- Open positions: `1`

## Open Positions

```text
ticker asset_type execution_mode         instrument entry_trade_date  business_days_held  units  cash_spent  current_position_value  entry_price  current_price  entry_spot  current_spot current_price_source  current_exit_signal_price current_exit_signal_source  current_quote_reliable  unrealized_pnl  unrealized_return_pct  success_rate  matched_signals  current_drop_pct  entry_iv_pct  current_iv_pct  rolling_sigma_20d_pct  option_open_interest  option_volume  option_spread_pct option_liquidity_status
   TXN     option         option TXN270129C00290000       2026-12-29                   1     22     37180.0                 36575.0         16.9          16.62       291.0        290.98          bid_ask_mid                      16.62                bid_ask_mid                    True          -605.0                  -1.63         88.46               26              1.42         51.18           51.25                  53.74                 148.0           85.0               0.14                      ok
```

## Today's Closed Trades (2026-12-30)

_None_

## Current Screener Snapshot

```text
ticker  success_rate_%  matched_signals  current_drop_%  target_rebound_$  target_price  rolling_sigma_20d_%  timing_score timing_status  early_entry_score  early_reclaim_%  early_recovery_stability_score  trend_return_10d_%  trend_slope_%/day                trend_health_status  call_candidate  early_entry_candidate
  MCHP           82.86               35            0.59              0.28         67.25                65.85         0.619          pass              0.365             20.2                           0.186               18.00              1.504                                 ok            True                  False
   KHC           94.74               19            0.59              0.10         24.60                26.94         0.587          pass              0.594             27.5                           0.186                3.62              0.585                                 ok            True                  False
   PEP           93.33               15            0.97              0.96        141.44                21.20         0.562          pass              0.480             11.6                           0.202                2.27              0.400                                 ok            True                  False
   BKR           84.85               33            0.61              0.21         49.05                34.33         0.522          pass              0.413             25.9                           0.240               11.97              1.119                                 ok            True                  False
  ORLY           93.94               33            0.59              0.38         90.68                25.93         0.504          pass              0.685             36.5                           0.318                5.21              0.633                                 ok            True                  False
  SOXL           67.57               37            0.35              0.09         37.16               191.95         0.886          pass              0.502             78.0                           0.410               23.47              0.371                                 ok           False                  False
  PCAR          100.00                7            0.74              0.56        107.67                28.01         0.664          pass              0.540             24.5                           0.265                5.28              0.713                                 ok           False                  False
  DXCM           90.24               41            0.32              0.18         82.05                69.30         0.653          pass              0.715             58.7                           0.378                6.66              0.622                                 ok           False                  False
  MPWR           71.05               38            0.49              4.87       1423.97                84.71         0.637          pass              0.324             24.6                           0.181               10.84              0.230                                 ok           False                  False
    MU           68.42               38            0.13              0.67        712.06                81.49         0.625          pass              0.471             73.8                           0.405               -4.27             -1.154 downtrend_blocked_slope_and_streak           False                  False
  CDNS           82.76               29            1.35              2.65        277.89                66.58         0.592          pass              0.386             42.2                           0.345               -8.94             -1.576            downtrend_blocked_slope           False                  False
  CHTR          100.00               39            0.43              0.55        182.71                58.45         0.591          pass              0.776             41.0                           0.308                5.01              0.655                                 ok           False                  False
```

## Recent Events

```text
                    timestamp_et             slot         event_type                                                                                                                                                                                                                                                                                                                                                                                                                              detail
2026-12-30T10:15:04.992018-05:00 early_entry_1015 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T10:10:06.139132-05:00 early_entry_1010 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T10:05:06.142528-05:00 early_entry_1005 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T10:00:06.105676-05:00 early_entry_1000 early_entry_shadow                                                                                                                                                                                                                                                                                                                                                               {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-30T00:00:05.969072-05:00     data_refresh       data_refresh                                                                                                                                                                                                                                                                                                                                                                                                           {'saved': 91, 'empty': 2}
2026-12-29T15:10:04.894132-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-29T15:05:06.710195-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-29T15:00:05.891322-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-29T14:55:04.890912-05:00       entry_1500       slot_skipped                                                                                                                                                                                                                                                                                                                                                                                                     {"reason": "already_processed"}
2026-12-29T14:50:06.104824-05:00       entry_1500              entry {"allocated_cash": 37180.0, "asset_type": "option", "contract_symbol": "TXN270129C00290000", "contracts": 22, "early_entry_score": 0.417, "entry_mode": "regular", "entry_option_price": 16.9, "execution_mode": "option", "matched_signals": 26, "option_liquidity_status": "ok", "option_open_interest": 148.0, "option_spread_pct": 13.61, "option_volume": 85.0, "success_rate": 88.46, "ticker": "TXN", "timing_score": 0.584}
```

## Equity Curves

The `Overall` chart compares Strategy, QQQ, and SPY from the live-paper start date using the same initial capital. The `1D / 1W / 1M` charts focus on strategy-only performance over each trailing window. The latest point is annotated with its exact ET checkpoint time and return %.

<details open>
<summary><strong>Overall</strong></summary>

![Reversal 3.5 Live Equity Overall](../../assets/reversal_3_3_live_equity_overall.png?v=20261230101504)

</details>

<details>
<summary><strong>1D</strong></summary>

![Reversal 3.5 Live Equity 1D](../../assets/reversal_3_3_live_equity_1d.png?v=20261230101504)

</details>

<details>
<summary><strong>1W</strong></summary>

![Reversal 3.5 Live Equity 1W](../../assets/reversal_3_3_live_equity.png?v=20261230101504)

</details>

<details>
<summary><strong>1M</strong></summary>

![Reversal 3.5 Live Equity 1M](../../assets/reversal_3_3_live_equity_1m.png?v=20261230101504)

</details>
