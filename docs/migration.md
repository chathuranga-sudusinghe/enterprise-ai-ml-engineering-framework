# Migrating from v2.1.0 to v3.0.0

[Issue #10](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/issues/10) · [Historical tree](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/tree/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0) · [Design decisions](knowledge-register.md) · [Approval record](adoption.md#issue-10-documentation-recovery)

## Scope and status

Use this guide to assess v3.0.0 against your current version, evidence and approvals. The changes below and the [legacy crosswalk](#legacy-disposition) help identify which decisions need new evidence. See the [v3.0.0 release page](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/releases/tag/v3.0.0) when published and the [release preparation record](adoption.md#release-acceptance-and-publication) for the planned publication and verification.

The v3 design carries forward problem definition, simple comparators, early authorized data inspection, evidence-based decisions, operational readiness and recovery. It brings architectural trade-offs into discovery and revisits them throughout delivery. Where relevant, assess representative, streamed or restricted inputs and document their limits. Distinguish proposed behavior, implementation, local checks, measured outcomes and production validation.

## What changes for adopters

- Choose applicable requirements and depth from [capabilities and risk](../framework/profiles.md), replacing project-size labels. Existing traceable evidence can support decisions.
- Protect final evaluation from tuning or selective reuse. Record exposure and follow the [protected evaluation procedure](../framework/verification-and-acceptance.md#protected-evaluation) when independence changes.
- Distinguish [release, authorized deployment and operational acceptance](../framework/verification-and-acceptance.md#decision-criteria). Controlled validation deployments require separate authorization and limited exposure. Verify the exact candidate before operational use.
- Enforce [action authority](../framework/requirements.md#auth) at execution boundaries outside the model when it can cause side effects. Trace safeguards and acceptance to the applicable criteria.
- Apply [accessibility and user communication](../framework/requirements.md#req), including recourse, to relevant workflows. Verify [data minimization](../framework/requirements.md#data) where personal data is processed and [adversarial resilience](../framework/requirements.md#eval) where exposure is material.
- Test applicable [alert routes](../framework/requirements.md#ops) and define criteria for refresh or retraining. [Revalidate affected decisions](../framework/requirements.md#change) and obtain applicable acceptance before promoting the changed candidate.

Use the [legacy mappings](#legacy-disposition) for individual obligations and original wording. The [adoption guide](project-adoption.md) explains how to record the proposed transition and the evidence that can carry forward.

## Delivery responsibilities

The Owner selected Issue #10 as the umbrella through integrated acceptance and publication. [PR #12](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/pull/12) integrated the foundation at `9d53badfd2d74025c981cb83d858ef69af4c0c55`. Child A [#13](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/issues/13) closed as completed after [PR #14](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/pull/14) integrated the methodology at `182644bbe04281ea890e716b559e51d0c124da57`. Child B [#15](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/issues/15) closed as completed after [PR #16](adoption.md#pr-16-review-and-integration) and [PR #17](adoption.md#pr-17-review-and-integration). [Issue #18](adoption.md#issue-18-release-readiness) covers final integration and release readiness.

| Workstream and dependency | Scope and exit evidence |
| --- | --- |
| Foundation · integrated via PR #12 | Preserve the research, ecosystem, review history and approved GitHub template removals. Correct the resolver, reconcile this inventory, verify the candidate and record outstanding restrictions. |
| A · Research-driven system engineering, after foundation integration | Derive technical requirements, iterative decisions, applicability and verification methods from the knowledge register. Connect architecture, software, AI, infrastructure and operations. Trace consequential claims to sources, criteria and decision evidence. Resolve F01, F05 and F07 without assuming stage or rule counts. |
| B · Adaptive evidence and modernization, after A | Explain how existing artifacts satisfy A’s criteria. The original trials for new and existing adoption are now optional under the [Owner decision](adoption.md#owner-decision-on-adoption-and-retirement). Verify legacy coverage, links and history before retiring superseded files. Complete navigation, versioning consolidation and applicable inheritance checks. Reconcile the F04 placeholder under the [foundation disposition](adoption.md#github-community-templates). Address F06, F08 and F09. |
| C · [Issue #18](adoption.md#issue-18-release-readiness), rights, citation and release readiness after B’s material inventory | Rights investigation can start earlier. Verify provenance, licensing authority, notices, attribution and citation syntax (F02). Reconcile release metadata and migration impact. Record unresolved blockers before integrated acceptance. Publication remains Owner-operated. |

## Target inventory

This table records the modernization plan. See the [retirement outcome](#retirement-outcome) and [retained files](#retained-files) for the result.

| Disposition | Files and responsibility |
| --- | --- |
| Update navigation and release guidance | `README.md` introduces adoption and routes readers. `CONTRIBUTING.md` holds project-specific guidance and compatibility rules. `CHANGELOG.md` preserves dated changes and migration impact. |
| Retain local authority and evidence | `AGENTS.md` is the local AI-use declaration. `docs/adoption.md` holds this repository’s decisions. `docs/project-adoption.md` guides adopters. `docs/references.md` identifies evidence, `docs/knowledge-register.md` interprets it and `docs/migration.md` preserves transition mappings. |
| Develop technical guidance | `framework/README.md` routes readers within the methodology. `framework/lifecycle.md` connects work and feedback. `framework/requirements.md` owns obligations. `framework/profiles.md` explains applicability. `framework/verification-and-acceptance.md` defines decision criteria. `framework/evidence.md` explains how to demonstrate them using existing artifacts. Avoid repeating catalogue text. |
| Inherit common GitHub prompts | Owner-authorized local removals of `.github/ISSUE_TEMPLATE/bug_report.md`, `.github/ISSUE_TEMPLATE/documentation_improvement.md`, `.github/ISSUE_TEMPLATE/feature_request.md` and `.github/PULL_REQUEST_TEMPLATE.md` remain in the candidate. Verify destination behavior after publication. |
| Assess remaining local overrides | Prefer central `SECURITY.md` and `CODE_OF_CONDUCT.md` where compatible. Preserve necessary local guidance and repair direct links, including agent instructions, before separately authorized removal. Confirm private reporting and escalation routes. |
| Retire active project association in B | Retire [case_studies/README.md](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/case_studies/README.md) and the [incomplete recommender example](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/case_studies/ecommerce_recommender_case_study.md). Cancel both proposed relocations. Keep historical status and attribution at the release revision. |
| Consolidate and verify | Retire `VERSIONING.md` after consolidation. Correct `CITATION.cff` against the schema. Transition to one `LICENSE` and applicable `NOTICE` only under [rights and retirement](#rights-and-retirement). Keep historical `AI_USAGE.md` and the empty `docs/images/.gitkeep` retired. |

The [methodology](../framework/README.md) defines the engineering decisions, and the [evidence guide](../framework/evidence.md) shows how existing records can support them. The [licensing record](#rights-and-retirement) explains the Issue #18 transition and preserves historical rights.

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

The two optional examples help with different adoption decisions. Existing project records can replace either or both. The numbered forms are archived v2.1.0 material. Apply v3 applicability and protected evaluation when reviewing v3. Legacy size labels and a fixed evaluation dataset alone cannot demonstrate those decisions.

## Legacy disposition

The Owner superseded the case-study relocations and authorized the retirement batches under Issue #15 subject to their evidence conditions. The eleven framework paths below and the thirteen numbered templates were removed from the active tree. Commit-pinned links preserve the historical fields, examples, decisions and attribution.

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

| Retired v2.1.0 form | Decision family and possible evidence source | Evidence to retain |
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
| F02 · Root `type: generic` in `CITATION.cff` violates the [schema](references.md#publication-and-rights-checks) | The candidate identifies v3.0.0 with a nested manual citation. Add the quoted confirmed release date and verify the GitHub citation display before publication. The original v2.1.0 citation remains at its release commit. |
| F03 · README named the v3.0.1 candidate | The [README](../README.md#engineering-and-governance) directs readers to the [adoption record](adoption.md#governing-baselines), which distinguishes bootstrap acceptance, v3.2.0 migration and engineering release status. |
| F04 · SECURITY names a placeholder route | The candidate replaces the placeholder in [SECURITY.md](../SECURITY.md) and clarifies private conduct reporting and escalation in [CODE_OF_CONDUCT.md](../CODE_OF_CONDUCT.md). The published account fallback and escalation instructions were rechecked. Destination private-report availability and mailbox delivery remain unverified. [Reporting evidence](references.md#private-reporting-route) |
| F05 · Gate 2 covers success and risk while stage 2 is data | The Child A lifecycle separates success and risk from input readiness. The [F05 walkthrough](../framework/verification-and-acceptance.md#f05-decisions-after-combining-or-skipping-activities) exercises combined work, a justified omission and a return path after rights change. |
| F06 · The recommender example has no completed results | Removed both active case-study files after checking known inbound references and preserving the v2.1.0 archive and attribution. No active adopter dependency was identified in the sources inspected. The archive records the example as incomplete. |
| F07 · Fixed evaluation data lacks a clear access and reuse decision | Child A defines [protected evaluation](../framework/verification-and-acceptance.md#protected-evaluation). The [F07 walkthrough](../framework/verification-and-acceptance.md#f07-reuse-of-a-protected-result) records how exposure during selection changes the claim and its confirmation requirement. |
| F08 · CHANGELOG uses the former repository name | Corrected the canonical comparison and release targets in [CHANGELOG.md](../CHANGELOG.md). The comparison resolved from v2.1.0 to `dev`, and the canonical release page returned HTTP 200. The dated release entries are preserved. [Navigation evidence](references.md#child-b-navigation-checks) |
| F09 · PR form has generic validation prompts | The foundation removed the local override. The shared template asks for verification and limitations. The PR #16 reviewer reported passing signed-in destination checks. Itemized chooser and PR prefill observations are unrecorded. [Destination evidence](references.md#child-b-navigation-checks) |

Child A's written decision paths were independently reviewed, accepted and integrated in PR #14. The walkthroughs establish documentation evidence. Child B uses those paths when verifying coverage before retirement.

### Child B coverage and retirement checks

The file, rule, gate, roadmap and template tables above identify the historical paths and the working destinations. Both authorized removal batches are recorded under [Retirement outcome](#retirement-outcome).

| Material | Coverage observed in the candidate | Before retirement |
| --- | --- | --- |
| Eleven framework documents in [Legacy disposition](#legacy-disposition) | The methodology and lifecycle cover discovery through retirement. The catalogue, profiles and acceptance criteria carry the [rule](#rule-crosswalk), [gate](#gate-crosswalk) and [roadmap](#roadmap-continuity) mappings. The evidence guide covers [evidence and exceptions](../framework/evidence.md#handle-failures-and-limits), [metrics](../framework/evidence.md#choose-measures-and-decision-thresholds), ownership and escalation, and [case-study reporting](../framework/evidence.md#report-outcomes-and-lessons). | Removed after confirming replacement coverage and checking known inbound paths and fragments. The case study index retired in the same batch as the case study format. |
| Thirteen forms in the [template crosswalk](#template-crosswalk) | The existing-artifact guide routes purpose, risks, data, comparison, evaluation, release, deployment, operations and restoration to reviewable records. Disclosure remains with its applicable authority. | Numbered forms retired after checking coverage, the original blobs and known inbound references. Practical usability remains unmeasured. |
| `VERSIONING.md` | [Framework versioning](../CONTRIBUTING.md#framework-versioning) distinguishes corrections, compatible extensions and changes requiring migration. [CHANGELOG.md](../CHANGELOG.md) records development changes and preserves the dated v2.1.0 entry. The README now points to the consolidated guidance. | Removed. The original headings and release-line examples remain at the pinned historical destination. |
| `case_studies/README.md` and `case_studies/ecommerce_recommender_case_study.md` | The active README routes readers to the methodology. The [historical directory](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/tree/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/case_studies) preserves the incomplete example and attribution. | Both files removed. No known external adopter link was identified. |

The initial local inbound scan covered tracked Markdown and the citation record. It found the then-active README dependencies on legacy guidance, `VERSIONING.md` and the case study directory. The updated README routes those readers to the methodology, contribution guidance and migration inventory. Historical references in this inventory remain pinned.

### Exact retirement candidates

The Owner authorized the 27 paths below from `framework/01_framework_overview.md` through `VERSIONING.md`, inclusive, against candidate SHA-256 `896fe30ad45d789bde14c8df97cc3d57e24f5698388f0138a3afef35d380a54f`. `SECURITY.md` and `CODE_OF_CONDUCT.md` are outside that batch and remain in the repository. The [file](#legacy-disposition), [rule](#rule-crosswalk), [gate](#gate-crosswalk), [roadmap](#roadmap-continuity) and [template](#template-crosswalk) crosswalks preserve the source paths and technical mappings. The commit-pinned v2.1.0 revision preserves the original notices and attribution.

The table preserves the original conditions for the 27 authorized paths. The later [Owner decision](adoption.md#owner-decision-on-adoption-and-retirement) supersedes the trial dependency for the numbered forms. See the [retirement outcome](#retirement-outcome) for the disposition of both batches. The last two rows record current restrictions for the retained local policies.

| Relative path | Replacement and coverage checked | Historical retirement condition or retained-policy restriction |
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

- **Removed:** All eleven historical framework documents, both case-study files, and `VERSIONING.md`. The case study and its format were removed together. Each removed path was verified byte-for-byte against the Child A baseline before removal, with a corresponding file in the commit-pinned v2.1.0 archive.
- **Removed in the follow-up:** All thirteen numbered templates under the [Owner decision](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/issues/15#issuecomment-7643979219). Each file matched its commit-pinned v2.1.0 copy byte-for-byte, including its original copyright and license notice. The [template crosswalk](#template-crosswalk) preserves the individual paths and evidence mappings.
- **Retained at the time of the batch:** `SECURITY.md`, `CODE_OF_CONDUCT.md` and the then-current licensing and citation records. See the later [rights disposition](#rights-and-retirement) and [conduct decision](adoption.md#code-of-conduct-inheritance-review).

If a reader arrives through a legacy branch link, direct them first to the [active methodology](../framework/README.md), then to the corresponding rule, gate, roadmap or template mapping above. For an old heading or exact released text, use the same path and fragment at the [commit-pinned v2.1.0 tree](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/tree/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0). For the retired case study use the [pinned incomplete example](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/case_studies/ecommerce_recommender_case_study.md). For versioning use [current contribution guidance](../CONTRIBUTING.md#framework-versioning) or the [original versioning document](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/VERSIONING.md) with its original fragment.

### Numbered template retirement prerequisites

The [current Owner decision](adoption.md#owner-decision-on-adoption-and-retirement) supersedes the earlier mandatory trial condition. The follow-up confirmed each numbered path's replacement in the [exact retirement inventory](#exact-retirement-candidates) and its original at the pinned v2.1.0 revision. Repository Markdown and the available Issue #10, #13 and #15 and PR #14 and #16 discussions showed no mutable inbound link to a numbered form and identified no named adopter requiring a redirect. This check is bounded to those sources. For later reports of old links, use the commit-pinned destination or the corresponding v3 evidence mapping.

| Numbered forms | Replacement evidence carried forward |
| --- | --- |
| 01 | Requirements and the evidence guide carry intended use, outcomes, assumptions and accountable decisions. |
| 02–07, 10 | Individual mappings cover thresholds and risk, data lineage and readiness, comparison and protected evaluation, and authorized deployment. |
| 08, 09, 11 | The approved technical re-review and [source-to-requirement trace](knowledge-register.md#how-engineering-decisions-connect) cover adversarial resilience, accessibility and user communication, alert routing, model maintenance and revalidation. |
| 12 | Deployment and change guidance cover the restorable baseline, restore evidence, trigger and authority. |
| 13 | The pinned governing core §10 supplies this repository's disclosure obligation. Preserve adopter-specific obligations under their own authority. |

### Integrated coverage after retirement

| Domain | Coverage in the retained methodology |
| --- | --- |
| Predictive AI and ML, data engineering | [DATA](../framework/requirements.md#data), [EXP](../framework/requirements.md#exp) and [EVAL](../framework/requirements.md#eval) connect input rights, quality, lineage and protected splits to comparators, repeatability, error slices and intended-use decisions. |
| Generative and agentic AI | [GEN](../framework/requirements.md#gen), [RAG](../framework/requirements.md#rag) and [MODAL](../framework/requirements.md#modal) cover generation, retrieval and combined inputs. [AUTH](../framework/requirements.md#auth) and [PROTO](../framework/requirements.md#proto) cover permission at execution, protocol boundaries, audit and recovery. |
| Software, cloud and infrastructure | [ARCH](../framework/requirements.md#arch), [INT](../framework/requirements.md#int) and [DEP](../framework/requirements.md#dep) tie contracts, versioned infrastructure, capacity, permissions and isolation to an identified candidate and destination. [Design rationale](knowledge-register.md#how-engineering-decisions-connect) |
| DevOps and MLOps | [INT](../framework/requirements.md#int), [REL](../framework/requirements.md#rel), [DEP](../framework/requirements.md#dep) and [CHANGE](../framework/requirements.md#change) connect software, data, model or index, configuration and infrastructure revisions to promotion, exposure and revalidation. [Delivery and maintenance sources](references.md#delivery-and-maintenance-evidence) |
| Security, privacy, reliability and operations | [RISK](../framework/requirements.md#risk), [DEP](../framework/requirements.md#dep), [OPS](../framework/requirements.md#ops) and [CHANGE](../framework/requirements.md#change) cover access, privacy, secrets, logs, service limits, monitoring, response, recovery and retirement. |

The initial inspection mapped coverage at the level of framework obligations. Independent review found gaps in adversarial resilience, user-facing accessibility and communication, and operational refresh and alert routing. The Owner authorized targeted refinements and explicit data minimization in [Issue #15](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/issues/15). The [research trace](knowledge-register.md#how-engineering-decisions-connect) links each refinement to existing requirements. [PR #16](adoption.md#pr-16-review-and-integration) integrated the independently approved refinements. Project-level configurations, tests and runbooks depend on the adopter's environment and risk.

### Optional examples

Keep [project-adoption-record.md](../templates/project-adoption-record.md) as an optional consolidated decision record. Its resolution ledger exposes changes in active, requested and selected pins, and its history separates preparation, authorization, acceptance and activation. Review whether an adopter can omit it and still find the same evidence in existing records.

Keep [existing-project-audit.md](../templates/existing-project-audit.md) as an optional transition assessment where existing decisions or recovery points need review. Its distinct output is the impact on consumers and prior evidence, plus restoration and interim restrictions. The narrowed example links to the consolidated decision instead of repeating its resolution ledger and approval history. If independent users can capture the same transition assessment without a separate form, reconsider this example on that evidence.

Retain both because the adoption decision stands on its own for new projects, while the audit serves migrations that need a separate evidence-validity and recovery assessment. The adoption record links to that assessment. A single existing project record can serve both purposes. Practical use can reveal whether a combined example would reduce repeat entry without losing either decision.

<a name="proposed-retained-structure-for-child-c"></a>

### Retained files

The local security and conduct policies explain how to report concerns and how this project handles them.

| Retained paths | Distinct purpose |
| --- | --- |
| `README.md`, `CONTRIBUTING.md`, `CHANGELOG.md` | Entry point, contribution and compatibility guidance, and dated change history |
| `AGENTS.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md` | Project operating instructions, private technical reporting and conduct expectations |
| `CITATION.cff`, `LICENSE`, `NOTICE` | Candidate citation, project grant and notices. The v2.1.0 archive retains the earlier license and citation files. |
| `docs/adoption.md`, `docs/knowledge-register.md`, `docs/migration.md`, `docs/project-adoption.md`, `docs/references.md` | Repository decisions and verification, design rationale, migration crosswalk, adopter procedure and primary sources |
| `framework/README.md`, `framework/lifecycle.md`, `framework/requirements.md`, `framework/profiles.md`, `framework/verification-and-acceptance.md`, `framework/evidence.md` | Methodology navigation, work dependencies, obligations, applicability, decision criteria and ways to demonstrate them |
| `templates/project-adoption-record.md`, `templates/existing-project-audit.md` | Optional overall decision record and transition assessment, respectively |

The historical case study remains at its pinned destination. The examples under `templates/` are optional and serve distinct adoption decisions.

<a name="child-c-rights-citation-and-attribution-worklist"></a>

### Provenance and attribution

| Material and provenance | Evidence and disposition |
| --- | --- |
| Legacy-derived content and diagrams in `README.md`, `framework/`, `docs/migration.md`, `docs/knowledge-register.md` and `templates/` | The [crosswalk](#legacy-disposition) identifies source material. The eleven historical framework files, thirteen numbered forms and two case-study files carried CC BY 4.0 and copyright notices. The Owner confirmed authority over carried-forward project text, examples and diagrams. Keep the archived grants, attribution and change history. |
| v3 prose and examples, including `docs/project-adoption.md`, `docs/references.md` and the methodology and examples above | Inspected commit history records one author name. The Owner confirmed ownership and applicable licensing authority over original v3 material. The registers cite sources and identify framework adaptations. Preserve the citations and any applicable third-party terms. |
| Python resolver embedded in `docs/project-adoption.md` | The code block matches the Issue #18 baseline byte-for-byte. The Owner specifically confirmed applicable rights over the resolver under the copyright and patent grant. |
| Policies and repository prose in `AGENTS.md`, `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md` and `docs/adoption.md` | The files describe local instructions and link to upstream policy. A comparison of retained Markdown against ten pinned central and agent policy files found no contiguous 24-word matches after normalizing case and punctuation and excluding URLs. This check covers those policy files and cannot establish ownership of other material. |
| `CHANGELOG.md`, `CITATION.cff`, `NOTICE`, the two legacy license files, and GitHub release metadata | Before removal, both active license files matched the v2.1.0 blobs. The historical release remains published at the recorded tag target. The candidate CFF identifies v3.0.0 under Apache-2.0. The original citation and earlier rights remain at the v2.1.0 commit. |

The inspected merged PRs #1–#6, #11, #12, #14, #16 and #17 were opened by the same maintainer account. Their authorship and the Git history corroborate project provenance. Confirm any material sourced through reviews, patches, other accounts or off-platform contributions, and obtain the relevant permission or retain the source terms. Keep sensitive supporting agreements in the Owner's private record. Use the [license and citation sources](references.md#publication-and-rights-checks) for the disposition.

## Rights and retirement

On 12 December 2026, Chathuranga Sudusinghe confirmed ownership and applicable licensing authority over the original project material, including carried-forward v2.1.0 content, v3.0.0 documentation, diagrams, examples and the embedded Python resolver. The Owner reported no known employment, assignment, contributor or third-party restriction on relicensing that material and authorized the Apache License 2.0 copyright and applicable patent grants within his authority. The provenance checks above found no conflicting evidence in the inspected material. This disposition covers Owner-controlled material. Preserve any applicable third-party terms, notices and citations.

For FINAL-03 in the [final foundation review](adoption.md#final-foundation-review), the [former PR acknowledgement](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/56672b8cccaf19846619f2638a669b2cc59cc36f/.github/PULL_REQUEST_TEMPLATE.md#licensing) named MIT and CC BY 4.0. The [shared PR template](https://github.com/chathuranga-sudusinghe/.github/blob/41ac62fe7359991391c0762fc62d3fc160713f85/.github/pull_request_template.md) invites licensing concerns. Both describe contribution context. The Owner's separate confirmation supplies the authority for the new grant. The updated [contribution terms](../CONTRIBUTING.md#licensing) apply to this edition.

- [`LICENSE`](../LICENSE) is the unmodified [Apache Software Foundation text](https://www.apache.org/licenses/LICENSE-2.0.txt). The Owner explicitly authorized adding it and removing `LICENSE-CODE-MIT` and `LICENSE-DOCS-CC-BY-4.0` from the active candidate. The original [MIT terms](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/LICENSE-CODE-MIT) and [CC BY notice](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/LICENSE-DOCS-CC-BY-4.0) remain available at the published commit. Existing grants continue under their original terms.
- [`NOTICE`](../NOTICE) names Chathuranga Sudusinghe as copyright holder, uses 2026 as supported by the v2 notice and the 2026 development history, and preserves the historical credit and record of adaptation. The [v2.1.0 notice](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/NOTICE) contains the original attribution and rights summary.
- [`CITATION.cff`](../CITATION.cff) identifies the v3.0.0 edition and its tag-versioned manual under Apache-2.0. Reconfirm the planned citation date before publication and verify the versioned links after tagging. Cite the exact revision when using development material. The [historical citation](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/CITATION.cff) remains at the published v2.1.0 commit.

The historical [versioning guide](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/VERSIONING.md) remains at the release revision. Its active replacement is [framework versioning](../CONTRIBUTING.md#framework-versioning), with change history in [CHANGELOG.md](../CHANGELOG.md). The active `VERSIONING.md` file was removed under the Issue #15 authorization. See [Issue #18](adoption.md#issue-18-release-readiness) for the v3.0.0 release record.

## Readiness test

Use the [crosswalks](#legacy-disposition) to trace applicable obligations and evidence both ways between the previous release and the current guidance. Check rendered navigation and source history. Use the documented walkthroughs and engineering coverage for this release assessment. Under the [Owner decision](adoption.md#owner-decision-on-adoption-and-retirement), practical adoption validation remains deferred to future use. Follow the [release acceptance procedure](adoption.md#release-acceptance-and-publication) for final approval.
