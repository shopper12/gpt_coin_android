# Auto Rules Reflection

Generated UTC: `2026-12-30T02:24:26.460345+00:00`

## Notes

- rule_change_guard=daily_workflow_only; generated_date=2026-12-30
- total_signals=5901
- weighted_avg_return=-0.11%
- weighted_t1_hit=3.6%
- weighted_stop_hit=6.3%
- missed_pump_count=0

## Proposed changes

- `scoring.overheat5mWeight`: `10.9` -> `11.5` / reduce late 5m chase
- `scoring.hardBlock5mPumpPct`: `2.2` -> `2.1` / block stronger 5m spike
- `prePumpRotation.maxChange5mPct`: `2.2` -> `2.1` / weak result; avoid late pre-pump entries
- `prePumpRotation.maxChange30mPct`: `3.8` -> `3.65` / pre-pump failed; avoid 30m chase
- `prePumpRotation.maxRangePct`: `4.8` -> `4.65` / pre-pump failed; require tighter setup
- `prePumpRotation.minRangePosition`: `0.73` -> `0.75` / pre-pump failed; require better box position

## Strategy summary

```json
{
  "PRE_PUMP_ROTATION": {
    "signals": 5901,
    "avg_return_pct": -0.10745967022474294,
    "median_return_pct": -0.14705882352940342,
    "p25_return_pct": -0.78125,
    "p75_return_pct": 0.37341299477221807,
    "target1_hit_rate_pct": 3.6265039823758687,
    "target2_hit_rate_pct": 1.1354007795288934,
    "stop_hit_rate_pct": 6.337908829012032,
    "avg_mfe_pct": 0.9822492469375544,
    "avg_mae_pct": -0.9532394127016535
  }
}
```
