# AI/ML Engineering Framework

**A practical AI/ML engineering playbook for real-data-first, baseline-driven, production-aware AI/ML projects.**

## What this framework is

The AI/ML Engineering Framework is a public engineering guide created by Chathuranga Sudusinghe for structuring AI/ML projects from problem definition through maintenance.

It is designed for practitioners who need more than a model or notebook. The framework connects business or research goals, real-data inspection, credible baselines, advanced AI decisions, evaluation, documentation, delivery, production operation, and maintenance in one practical workflow.

Its purpose is to help teams and individual engineers make project decisions explicit, retain reviewable evidence, and consider production concerns early. It supports engineering judgment; it does not guarantee project or production success.

## What this framework is not

This framework is not an official industry standard, legal advice, compliance certification, or a replacement for organization-specific governance, security, privacy, risk, or regulatory review. It does not guarantee that a project is production-ready. Teams remain responsible for adapting the guidance to their context.

## What this framework provides

- An **8-stage AI/ML engineering lifecycle**
- A **20-step practical execution roadmap**
- **30 engineering rules**, each with a purpose, expected evidence, and a Go/No-Go gate question
- A real-data-first workflow that examines source data before model development
- Baseline-driven development that requires a fair reference before advanced AI
- A production-aware approach to delivery, deployment, monitoring, rollback, and recovery
- Guidance for documentation, governance, security, privacy, cost, reliability, and maintenance
- Fillable templates, stage completion gates, metric examples, role guidance, and case study structure

## Who should use this

This framework may be useful for:

- AI/ML engineers building end-to-end systems
- Data scientists developing production-oriented projects
- Software engineers moving into AI/ML engineering
- Students building serious, evidence-based portfolio projects
- Teams that want a practical AI/ML delivery and review checklist
- Recruiters or hiring managers reviewing the engineering depth of a project
- Open-source contributors improving practical AI/ML guidance

## Framework lifecycle

Problem → Data → Baseline → Advanced AI → Evaluation → Delivery → Production → Maintenance

| Stage | Practical focus |
|---|---|
| Problem | Define the problem, users, success metrics, risks, scope, and constraints. |
| Data | Confirm requirements, preserve sources, inspect schemas, clean, validate, and split real data. |
| Baseline | Select, implement, and evaluate a fair reference method. |
| Advanced AI | Add advanced AI/ML methods only when they address a measured baseline gap. |
| Evaluation | Test the integrated system, compare fairly, analyze errors, and iterate. |
| Delivery | Package, document, review, and prepare the project for release. |
| Production | Deploy or operate the system in a real-world or production-ready environment. |
| Maintenance | Monitor, collect feedback, retrain, recover, rollback, and improve. |

Detailed guidance is available in the [framework directory](framework/).

## How to use this framework

1. **Start with the problem.** Define the user, decision, intended outcome, success measures, risks, and constraints.
2. **Inspect real data before coding.** Confirm access and permissions, preserve source data, understand the schema, and identify quality or leakage risks.
3. **Build a simple baseline first.** Select a credible reference method and make its implementation and results reproducible.
4. **Evaluate fairly.** Use consistent datasets, splits, metrics, thresholds, and operating conditions.
5. **Add advanced models only when justified.** Require evidence that added complexity addresses a meaningful baseline gap.
6. **Document evidence and decisions.** Use the engineering rules, completion gates, and templates to record results, exceptions, risks, and approvals.
7. **Prepare for delivery and production.** Review packaging, security, integration, observability, cost, reliability, rollback, and recovery.
8. **Maintain the system deliberately.** Monitor outcomes and failures, collect feedback, reassess risks, and define retraining or retirement criteria.

Start with the [framework overview](framework/01_framework_overview.md), then use the [20-step roadmap](framework/03_20_main_steps.md), [30 engineering rules](framework/04_30_engineering_rules.md), and relevant [templates](templates/).

## Applied case study

This framework is being applied to a real AI/ML engineering project:

