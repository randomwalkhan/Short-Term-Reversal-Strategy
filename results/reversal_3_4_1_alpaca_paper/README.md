# Reversal 3.5-alpaca-paper.1

Latest checkpoint (ET): `2026-12-15 09:49:11 EST`
Last slot: `manage_1000`

## Alpaca Paper Account

- Status: `ACTIVE`
- Cash: `$76,341.23`
- Portfolio value: `$76,341.23`
- Strategy capital cap: `$10,000.00`
- Options level: `3`

## Open / Pending Positions

```text
ticker         status entry_mode     contract_symbol  contracts  entry_option_price  current_option_price current_price_source  current_exit_signal_price  current_quote_reliable  position_value  unrealized_pnl  unrealized_return_pct  business_days_held
  CRWD exit_submitted    regular CRWD270115C00232500          2               18.35                14.425          bid_ask_mid                     14.425                    True          2885.0          -785.0             -21.389646                   2
```

## Closed Trades

```text
ticker     contract_symbol entry_trade_date_et exit_trade_date_et  entry_option_price  exit_option_price  contracts     pnl  return_pct                  exit_reason
   CEG  CEG261120C00290000          2026-10-12         2026-10-13               18.70              21.30          2   520.0   13.903743 take_profit_day1_hit_at_scan
  SNPS SNPS261120C00500000          2026-10-13         2026-10-14               25.50              20.00          1  -550.0  -21.568627        stop_loss_hit_at_scan
   CEG  CEG261120C00270000          2026-10-15         2026-10-16               19.50              17.10          2  -480.0  -12.307692        stop_loss_hit_at_scan
  CSCO CSCO261120C00115000          2026-10-14         2026-10-19                5.85               2.96          8 -2312.0  -49.401709        stop_loss_hit_at_scan
   CEG  CEG261120C00270000          2026-10-16         2026-10-19               17.10              14.00          2  -620.0  -18.128655        stop_loss_hit_at_scan
   ADP  ADP261120C00290000          2026-10-19         2026-10-20                9.70              10.80          5   550.0   11.340206 take_profit_day1_hit_at_scan
  TEAM TEAM261120C00230000          2026-10-22         2026-10-23               18.80              16.70          2  -420.0  -11.170213        stop_loss_hit_at_scan
   WMT  WMT261127C00119000          2026-10-27         2026-10-28                4.65               3.70         10  -950.0  -20.430108        stop_loss_hit_at_scan
  MSTR MSTR261218C00140000          2026-10-28         2026-10-30               15.50               8.80          3 -2010.0  -43.225806        stop_loss_hit_at_scan
   CEG  CEG261218C00260000          2026-10-30         2026-11-02               19.70              22.60          2   580.0   14.720812 take_profit_day1_hit_at_scan
   CEG  CEG261218C00260000          2026-11-02         2026-11-03               18.20              21.00          2   560.0   15.384615 take_profit_day1_hit_at_scan
  MDLZ MDLZ261218C00067500          2026-11-03         2026-11-04                1.40               1.65         35   875.0   17.857143 take_profit_day1_hit_at_scan
  ORLY ORLY261218C00095000          2026-11-05         2026-11-05                2.00               1.55         25 -1125.0  -22.500000        stop_loss_hit_at_scan
  MDLZ MDLZ261218C00065000          2026-11-06         2026-11-16                3.20               2.45         15 -1125.0  -23.437500        stop_loss_hit_at_scan
  QCOM QCOM261218C00170000          2026-11-16         2026-11-17               11.15               9.05          4  -840.0  -18.834081        stop_loss_hit_at_scan
   APP  APP261218C00400000          2026-11-17         2026-11-18               31.30              27.60          1  -370.0  -11.821086        stop_loss_hit_at_scan
   APP  APP270115C00380000          2026-11-19         2026-11-20               38.50              30.20          1  -830.0  -21.558442        stop_loss_hit_at_scan
   APP  APP270115C00420000          2026-12-02         2026-12-04               37.10              25.60          1 -1150.0  -30.997305        stop_loss_hit_at_scan
  AMGN AMGN270115C00480000          2026-12-03         2026-12-04               20.00              23.50          2   700.0   17.500000 take_profit_day1_hit_at_scan
  NXPI NXPI270115C00250000          2026-12-08         2026-12-10               20.50              15.30          2 -1040.0  -25.365854        stop_loss_hit_at_scan
```

## Recent Events

