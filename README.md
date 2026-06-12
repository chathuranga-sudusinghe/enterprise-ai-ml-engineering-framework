# Enterprise AI/ML Engineering Framework v2.1.0

**A practical AI/ML engineering playbook for real-data-first, baseline-driven, production-aware AI/ML projects.**

## What this framework is

The Enterprise AI/ML Engineering Framework is an open-source guide created by Chathuranga Sudusinghe for structuring serious AI/ML projects from problem definition through maintenance.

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
| [AI_USAGE.md](AI_USAGE.md) | AI-assisted development disclosure and human responsibility statement |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Contribution workflow, principles, review checklist, and licensing expectations |
| [SECURITY.md](SECURITY.md) | Responsible reporting guidance for security and privacy concerns |
| [CHANGELOG.md](CHANGELOG.md) | Notable framework and repository changes by release |
| [VERSIONING.md](VERSIONING.md) | Framework release and breaking-change guidance |

## Release

**Current release:** v2.1.0

See [CHANGELOG.md](CHANGELOG.md) for release changes and [VERSIONING.md](VERSIONING.md) for the framework's versioning approach. Version numbers describe framework releases, not a software API.

## AI-assisted development disclosure

This framework was developed through a human-led, AI-assisted workflow. ChatGPT, OpenAI Codex, DeepSeek, and GitHub Copilot supported selected planning, drafting, coding-assistance, review, and refinement activities. Visual Studio Code, Ubuntu terminal / WSL2, Git, and GitHub supported local development and repository management.

All AI-assisted outputs were reviewed by the human maintainer before being committed or published. See [AI_USAGE.md](AI_USAGE.md) for the full disclosure.

## Licensing

- **Code, scripts, and automation files:** MIT License. See [LICENSE-CODE-MIT](LICENSE-CODE-MIT).
- **Documentation, framework text, templates, checklists, diagrams, and case studies:** Creative Commons Attribution 4.0 International (CC BY 4.0). See [LICENSE-DOCS-CC-BY-4.0](LICENSE-DOCS-CC-BY-4.0).

See [NOTICE](NOTICE) for the repository's licensing and attribution summary.

## Attribution

When adapting or reusing the documentation, use the following attribution and indicate material changes:

> Based on the Enterprise AI/ML Engineering Framework by Chathuranga Sudusinghe.

See [CITATION.cff](CITATION.cff) for citation metadata.

## Disclaimer

This repository provides general educational and engineering guidance. It is provided without warranties and should be reviewed against the needs, policies, controls, and laws applicable to each project and organization.
