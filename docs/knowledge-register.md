# Engineering knowledge and design decisions

[Issue #10](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/issues/10) · [Sources](references.md#engineering-sources-for-issue-10) · [Migration and file decisions](migration.md) · [Repository authority](adoption.md#issue-10-documentation-recovery)

## Decision status

On 11 December 2026 the Owner reconfirmed completion of the research, audit, gap analysis, architecture, crosswalk and implementation planning. The approved direction makes the delivered system and its intended use the unit of engineering. Counts from v2.1.0 describe the migration inventory only. Tools, provider choices and versions belong in project evidence where relevant.

The S records bound the source claims. The K entries below record the engineering interpretation. The linked identifiers lead to the requirement definitions in the Child A methodology. The checks below describe methods and expected evidence. No runtime test result, deployment, adoption or release follows from this register.

## Foundational principles

The Owner approved these design principles for Issue #10 on 11 December 2026. They guide engineering decisions across the work. They prescribe no sequence, category list or document count.

- **Research-driven methodology.** Start with the problem and available evidence. Separate source findings, their limits and the proposed adaptation. Revisit a source when its applicability changes.
- **Integrated system engineering.** Judge the whole workflow, including people, software, data, models, infrastructure and failure paths, against the intended outcome.
- **Technology and vendor independence.** Specify observable behavior and replaceable contracts. Keep implementation and version choices in project evidence.
- **Adaptive practice.** Select methods by actual capabilities, operating conditions and constraints. Explain consequential exclusions.
- **Risk-proportionate requirements.** Scale depth and independence with exposure, consequence, uncertainty and reversibility. Preserve applicable safeguards.
- **Evidence-driven verification.** Define criteria before confirmation. Retain revision-specific observations, failures, limitations and an accountable decision.
- **Minimal documentation overhead.** Reuse existing evidence. Teams may adapt, combine, replace or omit every engineering template. No particular filename, directory, document layout or number of records is required by the methodology.
- **Unified adoption.** Prepare the applicable engineering and governance decisions together through [one entry point](project-adoption.md). External adopters retain their own authorities and practices.

## Traceability and ownership

For each consequential claim, record the source and finding, requirement ID, applicability rationale, decision owner, method, implementation revision, expected criterion, observed evidence and acceptance disposition. Index evidence by requirement and decision so a changed dependency can identify decisions to revisit. Mark a gap with its impact, owner and next action. Retain superseded and negative results.

REQ owns intended use, ARCH owns trade-offs, RISK owns safeguard criteria and EVAL owns the evaluation contract. Capability-specific checks extend these shared definitions. DATA supplies EXP and RAG with provenance. INT supplies PROTO and REL with interface and artifact identity. CHANGE follows their dependencies back to affected decisions. ADOPT records selection and exceptions.

### K-REQ

[S-REQ](references.md#s-req) → **[REQ](../framework/requirements.md#req)**. Start with the decision, affected people, current process, non-goals and measurable outcome. Link constraints and harms to an accountable owner.

**Decision evidence.** Follow a need in both directions through its criterion, design, test and decision. Reject an orphan or unmeasurable criterion at design review.

### K-ARCH

[S-ARCH](references.md#s-arch) → **[ARCH](../framework/requirements.md#arch)**. Map system context, state and trust boundaries, dependencies, owners and failure behavior. Compare doing nothing, simpler alternatives and replacement options.

**Decision evidence.** Walk a quality scenario through current, target and transition views. Record stimulus, environment, measurable response, rejected options and residual risk before design acceptance.

### K-DATA

[S-DATA](references.md#s-data) → **[DATA](../framework/requirements.md#data)**. For datasets, streams or knowledge sources, connect permission and intended use to lineage, schema, quality, representation and retention. Use authorized representative evidence when originals cannot be copied.

**Decision evidence.** Trace one source version through transformations and splits. Check missing, stale, shifted and unauthorized inputs. Record reconstruction limits and the readiness decision.

[RAG](../framework/requirements.md#rag) applies these provenance checks to retrieval sources.

### K-EXPERIMENT

[S-EXPERIMENT](references.md#s-experiment) → **[EXP](../framework/requirements.md#exp)**. For trained models, deep learning and comparative trials, choose a credible existing process or simple comparator. Freeze the comparison contract and justify extra complexity with a measured gap or testable hypothesis.

**Decision evidence.** Record inputs, split identity, configuration, variation, compute and exceptions. Reconcile comparability before interpreting gains. Use [EVAL](../framework/requirements.md#eval) for confirmation.

### K-INTEGRATION

[S-INTEGRATION](references.md#s-integration) → **[INT](../framework/requirements.md#int)**. Describe versioned interface semantics, error behavior, identity and compatibility independently of the provider. Trace dependencies and candidate artifacts to their source.

**Decision evidence.** Exercise a compatible substitute, malformed input and a failed dependency. Record contract results, provenance scope and migration implications for integration review.

[PROTO](../framework/requirements.md#proto) applies these contract checks to the selected protocol.

### K-EVAL

[S-EVAL](references.md#s-eval) → **[EVAL](../framework/requirements.md#eval)**. Separate component verification, intended-use validation, workflow behavior, system quality and business outcomes. Declare populations, slices, thresholds, guardrails and uncertainty before confirmation.

**Decision evidence.** Record pass, fail and unavailable evidence for the exact revision. Inspect adverse slices and error costs. Reopen affected decisions after correction. Apply the protected evaluation design below.

### K-GEN

[S-GEN](references.md#s-gen) → **[GEN](../framework/requirements.md#gen), [RAG](../framework/requirements.md#rag)**. For generated output, capture model, prompt, configuration, output contract and fallback. With retrieval, add corpus rights, index revision, access filters, freshness and provenance.

**Decision evidence.** Evaluate generation separately from retrieval. Include absent, conflicting, stale and inaccessible evidence. Compare judge results with human review and record abstention and escalation failures.

### K-MODAL

[S-MODAL](references.md#s-modal) → **[MODAL](../framework/requirements.md#modal)**. For combined or converted modalities, identify pairing assumptions, alignment, missingness and groups at risk of exclusion.

**Decision evidence.** Compare each relevant modality with the combined workflow under missing, mismatched and degraded inputs. Limit acceptance to supported combinations.

### K-AUTH

[S-AUTH](references.md#s-auth) → **[AUTH](../framework/requirements.md#auth), [PROTO](../framework/requirements.md#proto)**. For actions, check identity, scope, state and approval at execution outside the model. Bound time, retries and side effects. Define message, tool and peer contracts for the selected protocol.

**Decision evidence.** Use inert cases for denied authority, stale approval, replay, incompatible peers, interrupted state and recovery. Inspect the audit record before authorizing a workflow. MCP is an example.

### K-RISK

[S-RISK](references.md#s-risk) → **[RISK](../framework/requirements.md#risk)**. Identify threats, privacy and rights obligations, foreseeable misuse, affected groups, human fallback and owners throughout design and operation.

**Decision evidence.** Map each material harm to prevention, detection, response, observed effectiveness and a residual-risk decision. Escalate unresolved authority or missing critical evidence.

[AUTH](../framework/requirements.md#auth) applies risk controls to runtime actions.

### K-PROD

[S-PROD](references.md#s-prod) → **[REL](../framework/requirements.md#rel), [DEP](../framework/requirements.md#dep), [OPS](../framework/requirements.md#ops)**. Identify the candidate, deployment target and conditions of reliance separately. Set quality, cost, latency and reliability budgets tied to user needs.

**Decision evidence.** Review artifact identity for release, staged exposure and recovery rehearsal for deployment, then indicators over a stated window for operational acceptance. Record outcome attribution separately.

### K-CHANGE

[S-CHANGE](references.md#s-change) → **[CHANGE](../framework/requirements.md#change)**. For a changed dependency, population, operating envelope or retirement, find affected consumers, evidence, permissions and retained assets.

**Decision evidence.** Verify migration or rollback, continuity, revocation, retention or disposal and handover. Identify who closes obligations and what triggers reassessment.

### K-FLOW

[S-FLOW](references.md#s-flow) → **[INT](../framework/requirements.md#int), [REL](../framework/requirements.md#rel), [ADOPT](../framework/requirements.md#adopt)**. Select integration and release strategy from team dependencies, feedback time, supported versions, reversibility and control coverage.

**Decision evidence.** Compare delay, conflict and recovery evidence against a stated need. Verify continuity of review, artifact identity and rollback across the chosen path.

### K-ADOPT

[S-ADOPT](references.md#s-adopt) → **[ADOPT](../framework/requirements.md#adopt)**. For a new project, select scope, pins, owners and profiles. For an existing project, inventory the actual state, map gaps and prioritize remediation before accepting transition.

**Design decision.** Use one [adoption entry point](project-adoption.md) to collect the applicable decisions. [Release and tag evidence](references.md#release-discovery-and-version-ordering) establishes candidate identity. Compatibility needs revision-specific review. An explicit target, a discovered update and an authorized baseline can all differ.

**Decision evidence.** To evaluate usability, observe an independent adopter using the relevant path without coaching. Record errors, omissions, rework, decision evidence and limits. The [Issue #15 decision](adoption.md#owner-decision-on-adoption-and-retirement) uses documentation walkthroughs, engineering coverage verification and technical review for the current acceptance assessment. Practical adoption will inform later releases.

## How engineering decisions connect

The following dependencies explain the design. They can recur within a change or across releases. The Child A [lifecycle](../framework/lifecycle.md) and [decision criteria](../framework/verification-and-acceptance.md#decision-criteria) put the dependencies into practice.

The Issue #15 refinements apply additional verified guidance through existing families. REQ and EVAL use [accessibility and user communication sources](references.md#accessibility-and-user-communication) to check the workflow people actually use. DATA and RISK apply [minimization](references.md#data-minimization) to processing and evidence without weakening authorized auditability. EVAL, GEN, RAG and AUTH use the [AI security sources](references.md#ai-security-and-adversarial-resilience) to connect representative adversarial conditions to safeguards and decisions. OPS and CHANGE use the [maintenance and alerting sources](references.md#model-maintenance-and-alert-routing) to distinguish a trigger from authorization to change or promote a candidate.

- A business decision and its failure costs determine the comparator, stakeholder criteria and acceptable exposure ([K-REQ](#k-req), [K-RISK](#k-risk)). If a simpler workflow suffices, record why added complexity was declined.
- Architecture allocates quality targets and authority across people, software interfaces, knowledge sources and infrastructure. Trace data rights, freshness and representation into the experiment or retrieval design. Unavailable or unsuitable inputs can change the design or narrow the claim ([K-ARCH](#k-arch), [K-DATA](#k-data), [K-EXPERIMENT](#k-experiment)).
- Select model, generation, retrieval, modality and action checks from the capabilities actually used. Combine them with interface, privacy, security and workflow tests. A strong component result cannot override an unsafe action or failed system criterion ([K-GEN](#k-gen), [K-MODAL](#k-modal), [K-AUTH](#k-auth), [K-EVAL](#k-eval)).
- For DevOps and MLOps, relate the software build, data, model or index, configuration, infrastructure and policy revisions that determine behavior. Verify compatibility, capacity, isolation and recovery in the intended environment, including cloud environments where applicable. Recheck affected claims when one element changes ([K-INTEGRATION](#k-integration), [K-FLOW](#k-flow), [delivery research](references.md#delivery-and-maintenance-evidence)).
- Compare operational signals with the original outcome and guardrails. A failed assumption can reopen design, suspend exposure or trigger rollback. Verify continuity, disposition of retained assets and revoked authority at retirement ([K-PROD](#k-prod), [K-CHANGE](#k-change)).

## Lifecycle and acceptance architecture

The table below preserves the design rationale. Use the methodology's [decision criteria](../framework/verification-and-acceptance.md#decision-criteria) for project acceptance.

Trace every consequential claim through **source → requirement → project applicability → design or implementation → revision-specific evidence → decision**. Use bidirectional links so a changed interface, model, policy, dependency or operating condition identifies which evidence and decisions need reassessment. Keep architecture and risk review active throughout incremental delivery.

| Decision | Required question and evidence |
|---|---|
| **Requirements and design** | Is intended use defined, and can the proposed architecture meet the consequential requirements? Record quality scenarios, alternatives, interface and authority boundaries, validation plans, and unresolved assumptions. |
| **Integration and evaluation** | Does the identified candidate satisfy its contracts and intended-use criteria? Record model or retrieval results, component and integration checks, workflow and system findings, uncertainty, failures and risk dispositions at their respective levels. |
| **Release acceptance** | Is the identified artifact approved for distribution or promotion? Record source and artifact identity, verification, applicable review, limitations, release notes and approval. |
| **Deployment authorization** | Can that artifact be introduced into the named environment within the approved exposure? Record configuration, permissions, rollout criteria, health checks, rollback and recovery exercises, and authorization. |
| **Operational acceptance** | Does the deployed system meet the criteria for reliance under the stated conditions? Record observation window, reliability and quality signals, cost, alerts, responders, limits and residual-risk decision. Record business outcomes separately with their measurement design. |
| **Change or retirement** | Which requirements, consumers and previous decisions are affected? Verify revalidation, continuity, revocation, retention or deletion, and handover as applicable. |

### Evidence without a prescribed format

A reviewer must be able to reconstruct the applicable obligation, criterion, scope and revision, method, observed result, limitations and accountable decision. A linked requirement, build result and decision in an existing review system can supply this chain. A single maintained record can do the same. Preserve identifiers and authorized access so evidence can be checked after a change. A missing link remains a gap even when a form is complete.

### Example decision path

An illustrative retrieval workflow starts with a need to answer only from material the requester can access. [S-AUTH](references.md#s-auth) and [K-AUTH](#k-auth) motivate the AUTH check, while [K-GEN](#k-gen) supplies RAG quality checks. At design review, identify the component that enforces access. At integration, use a synthetic revoked-access case against an identified index and policy revision. Record the expected denial, actual response, accessible citations and audit event. A disclosed restricted passage blocks acceptance of that revision even if average relevance improves. A changed access policy reopens that decision. This is a proposed test, with no observed result.

For an illustrative image classifier, suppose a revised camera introduces input conditions absent from the accepted evidence. [OPS](../framework/requirements.md#ops) routes the observation to the service owner and [CHANGE](../framework/requirements.md#change) identifies which earlier decisions the camera change affects. Compare the changed workflow against the accepted baseline for the affected conditions, using protected confirmation where applicable. Keep the prior operating limits until the relevant decision is supported. This is a documentation walkthrough. [Model maintenance rationale](references.md#model-maintenance-and-alert-routing)

### Composable capability profiles

The table below preserves the rationale for the overlays. Use the methodology's [capability overlays](../framework/profiles.md#capability-overlays) to select applicable requirements and tailor verification. Document those decisions in the project’s adoption record.

| Overlay trigger | Added engineering evidence |
|---|---|
| Material data pipeline or data product | Data contracts, lineage, quality and freshness, ownership, and recovery or reconstruction. |
| Predictive ML, deep learning or scientific experimentation | Comparator, experiment and split integrity, reproducibility, uncertainty and relevant failure slices. |
| Generative model or RAG | Versioned generation configuration, task quality and safety. With retrieval, add corpus rights, retrieval quality, grounding, freshness and abstention. |
| Multimodal inputs or outputs | Modality coverage, alignment, representative slices and behavior under missing or mismatched inputs. |
| Agentic actions or protocol integration | Execution authority, approval, bounded behavior, state recovery and audit. Where applicable, add peer compatibility, tool contracts and protocol-specific access checks. |
| Operated, externally exposed or consequential system | Environment isolation, operational indicators and budgets, rollout and recovery evidence, proportionate independent human review and ongoing reassessment. |

A project can combine overlays. The project’s staffing model, branch strategy and permission profile remain separate governance decisions.

### Protected evaluation design

Use development evidence for iteration. Before the final check, identify the candidate, independent holdout or prospective window, access authority, metric definitions and stopping conditions. Record who could see which evidence and when. If results influence further selection, mark the affected claim exploratory, preserve the exposure record and obtain independent confirmatory evidence or narrow the claim. This is a framework adaptation of K-EXPERIMENT and K-EVAL. Execution authority stays with the applicable governance procedure.

### Integration strategy selection

| Context | Option to assess | Evidence that could change the choice |
| --- | --- | --- |
| Small changes with rapid, reliable feedback | Frequent trunk integration with controlled exposure | Queue delay, failed checks, recovery time and ability to isolate incomplete behavior |
| Coordinated releases or multiple maintained lines | Persistent integration separated from stable release | Divergence, propagation of fixes, reproducible promotion and support obligations |
| Interdependent work needs a temporary shared boundary | Time-limited epic integration where permitted | Named owner, protection equivalence, synchronization cost, exit criteria and reintegration test |
| A different constraint prevents these choices | Document an alternative and compare its risks | Pilot routing, review continuity, hotfix handling, recovery and evidence retention before relying on it |

Release-scoped temporary integration remains experimental. Branch choice does not confer deployment authority. Repository policy selects permitted workflows. These alternatives do not change this repository’s strategy.

### Practical challenges for the design

Inspection of internal project documentation informed these non-normative tests of coverage. No internal implementation, architecture or results are dependencies.

- Can a recommendation remain advisory when action approval is absent, even if a prediction succeeds? Separate forecast quality, policy decisions and execution logs.
- Can a retrieval service prevent cross-boundary disclosure when access changes after indexing? Test revocation and fallback independently of answer fluency.
- Can a workflow improve processing time without improving the underlying outcome? Trace both claims to distinct baselines, observation windows and owners.

The inspection distinguished documented implementations from proposed functionality. Runtime behavior and operational outcomes were not independently tested.
