> License: CC BY 4.0  
> © 2026 Chathuranga Sudusinghe  
> If adapted or reused, please provide attribution and indicate changes made.

# Project Size Guide

Project size describes expected evidence depth, not project importance. Increase rigor when data sensitivity, user impact, automation, exposure, or uncertainty is high.

| Dimension | Mini | Portfolio | Flagship |
|---|---|---|---|
| Goal | Test one focused idea | Demonstrate an end-to-end engineering project | Build a production-oriented reference implementation |
| Data | Small real or representative dataset | Versioned real-data pipeline with validation | Governed, reproducible pipeline with lineage and controls |
| Baseline | One credible simple baseline | Multiple relevant baselines or ablations | Strong baselines with systematic trade-off analysis |
| Evaluation | Core metric and brief error analysis | Slices, robustness, operational metrics | Comprehensive offline, online, safety, and operational evidence |
| Delivery | Reproducible local run | Tested service or batch workflow | Release strategy, security review, runbooks, rollback, recovery |
| Monitoring | Proposed signals | Implemented local or test monitoring | Owned production monitoring, alerts, response, and review cadence |
| Documentation | Core templates | Lifecycle evidence and case study | Full traceability, decisions, risks, and operational evidence |

## Selection prompts

- Who could be affected by incorrect output?
- Is sensitive or regulated data involved?
- Does the system automate consequential decisions?
- How widely will it be exposed?
- How costly is failure or recovery?

A small codebase can still require flagship-level review when impact is high.
