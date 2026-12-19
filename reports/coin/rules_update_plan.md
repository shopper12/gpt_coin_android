# Auto Rules Reflection

Generated UTC: `2026-12-19T00:39:49.097255+00:00`

## Notes

- rule_change_guard=daily_workflow_only; generated_date=2026-12-19
- total_signals=6759
- weighted_avg_return=-0.12%
- weighted_t1_hit=3.4%
- weighted_stop_hit=6.6%
- missed_pump_count=0

## Proposed changes

- `scoring.overheat5mWeight`: `7.9` -> `8.5` / reduce late 5m chase
- `scoring.hardBlock5mPumpPct`: `2.7` -> `2.6` / block stronger 5m spike
- `compressionBreakout.minFiveMinuteVolumeRatio`: `1.55` -> `1.6` / require cleaner volume
- `prePumpRotation.maxChange5mPct`: `2.7` -> `2.6` / weak result; avoid late pre-pump entries
- `prePumpRotation.maxChange30mPct`: `4.55` -> `4.4` / pre-pump failed; avoid 30m chase
- `prePumpRotation.maxRangePct`: `5.55` -> `5.4` / pre-pump failed; require tighter setup
- `prePumpRotation.minRangePosition`: `0.63` -> `0.65` / pre-pump failed; require better box position

## Strategy summary

```json
{
  "PRE_PUMP_ROTATION": {
    "signals": 6759,
    "avg_return_pct": -0.11685639808767272,
    "median_return_pct": -0.1477832512315271,
    "p25_return_pct": -0.8064516129032229,
    "p75_return_pct": 0.37174721189591076,
    "target1_hit_rate_pct": 3.447255511170291,
    "target2_hit_rate_pct": 1.301967746708093,
    "stop_hit_rate_pct": 6.628199437786655,
    "avg_mfe_pct": 0.9437760325432086,
    "avg_mae_pct": -0.9825642846884366
  }
}
```
