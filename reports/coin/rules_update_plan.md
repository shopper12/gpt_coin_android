# Auto Rules Reflection

Generated UTC: `2026-12-28T01:16:00.891875+00:00`

## Notes

- rule_change_guard=daily_workflow_only; generated_date=2026-12-28
- total_signals=6621
- weighted_avg_return=-0.11%
- weighted_t1_hit=4.1%
- weighted_stop_hit=7.2%
- missed_pump_count=0

## Proposed changes

- `scoring.overheat5mWeight`: `10.3` -> `10.9` / reduce late 5m chase
- `scoring.hardBlock5mPumpPct`: `2.3` -> `2.2` / block stronger 5m spike
- `compressionBreakout.minFiveMinuteVolumeRatio`: `1.75` -> `1.8` / require cleaner volume
- `prePumpRotation.maxChange5mPct`: `2.3` -> `2.2` / weak result; avoid late pre-pump entries
- `prePumpRotation.maxChange30mPct`: `3.95` -> `3.8` / pre-pump failed; avoid 30m chase
- `prePumpRotation.maxRangePct`: `4.95` -> `4.8` / pre-pump failed; require tighter setup
- `prePumpRotation.minRangePosition`: `0.71` -> `0.73` / pre-pump failed; require better box position

## Strategy summary

```json
{
  "PRE_PUMP_ROTATION": {
    "signals": 6621,
    "avg_return_pct": -0.10602523941241788,
    "median_return_pct": -0.1686340640809445,
    "p25_return_pct": -0.8064516129032264,
    "p75_return_pct": 0.38001407459535536,
    "target1_hit_rate_pct": 4.12324422292705,
    "target2_hit_rate_pct": 1.5254493278960881,
    "stop_hit_rate_pct": 7.174142878719227,
    "avg_mfe_pct": 1.0402046793709712,
    "avg_mae_pct": -0.9785947424765564
  }
}
```