- [Enterprise Multimodal E-Commerce Recommender](https://github.com/chathuranga-sudusinghe/enterprise-multimodal-ecommerce-recommender) — an applied case study showing how the framework can guide a real-data-first, baseline-driven, production-aware AI/ML project from project setup through dataset inspection, baseline design, evaluation, documentation, and iterative improvement.

See [case_studies/](case_studies/) for framework-based case study documentation.

## Repository structure

| Path | Purpose |
|---|---|
| [framework/](framework/) | Core lifecycle, execution roadmap, engineering rules, gates, evidence checklists, metrics, roles, and project sizing guidance |
| [templates/](templates/) | Fillable artifacts for problem definition, data readiness, baselines, evaluation, delivery, deployment, monitoring, recovery, and AI-assisted development disclosure |
| [case_studies/](case_studies/) | Applied examples showing how the framework is used in real AI/ML engineering projects, including the Enterprise Multimodal E-Commerce Recommender case study |
| [README.md](README.md) | Repository landing page and quick-start orientation |
| [AGENTS.md](AGENTS.md) | Candidate project operating instructions |
| [docs/adoption.md](docs/adoption.md) | Governance baselines, approvals, and verification status |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Contribution workflow, principles, review checklist, and licensing expectations |
| [SECURITY.md](SECURITY.md) | Responsible reporting guidance for security and privacy concerns |
| [CHANGELOG.md](CHANGELOG.md) | Notable framework and repository changes by release |
| [VERSIONING.md](VERSIONING.md) | Framework release and breaking-change guidance |

## Release

**Current stable release:** [v2.1.0](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/releases/tag/v2.1.0). Issue [#10](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/issues/10) targets `v3.0.0` for development. Release approval remains pending.

See [CHANGELOG.md](CHANGELOG.md) for release changes and [VERSIONING.md](VERSIONING.md) for the framework's versioning approach. Version numbers describe framework releases, not a software API.

## Engineering and governance

| Framework | Baseline and status |
| --- | --- |
| [Centralized repository governance](https://github.com/chathuranga-sudusinghe/.github/blob/41ac62fe7359991391c0762fc62d3fc160713f85/GOVERNANCE.md) | `v1.2.0` at `41ac62fe7359991391c0762fc62d3fc160713f85`, published reference. Review policy activation remains pending in the inspected record. |
| [AI Agent Governance Framework](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/tree/ff14ec65e23bdb44577a995c3c21a4aef453d753) | `v3.0.1` at `ff14ec65e23bdb44577a995c3c21a4aef453d753`, project adoption candidate. Verification and acceptance remain pending. |
| [AI/ML Engineering Framework](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/releases/tag/v2.1.0) | `v2.1.0` at `7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0` is the current release. The v3.0.0 design is under development. |

See the [adoption record](docs/adoption.md) for the Issue #10 bootstrap, branch strategy and review requirements, and the [reference register](docs/references.md) for source verification and its limits.

### AI-assisted development disclosure

The framework is developed through human-led engineering with AI assistance. Human review and approval govern acceptance, and accountability stays with the person accepting the work. The project documents material AI assistance and how it was verified, including factual tool names when they clarify the evidence or meet a disclosure requirement.

The [v2.1.0 disclosure](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/AI_USAGE.md) records historical AI assistance, human review and accountability. The [candidate AI-use declaration](AGENTS.md) documents current operating instructions and points to the project adoption record.

## Licensing

- **Code, scripts, and automation files:** MIT License. See [LICENSE-CODE-MIT](LICENSE-CODE-MIT).
- **Documentation, framework text, templates, checklists, diagrams, and case studies:** Creative Commons Attribution 4.0 International (CC BY 4.0). See [LICENSE-DOCS-CC-BY-4.0](LICENSE-DOCS-CC-BY-4.0).

See [NOTICE](NOTICE) for the repository's licensing and attribution summary.

## Attribution

When adapting or reusing the documentation, use the following attribution from the v2.1.0 notice and indicate material changes:

> Based on the Enterprise AI/ML Engineering Framework by Chathuranga Sudusinghe.

See [CITATION.cff](CITATION.cff) for citation metadata.

## Disclaimer

This repository provides general educational and engineering guidance. It is provided without warranties and should be reviewed against the needs, policies, controls, and laws applicable to each project and organization.
