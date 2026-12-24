# Binance BTC Backtest Latest

- Symbol: `BTCUSDT`
- Market: `futures`
- Interval: `5m`
- Period: `2026-06-27` → `2026-12-24`
- Rows tested: `45216`

## Best summary

- Trades: `22`
- Net PnL: `-471.86458132659936`
- Net PnL %: `-4.718645813265994`
- Win rate %: `59.09090909090909`
- Profit factor: `1.360790100722925`
- Max drawdown %: `9.636182904363249`

## Best params

```json
{
  "psar_step": 0.02,
  "psar_max": 0.2,
  "h4_adx_min": 5.0,
  "h1_adx_min": 20.0,
  "h1_vol_mult": 1.5,
  "entry_adx_min": 12.0,
  "window_bars": 12,
  "max_bars": 24,
  "tp1_r": 1.0,
  "cooldown": 6,
  "rsi_min": 40.0,
  "rsi_max": 76.0,
  "dlb_len": 20,
  "atr_stop": 2.0,
  "atr_trail": 3.0,
  "vol_mult": 1.0,
  "tp2_r": 2.5,
  "setup_min": 1,
  "psar_exit": false,
  "csb_min": 0,
  "ci_limit": 55.0,
  "risk_pct": 1.5
}
```

## Guardrail

This is a bar-based research backtest. It is not a tick-accurate execution simulator and must not be treated as a live trading guarantee.
