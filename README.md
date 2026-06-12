# Enterprise AI/ML Engineering Framework v2.1

**A practical AI/ML engineering playbook for real-data-first, baseline-driven, production-aware AI/ML projects.**

## What this framework is

The Enterprise AI/ML Engineering Framework is a practical structure for serious AI/ML projects, from problem definition and data readiness through evaluation, delivery, deployment, monitoring, and maintenance. It encourages teams to use real or representative data, establish credible baselines, record evidence, and make production decisions deliberately.

## What this framework is not

This framework is not an official industry standard, legal advice, compliance certification, or a replacement for organization-specific governance, security, privacy, risk, or regulatory review. It does not guarantee that a project is production-ready. Teams remain responsible for adapting the guidance to their context.

## Core lifecycle

Problem → Data → Baseline → Advanced AI → Evaluation → Delivery → Production → Maintenance

| Stage       | Purpose                                                                                                         |
| ----------- | --------------------------------------------------------------------------------------------------------------- |
| Problem     | Understand the business or research problem, success metrics, risks, and constraints.                           |
| Data        | Confirm data requirements, access, source preservation, schema inspection, cleaning, validation, and splitting. |
| Baseline    | Build and evaluate a fair reference method before advanced AI.                                                  |
| Advanced AI | Justify and develop advanced AI/ML methods only when they add measurable value.                                 |
| Evaluation  | Test, validate, compare against the baseline, analyze errors, and iterate.                                      |
| Delivery    | Package, document, review, and prepare the system for release.                                                  |
| Production  | Deploy or operate the system in a real-world or production-ready environment.                                   |
| Maintenance | Monitor, retrain, recover, rollback, and continuously improve.                                                  |

## What v2.1 adds

- Evidence expectations and stage completion gates.
- Fillable templates for planning, evaluation, delivery, and maintenance.
- Example metrics and thresholds that teams can adapt.
- Role responsibilities and project sizing guidance.
- A consistent format for practical case studies.

## Repository structure

- `framework/`: lifecycle guidance, engineering rules, gates, checklists, and supporting guides.
- `templates/`: fillable project planning, evaluation, delivery, deployment, and maintenance artifacts.
- `case_studies/`: examples and placeholders showing how the framework can be applied.
- `docs/images/`: diagrams and other documentation images.

## How to use this framework

1. Choose a project size using the project size guide.
2. Start with the problem definition and success metrics templates.
3. Follow the eight lifecycle stages and twenty-step execution roadmap, tailoring depth to project risk and scope.
4. Use the thirty engineering rules as quality gates and retain relevant evidence.
5. Record exceptions, assumptions, and unresolved risks.
6. Revisit evaluation and readiness decisions as data, models, or operating conditions change.

The framework should support engineering judgment, not replace it.

## AI-assisted development disclosure

This framework was developed through a human-led, AI-assisted workflow. ChatGPT, OpenAI Codex, DeepSeek, and GitHub Copilot supported selected planning, drafting, coding-assistance, review, and refinement activities. Visual Studio Code, Ubuntu terminal / WSL2, Git, and GitHub supported local development and repository management.

All AI-assisted outputs were reviewed by the human maintainer before being committed or published. See [AI_USAGE.md](AI_USAGE.md) for the full disclosure.

## Licensing

Code, scripts, and automation files are licensed under the MIT License in `LICENSE-CODE-MIT`. Documentation, framework text, templates, checklists, diagrams, and case studies are licensed under CC BY 4.0 as described in `LICENSE-DOCS-CC-BY-4.0` and `NOTICE`.

## Attribution

When adapting or reusing the documentation, use the following attribution and indicate material changes:

> Based on the Enterprise AI/ML Engineering Framework by Chathuranga Sudusinghe.

See `CITATION.cff` for citation metadata.

## Disclaimer

This repository provides general educational and engineering guidance. It is provided without warranties and should be reviewed against the needs, policies, controls, and laws applicable to each project and organization.
