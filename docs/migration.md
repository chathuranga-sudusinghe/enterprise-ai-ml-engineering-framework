# Migration from v2.1.0 to the proposed v3.0.0

[Issue #10](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/issues/10) · [Historical tree](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/tree/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0) · [Design decisions](knowledge-register.md) · [Approval record](adoption.md#issue-10-documentation-recovery)

## Scope and status

The Owner approved the architecture and implementation inventory following the audit. This record uses the later approved file names over earlier design sketches. On 11 December 2026 the Owner superseded the proposed versioning pointer and specified a conditional licensing destination. The inventories below describe migration intent. The recovery batch documented research and scope. The subsequent ecosystem change adds [project adoption guidance](project-adoption.md) and selects [shared GitHub templates](adoption.md#github-community-templates). The [unified procedure](project-adoption.md) now prepares one candidate from the applicable sources. Compare it to accepted pins before migration. A mapped destination is not proof of implemented coverage.

Preserve problem-first engineering, credible simple comparators, early authorized data inspection, evidence-backed decisions, operational readiness and recovery. Replace size labels as the primary tailoring mechanism with capabilities, exposure, uncertainty and impact. Move architectural trade-offs into discovery and revisit them across delivery. Allow representative, streamed or restricted inputs with explicit limitations. Separate proposed behavior, implementation, local checks, measured outcomes and production validation.

## Delivery responsibilities

The Owner selected Issue #10 as the umbrella. Keep it open through integrated acceptance and the approved v3.0.0 release. [PR #12](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/pull/12) integrated the foundation at `9d53badfd2d74025c981cb83d858ef69af4c0c55`. [Issue #13](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/issues/13) tracks Child A. The Owner assigns issues and short-lived branches from the accepted integration baseline for reviewed squash PRs to `dev`. Use non-closing references to #10. Reserve `main` for the approved release process.

| Workstream and dependency | Scope and exit evidence |
| --- | --- |
| Foundation · integrated via PR #12 | Preserve the research, ecosystem, review history and approved GitHub template removals. Correct the resolver, reconcile this inventory, verify the candidate and record outstanding restrictions. |
| A · Research-driven system engineering, after foundation integration | Derive technical requirements, iterative decisions, applicability and verification methods from the knowledge register. Connect architecture, software, AI, infrastructure and operations. Trace consequential claims to sources, criteria and decision evidence. Resolve F01, F05 and F07 without assuming stage or rule counts. |
| B · Adaptive evidence and modernization, after A | Explain how existing artifacts satisfy A’s criteria. Trial new and existing adoption with and without examples. Verify legacy coverage, links and history before retiring superseded files. Complete navigation, versioning consolidation and applicable inheritance checks. Reconcile the F04 placeholder under the [foundation disposition](adoption.md#github-community-templates). Address F06, F08 and F09. |
| C · Rights, citation and release readiness, after B’s material inventory | Rights investigation can start earlier. Verify provenance, licensing authority, notices, attribution and citation syntax (F02). Reconcile release metadata and migration impact. Record unresolved blockers before integrated acceptance. Publication remains Owner-operated. |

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

The [Child A methodology](../framework/README.md) contains the lifecycle, catalogue, profiles and decision criteria. Detailed evidence guidance in `framework/evidence.md` remains assigned to Child B. Legacy files, historical references and the existing licensing remain in place.

### Optional engineering examples

Use the [evidence principle](knowledge-register.md#evidence-without-a-prescribed-format) to judge usefulness. No template inventory or repository file count is an acceptance criterion.

| Previously proposed under `templates/` | Disposition and reason |
| --- | --- |
| [project-adoption-record.md](../templates/project-adoption-record.md) | Keep as an optional illustration of how to distinguish requested, active and discovered pins across authorities. |
| [existing-project-audit.md](../templates/existing-project-audit.md) | Keep as an optional change assessment. It tests prior evidence, impact and restoration without repeating the resolution ledger. Combine with local change review where possible. |
| `README.md` | Omit a separate index while the adoption guide can route directly to the examples. |
| `requirements-and-traceability.md`, `architecture-and-decisions.md` | Use existing requirements, architecture views and decision records. Demonstrate a linked decision in the guidance. |
| `data-readiness-and-lineage.md`, `experiment-and-baseline.md`, `evaluation-plan-and-report.md` | Prefer identified source manifests, experiment records and evaluation results to copying measurements into extra forms. |
| `acceptance-decision.md`, `operations-and-retirement-plan.md` | Show how approval records, service evidence, recovery exercises and decommissioning records support separate decisions. |

Child B should retain an example only where it helps an adopter make or verify a decision. Revisit overlap during the usability exercises. Engineering examples never replace the centralized GitHub forms.

## Legacy disposition

The Owner superseded the case-study relocations. Confirm exact removal authority for those paths before deletion. The prior authorization for the following eleven framework documents and thirteen templates remains conditional on coverage, history and reference checks. They are still present. Links identify the immutable source. Preserve unique fields, assumptions, examples, exceptions, decisions and attribution. Check current inbound paths and fragments, including known adopter links, before any removal. Escalate an unresolved live dependency. Leave historical tracker records intact.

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
| F04 · SECURITY names a placeholder route | Open in Child B. The [verified private fallback](references.md#private-reporting-route) clears the foundation dependency. Reconcile local security and conduct guidance and confirm the project route before closure. |
| F05 · Gate 2 covers success and risk while stage 2 is data | The Child A lifecycle separates success and risk from input readiness. The [F05 walkthrough](../framework/verification-and-acceptance.md#f05-decisions-after-combining-or-skipping-activities) exercises combined work, a justified omission and a return path after rights change. |
| F06 · The recommender example has no completed results | Remove the active association. Preserve the incomplete status at the historical revision and verify inbound references before retirement in B. |
| F07 · Fixed evaluation data lacks a clear access and reuse decision | Child A defines [protected evaluation](../framework/verification-and-acceptance.md#protected-evaluation). The [F07 walkthrough](../framework/verification-and-acceptance.md#f07-reuse-of-a-protected-result) records how exposure during selection changes the claim and its confirmation requirement. |
| F08 · CHANGELOG uses the former repository name | Verify canonical comparison and release targets, then repair destinations while retaining historical entries. Redirect behavior remains unverified. |
| F09 · PR form has generic validation prompts | Removed the local override in favor of the [shared PR template](references.md#github-template-inheritance). Confirm actual prefill after publication. |

The Child A walkthroughs assess the written decision paths. Independent human review and Owner acceptance are pending. They establish no runtime result, and Child B still verifies legacy coverage and references before retirement.

## Rights and retirement

The approved destination is one Apache-2.0 `LICENSE` and applicable `NOTICE` for eligible v3 material. The [existing notice](../NOTICE), [MIT terms](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/LICENSE-CODE-MIT), [CC BY notice](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/LICENSE-DOCS-CC-BY-4.0) and [historical disclosure](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/AI_USAGE.md) remain evidence of the previous distribution. The local history inspected shows one author name. That does not establish exclusive ownership, assignments, third-party permissions or patent authority.

For FINAL-03 in the [final review](adoption.md#final-foundation-review), Child C must account for the [former PR acknowledgement](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/56672b8cccaf19846619f2638a669b2cc59cc36f/.github/PULL_REQUEST_TEMPLATE.md#licensing). It named MIT and CC BY 4.0. The [shared PR template](https://github.com/chathuranga-sudusinghe/.github/blob/41ac62fe7359991391c0762fc62d3fc160713f85/.github/pull_request_template.md) invites licensing concerns without that acknowledgement. [Contribution terms](../CONTRIBUTING.md#licensing) remain in place. Check actual contribution records and applicable terms by revision. Neither template alone establishes consent to relicense.

Before a switch, inventory provenance and rights per retained contribution, adaptation and third-party asset. Confirm authority for the intended grants, retain required notices and change indications, and separate or exclude unresolved material. Review the [license sources](references.md#publication-and-rights-checks) and obtain an explicit bounded Owner decision on the new file, notice and two removals. Existing grants and release history survive. No license change is authorized by this record.

Move the [versioning guidance](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/VERSIONING.md) to CONTRIBUTING and release records. Preserve the distinction between corrections, compatible extensions and changes requiring migration, including changes to obligations, applicability and evidence. Preserve release dates, notes, attribution and migration impact in CHANGELOG and release documentation. Inventory references to the old page and its headings, including the README. The final structure omits the forwarding page. Obtain exact deletion authority before removing it.

## Readiness test

Implement the catalogue against the approved knowledge inputs, then connect lifecycle, profiles, decisions, records and adoption guidance. Before retiring legacy material, reconcile every rule, gate, step, unique field and referenced fragment with the working destination. Verify both forward and reverse traceability, rendered navigation and history. Have an independent adopter exercise a new project and an existing migration. Capture failures and remaining risks before release review.
