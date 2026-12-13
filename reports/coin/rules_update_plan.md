# Auto Rules Reflection

Generated UTC: `2026-12-13T09:36:46.900966+00:00`

## Notes

- rule_change_guard=daily_workflow_only; generated_date=2026-12-13
- total_signals=6382
- weighted_avg_return=-0.15%
- weighted_t1_hit=4.1%
- weighted_stop_hit=8.1%
- missed_pump_count=0

## Proposed changes

- `scoring.overheat5mWeight`: `6.7` -> `7.3` / reduce late 5m chase
- `scoring.hardBlock5mPumpPct`: `2.9` -> `2.8` / block stronger 5m spike
- `compressionBreakout.minFiveMinuteVolumeRatio`: `1.45` -> `1.5` / require cleaner volume
- `prePumpRotation.maxChange5mPct`: `2.9` -> `2.8` / weak result; avoid late pre-pump entries
- `prePumpRotation.maxChange30mPct`: `4.85` -> `4.7` / pre-pump failed; avoid 30m chase
- `prePumpRotation.maxRangePct`: `5.85` -> `5.7` / pre-pump failed; require tighter setup
- `prePumpRotation.minRangePosition`: `0.59` -> `0.61` / pre-pump failed; require better box position

## Strategy summary

```json
{
  "PRE_PUMP_ROTATION": {
    "signals": 6382,
    "avg_return_pct": -0.15357397363791359,
    "median_return_pct": -0.16942350600012063,
    "p25_return_pct": -0.8625063419583967,
    "p75_return_pct": 0.3167062549485352,
    "target1_hit_rate_pct": 4.089627076151676,
    "target2_hit_rate_pct": 1.61391413350047,
    "stop_hit_rate_pct": 8.085239736759636,
    "avg_mfe_pct": 0.980449784957526,
    "avg_mae_pct": -1.0411693875698418
  }
}
```
