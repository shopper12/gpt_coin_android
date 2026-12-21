# Auto Rules Reflection

Generated UTC: `2026-12-21T00:50:15.786936+00:00`

## Notes

- rule_change_guard=daily_workflow_only; generated_date=2026-12-21
- total_signals=6689
- weighted_avg_return=-0.10%
- weighted_t1_hit=4.7%
- weighted_stop_hit=7.3%
- missed_pump_count=0

## Proposed changes

- `scoring.overheat5mWeight`: `8.5` -> `9.1` / reduce late 5m chase
- `scoring.hardBlock5mPumpPct`: `2.6` -> `2.5` / block stronger 5m spike
- `compressionBreakout.minFiveMinuteVolumeRatio`: `1.6` -> `1.65` / require cleaner volume
- `prePumpRotation.maxChange5mPct`: `2.6` -> `2.5` / weak result; avoid late pre-pump entries
- `prePumpRotation.maxChange30mPct`: `4.4` -> `4.25` / pre-pump failed; avoid 30m chase
- `prePumpRotation.maxRangePct`: `5.4` -> `5.25` / pre-pump failed; require tighter setup
- `prePumpRotation.minRangePosition`: `0.65` -> `0.67` / pre-pump failed; require better box position

## Strategy summary

```json
{
  "PRE_PUMP_ROTATION": {
    "signals": 6689,
    "avg_return_pct": -0.10157475514863665,
    "median_return_pct": -0.1547987616099038,
    "p25_return_pct": -0.826972010178117,
    "p75_return_pct": 0.3636363636363559,
    "target1_hit_rate_pct": 4.709224099267454,
    "target2_hit_rate_pct": 1.9434893108087905,
    "stop_hit_rate_pct": 7.310509792196143,
    "avg_mfe_pct": 1.096591812335014,
    "avg_mae_pct": -1.0487452544264948
  }
}
```
