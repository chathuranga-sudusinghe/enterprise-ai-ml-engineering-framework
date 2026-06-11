> License: CC BY 4.0  
> © 2026 Chathuranga Sudusinghe  
> If adapted or reused, please provide attribution and indicate changes made.

# Metrics and Threshold Examples

These examples are prompts, not universal targets. Select metrics and thresholds from user needs, baseline evidence, risk, and operating constraints.

| Area | Example metric | Example threshold approach |
|---|---|---|
| Business outcome | Conversion lift, time saved, loss avoided | Exceed the current process by an agreed meaningful margin |
| Ranking | Precision@K, recall@K, NDCG@K | Improve over popularity or rules baseline on a fixed test set |
| Classification | Precision, recall, F1, AUROC, calibration | Set by error cost and required operating point |
| Forecasting | MAE, RMSE, MAPE, coverage | Beat naive or seasonal baseline across key segments |
| Generative quality | Task success, groundedness, citation accuracy | Meet reviewed task rubric with bounded critical-error rate |
| Fairness and slices | Performance gap by relevant slice | Keep gaps within reviewed, context-specific tolerances |
| Reliability | Availability, error rate, timeout rate | Match the service objective and fallback design |
| Latency | p50, p95, p99 response time | Fit the user workflow under expected load |
| Cost | Cost per request, user, or outcome | Stay within an approved unit-economics budget |
| Data quality | Missingness, freshness, schema failures | Alert before quality loss invalidates downstream use |
| Drift | Feature, prediction, or label distribution change | Trigger investigation using validated warning bands |
| Safety | Severe failure or policy violation rate | Use strict limits and human review for high-impact cases |

## Threshold record

For every release threshold, record the metric definition, population, period, baseline, target, guardrail, evidence source, owner, and action on breach.
