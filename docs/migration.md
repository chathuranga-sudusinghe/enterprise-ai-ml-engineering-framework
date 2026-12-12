# Migration from v2.1.0 to the proposed v3.0.0

[Issue #10](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/issues/10) · [Historical tree](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/tree/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0) · [Design decisions](knowledge-register.md) · [Approval record](adoption.md#issue-10-documentation-recovery)

## Scope and status

The Owner approved the architecture and implementation inventory following the audit. This record uses the later approved file names over earlier design sketches. On 11 December 2026 the Owner superseded the proposed versioning pointer and specified a conditional licensing destination. The inventories below describe migration intent. The recovery batch documented research and scope. The subsequent ecosystem change adds [project adoption guidance](project-adoption.md) and selects [shared GitHub templates](adoption.md#github-community-templates). The [unified procedure](project-adoption.md) now prepares one candidate from the applicable sources. Compare it to accepted pins before migration. A mapped destination is not proof of implemented coverage.

Preserve problem-first engineering, credible simple comparators, early authorized data inspection, evidence-backed decisions, operational readiness and recovery. Replace size labels as the primary tailoring mechanism with capabilities, exposure, uncertainty and impact. Move architectural trade-offs into discovery and revisit them across delivery. Allow representative, streamed or restricted inputs with explicit limitations. Separate proposed behavior, implementation, local checks, measured outcomes and production validation.

## Delivery responsibilities

The Owner selected Issue #10 as the umbrella. Keep it open through integrated acceptance and the approved v3.0.0 release. [PR #12](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/pull/12) integrated the foundation at `9d53badfd2d74025c981cb83d858ef69af4c0c55`. Child A [#13](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/issues/13) closed as completed after [PR #14](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/pull/14) integrated the methodology at `182644bbe04281ea890e716b559e51d0c124da57`. [Issue #15](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/issues/15) tracks Child B from that baseline. The Owner assigns issues and short-lived branches from the accepted integration baseline for reviewed squash PRs to `dev`. Use non-closing references to #10. Reserve `main` for the approved release process.

| Workstream and dependency | Scope and exit evidence |
| --- | --- |
| Foundation · integrated via PR #12 | Preserve the research, ecosystem, review history and approved GitHub template removals. Correct the resolver, reconcile this inventory, verify the candidate and record outstanding restrictions. |
| A · Research-driven system engineering, after foundation integration | Derive technical requirements, iterative decisions, applicability and verification methods from the knowledge register. Connect architecture, software, AI, infrastructure and operations. Trace consequential claims to sources, criteria and decision evidence. Resolve F01, F05 and F07 without assuming stage or rule counts. |
| B · Adaptive evidence and modernization, after A | Explain how existing artifacts satisfy A’s criteria. Trial new and existing adoption with and without examples. Verify legacy coverage, links and history before retiring superseded files. Complete navigation, versioning consolidation and applicable inheritance checks. Reconcile the F04 placeholder under the [foundation disposition](adoption.md#github-community-templates). Address F06, F08 and F09. |
| C · Rights, citation and release readiness, after B’s material inventory | Rights investigation can start earlier. Verify provenance, licensing authority, notices, attribution and citation syntax (F02). Reconcile release metadata and migration impact. Record unresolved blockers before integrated acceptance. Publication remains Owner-operated. |

### What changes for adopters

- Choose applicable requirements and depth from [capabilities and risk](../framework/profiles.md), replacing project-size labels. Existing traceable evidence can support decisions.
- Protect final evaluation from tuning or selective reuse. Record exposure and follow the [protected evaluation procedure](../framework/verification-and-acceptance.md#protected-evaluation) when independence changes.
- Distinguish [release, authorized deployment and operational acceptance](../framework/verification-and-acceptance.md#decision-criteria). Controlled validation deployments require separate authorization and limited exposure. Verify the exact candidate before operational use.
- Enforce [action authority](../framework/requirements.md#auth) at execution boundaries outside the model when it can cause side effects. Trace safeguards and acceptance to the applicable criteria.
- Apply [accessibility and user communication](../framework/requirements.md#req), including recourse, to relevant workflows. Verify [data minimization](../framework/requirements.md#data) where personal data is processed and [adversarial resilience](../framework/requirements.md#eval) where exposure is material.
- Test applicable [alert routes](../framework/requirements.md#ops) and define criteria for refresh or retraining. [Revalidate affected decisions](../framework/requirements.md#change) and obtain applicable acceptance before promoting the changed candidate.

Use the [legacy mappings](#legacy-disposition) for individual obligations and original wording.

## Target inventory

The following is a purpose-based proposal. Keep only documents that answer a distinct question. Use conventional repository names and descriptive kebab-case without numeric prefixes elsewhere. The historical paths below identify the source material.

| Disposition | Files and responsibility |
| --- | --- |
| Update navigation and release guidance | `README.md` introduces adoption and routes readers. `CONTRIBUTING.md` holds project-specific guidance and compatibility rules. `CHANGELOG.md` preserves dated changes and migration impact. |
| Retain local authority and evidence | `AGENTS.md` is the local AI-use declaration. `docs/adoption.md` holds this repository’s decisions. `docs/project-adoption.md` guides adopters. `docs/references.md` identifies evidence, `docs/knowledge-register.md` interprets it and `docs/migration.md` preserves transition mappings. |
| Develop technical guidance | `framework/README.md` routes readers within the methodology. `framework/lifecycle.md` connects work and feedback. `framework/requirements.md` owns obligations. `framework/profiles.md` explains applicability. `framework/verification-and-acceptance.md` defines decision criteria. `framework/evidence.md` explains how to demonstrate them using existing artifacts. Avoid repeating catalogue text. |
| Inherit common GitHub prompts | Owner-authorized local removals of `.github/ISSUE_TEMPLATE/bug_report.md`, `.github/ISSUE_TEMPLATE/documentation_improvement.md`, `.github/ISSUE_TEMPLATE/feature_request.md` and `.github/PULL_REQUEST_TEMPLATE.md` remain in the candidate. Verify destination behavior after publication. |
| Assess remaining local overrides | Prefer central `SECURITY.md` and `CODE_OF_CONDUCT.md` where compatible. Preserve necessary local guidance and repair direct links, including agent instructions, before separately authorized removal. Confirm private reporting and escalation routes. |
| Retire active project association in B | Retire [case_studies/README.md](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/case_studies/README.md) and the [incomplete recommender example](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/case_studies/ecommerce_recommender_case_study.md). Cancel both proposed relocations. Keep historical status and attribution at the release revision. |
| Consolidate and verify | Retire `VERSIONING.md` after consolidation. Correct `CITATION.cff` against the schema. Transition to one `LICENSE` and applicable `NOTICE` only under [rights and retirement](#rights-and-retirement). Keep historical `AI_USAGE.md` and the empty `docs/images/.gitkeep` retired. |

The [Child A methodology](../framework/README.md) contains the lifecycle, catalogue, profiles and decision criteria. The [Child B evidence guide](../framework/evidence.md) shows how existing records can support those decisions. The [retirement outcome](#retirement-outcome) identifies removed paths and retained candidates. Existing licensing remains in effect.

### Optional adoption examples

Use the [evidence principle](knowledge-register.md#evidence-without-a-prescribed-format) to judge usefulness. No template inventory or repository file count is an acceptance criterion.

| Previously proposed under `templates/` | Disposition and reason |
| --- | --- |
| [project-adoption-record.md](../templates/project-adoption-record.md) | Keep as an optional illustration of how to distinguish requested, active and discovered pins across authorities. |
| [existing-project-audit.md](../templates/existing-project-audit.md) | Keep as an optional change assessment. It tests prior evidence, impact and restoration without repeating the resolution ledger. Combine with local change review where possible. |
| `README.md` | Omit a separate index while the adoption guide can route directly to the examples. |
| `requirements-and-traceability.md`, `architecture-and-decisions.md` | Use existing requirements, architecture views and decision records. Demonstrate a linked decision in the guidance. |
| `data-readiness-and-lineage.md`, `experiment-and-baseline.md`, `evaluation-plan-and-report.md` | Prefer identified source manifests, experiment records and evaluation results to copying measurements into extra forms. |
| `acceptance-decision.md`, `operations-and-retirement-plan.md` | Show how approval records, service evidence, recovery exercises and decommissioning records support separate decisions. |

Child B should retain an example only where it helps an adopter make or verify a decision. Revisit overlap during the usability exercises. The numbered forms are retained v2.1.0 material pending the [independent trial](adoption.md#independent-trial-brief). Apply v3 applicability and protected evaluation when reviewing v3. Legacy size labels and a fixed evaluation dataset alone cannot demonstrate those decisions.

## Legacy disposition

The Owner superseded the case-study relocations and authorized the exact retirement batch under Issue #15 subject to its evidence conditions. The eleven framework paths below were removed from the active tree. The thirteen numbered templates remain while independent adoption-trial evidence is pending. Links identify the immutable sources and preserve the historical fields, examples, decisions and attribution.

| Retire after verification | Destination |
| --- | --- |
| [framework/01_framework_overview.md](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/01_framework_overview.md) | `framework/README.md` |
| [framework/02_8_stage_lifecycle.md](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/02_8_stage_lifecycle.md) | `framework/lifecycle.md` |
| [framework/03_20_main_steps.md](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/03_20_main_steps.md) | `framework/lifecycle.md` |
| [framework/04_30_engineering_rules.md](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/04_30_engineering_rules.md) | `framework/requirements.md` |
| [framework/05_stage_completion_gates.md](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/05_stage_completion_gates.md) | `framework/verification-and-acceptance.md` |
| [framework/06_rule_evidence_checklist.md](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/06_rule_evidence_checklist.md) | `framework/evidence.md` |
| [framework/07_metrics_threshold_examples.md](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/07_metrics_threshold_examples.md) | `framework/evidence.md` · context-specific metrics and thresholds |
| [framework/08_role_responsibility_matrix.md](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/08_role_responsibility_matrix.md) | `framework/verification-and-acceptance.md` · accountable roles and local assignment evidence |
| [framework/09_project_size_guide.md](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/09_project_size_guide.md) | `framework/profiles.md` |
| [framework/10_case_study_format.md](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/10_case_study_format.md) | `framework/evidence.md` · preserve context, limitations, failures and lessons in general reporting guidance |
| [framework/Enterprise_AI_ML_Engineering_Framework_v2_1.md](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/Enterprise_AI_ML_Engineering_Framework_v2_1.md) | `framework/README.md` |

### Roadmap continuity

The [original roadmap](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/03_20_main_steps.md) supplies these dependencies for the iterative lifecycle. Numbers identify historical steps only.

| Steps | Retained activity | Decision families |
| --- | --- | --- |
| 1–2 | Frame the need, constraints, risks and measures | REQ, RISK |
| 3–6 | Determine data needs, preserve sources, inspect, validate and split | DATA, EVAL |
| 7–9 | Select, implement and evaluate the comparator | EXP, EVAL |
| 10–12 | Justify complexity, prepare inputs and develop the selected approach | ARCH, DATA, EXP and applicable capability families |
| 13–15 | Integrate, compare, validate, analyze errors and iterate | INT, EVAL, CHANGE |
| 16–17 | Package, document and review delivery with stakeholders | REL, ADOPT |
| 18 | Introduce the system into its intended environment | DEP, OPS |
| 19–20 | Monitor, gather feedback, reassess, recover and improve | OPS, CHANGE, DEP |

### Rule crosswalk

The legacy rule headings control this mapping. The grouped checklist is unreliable for rule identity. Match each destination family ID against the [requirements catalogue](../framework/requirements.md), then follow its knowledge entries to the supporting sources. Use the [profiles](../framework/profiles.md) to decide which requirements apply.

| Original rule and heading reference | Destination and evidence change |
| --- | --- |
| [1](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/04_30_engineering_rules.md#rule-1--business-and-research-problem-rule) Business and research problem | **REQ** — intended use, stakeholders and accountable need. |
| [2](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/04_30_engineering_rules.md#rule-2--project-scope-rule-mini-vs-flagship) Project scope | **ADOPT**, `framework/profiles.md` — capability and risk-based applicability. |
| [3](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/04_30_engineering_rules.md#rule-3--success-metrics-risks-and-constraints-rule) Success metrics, risks and constraints | **REQ**, **RISK**, **EVAL** — criteria, constraints and acceptance. |
| [4](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/04_30_engineering_rules.md#rule-4--data-requirements-and-real-data-first-engineering-rule) Data requirements and real-data-first | **DATA**, **REQ** — requirements-to-data trace and representative coverage. |
| [5](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/04_30_engineering_rules.md#rule-5--full-dataset-availability-and-source-preservation-rule) Dataset availability and source preservation | **DATA** — rights, lineage and permission-aware reconstruction or retention. |
| [6](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/04_30_engineering_rules.md#rule-6--data-understanding-and-schema-inspection-rule) Data understanding and schema inspection | **DATA** — semantics, schema and quality. |
| [7](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/04_30_engineering_rules.md#rule-7--data-cleaning-validation-and-readiness-rule) Cleaning, validation and readiness | **DATA**, **EVAL** — readiness, leakage and split integrity. |
| [8](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/04_30_engineering_rules.md#rule-8--baseline-and-experiment-rule) Baseline and experiment | **EXP** — reproducible comparator and experiment record. |
| [9](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/04_30_engineering_rules.md#rule-9--baseline-benchmark-and-advanced-model-alignment-rule) Baseline and benchmark alignment | **EXP**, **EVAL** — comparable evaluation contract and justified exceptions. |
| [10](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/04_30_engineering_rules.md#rule-10--purposeful-ai-and-tool-selection-rule) Purposeful AI and tool selection | **ARCH**, **REQ** — alternatives, suitability and dependencies. |
| [11](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/04_30_engineering_rules.md#rule-11--advanced-solution-justification-rule) Advanced solution justification | **ARCH**, **EXP** — trade-off, hypothesis and acceptance criterion. |
| [12](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/04_30_engineering_rules.md#rule-12--rag-and-knowledge-system-rule) RAG and knowledge systems | **RAG**, **DATA**, **EVAL** — corpus, retrieval and answers. |
| [13](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/04_30_engineering_rules.md#rule-13--llm-engineering-rule) LLM engineering | **GEN**, **EVAL**, **RISK** — configuration, behavior and failure criteria. |
| [14](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/04_30_engineering_rules.md#rule-14--agentic-ai-rule) Agentic AI | **AUTH** — action authority, approvals, state, audit and recovery. |
| [15](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/04_30_engineering_rules.md#rule-15--mcp-and-acp-rule) MCP and ACP | **PROTO**, **INT**, **AUTH** — applicable interface, version, trust and compatibility. Identify the specific protocol before imposing its obligations. |
| [16](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/04_30_engineering_rules.md#rule-16--testing-and-quality-gate-rule) Testing and quality gates | **INT**, **EVAL**, `framework/lifecycle.md` — verification and evidence-backed gates. |
| [17](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/04_30_engineering_rules.md#rule-17--evaluation-and-validation-rule) Evaluation and validation | **EVAL** — criteria, observations, uncertainty and intended-use validation. |
| [18](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/04_30_engineering_rules.md#rule-18--error-analysis-and-iteration-rule) Error analysis and iteration | **EVAL**, **CHANGE** — issue analysis, corrective work and re-evaluation. |
| [19](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/04_30_engineering_rules.md#rule-19--documentation-rule) Documentation | **ADOPT**, **ARCH**, **REL** — maintained project records. AI-tool disclosure follows the agent governance pin. |
| [20](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/04_30_engineering_rules.md#rule-20--delivery-and-release-readiness-rule) Delivery and release readiness | **REL**, **DEP** — separate release and deployment decisions. |
| [21](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/04_30_engineering_rules.md#rule-21--final-project-completion-checklist-rule) Final completion checklist | **ADOPT**, `framework/lifecycle.md` — decision-specific checks and residual-risk disposition. |
| [22](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/04_30_engineering_rules.md#rule-22--project-communication-and-technical-presentation-rule) Communication and presentation | **ADOPT**, `docs/project-adoption.md` — audience, limitations and evidence-backed status. |
| [23](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/04_30_engineering_rules.md#rule-23--end-to-end-architecture-rule) End-to-end architecture | **ARCH**, **INT**, **RISK** — boundaries, components, interfaces and quality scenarios across the lifecycle. |
| [24](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/04_30_engineering_rules.md#rule-24--preferred-development-and-tooling-rule) Development and tooling | **INT**, **ARCH** — reproducible dependencies and justified choices. |
| [25](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/04_30_engineering_rules.md#rule-25--mlops-and-lifecycle-rule) MLOps and lifecycle | **EXP**, **INT**, **REL**, **OPS**, **CHANGE** — lineage, promotion, monitoring and reassessment. |
| [26](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/04_30_engineering_rules.md#rule-26--production-deployment-rule) Production deployment | **DEP** — environment, rollout, health checks and recovery. |
| [27](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/04_30_engineering_rules.md#rule-27--observability-and-reliability-rule) Observability and reliability | **OPS**, **DEP** — indicators, ownership, failure and recovery evidence. |
| [28](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/04_30_engineering_rules.md#rule-28--security-privacy-and-governance-rule) Security, privacy and governance | **RISK**, **AUTH**, **ADOPT** — runtime and engineering safeguards. Agent permission policy stays with the pinned agent framework. |
| [29](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/04_30_engineering_rules.md#rule-29--cost-latency-and-scalability-rule) Cost, latency and scalability | **REQ**, **ARCH**, **OPS** — budgets, design trade-offs and measurements. |
| [30](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/04_30_engineering_rules.md#rule-30--maintenance-rollback-recovery-and-continuous-improvement-rule) Maintenance, rollback, recovery and improvement | **CHANGE**, **OPS**, **DEP** — revalidation, recovery and retirement. |

### Gate crosswalk

Use [lifecycle dependencies](../framework/lifecycle.md) to locate each decision and the [decision criteria](../framework/verification-and-acceptance.md#decision-criteria) to assess it. Stage number alone cannot identify a gate.

| Original gate | Decision destination |
| --- | --- |
| [1](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/05_stage_completion_gates.md#gate-1-problem-and-scope) Problem and scope | **Requirements and design** for intended use and scope. |
| [2](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/05_stage_completion_gates.md#gate-2-success-and-risk) Success and risk | **Requirements and design** for success criteria and residual risk. |
| [3](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/05_stage_completion_gates.md#gate-3-data-readiness) Data readiness | **Input and integration readiness** for data readiness. |
| [4](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/05_stage_completion_gates.md#gate-4-baseline) Baseline | **Comparator or experiment acceptance** for baseline evidence. |
| [5](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/05_stage_completion_gates.md#gate-5-advanced-solution) Advanced solution | **Requirements and design** for the architecture choice and evidence plan. Use **Comparator or experiment acceptance** where experimental evidence supports the choice. |
| [6](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/05_stage_completion_gates.md#gate-6-system-evaluation) System evaluation | **Integrated verification and intended-use validation** for system evaluation. |
| [7](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/05_stage_completion_gates.md#gate-7-delivery-and-deployment) Delivery and deployment | **Release acceptance** and **Deployment authorization** for their respective decisions. |
| [8](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/framework/05_stage_completion_gates.md#gate-8-monitoring-and-maintenance) Monitoring and maintenance | **Operational acceptance** and **Change or retirement** for monitoring, maintenance and recovery. |

### Template crosswalk

Preserve each applicable decision and its supporting evidence. The middle column gives examples of where a reviewer might find it. No replacement file is required. Verify meaningful coverage, including negative results and exceptions, before withdrawing a legacy form.

| Retire after verification | Decision family and possible evidence source | Evidence to retain |
| --- | --- | --- |
| [templates/01_problem_definition_template.md](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/templates/01_problem_definition_template.md) | REQ · stakeholder brief or backlog | Stakeholders, need and scope |
| [templates/02_success_metrics_risks_template.md](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/templates/02_success_metrics_risks_template.md) | REQ, RISK · outcome criteria and risk register | Outcome contract, guardrails and risk |
| [templates/03_dataset_source_manifest_template.md](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/templates/03_dataset_source_manifest_template.md) | DATA · source catalogue and access decision | Source, rights and lineage |
| [templates/04_data_readiness_checklist.md](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/templates/04_data_readiness_checklist.md) | DATA, EVAL · validation and split reports | Data readiness, integrity and leakage |
| [templates/05_baseline_design_template.md](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/templates/05_baseline_design_template.md) | ARCH, EXP · comparator decision and run specification | Comparator design and reproducibility |
| [templates/06_baseline_evaluation_report_template.md](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/templates/06_baseline_evaluation_report_template.md) | EXP, EVAL · comparison evidence and baseline decision | Baseline results and separate decision |
| [templates/07_advanced_solution_justification_template.md](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/templates/07_advanced_solution_justification_template.md) | ARCH, EXP · trade-off analysis and stopping criteria | Alternatives, hypothesis and stopping criteria |
| [templates/08_evaluation_report_template.md](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/templates/08_evaluation_report_template.md) | EVAL · system tests and validation decision | System evaluation and residual uncertainty |
| [templates/09_delivery_readiness_checklist.md](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/templates/09_delivery_readiness_checklist.md) | REL · artifact identity and release review | Release readiness and review |
| [templates/10_deployment_readiness_checklist.md](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/templates/10_deployment_readiness_checklist.md) | DEP · environment checks and deployment authorization | Target deployment approval and recovery |
| [templates/11_monitoring_maintenance_plan.md](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/templates/11_monitoring_maintenance_plan.md) | OPS, CHANGE · alerts, owners and retirement decisions | Indicators, response, reassessment and retirement |
| [templates/12_rollback_recovery_plan.md](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/templates/12_rollback_recovery_plan.md) | DEP, OPS, CHANGE · recovery drills and operational runbooks | Recovery rehearsal and operational restoration |
| [templates/13_ai_assisted_development_disclosure.md](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/templates/13_ai_assisted_development_disclosure.md) | ADOPT · applicable disclosure and human verification evidence | Pointer to the applicable disclosure procedure and review evidence |

## Inspection dispositions

These F01–F09 identifiers refer to the December repository inspection, separately from the earlier bootstrap review. The Owner directed integration into modernization. Local changes and open checks are identified separately.

| Finding and evidence | Resolution and verification |
| --- | --- |
| F01 · Checklist group 11–15 calls advanced rules baseline experiments | The [rule crosswalk](#rule-crosswalk) maps rules 11–15 individually. The [F01 walkthrough](../framework/verification-and-acceptance.md#f01-evidence-for-distinct-obligations) shows why comparator evidence leaves retrieval, generation, action and protocol checks open. |
| F02 · Root `type: generic` in `CITATION.cff` violates the [schema](references.md#publication-and-rights-checks) | Select a truthful supported representation, retain historical citation details and validate the entire record, including the separate nested citation. |
| F03 · README named the v3.0.1 candidate | Updated the [baseline summary](../README.md#engineering-and-governance) to distinguish bootstrap acceptance, v3.2.0 migration and engineering release status. |
| F04 · SECURITY names a placeholder route | The candidate replaces the placeholder in [SECURITY.md](../SECURITY.md) and clarifies private conduct reporting and escalation in [CODE_OF_CONDUCT.md](../CODE_OF_CONDUCT.md). The published account fallback and escalation instructions were rechecked. Destination private-report availability and mailbox delivery remain unverified. [Reporting evidence](references.md#private-reporting-route) |
| F05 · Gate 2 covers success and risk while stage 2 is data | The Child A lifecycle separates success and risk from input readiness. The [F05 walkthrough](../framework/verification-and-acceptance.md#f05-decisions-after-combining-or-skipping-activities) exercises combined work, a justified omission and a return path after rights change. |
| F06 · The recommender example has no completed results | Removed both active case-study files after checking known inbound references and preserving the v2.1.0 archive and attribution. No active adopter dependency was identified in the sources inspected. The archive records the example as incomplete. |
| F07 · Fixed evaluation data lacks a clear access and reuse decision | Child A defines [protected evaluation](../framework/verification-and-acceptance.md#protected-evaluation). The [F07 walkthrough](../framework/verification-and-acceptance.md#f07-reuse-of-a-protected-result) records how exposure during selection changes the claim and its confirmation requirement. |
| F08 · CHANGELOG uses the former repository name | Corrected the canonical comparison and release targets in [CHANGELOG.md](../CHANGELOG.md). The comparison resolved from v2.1.0 to `dev`, and the canonical release page returned HTTP 200. The dated release entries are preserved. [Navigation evidence](references.md#child-b-navigation-checks) |
| F09 · PR form has generic validation prompts | The local override was removed in the foundation, and the current account template still asks for verification and limitations. Destination chooser and PR prefill remain open pending signed-in preview without submission. [Destination evidence](references.md#child-b-navigation-checks) |

Child A's written decision paths were independently reviewed, accepted and integrated in PR #14. The walkthroughs establish documentation evidence. Child B uses those paths when verifying coverage before retirement.

### Child B coverage and retirement checks

The file, rule, gate, roadmap and template tables above identify the historical paths and the working destinations. The approved removals are recorded under [Retirement outcome](#retirement-outcome). The numbered forms still have an outstanding usability condition.

| Material | Coverage observed in the candidate | Before retirement |
| --- | --- | --- |
| Eleven framework documents in [Legacy disposition](#legacy-disposition) | The methodology and lifecycle cover discovery through retirement. The catalogue, profiles and acceptance criteria carry the [rule](#rule-crosswalk), [gate](#gate-crosswalk) and [roadmap](#roadmap-continuity) mappings. The evidence guide covers [evidence and exceptions](../framework/evidence.md#handle-failures-and-limits), [metrics](../framework/evidence.md#choose-measures-and-decision-thresholds), ownership and escalation, and [case-study reporting](../framework/evidence.md#report-outcomes-and-lessons). | Removed after confirming replacement coverage and checking known inbound paths and fragments. The case study index retired in the same batch as the case study format. |
| Thirteen forms in the [template crosswalk](#template-crosswalk) | The existing-artifact guide routes purpose, risks, data, comparison, evaluation, release, deployment, operations and restoration to reviewable records. Disclosure remains with the applicable disclosure procedure. The adoption guide separates the two optional examples by purpose. | Complete the adoption trials and check that distinctive fields such as split use, uncertainty, escalation, backup evidence and post-incident follow-up can be found. Retain the historical forms while external inbound coverage and exact retirement conditions are open. |
| `VERSIONING.md` | [Framework versioning](../CONTRIBUTING.md#framework-versioning) distinguishes corrections, compatible extensions and changes requiring migration. [CHANGELOG.md](../CHANGELOG.md) records development changes and preserves the dated v2.1.0 entry. The README now points to the consolidated guidance. | Removed. The original headings and release-line examples remain at the pinned historical destination. |
| `case_studies/README.md` and `case_studies/ecommerce_recommender_case_study.md` | The active README routes readers to the methodology. The [historical directory](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/tree/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/case_studies) preserves the incomplete example and attribution. | Both files removed. No known external adopter link was identified. |

The initial local inbound scan covered tracked Markdown and the citation record. It found the then-active README dependencies on legacy guidance, `VERSIONING.md` and the case study directory. The updated README routes those readers to the methodology, contribution guidance and migration inventory. Historical references in this inventory remain pinned.

### Exact retirement candidates

The Owner authorized the 27 paths below from `framework/01_framework_overview.md` through `VERSIONING.md`, inclusive, against candidate SHA-256 `896fe30ad45d789bde14c8df97cc3d57e24f5698388f0138a3afef35d380a54f`. `SECURITY.md` and `CODE_OF_CONDUCT.md` are outside that batch and remain in the repository. The [file](#legacy-disposition), [rule](#rule-crosswalk), [gate](#gate-crosswalk), [roadmap](#roadmap-continuity) and [template](#template-crosswalk) crosswalks preserve the source paths and technical mappings. The immutable v2.1.0 revision preserves the original notices and attribution.

The table preserves the path-specific conditions of that approval. The 14 qualifying removals and the 13 retained paths are recorded in the outcome below.

| Relative path | Replacement and coverage checked | Remaining dependency |
| --- | --- | --- |
| `framework/01_framework_overview.md` | [Framework overview](../framework/README.md) connects lifecycle, profiles, criteria and evidence. The eight principles and the risk-based tailoring approach carry the useful foundations. | Common conditions. |
| `framework/02_8_stage_lifecycle.md` | [Lifecycle](../framework/lifecycle.md) and [decision criteria](../framework/verification-and-acceptance.md#decision-criteria) cover intended use through maintenance and retirement, with dependencies and evidence in place of the fixed sequence. | Common conditions. |
| `framework/03_20_main_steps.md` | [Lifecycle](../framework/lifecycle.md) and the [roadmap crosswalk](#roadmap-continuity) preserve the work and feedback from all 20 historical steps. | Common conditions. |
| `framework/04_30_engineering_rules.md` | [Requirements](../framework/requirements.md) and the [30-rule crosswalk](#rule-crosswalk) preserve the applicable obligations and evidence with individual mappings. | Confirm external references to rule numbers and heading fragments. |
| `framework/05_stage_completion_gates.md` | The [gate crosswalk](#gate-crosswalk) maps all eight gates to [decision criteria](../framework/verification-and-acceptance.md#decision-criteria), including separate release, deployment and reliance decisions. | Confirm external references to gate numbers and heading fragments. |
| `framework/06_rule_evidence_checklist.md` | [Evidence status and exceptions](../framework/evidence.md#handle-failures-and-limits) cover result, owner, rationale, limitations and reassessment. The rule crosswalk replaces the inaccurate historical grouping. | Common conditions. |
| `framework/07_metrics_threshold_examples.md` | [Measure and threshold examples](../framework/evidence.md#choose-measures-and-decision-thresholds) preserve scope, comparator, limits, review and response. Legacy metric names remain available as historical examples. | Common conditions. |
| `framework/08_role_responsibility_matrix.md` | [Decision responsibilities](../framework/verification-and-acceptance.md#plan-and-assess-evidence) and [evidence traceability](../framework/evidence.md#build-the-evidence-chain) identify approver, evidence roles, backup and escalation. Role assignments stay with the project. | Common conditions. |
| `framework/09_project_size_guide.md` | [Profiles](../framework/profiles.md) retain exposure, uncertainty, consequence and recovery as tailoring inputs. Size labels are historical. | Common conditions. |
| `framework/10_case_study_format.md` | [Outcome and lessons guidance](../framework/evidence.md#report-outcomes-and-lessons) preserves context, comparisons, delivery, boundaries and adverse findings. | The retained case study index still names this path. Retire both in the same approved batch, or repair the index before removal. |
| `framework/Enterprise_AI_ML_Engineering_Framework_v2_1.md` | [Landing page](../README.md) and [methodology](../framework/README.md) carry the entry points and responsible-use principles. The v2.1.0 edition remains pinned. | Common conditions. |
| `templates/01_problem_definition_template.md` | REQ and [decision artifacts](../framework/evidence.md#reuse-evidence-at-each-decision) retain intended use, current process, outcome, scope, assumptions and open questions. | Check these outputs in the adoption trial without examples. |
| `templates/02_success_metrics_risks_template.md` | REQ, RISK and [threshold guidance](../framework/evidence.md#choose-measures-and-decision-thresholds) cover baseline, target, window, breach response, residual risk and ownership. | Common conditions. |
| `templates/03_dataset_source_manifest_template.md` | DATA and [input evidence](../framework/evidence.md#reuse-evidence-at-each-decision) cover lineage, sensitivity, permissions, versions and separate training, evaluation and serving uses. | Common conditions. |
| `templates/04_data_readiness_checklist.md` | DATA, EVAL and [input evidence](../framework/evidence.md#reuse-evidence-at-each-decision) carry label ambiguity, quality, split and leakage checks and training–serving alignment. | Common conditions. |
| `templates/05_baseline_design_template.md` | ARCH, EXP and [comparison artifacts](../framework/evidence.md#reuse-evidence-at-each-decision) retain the comparator rationale, run specification, split, metrics and operating constraints. | Common conditions. |
| `templates/06_baseline_evaluation_report_template.md` | EXP, EVAL and the [evidence chain](../framework/evidence.md#build-the-evidence-chain) retain versioned results, slices, variation, operational limits and the resulting decision. | Common conditions. |
| `templates/07_advanced_solution_justification_template.md` | ARCH, EXP and [protected evaluation](../framework/verification-and-acceptance.md#protected-evaluation) retain alternatives, expected gains and costs, comparison design, stopping criteria and evidence limits. | Common conditions. |
| `templates/08_evaluation_report_template.md` | EVAL and [acceptance criteria](../framework/verification-and-acceptance.md#decision-criteria) cover workflow performance, adverse slices, cost, representative adversarial robustness, safety, uncertainty and acceptance. GEN, RAG and AUTH retain applicable trust-boundary checks. | Common conditions. Verify the amended coverage during re-review. |
| `templates/09_delivery_readiness_checklist.md` | REQ, EVAL and [release evidence](../framework/evidence.md#reuse-evidence-at-each-decision) connect accessibility and user communication to readiness, including material limits and recourse. REL, INT and RISK retain tested interfaces, ownership and reviewed artifact identity. | Common conditions. Verify the amended coverage during re-review. |
| `templates/10_deployment_readiness_checklist.md` | DEP, OPS and [deployment evidence](../framework/evidence.md#reuse-evidence-at-each-decision) retain target readiness, exposure, monitoring, recovery, approval and follow-up. | Common conditions. |
| `templates/11_monitoring_maintenance_plan.md` | OPS, CHANGE and [operational evidence](../framework/evidence.md#reuse-evidence-at-each-decision) cover health, drift, tested alert routing, model refresh or retraining triggers, revalidation, ownership and retirement. | Common conditions. Verify the amended coverage during re-review. |
| `templates/12_rollback_recovery_plan.md` | DEP, CHANGE and [recovery evidence](../framework/evidence.md#reuse-evidence-at-each-decision) retain detection and containment, prior versions and data, restore evidence, recovery objectives and follow-up. | Check recovery evidence in the existing-project trial. |
| `templates/13_ai_assisted_development_disclosure.md` | The [disclosure evidence route](../framework/evidence.md#reuse-evidence-at-each-decision) preserves material assistance, human verification, applicable safety and rights checks, limits and accountability. For this repository, the [pinned governing core](adoption.md#governing-baselines) supplies the disclosure rule in §10. | Common conditions. Keep any external disclosure requirement with its authority when retiring the form. |
| `case_studies/README.md` | The root guide no longer directs readers to the case studies. [Outcome and lessons guidance](../framework/evidence.md#report-outcomes-and-lessons) and the pinned directory preserve the useful reporting and maturity context. | Coordinate with the case study and format paths. |
| `case_studies/ecommerce_recommender_case_study.md` | The pinned example preserves the incomplete project status, placeholders and attribution. The current evidence guide supplies an expressly illustrative example. | Confirm no active adopter depends on the path. Preserve the pinned incomplete example and its attribution. |
| `VERSIONING.md` | [Framework versioning](../CONTRIBUTING.md#framework-versioning), [CHANGELOG.md](../CHANGELOG.md) and the [stable release record](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/releases/tag/v2.1.0) hold the current explanation and historical release context. The original release-line examples remain pinned. | Check external references to the old page and its `release-lines`, `breaking-changes` and `release-practice` fragments. |
| `SECURITY.md` | [Account security policy](https://github.com/chathuranga-sudusinghe/.github/blob/dev/SECURITY.md) provides the private route. [Project-specific reporting](../CONTRIBUTING.md#project-specific-reporting) carries the scope for reporting unsafe guidance and third-party routing. | **Retain.** Effective inherited display is unverified while this override is active. Verify project-specific scope and triage expectations, private reporting visibility and fallback. Repair direct links from README, CONTRIBUTING and AGENTS under approved scope before any removal. |
| `CODE_OF_CONDUCT.md` | [Account conduct policy](https://github.com/chathuranga-sudusinghe/.github/blob/dev/CODE_OF_CONDUCT.md) covers expected conduct and private escalation. The contribution guide identifies the applicable reporting routes. | **Retain.** Effective inherited display is unverified. Confirm that local moderation and confidentiality expectations are preserved and repair the contribution guide link if a removal is approved. |

### Retirement preflight

A read-only projection omitted the exact 27-path batch from the current inventory in memory. The projected 23 paths matched the retained structure below. All 373 distinct-per-file local Markdown links and fragments passed against that projection. No mutable repository link to a path in the batch was found in retained Markdown. The projected methodology and examples use descriptive filenames and contain no fixed v2.1.0 stage, step or rule counts. Historical counts and source links remain in this migration record.

The preflight checked the comments available for Issues #10, #13 and #15. It found no mutable links to the batch in those comments or in the repository documentation.

### Retirement outcome

The post-approval review included the repository records, Issue #10, #13 and #15 discussions, and the PR #14 discussion. These sources identified no named downstream adopter or mutable legacy link to contact or fix. This is a bounded check. It does not establish that all public clones, bookmarks or forks are free of such links. No external repository was modified.

- **Removed:** All eleven historical framework documents, both case-study files, and `VERSIONING.md`. The case study and its format were removed together. Each removed path was verified byte-for-byte against the Child A baseline before removal, with a corresponding file in the immutable v2.1.0 archive.
- **Retained:** All thirteen numbered templates. Their retirement depends on the [remaining evidence](#numbered-template-retirement-prerequisites). Existing records and optional examples can support the same decisions.
- **Retained outside the batch:** `SECURITY.md`, `CODE_OF_CONDUCT.md` and the existing licensing and citation records. Signed-in GitHub previews and any policy inheritance decisions remain separate.

If a reader arrives through a legacy branch link, direct them first to the [active methodology](../framework/README.md), then to the corresponding rule, gate, roadmap or template mapping above. For an old heading or exact released text, use the same path and fragment at the [immutable v2.1.0 tree](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/tree/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0). For the retired case study use the [pinned incomplete example](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/case_studies/ecommerce_recommender_case_study.md). For versioning use [current contribution guidance](../CONTRIBUTING.md#framework-versioning) or the [original versioning document](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/VERSIONING.md) with its original fragment.

### Numbered template retirement prerequisites

The [exact retirement inventory](#exact-retirement-candidates) maps each numbered path to its current destination. Before removing any of these paths, record independent human [adoption-trial results](adoption.md#independent-trial-brief) for the exact candidate with and without examples, including limitations. Confirm applicable coverage, known inbound routes and immutable historical destinations for the path being removed. Record human review and Owner acceptance of the evidence under the existing conditional authorization. Treat an unexercised path or use condition as unobserved when interpreting a trial. Use the linked crosswalk and review evidence to assess coverage that a task did not exercise.

| Numbered forms | Evidence still needed or to carry forward |
| --- | --- |
| 01 | Show that a new adopter can establish intended use, outcomes, assumptions and accountable decisions using existing records without an example. |
| 02–07, 10 | Apply the common conditions. Confirm that the individual destinations still cover thresholds and risk, data lineage and readiness, comparison and protected evaluation, and authorized deployment. |
| 08, 09, 11 | The documentation re-review found the earlier coverage gaps addressed. Carry forward the [source-to-requirement trace](knowledge-register.md#how-engineering-decisions-connect) for adversarial resilience, accessibility and user communication, and alert routing, model maintenance and revalidation. The common conditions still apply. |
| 12 | Show that an existing adopter using project records can identify the restorable baseline, evidence that supports restoration, and the conditions and authority for invoking it. |
| 13 | The pinned governing core §10 supplies this repository's disclosure obligation. Preserve any applicable external disclosure obligations under their own authority. The common conditions still apply. |

### Integrated coverage after retirement

| Domain | Coverage in the retained methodology |
| --- | --- |
| Predictive AI and ML, data engineering | [DATA](../framework/requirements.md#data), [EXP](../framework/requirements.md#exp) and [EVAL](../framework/requirements.md#eval) connect input rights, quality, lineage and protected splits to comparators, repeatability, error slices and intended-use decisions. |
| Generative and agentic AI | [GEN](../framework/requirements.md#gen), [RAG](../framework/requirements.md#rag) and [MODAL](../framework/requirements.md#modal) cover generation, retrieval and combined inputs. [AUTH](../framework/requirements.md#auth) and [PROTO](../framework/requirements.md#proto) cover permission at execution, protocol boundaries, audit and recovery. |
| Software, cloud and infrastructure | [ARCH](../framework/requirements.md#arch), [INT](../framework/requirements.md#int) and [DEP](../framework/requirements.md#dep) tie contracts, versioned infrastructure, capacity, permissions and isolation to an identified candidate and destination. [Design rationale](knowledge-register.md#how-engineering-decisions-connect) |
| DevOps and MLOps | [INT](../framework/requirements.md#int), [REL](../framework/requirements.md#rel), [DEP](../framework/requirements.md#dep) and [CHANGE](../framework/requirements.md#change) connect software, data, model or index, configuration and infrastructure revisions to promotion, exposure and revalidation. [Delivery and maintenance sources](references.md#delivery-and-maintenance-evidence) |
| Security, privacy, reliability and operations | [RISK](../framework/requirements.md#risk), [DEP](../framework/requirements.md#dep), [OPS](../framework/requirements.md#ops) and [CHANGE](../framework/requirements.md#change) cover access, privacy, secrets, logs, service limits, monitoring, response, recovery and retirement. |

The initial inspection mapped coverage at the level of framework obligations. Independent review found gaps in adversarial resilience, user-facing accessibility and communication, and operational refresh and alert routing. The Owner authorized targeted refinements and explicit data minimization in [Issue #15](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/issues/15). The [research trace](knowledge-register.md#how-engineering-decisions-connect) links each refinement to existing requirements. The amended candidate needs independent review and acceptance. Project-level configurations, tests and runbooks still depend on the adopter's environment and risk.

### Optional examples

Keep [project-adoption-record.md](../templates/project-adoption-record.md) as an optional consolidated decision record. Its resolution ledger exposes changes in active, requested and selected pins, and its history separates preparation, authorization, acceptance and activation. Review whether an adopter can omit it and still find the same evidence in existing records.

Keep [existing-project-audit.md](../templates/existing-project-audit.md) as an optional transition assessment where existing decisions or recovery points need review. Its distinct output is the impact on consumers and prior evidence, plus restoration and interim restrictions. The narrowed example links to the consolidated decision instead of repeating its resolution ledger and approval history. If independent users can capture the same transition assessment without a separate form, reconsider this example on that evidence.

Retain both for the forthcoming trials so each can be assessed on its own contribution. A single project record may cover both purposes. Consider consolidating the examples if observed use shows that an optional transition section or an existing change review preserves the same decisions and reduces repeat entry.

### Proposed retained structure for Child C

This is the proposed 23-file inventory after the remaining thirteen numbered templates meet their retirement conditions. The current candidate contains these paths and those thirteen retained templates. The two local policies remain in this inventory while inheritance and project-specific coverage are unverified. The file count describes the proposal.

| Retained paths | Distinct purpose |
| --- | --- |
| `README.md`, `CONTRIBUTING.md`, `CHANGELOG.md` | Entry point, contribution and compatibility guidance, and dated change history |
| `AGENTS.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md` | Project operating instructions, private technical reporting and conduct expectations |
| `CITATION.cff`, `LICENSE-CODE-MIT`, `LICENSE-DOCS-CC-BY-4.0`, `NOTICE` | Current citation, grants and notices. Child C reviews the proposed v3 transition. |
| `docs/adoption.md`, `docs/knowledge-register.md`, `docs/migration.md`, `docs/project-adoption.md`, `docs/references.md` | Repository decisions and verification, design rationale, migration crosswalk, adopter procedure and primary sources |
| `framework/README.md`, `framework/lifecycle.md`, `framework/requirements.md`, `framework/profiles.md`, `framework/verification-and-acceptance.md`, `framework/evidence.md` | Methodology navigation, work dependencies, obligations, applicability, decision criteria and ways to demonstrate them |
| `templates/project-adoption-record.md`, `templates/existing-project-audit.md` | Optional overall decision record and transition assessment, respectively |

After authorized retirement of both case study paths there is no active `case_studies/` directory. Keep the examples under `templates/` only while each has a useful purpose. Reconcile the actual retained material with this inventory before any Child C release decision.

### Child C rights, citation and attribution worklist

| Material to review | Current evidence and Child C action |
| --- | --- |
| `LICENSE-CODE-MIT`, `LICENSE-DOCS-CC-BY-4.0`, `NOTICE` | Preserve current grants, copyright statements and the suggested attribution. Determine which retained material can be offered under the proposed Apache-2.0 grant and what existing notices remain applicable. Plan the exact license and notice changes only after authority is established. |
| `README.md#licensing`, `README.md#attribution`, `CONTRIBUTING.md#licensing` | These describe the existing terms, contributions and the attribution wording. Update v3-facing statements together after a decision while preserving historical terms used to accept contributions. |
| `CITATION.cff` | The current file identifies the legacy title, author, v2.1 version, release date and CC BY identifier. Review the root and preferred citation fields separately under F02. Validate the schema and reconcile final title, version, date and license when the release record is approved. |
| The 11 legacy framework files, 13 numbered forms and two case-study files | All 26 carry explicit CC BY 4.0 and copyright headers. Keep the notices, original paths and v2.1.0 revision as provenance. Trace reused or adapted content into the v3 framework and evidence guide so retention or retirement of an active path does not obscure attribution. |
| v3 guidance, project records and optional examples | The absence of a per-file notice does not establish the rights to relicense. Check authorship, contribution terms, adaptations and any third-party material. Inspect the embedded resolver in `docs/project-adoption.md` separately under the applicable code terms. Keep source citations with the claims they support. |
| `CHANGELOG.md`, GitHub releases and the historical PR template | Preserve dated releases and their original grants. Reconcile final v3 release metadata and review actual contribution records against the terms at the time. The [former PR acknowledgement](#rights-and-retirement) is evidence to inspect. |

Use the [license and citation sources](references.md#publication-and-rights-checks) for the rights review. Licensing authority and release readiness remain Child C and Owner decisions. The existing licenses, notices, citation metadata and release metadata are unchanged by this inventory.

## Rights and retirement

The approved destination is one Apache-2.0 `LICENSE` and applicable `NOTICE` for eligible v3 material. The [existing notice](../NOTICE), [MIT terms](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/LICENSE-CODE-MIT), [CC BY notice](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/LICENSE-DOCS-CC-BY-4.0) and [historical disclosure](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/AI_USAGE.md) remain evidence of the previous distribution. The local history inspected shows one author name. That does not establish exclusive ownership, assignments, third-party permissions or patent authority.

For FINAL-03 in the [final review](adoption.md#final-foundation-review), Child C must account for the [former PR acknowledgement](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/56672b8cccaf19846619f2638a669b2cc59cc36f/.github/PULL_REQUEST_TEMPLATE.md#licensing). It named MIT and CC BY 4.0. The [shared PR template](https://github.com/chathuranga-sudusinghe/.github/blob/41ac62fe7359991391c0762fc62d3fc160713f85/.github/pull_request_template.md) invites licensing concerns without that acknowledgement. [Contribution terms](../CONTRIBUTING.md#licensing) remain in place. Check actual contribution records and applicable terms by revision. Neither template alone establishes consent to relicense.

Before a switch, inventory provenance and rights per retained contribution, adaptation and third-party asset. Confirm authority for the intended grants, retain required notices and change indications, and separate or exclude unresolved material. Review the [license sources](references.md#publication-and-rights-checks) and obtain an explicit bounded Owner decision on the new file, notice and two removals. Existing grants and release history survive. No license change is authorized by this record.

The historical [versioning guide](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/VERSIONING.md) remains at the release revision. Its active replacement is [framework versioning](../CONTRIBUTING.md#framework-versioning), with change history in [CHANGELOG.md](../CHANGELOG.md). The active `VERSIONING.md` file was removed under the Issue #15 authorization. Final public release records remain Child C work.

## Readiness test

Implement the catalogue against the approved knowledge inputs, then connect lifecycle, profiles, decisions, records and adoption guidance. Before retiring legacy material, reconcile every rule, gate, step, unique field and referenced fragment with the working destination. Verify both forward and reverse traceability, rendered navigation and history. Have an independent adopter exercise a new project and an existing migration. Capture failures and remaining risks before release review.
