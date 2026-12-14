# Auto Rules Reflection

Generated UTC: `2026-12-14T09:59:10.515841+00:00`

## Notes

- rule_change_guard=daily_workflow_only; generated_date=2026-12-14
- total_signals=6753
- weighted_avg_return=-0.12%
- weighted_t1_hit=3.7%
- weighted_stop_hit=7.4%
- missed_pump_count=0

## Proposed changes

- `scoring.overheat5mWeight`: `7.3` -> `7.9` / reduce late 5m chase
- `scoring.hardBlock5mPumpPct`: `2.8` -> `2.7` / block stronger 5m spike
- `compressionBreakout.minFiveMinuteVolumeRatio`: `1.5` -> `1.55` / require cleaner volume
- `prePumpRotation.maxChange5mPct`: `2.8` -> `2.7` / weak result; avoid late pre-pump entries
- `prePumpRotation.maxChange30mPct`: `4.7` -> `4.55` / pre-pump failed; avoid 30m chase
- `prePumpRotation.maxRangePct`: `5.7` -> `5.55` / pre-pump failed; require tighter setup
- `prePumpRotation.minRangePosition`: `0.61` -> `0.63` / pre-pump failed; require better box position

## Strategy summary

```json
{
  "PRE_PUMP_ROTATION": {
    "signals": 6753,
    "avg_return_pct": -0.12348423929092453,
    "median_return_pct": -0.15886105115083313,
    "p25_return_pct": -0.7861635220125787,
    "p75_return_pct": 0.3194888178913738,
    "target1_hit_rate_pct": 3.716866577817266,
    "target2_hit_rate_pct": 1.7325633051976899,
    "stop_hit_rate_pct": 7.3745002221235,
    "avg_mfe_pct": 0.9501972942882386,
    "avg_mae_pct": -0.941197978932439
  }
}
```
