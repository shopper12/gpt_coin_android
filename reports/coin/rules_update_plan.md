# Auto Rules Reflection

Generated UTC: `2026-12-11T11:25:08.206644+00:00`

## Notes

- rule_change_guard=daily_workflow_only; generated_date=2026-12-11
- total_signals=6288
- weighted_avg_return=-0.11%
- weighted_t1_hit=4.2%
- weighted_stop_hit=8.4%
- missed_pump_count=0

## Proposed changes

- `scoring.overheat5mWeight`: `6.1` -> `6.7` / reduce late 5m chase
- `scoring.hardBlock5mPumpPct`: `3.0` -> `2.9` / block stronger 5m spike
- `compressionBreakout.minFiveMinuteVolumeRatio`: `1.4` -> `1.45` / require cleaner volume
- `prePumpRotation.maxChange5mPct`: `3.0` -> `2.9` / weak result; avoid late pre-pump entries
- `prePumpRotation.maxChange30mPct`: `5.0` -> `4.85` / pre-pump failed; avoid 30m chase
- `prePumpRotation.maxRangePct`: `6.0` -> `5.85` / pre-pump failed; require tighter setup
- `prePumpRotation.minRangePosition`: `0.57` -> `0.59` / pre-pump failed; require better box position

## Strategy summary

```json
{
  "PRE_PUMP_ROTATION": {
    "signals": 6288,
    "avg_return_pct": -0.11423789025723041,
    "median_return_pct": -0.15917977570626796,
    "p25_return_pct": -0.859106529209622,
    "p75_return_pct": 0.37418147801683815,
    "target1_hit_rate_pct": 4.2461832061068705,
    "target2_hit_rate_pct": 1.653944020356234,
    "stop_hit_rate_pct": 8.365139949109416,
    "avg_mfe_pct": 1.1493431860251788,
    "avg_mae_pct": -1.0760381702091775
  }
}
```
