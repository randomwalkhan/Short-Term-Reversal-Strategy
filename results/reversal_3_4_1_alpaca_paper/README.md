# Reversal 3.5-alpaca-paper.1

Latest checkpoint (ET): `2027-01-01 10:12:18 EST`
Last slot: `early_entry_1010`

## Alpaca Paper Account

- Status: `ACTIVE`
- Cash: `$68,173.02`
- Portfolio value: `$72,353.02`
- Strategy capital cap: `$10,000.00`
- Options level: `3`

## Open / Pending Positions

```text
ticker status entry_mode     contract_symbol  contracts  entry_option_price  current_option_price current_price_source  current_exit_signal_price  current_quote_reliable  position_value  unrealized_pnl  unrealized_return_pct  business_days_held
  DXCM   open    regular DXCM270219C00085000         11                 4.3                  4.15          bid_ask_mid                       4.15                    True          4565.0          -165.0              -3.488372                   0
```

## Closed Trades

```text
ticker     contract_symbol entry_trade_date_et exit_trade_date_et  entry_option_price  exit_option_price  contracts     pnl  return_pct                  exit_reason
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
   PEP  PEP270115C00140000          2026-12-15         2026-12-16                3.15               1.75         15 -2100.0  -44.444444        stop_loss_hit_at_scan
  MCHP MCHP270219C00067500          2026-12-29         2026-12-30                6.00               5.30          8  -560.0  -11.666667        stop_loss_hit_at_scan
  QCOM QCOM270129C00165000          2026-12-28         2026-12-30                8.35               6.80          5  -775.0  -18.562874        stop_loss_hit_at_scan
```

## Recent Events

```text
                    timestamp_et             slot    event_type                                                       detail
2027-01-01T10:12:18.438325-05:00 early_entry_1010 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
2027-01-01T10:07:15.101122-05:00      manage_1000 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
2027-01-01T10:02:11.711610-05:00      manage_1000 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
2027-01-01T09:57:08.436887-05:00      manage_1000 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
2027-01-01T09:52:04.801288-05:00      manage_1000 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
2027-01-01T09:47:01.565741-05:00           manual market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
2027-01-01T09:41:58.222946-05:00      manage_0930 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
2027-01-01T09:21:46.842621-05:00      manage_0930 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
2027-01-01T09:16:43.265082-05:00   share_ext_0915 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
2027-01-01T09:11:40.078351-05:00   share_ext_0910 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
2027-01-01T09:06:36.219087-05:00   share_ext_0905 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
2027-01-01T09:01:32.635797-05:00   share_ext_0900 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
2027-01-01T08:56:28.894698-05:00   share_ext_0855 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
2027-01-01T08:51:25.287239-05:00   share_ext_0850 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
2027-01-01T08:46:21.678074-05:00   share_ext_0845 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
2027-01-01T08:41:18.255013-05:00   share_ext_0840 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
2027-01-01T08:36:14.669844-05:00   share_ext_0835 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
2027-01-01T08:31:11.433890-05:00   share_ext_0830 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
2027-01-01T08:26:08.157815-05:00   share_ext_0825 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
2027-01-01T08:21:04.567257-05:00   share_ext_0820 market_closed {"holiday_name": "New Year's Day", "reason": "nyse_holiday"}
```