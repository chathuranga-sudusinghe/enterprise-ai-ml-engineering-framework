> License: CC BY 4.0  
> © 2026 Chathuranga Sudusinghe  
> If adapted or reused, please provide attribution and indicate changes made.

# Thirty Engineering Rules

The rules are practical quality gates for reviewing evidence before a project moves forward. Apply them in proportion to project size, impact, and risk.

Problem → Data → Baseline → Advanced AI → Evaluation → Delivery → Production → Maintenance

## Problem

### Rule 1 — Business and Research Problem Rule

**Purpose:**
Ensure the project addresses a defined business or research need rather than starting with a preferred technology.

**Evidence expected:**

* A clear problem statement and intended users or beneficiaries
* The current process, decision, or research gap
* An accountable problem owner and relevant stakeholders

**Gate question:**
Go/No-Go: Is the problem sufficiently clear, valuable, and owned to justify further work?

### Rule 2 — Project Scope Rule: Mini vs Flagship

**Purpose:**
Set an evidence and delivery scope that matches the project's goals, impact, and available resources.

**Evidence expected:**

* A Mini or Flagship classification with rationale
* Defined scope, non-goals, assumptions, and boundaries
* Planned deliverables, review depth, and resource limits

**Gate question:**
Go/No-Go: Is the selected project scope realistic and appropriate for its intended use and risk?

### Rule 3 — Success Metrics, Risks, and Constraints Rule

**Purpose:**
Define how success will be judged and which risks or constraints can prevent acceptable delivery.

**Evidence expected:**

* Primary outcome metrics, guardrails, and draft thresholds
* A risk register covering technical, user, and operational risks
* Documented legal, privacy, cost, time, and platform constraints

**Gate question:**
Go/No-Go: Are success, unacceptable outcomes, and binding constraints measurable enough to guide decisions?

## Data

### Rule 4 — Data Requirements and Real-Data-First Engineering Rule

**Purpose:**
Translate the problem into explicit data needs and use real or representative data as early as practical.

**Evidence expected:**

* Required entities, fields, labels, history, volume, and freshness
* A mapping from data requirements to success metrics and use cases
* Real or representative samples with documented limitations

**Gate question:**
Go/No-Go: Is suitable data likely to exist for the intended problem and evaluation?

### Rule 5 — Full Dataset Availability and Source Preservation Rule

**Purpose:**
Protect reproducibility by confirming access and preserving original data sources before transformation.

**Evidence expected:**

* Source ownership, access method, permissions, and usage restrictions
* An immutable or versioned reference to the original source
* Coverage, refresh, retention, and recovery expectations

**Gate question:**
Go/No-Go: Can authorized reviewers reproduce the dataset from preserved and traceable sources?

### Rule 6 — Data Understanding and Schema Inspection Rule

**Purpose:**
Establish what the data represents before cleaning, feature engineering, or modeling begins.

**Evidence expected:**

* Schema, types, units, keys, relationships, and time semantics
* Profiles for distributions, missingness, duplicates, and unusual values
* Domain review of labels, collection processes, and known biases

**Gate question:**
Go/No-Go: Is the data understood well enough to design valid preparation and evaluation?

### Rule 7 — Data Cleaning, Validation, and Readiness Rule

**Purpose:**
Produce reliable, leakage-aware, and reproducible datasets for training, evaluation, and operation.

**Evidence expected:**

* Versioned cleaning and preparation decisions
* Automated or repeatable quality, schema, and leakage checks
* Justified train, validation, and test splits with readiness results

**Gate question:**
Go/No-Go: Does the prepared data pass the agreed readiness checks without unresolved critical defects?

## Baseline

### Rule 8 — Baseline and Experiment Rule

**Purpose:**
Create the simplest credible reference and a controlled experiment process before advanced development.

**Evidence expected:**

* A baseline selected for the actual decision or task
* Reproducible code, configuration, data version, and run instructions
* An experiment log containing hypotheses, changes, results, and conclusions

**Gate question:**
Go/No-Go: Is there a reproducible baseline and experiment contract for measuring progress?

### Rule 9 — Baseline, Benchmark, and Advanced Model Alignment Rule

**Purpose:**
Ensure baseline and advanced methods are compared fairly under the same evaluation conditions.

**Evidence expected:**

* Shared datasets, splits, metrics, thresholds, and evaluation procedures
* A benchmark report covering quality and relevant operational measures
* Documented exceptions where methods require different treatment

**Gate question:**
Go/No-Go: Can reviewers make a fair, evidence-based comparison between the baseline and advanced approach?

## Advanced AI

### Rule 10 — Purposeful AI and Tool Selection Rule

**Purpose:**
Select AI methods and tools because they fit the problem, not because they are fashionable or available.

