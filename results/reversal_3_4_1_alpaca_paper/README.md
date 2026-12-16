# Reversal 3.5-alpaca-paper.1

Latest checkpoint (ET): `2026-12-16 09:48:36 EST`
Last slot: `manage_1000`

## Alpaca Paper Account

- Status: `ACTIVE`
- Cash: `$74,240.14`
- Portfolio value: `$74,240.14`
- Strategy capital cap: `$10,000.00`
- Options level: `3`

## Open / Pending Positions

```text
ticker         status entry_mode    contract_symbol  contracts  entry_option_price  current_option_price current_price_source  current_exit_signal_price  current_quote_reliable  position_value  unrealized_pnl  unrealized_return_pct  business_days_held
   PEP exit_submitted    regular PEP270115C00140000         15                3.15                 1.775          bid_ask_mid                      1.775                    True          2662.5         -2062.5             -43.650794                   1
```

## Closed Trades

```text
ticker     contract_symbol entry_trade_date_et exit_trade_date_et  entry_option_price  exit_option_price  contracts     pnl  return_pct                  exit_reason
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
  CRWD CRWD270115C00232500          2026-12-11         2026-12-15               18.35              13.65          2  -940.0  -25.613079        stop_loss_hit_at_scan
```

## Recent Events

```text
                    timestamp_et             slot            event_type                                                                                                                                                                                 detail
2026-12-16T09:48:36.288472-05:00      manage_1000  exit_order_submitted        {"alpaca_order_id": "1e56bf1d-c4eb-4b09-9ef9-8b79dabe30aa", "contract_symbol": "PEP270115C00140000", "limit_price": "1.65", "reason": "stop_loss_hit_at_scan", "ticker": "PEP"}
2026-12-15T14:59:02.160056-05:00       entry_1500          entry_filled                                                                                      {"contract_symbol": "PEP270115C00140000", "contracts": 15, "filled_price": 3.15, "ticker": "PEP"}
2026-12-15T14:52:51.972652-05:00       entry_1500 entry_order_submitted {"alpaca_order_id": "530ee144-b35b-42eb-8b31-4b0c28fe3d2d", "contract_symbol": "PEP270115C00140000", "contracts": 15, "entry_mode": "regular", "limit_price": "3.15", "ticker": "PEP"}
2026-12-15T12:00:16.734717-05:00 early_entry_1200    early_entry_shadow                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T11:54:09.534377-05:00 early_entry_1150    early_entry_shadow                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T11:48:02.653405-05:00 early_entry_1145    early_entry_shadow                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T11:41:54.762846-05:00 early_entry_1140    early_entry_shadow                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T11:35:47.136523-05:00 early_entry_1135    early_entry_shadow                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T11:29:43.544389-05:00 early_entry_1125    early_entry_shadow                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T11:23:36.578609-05:00 early_entry_1120    early_entry_shadow                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T11:17:24.335166-05:00 early_entry_1115    early_entry_shadow                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T11:11:18.278126-05:00 early_entry_1110    early_entry_shadow                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T11:05:11.909147-05:00 early_entry_1105    early_entry_shadow                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T10:59:06.295302-05:00 early_entry_1055    early_entry_shadow                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T10:53:00.592775-05:00 early_entry_1050    early_entry_shadow                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T10:46:54.219442-05:00 early_entry_1045    early_entry_shadow                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T10:40:52.570202-05:00 early_entry_1040    early_entry_shadow                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T10:34:46.248984-05:00 early_entry_1030    early_entry_shadow                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T10:28:38.339745-05:00 early_entry_1025    early_entry_shadow                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
2026-12-15T10:22:30.285543-05:00 early_entry_1020    early_entry_shadow                                                                                                                  {"reason": "no_candidate", "shadow_only": true, "would_enter": false}
```