```text
                    timestamp_et             slot           event_type                                                                                                                                                                                                               detail
2026-12-15T09:49:11.448938-05:00      manage_1000 exit_order_submitted                                   {"alpaca_order_id": "a4bf89ef-eec0-48f1-b055-a495d162ae90", "contract_symbol": "CRWD270115C00232500", "limit_price": "12.35", "reason": "stop_loss_hit_at_scan", "ticker": "CRWD"}
2026-12-15T09:39:03.915712-05:00      manage_0930         exit_skipped {"contract_symbol": "CRWD270115C00232500", "current_ask": 0.0, "current_bid": 0.0, "current_option_price": 15.43, "current_price_source": "last_price_stale", "reason": "unreliable_option_quote", "ticker": "CRWD"}
2026-12-15T09:33:59.832791-05:00      manage_0930         exit_skipped {"contract_symbol": "CRWD270115C00232500", "current_ask": 0.0, "current_bid": 0.0, "current_option_price": 15.43, "current_price_source": "last_price_stale", "reason": "unreliable_option_quote", "ticker": "CRWD"}
2026-12-15T09:28:55.925651-05:00      manage_0930         exit_skipped {"contract_symbol": "CRWD270115C00232500", "current_ask": 0.0, "current_bid": 0.0, "current_option_price": 15.43, "current_price_source": "last_price_stale", "reason": "unreliable_option_quote", "ticker": "CRWD"}
2026-12-15T09:23:52.329100-05:00      manage_0930         exit_skipped {"contract_symbol": "CRWD270115C00232500", "current_ask": 0.0, "current_bid": 0.0, "current_option_price": 15.43, "current_price_source": "last_price_stale", "reason": "unreliable_option_quote", "ticker": "CRWD"}
2026-12-15T09:18:48.577151-05:00      manage_0930         exit_skipped {"contract_symbol": "CRWD270115C00232500", "current_ask": 0.0, "current_bid": 0.0, "current_option_price": 15.43, "current_price_source": "last_price_stale", "reason": "unreliable_option_quote", "ticker": "CRWD"}
2026-12-14T16:28:37.315750-05:00             exit      exit_not_filled                                                                                                                                    {"contract_symbol": "CRWD270115C00232500", "status": "expired", "ticker": "CRWD"}
2026-12-14T15:07:53.873220-05:00       entry_1500        entry_skipped                                                                                       {"entry_mode": "regular", "option_liquidity_status": "low_volume", "reason": "no_trade_low_option_liquidity", "ticker": "ADP"}
2026-12-14T11:47:42.362270-05:00 early_entry_1145   early_entry_shadow                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-14T10:44:51.773760-05:00 early_entry_1040   early_entry_shadow                                                                                                                                                {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-14T09:56:56.892906-05:00      manage_1000 exit_order_submitted                            {"alpaca_order_id": "19e3a34d-f19d-4162-a31c-51a07ff43e3d", "contract_symbol": "CRWD270115C00232500", "limit_price": "21.85", "reason": "take_profit_day1_hit_at_scan", "ticker": "CRWD"}
2026-12-13T23:56:55.633050-05:00   share_ext_2355        market_closed                                                                                                                                                                          {"holiday_name": null, "reason": "weekend"}
2026-12-13T23:51:51.665162-05:00   share_ext_2350        market_closed                                                                                                                                                                          {"holiday_name": null, "reason": "weekend"}
2026-12-13T23:46:47.429231-05:00   share_ext_2345        market_closed                                                                                                                                                                          {"holiday_name": null, "reason": "weekend"}
2026-12-13T23:41:42.407287-05:00   share_ext_2340        market_closed                                                                                                                                                                          {"holiday_name": null, "reason": "weekend"}
2026-12-13T23:36:36.143286-05:00   share_ext_2335        market_closed                                                                                                                                                                          {"holiday_name": null, "reason": "weekend"}
2026-12-13T23:31:29.114394-05:00   share_ext_2330        market_closed                                                                                                                                                                          {"holiday_name": null, "reason": "weekend"}
2026-12-13T23:26:25.136887-05:00   share_ext_2325        market_closed                                                                                                                                                                          {"holiday_name": null, "reason": "weekend"}
2026-12-13T23:21:20.846508-05:00   share_ext_2320        market_closed                                                                                                                                                                          {"holiday_name": null, "reason": "weekend"}
2026-12-13T23:16:17.029353-05:00   share_ext_2315        market_closed                                                                                                                                                                          {"holiday_name": null, "reason": "weekend"}
```