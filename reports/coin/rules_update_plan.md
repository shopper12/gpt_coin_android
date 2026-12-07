# Auto Rules Reflection

Generated UTC: `2026-12-07T02:55:46.088377+00:00`

## Notes

- rule_change_guard=daily_workflow_only; generated_date=2026-12-07
- total_signals=7006
- weighted_avg_return=-0.11%
- weighted_t1_hit=3.5%
- weighted_stop_hit=7.3%
- missed_pump_count=0

## Proposed changes

- `minimumScore`: `80.0` -> `82.0` / weak result; tighten score gate
- `scoring.overheat5mWeight`: `5.5` -> `6.1` / reduce late 5m chase
- `scoring.hardBlock5mPumpPct`: `3.5` -> `3.0` / block stronger 5m spike
- `compressionBreakout.minFiveMinuteVolumeRatio`: `1.35` -> `1.4` / require cleaner volume
- `prePumpRotation.maxChange5mPct`: `3.2` -> `3.0` / weak result; avoid late pre-pump entries
- `prePumpRotation.maxChange30mPct`: `6.0` -> `5.0` / pre-pump failed; avoid 30m chase
- `prePumpRotation.maxRangePct`: `6.8` -> `6.0` / pre-pump failed; require tighter setup
- `prePumpRotation.minRangePosition`: `0.55` -> `0.57` / pre-pump failed; require better box position

## Strategy summary

```json
{
  "PRE_PUMP_ROTATION": {
    "signals": 7006,
    "avg_return_pct": -0.1103807637504321,
    "median_return_pct": -0.1522843031988272,
    "p25_return_pct": -0.7396449704142012,
    "p75_return_pct": 0.31233732431025507,
    "target1_hit_rate_pct": 3.5112760491007706,
    "target2_hit_rate_pct": 1.3131601484441906,
    "stop_hit_rate_pct": 7.2937482158150155,
    "avg_mfe_pct": 0.8734252215396603,
    "avg_mae_pct": -0.908764192346239
  }
}
```
