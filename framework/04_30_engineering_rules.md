> License: CC BY 4.0  
> © 2026 Chathuranga Sudusinghe  
> If adapted or reused, please provide attribution and indicate changes made.

# Thirty Engineering Rules

## Problem and ownership

1. Define the user and decision before selecting technology.
2. State scope, non-goals, assumptions, and constraints.
3. Assign an accountable owner for outcomes and risks.
4. Define measurable success and guardrail metrics.
5. Record foreseeable harms, misuse, and failure modes.

## Data

6. Document every material data source and usage right.
7. Use real or representative data as early as practical.
8. Validate schema, quality, coverage, and freshness automatically where useful.
9. Prevent target leakage and train-serving inconsistency.
10. Version data definitions, transformations, and splits.

## Baselines and experiments

11. Build the simplest credible baseline first.
12. Make baseline results reproducible.
13. Compare advanced approaches against the same evaluation contract.
14. Change one meaningful experimental factor at a time where practical.
15. Record configurations, artifacts, results, and conclusions.

## Evaluation

16. Evaluate metrics that represent the intended decision.
17. Include slices, error analysis, and uncertainty where relevant.
18. Test robustness to realistic bad inputs and operating conditions.
19. Measure latency, reliability, throughput, and cost where relevant.
20. Require explicit evidence before claiming improvement or readiness.

## Delivery and operations

21. Separate configuration and secrets from code.
22. Pin and review material dependencies and artifacts.
23. Test interfaces, data contracts, and fallback behavior.
24. Define safe deployment, rollback, and recovery procedures.
25. Add observability for data, model, service, and user outcomes.

## Maintenance and governance

26. Set alert owners, response actions, and escalation paths.
27. Define retraining, review, restriction, and retirement criteria.
28. Protect sensitive data and apply least-privilege access.
29. Maintain traceability from requirements to evidence and decisions.
30. Reassess risk whenever data, models, users, or context materially change.
