# Auto Rules Reflection

Generated UTC: `2026-12-26T01:34:27.702969+00:00`

## Notes

- rule_change_guard=daily_workflow_only; generated_date=2026-12-26
- total_signals=6839
- weighted_avg_return=-0.11%
- weighted_t1_hit=4.0%
- weighted_stop_hit=6.6%
- missed_pump_count=0

## Proposed changes

- `scoring.overheat5mWeight`: `9.7` -> `10.3` / reduce late 5m chase
- `scoring.hardBlock5mPumpPct`: `2.4` -> `2.3` / block stronger 5m spike
- `compressionBreakout.minFiveMinuteVolumeRatio`: `1.7` -> `1.75` / require cleaner volume
- `prePumpRotation.maxChange5mPct`: `2.4` -> `2.3` / weak result; avoid late pre-pump entries
- `prePumpRotation.maxChange30mPct`: `4.1` -> `3.95` / pre-pump failed; avoid 30m chase
- `prePumpRotation.maxRangePct`: `5.1` -> `4.95` / pre-pump failed; require tighter setup
- `prePumpRotation.minRangePosition`: `0.69` -> `0.71` / pre-pump failed; require better box position

## Strategy summary

```json
{
  "PRE_PUMP_ROTATION": {
    "signals": 6839,
    "avg_return_pct": -0.10678456559341415,
    "median_return_pct": -0.159123882622736,
    "p25_return_pct": -0.7926023778071447,
    "p75_return_pct": 0.3558718861209964,
    "target1_hit_rate_pct": 3.991811668372569,
    "target2_hit_rate_pct": 1.5791782424331042,
    "stop_hit_rate_pct": 6.579909343471267,
    "avg_mfe_pct": 0.9957791318224,
    "avg_mae_pct": -0.9762930044283203
  }
}
```