**Evidence expected:**

* Requirements mapped to the proposed method and tool capabilities
* Considered simpler, non-AI, and alternative AI options
* Trade-offs covering maturity, portability, support, and operational burden

**Gate question:**
Go/No-Go: Is the selected approach the simplest suitable option for the measurable need?

### Rule 11 — Advanced Solution Justification Rule

**Purpose:**
Require measurable expected value before accepting additional model or system complexity.

**Evidence expected:**

* The baseline gap that the advanced solution is intended to address
* A testable improvement hypothesis and acceptance threshold
* Expected costs, risks, dependencies, and maintenance impact

**Gate question:**
Go/No-Go: Is advanced development justified by a material and testable expected benefit?

### Rule 12 — RAG and Knowledge System Rule

**Purpose:**
Make retrieval-augmented generation and knowledge systems traceable, evaluable, and grounded in approved sources.

**Evidence expected:**

* Document sources, permissions, ingestion, chunking, and update process
* Retrieval and answer-quality evaluation, including failure cases
* Citation, freshness, access-control, and fallback behavior

**Gate question:**
Go/No-Go: Does the knowledge system retrieve authorized, relevant evidence reliably enough for its intended use?

### Rule 13 — LLM Engineering Rule

**Purpose:**
Control prompts, models, outputs, and failure behavior when large language models are used.

**Evidence expected:**

* Versioned model, prompt, parameters, tools, and structured output contracts
* Task-specific evaluation for quality, grounding, and harmful failures
* Input limits, output validation, fallback, and human-review controls

**Gate question:**
Go/No-Go: Is the LLM behavior sufficiently controlled and evaluated for the intended workflow?

### Rule 14 — Agentic AI Rule

**Purpose:**
Limit and observe autonomous actions so agents remain understandable, interruptible, and recoverable.

**Evidence expected:**

* Defined goals, tools, permissions, memory, and action boundaries
* Tests for planning, tool use, loops, failures, and stop conditions
* Human approval points, audit records, and emergency interruption controls

**Gate question:**
Go/No-Go: Can the agent operate within bounded authority without creating unacceptable autonomous risk?

### Rule 15 — MCP and ACP Rule

**Purpose:**
Treat Model Context Protocol and Agent Communication Protocol integrations as governed system interfaces.

**Evidence expected:**

* Versioned server, tool, resource, message, and capability contracts
* Authentication, authorization, input validation, and trust-boundary review
* Compatibility, timeout, error, audit, and fallback tests

**Gate question:**
Go/No-Go: Are protocol integrations secure, testable, and dependable across expected participants and failures?

## Evaluation

### Rule 16 — Testing and Quality Gate Rule

**Purpose:**
Verify components, data contracts, integrations, and critical workflows before acceptance or release.

**Evidence expected:**

* Relevant unit, data, integration, end-to-end, and regression tests
* Defined pass criteria for critical quality gates
* Test results linked to the evaluated version and environment

**Gate question:**
Go/No-Go: Have all critical tests and quality gates passed for the candidate system?

### Rule 17 — Evaluation and Validation Rule

**Purpose:**
Determine whether the system meets outcome, quality, robustness, and operational requirements.

**Evidence expected:**

* Results for primary metrics, guardrails, slices, and uncertainty
* Robustness tests under realistic inputs and operating conditions
* Independent or stakeholder validation appropriate to project risk

**Gate question:**
Go/No-Go: Does the evidence show that the system meets its defined acceptance criteria?

### Rule 18 — Error Analysis and Iteration Rule

**Purpose:**
Use observed failures to guide improvements rather than relying only on aggregate metrics.

**Evidence expected:**

* Categorized errors and performance differences across important slices
* Root-cause hypotheses linked to data, model, system, or workflow factors
* Prioritized iterations with before-and-after evaluation results

**Gate question:**
Go/No-Go: Are critical failure patterns understood and reduced to an acceptable level?

## Delivery

### Rule 19 — Documentation Rule

**Purpose:**
Provide enough current documentation for reviewers, users, operators, and maintainers to understand the system.

**Evidence expected:**

* Problem, data, design, evaluation, limitations, and decision records
* Setup, usage, configuration, and troubleshooting instructions
* Ownership, change history, and links to maintained artifacts
* AI-assisted development disclosure when AI tools materially support planning, coding, documentation, review, design, or decision support

**Gate question:**
Go/No-Go: Can the intended audience understand, reproduce, and responsibly use the delivered system?

### Rule 20 — Delivery and Release Readiness Rule

**Purpose:**
Confirm that the candidate is packaged, versioned, tested, and operationally prepared for release.

**Evidence expected:**

* Versioned artifacts, dependencies, configuration, and release notes
* Completed delivery and deployment readiness checks
* Defined support, fallback, rollback, and release ownership

