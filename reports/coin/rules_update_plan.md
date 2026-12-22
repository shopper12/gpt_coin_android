# Auto Rules Reflection

Generated UTC: `2026-12-22T03:08:09.062324+00:00`

## Notes

- rule_change_guard=daily_workflow_only; generated_date=2026-12-22
- total_signals=6568
- weighted_avg_return=-0.13%
- weighted_t1_hit=4.0%
- weighted_stop_hit=7.3%
- missed_pump_count=0

## Proposed changes

- `scoring.overheat5mWeight`: `9.1` -> `9.7` / reduce late 5m chase
- `scoring.hardBlock5mPumpPct`: `2.5` -> `2.4` / block stronger 5m spike
- `compressionBreakout.minFiveMinuteVolumeRatio`: `1.65` -> `1.7` / require cleaner volume
- `prePumpRotation.maxChange5mPct`: `2.5` -> `2.4` / weak result; avoid late pre-pump entries
- `prePumpRotation.maxChange30mPct`: `4.25` -> `4.1` / pre-pump failed; avoid 30m chase
- `prePumpRotation.maxRangePct`: `5.25` -> `5.1` / pre-pump failed; require tighter setup
- `prePumpRotation.minRangePosition`: `0.67` -> `0.69` / pre-pump failed; require better box position

## Strategy summary

```json
{
  "PRE_PUMP_ROTATION": {
    "signals": 6568,
    "avg_return_pct": -0.12837235546102374,
    "median_return_pct": -0.1772533429404471,
    "p25_return_pct": -0.8429926238145535,
    "p75_return_pct": 0.37688442211056705,
    "target1_hit_rate_pct": 3.9890377588306944,
    "target2_hit_rate_pct": 1.507308160779537,
    "stop_hit_rate_pct": 7.29293544457978,
    "avg_mfe_pct": 1.0245052937477492,
    "avg_mae_pct": -1.0318812166561027
  }
}
```
