### CloudWatch Logs summaries (14 Nov 2026, UTC)

Per-minute summaries of the Lambda `REPORT` log lines of the aggregate and fan-out functions for 14 Nov 2026, 08:30-21:00 UTC. Columns: `minute`, `invocations`, `cold_starts`, `max_duration_ms`. They were produced with CloudWatch Logs Insights:

```
filter @message like /REPORT/
| stats count(*) as invocations, count(@initDuration) as cold_starts, max(@duration) as max_duration_ms by bin(1m) as minute
| sort minute asc
```

They are compared with the evaluation windows in `data/all_evaluations.csv` (`window_start`, `window_end`, UTC) in Section 4.1 of the paper.

### Where each table and figure comes from

| Paper item | Data file | Section printed by `analysis/make_results.py` |
|---|---|---|
| Table 3 (search performance, repeated measurements) | `all_evaluations.csv` | "Table 3: search performance", "Table 3: repeated measurements" |
| Convergence figure | `all_evaluations.csv` | writes `figures/convergence.pdf` |
| Latency attribution figure | `all_evaluations.csv` | "Latency attribution" |
| Table 5 (weights and normalisation) | `all_evaluations.csv` | "Sensitivity to weights and normalisation" |
| Table 4 and scalability figure | `scalability.csv` | "Table 4: scalability" |
| Heatmap figure | `heatmap.csv` | "Heatmap" |
| Table 6 (ablation) | `ablation.csv` | "Table 6: ablation" |