**Gate question:**
Go/No-Go: Is the release package complete and ready for controlled delivery?

### Rule 21 — Final Project Completion Checklist Rule

**Purpose:**
Prevent closure while required evidence, approvals, or material risks remain unresolved.

**Evidence expected:**

* Completed applicable lifecycle and engineering-rule checks
* A traceable list of deliverables, evidence, exceptions, and owners
* Documented residual risks, deferred work, and completion approval

**Gate question:**
Go/No-Go: Are all required completion conditions satisfied or formally accepted with owners?

### Rule 22 — Project Communication and Technical Presentation Rule

**Purpose:**
Communicate project value, evidence, limitations, and decisions clearly to technical and non-technical stakeholders.

**Evidence expected:**

* A concise project summary for the intended audience
* A technical walkthrough of architecture, data, baseline, and evaluation
* An honest account of limitations, risks, current maturity, and next steps

**Gate question:**
Go/No-Go: Can stakeholders make an informed decision from the project communication?

## Production

### Rule 23 — End-to-End Architecture Rule

**Purpose:**
Define how data, models, services, users, controls, and operational dependencies work together.

**Evidence expected:**

* An end-to-end architecture and data-flow diagram
* Interface, dependency, trust-boundary, and failure-mode documentation
* Ownership and operating expectations for each material component

**Gate question:**
Go/No-Go: Is the complete system architecture coherent, reviewable, and operable?

### Rule 24 — Preferred Development and Tooling Rule

**Purpose:**
Use maintainable tools and development practices that fit the team and target environment.

**Evidence expected:**

* Documented language, framework, platform, and tooling choices
* Reproducible environments with reviewed and versioned dependencies
* Formatting, testing, review, and configuration practices

**Gate question:**
Go/No-Go: Can the team reliably build, test, review, and maintain the system with the selected tooling?

### Rule 25 — MLOps and Lifecycle Rule

**Purpose:**
Make data, experiment, model, release, and retraining lifecycles traceable and repeatable.

**Evidence expected:**

* Version links across data, code, configuration, runs, models, and releases
* Automated or documented build, evaluation, promotion, and retraining workflows
* Artifact registry, approval, lineage, and reproducibility records

**Gate question:**
Go/No-Go: Can an approved model or AI system be reproduced, promoted, and replaced predictably?

### Rule 26 — Production Deployment Rule

**Purpose:**
Deploy through a controlled process that validates the target environment and limits release risk.

**Evidence expected:**

* Environment, capacity, dependency, and configuration verification
* A deployment strategy with health checks and post-release validation
* Tested fallback, rollback, recovery, and responsible owners

**Gate question:**
Go/No-Go: Can the system be deployed and reversed safely in the target environment?

### Rule 27 — Observability and Reliability Rule

**Purpose:**
Detect data, model, service, and user-impact failures early enough for effective response.

**Evidence expected:**

* Service objectives and monitored data, quality, reliability, and outcome signals
* Actionable alerts with thresholds, owners, and escalation paths
* Reliability, load, dependency-failure, and recovery test results

**Gate question:**
Go/No-Go: Can operators detect, diagnose, and respond to material failures within acceptable time?

### Rule 28 — Security, Privacy, and Governance Rule

**Purpose:**
Protect systems and data while meeting applicable organizational, contractual, and regulatory obligations.

**Evidence expected:**

* Threat, privacy, sensitive-data, and access-control reviews
* Secret management, least privilege, logging, retention, and deletion controls
* Required governance approvals and documented residual risks
* Review of AI-tool usage risks, including secrets, private data, sensitive data, proprietary content, confidential information, and human approval of generated outputs

**Gate question:**
Go/No-Go: Have material security, privacy, and governance risks been addressed or explicitly accepted?

### Rule 29 — Cost, Latency, and Scalability Rule

**Purpose:**
Confirm that the system can meet expected demand within approved performance and cost limits.

**Evidence expected:**

* Unit-cost estimates and measured resource consumption
* p50, p95, and relevant worst-case latency or throughput results
* Capacity assumptions, load tests, scaling limits, and cost guardrails

**Gate question:**
Go/No-Go: Does the system meet required cost, latency, and capacity targets under realistic load?

## Maintenance

### Rule 30 — Maintenance, Rollback, Recovery, and Continuous Improvement Rule

**Purpose:**
Keep the system useful and recoverable as data, requirements, dependencies, and operating conditions change.

**Evidence expected:**

* Monitoring, feedback, review, retraining, and retirement criteria
* Tested rollback, backup, restoration, and incident-response procedures
* A change process that triggers re-evaluation and records improvement evidence

**Gate question:**
Go/No-Go: Can the team maintain, recover, improve, or retire the system responsibly over time?
