# Engineering requirements

The catalogue defines technical obligations for the intended system. Select applicable requirements using the [profiles](profiles.md). Each catalogue ID identifies a family. Give each applicable obligation a project criterion with a stable identifier or link and stated check conditions. Record partial applicability at that level so a failure or exception can be traced to the affected obligation and decision. Revisit applicability and the criteria when the intended use, design, risks or operating conditions change.

For an important claim, link the source finding and its limits to the framework rationale, requirement ID, applicability, design or implementation, criterion, observed result and decision. Make the links work in both directions. Record the version assessed, how it was checked, the limits of the result, who was responsible and what was decided. That record helps reviewers trace a failed check back to the affected decision or identify which evidence a dependency change makes stale. These requirements apply the [research findings](../docs/references.md#engineering-sources-for-issue-10) as explained in the [design rationale](../docs/knowledge-register.md#traceability-and-ownership).

Each verification prompt describes evidence to inspect or produce under the project's applicable authority. Use the [decision criteria](verification-and-acceptance.md#decision-criteria) to assess the result. Reuse existing artifacts and retain negative and superseded results. Every example template is optional.

## REQ

**Intended use and requirements** · [K-REQ](../docs/knowledge-register.md#k-req)

Define the decision or workflow, affected people, the current process, intended and excluded uses, responsibilities and material constraints. Specify measurable outcome criteria and guardrails for failure costs and harms. Where relevant, allocate cost, latency, capacity and reliability budgets. Define how the outcome would be measured against current practice and who owns each claim.

For user-facing workflows, identify applicable accessibility requirements and how users and affected people will learn the intended uses, material limitations and available help, fallback or recourse. Specify when disclosure of AI use is warranted by context, risk or applicable obligations.

**Verify.** Trace a stakeholder need to a design choice and a measurable check, then back from the check to the intended decision. Check applicable accessibility criteria on representative end-to-end workflows, including fallback where relevant. Verify that the intended audience can find and use the relevant notices and reporting or recourse routes. Return criteria with unclear populations, ownership or measurement to discovery.

Lifecycle and requirements guidance connects stakeholder needs to engineering work. The outcome and guardrail criteria are the framework’s application of that connection. Select relevant accessibility criteria for the actual interface and tailor disclosure and recourse to the use. [S-REQ](../docs/references.md#s-req) · [Accessibility and user communication sources](../docs/references.md#accessibility-and-user-communication)

## ARCH

**Architecture and trade-offs** · [K-ARCH](../docs/knowledge-register.md#k-arch)

Describe system context, interfaces, data and state flows, trust boundaries, dependencies, human handoffs and responsible parties. Compare the current, target and transition designs, including retaining the existing process and simpler alternatives. Justify consequential technology and complexity choices. Define measurable responses for important normal, degraded and failure scenarios, including substitution, capacity and recovery where relevant.

**Verify.** Walk an important scenario through the affected components and environments. Inspect what triggers it, the conditions, expected measurable response, trade-offs, rejected options and outstanding assumptions. Treat measured performance as separate evidence from the design review.

Architecture description and scenario-based trade-off analysis serve different purposes. The framework uses both to examine choices and reserves performance conclusions for measured evidence. [S-ARCH](../docs/references.md#s-arch)

## RISK

**Risk and safeguards** · [K-RISK](../docs/knowledge-register.md#k-risk)

Identify material threats, foreseeable misuse, privacy and rights obligations, affected groups and harms. Assign prevention, detection, response and human fallback. Specify the approved operating envelope and the conditions for stopping or escalating. Record residual risks and who can accept them.

Review access to sensitive data, services and environments. Apply least privilege to people, service identities and workloads. Define how credentials and secrets are stored, distributed, rotated and revoked. Specify security events to record. Limit personal data in telemetry, logs and shared evidence to what the documented purpose requires while preserving necessary auditability. Protect logs from unauthorized access or modification and set retention and authorized deletion criteria. Apply [AUTH](#auth) where the system can take actions.

**Verify.** Trace each material harm to its criteria, controls and observed effectiveness. Review access grants and denial cases, the applicable credential lifecycle and security-log evidence, and whether minimization, retention and deletion controls work as specified. Redact secrets and sensitive data from verification evidence. Escalate unresolved authority and missing or failed critical safeguards before authorizing the affected use.

Contextual AI risk management and secure development guidance support selecting safeguards and reviewing their effectiveness for the intended use. Privacy guidance also applies minimization to log design and review. [S-RISK](../docs/references.md#s-risk) · [Data minimization source](../docs/references.md#data-minimization)

## DATA

**Input readiness and integrity** · [K-DATA](../docs/knowledge-register.md#k-data)

Identify intended uses and permissions for datasets, streams and knowledge sources. Inspect early using authorized inputs. Record source and version, schema and semantics, lineage through transformations and splits, quality, freshness, representativeness, retention and recovery. Preserve authorized source records or traceable references and explain access, copying or reconstruction limits for restricted and streamed inputs.

Identify the personal data necessary for each purpose and limit collection, processing, disclosure and retention accordingly. Account for relevant prompts, retrieved context, tool inputs and outputs, and derived records where the workflow uses them. Escalate a conflict with required retention or audit evidence to the applicable authority.

**Verify.** Follow a source through its consumers and check applicable missing, duplicate, stale, shifted, leaking or unauthorized inputs. Where personal data is involved, verify the rationale and effective limits for fields, uses and destinations. Review label meaning and quality where labels are used, and assess known collection biases and their effect on the intended populations. Document readiness and limit the use or claim where evidence is incomplete.

Breck et al. describe pipelines that can keep running despite unexpected inputs or training–serving skew. The framework extends input readiness checks to rights, lineage and the conditions of intended use. [S-DATA](../docs/references.md#s-data) · [K-DATA](../docs/knowledge-register.md#k-data) · [Data minimization source](../docs/references.md#data-minimization)

## EXP

**Comparators and experiments** · [K-EXPERIMENT](../docs/knowledge-register.md#k-experiment)

Choose a credible simple comparator or current process. Define the comparison contract before interpreting results. Include the hypothesis, comparable populations, splits, metrics, constraints and stopping criteria. Record relevant versions, configuration, variation, compute, deviations and reasons for added complexity. Apply the [EVAL](#eval) protected confirmation provisions when development or candidate selection could bias a confirmatory claim.

**Verify.** Check whether inputs, conditions and measurement support comparison and reproduction. Retain adverse and inconclusive results. Limit conclusions when material differences or uncertainty remain.

Reproducibility practices support scrutiny, and selection based on noisy estimates can bias comparisons. The framework applies these findings through a documented comparison contract. [S-EXPERIMENT](../docs/references.md#s-experiment)

## INT

**Integration and artifact integrity** · [K-INTEGRATION](../docs/knowledge-register.md#k-integration) · [K-FLOW](../docs/knowledge-register.md#k-flow)

Define versioned interface semantics, identity, errors and compatibility. Track the combination of software, data, model or index, infrastructure, policy, configuration and dependencies that determines system behavior. Make builds or assembly repeatable to the level needed for verification and recovery. Choose an integration strategy that preserves review, feedback, provenance and recovery within applicable repository policy.

Check third-party components against applicable security criteria. Assign responsibility for monitoring, triaging and responding to vulnerabilities in the system and its dependencies. Record the affected versions, disposition and residual risk, with a reassessment trigger for unresolved findings.

**Verify.** Trace an artifact to its inputs and applicable checks. Confirm dependency identities and review applicable component-security evidence and unresolved vulnerability dispositions for the candidate. Exercise the contract with normal and malformed input, a compatible substitute where relevant, and dependency failure. Assess integration delay, failed checks and recovery when the strategy materially affects delivery.

Secure development, provenance and fast integration feedback address different risks. The framework applies them to the combined revisions that determine behavior. [S-INTEGRATION](../docs/references.md#s-integration) · [S-FLOW](../docs/references.md#s-flow) · [Delivery and maintenance evidence](../docs/references.md#delivery-and-maintenance-evidence)

## EVAL

**Verification and intended-use validation** · [K-EVAL](../docs/knowledge-register.md#k-eval) · [K-EXPERIMENT](../docs/knowledge-register.md#k-experiment)

Before confirmation, define the candidate, use conditions, evaluation populations and slices, metrics, thresholds, guardrails, uncertainty and error costs. Separate component, integration and workflow checks, intended-use validation, operational observations and business outcomes. For confirmatory claims subject to selection effects, protect the independent holdout or prospective observation window and record access, exposure and reuse under the [protected evaluation procedure](verification-and-acceptance.md#protected-evaluation).

When the threat assessment identifies material adversarial exposure, define resilience and safe-failure criteria for the affected model, interface or workflow. Have authorized evaluators exercise representative abuse and degraded conditions and record coverage, limitations and results against those criteria.

**Verify.** Use revision-specific pass, fail and unavailable results. Inspect consequential slices and whether independence was preserved. A failed system criterion blocks the corresponding acceptance even if a component improves. Carry limitations forward and recheck decisions affected by a correction.

Product quality extends beyond model accuracy, and selection can bias performance estimates. The framework uses separate system criteria and protects independent confirmation. Adversarial risk differs across predictive and generative systems, so use the system's assessed threats to decide which resilience evidence is applicable. [S-EVAL](../docs/references.md#s-eval) · [S-EXPERIMENT](../docs/references.md#s-experiment) · [AI security and adversarial resilience sources](../docs/references.md#ai-security-and-adversarial-resilience)

## GEN

**Generated output** · [K-GEN](../docs/knowledge-register.md#k-gen)

Identify the model or service, prompts or instructions, settings, output contract, safety limits, and fallback or escalation. Define task-specific quality and failure criteria for the conditions of intended use.

Keep untrusted user input, retrieved content and tool output within their data roles. Prevent embedded instructions from overriding trusted system instructions or authorizing actions. Validate generated output before a downstream component interprets it or uses it to act.

Keep credentials and secrets outside model-visible context. Enforce critical safeguards independently of hidden instructions. Where uncontrolled inference could materially affect cost or availability, enforce resource limits and define safe behavior when they are reached.

**Verify.** Assess task success, unsupported output and applicable safety, abstention and fallback behavior. Exercise direct and indirect prompt-injection cases where applicable and verify that untrusted instructions cannot grant authority or bypass downstream controls. Inspect the context assembly for excluded secrets and check applicable resource limits and limit-hit behavior under approved conditions. When automated judges supply decision evidence, check their agreement and relevant failure modes against suitable human judgments.

NIST describes how generative AI risks can vary with context. In the RAG setting studied by ARES, the authors use human annotations to account for prediction errors from automated judges. The framework applies these findings through task-specific checks and local validation of any automated judge used as decision evidence. [S-GEN](../docs/references.md#s-gen) · [AI security and adversarial resilience sources](../docs/references.md#ai-security-and-adversarial-resilience)

## RAG

**Retrieval and knowledge systems** · [K-GEN](../docs/knowledge-register.md#k-gen) · [K-DATA](../docs/knowledge-register.md#k-data)

Track corpus rights, index and source revisions, provenance, access enforcement and freshness. Define approved sources and who may update the corpus or index. Define retrieval quality and coverage separately from grounding and answer relevance when generation is present. Define behavior for absent, stale, conflicting, inaccessible or suspect evidence.

**Verify.** Check retrieval and access independently of answer quality. Verify that revoked or out-of-scope material stays inaccessible and that missing evidence produces the agreed fallback. Where corpus or index poisoning is a material risk, check that unauthorized or unverified changes are contained and can be removed or reversed. Apply GEN to untrusted retrieved content used in generation. A comparator result alone supplies no evidence for those criteria.

ARES evaluates retrieved-context relevance, answer faithfulness and answer relevance as separate dimensions. Breck et al. describe input anomalies and training–serving skew. The framework applies these findings through separate evaluation and input-readiness checks, with access and integrity safeguards for retrieval sources. [S-GEN](../docs/references.md#s-gen) · [S-DATA](../docs/references.md#s-data) · [K-GEN](../docs/knowledge-register.md#k-gen) · [AI security and adversarial resilience sources](../docs/references.md#ai-security-and-adversarial-resilience)

## MODAL

**Multimodal behavior** · [K-MODAL](../docs/knowledge-register.md#k-modal)

Define supported modality combinations, alignment and pairing assumptions, availability and relevant representation gaps. Specify the behavior when a modality is missing, mismatched or degraded.

**Verify.** Compare appropriate individual and combined paths under representative conditions and failures. Limit the accepted use to supported combinations and conditions.

The image–text study associated training distribution with robustness in its setting. The framework uses that observation to motivate checks on supported combinations and records the limits of transfer. [S-MODAL](../docs/references.md#s-modal)

## AUTH

**Runtime action authority** · [K-AUTH](../docs/knowledge-register.md#k-auth) · [K-RISK](../docs/knowledge-register.md#k-risk)

Enforce identity, scope, current state and required human approval at the execution boundary outside the model. Bound execution time, retries and side effects. Provide auditable decisions, safe interruption and recovery.

Validate model-proposed actions and arguments against the approved tool contract and current permissions before execution. Where persisted memory influences actions, define who may write or retrieve it, check its provenance, and provide a way to isolate or restore affected state. Treat memory, tool output and peer messages as data at the authorization boundary.

**Verify.** Use authorized inert cases to check denied authority, expired approval, repeated requests and interrupted actions. Where applicable, confirm that untrusted tool or peer messages and altered memory cannot widen permissions or bypass approval. Inspect audit evidence and recovery. A correct recommendation supplies no action authority.

Tool misuse, excess privilege and memory or peer manipulation call for checks at different boundaries. The framework uses contextual risk guidance to set externally enforced execution limits and approval checks. [S-AUTH](../docs/references.md#s-auth) · [S-RISK](../docs/references.md#s-risk) · [AI security and adversarial resilience sources](../docs/references.md#ai-security-and-adversarial-resilience)

## PROTO

**Protocol, tool and peer contracts** · [K-AUTH](../docs/knowledge-register.md#k-auth) · [K-INTEGRATION](../docs/knowledge-register.md#k-integration)

Identify the selected protocol and version. Define message and tool contracts, peer identity and trust boundaries, permissions, compatibility, interruption and error handling. Apply [AUTH](#auth) where the interface enables actions.

**Verify.** Check representative peers, unsupported versions, malformed messages and interruption against the selected contract. Record which versions and interactions the evidence covers.

OWASP identifies tool misuse and insecure communication as risks. The MCP revision announcement gives an example of protocol versioning and changes to how clients identify themselves. The framework calls for checks against the actual peer and version and applies provenance guidance to trace the implementation assessed. [S-AUTH](../docs/references.md#s-auth) · [S-INTEGRATION](../docs/references.md#s-integration)

## REL

**Release readiness** · [K-PROD](../docs/knowledge-register.md#k-prod) · [K-FLOW](../docs/knowledge-register.md#k-flow)

Identify what will be distributed or promoted, its source and artifact revisions, dependencies, verification coverage, limitations, migration impact and approving authority. Preserve sufficient build, compatibility and recovery information for the recipient.

**Verify.** Match the release package to reviewed evidence and unresolved risks. Record approval for that artifact and scope. Assess the destination separately under [DEP](#dep).

Release engineering and integration guidance support identifying the candidate and preserving fast feedback. The framework makes release approval specific to the assessed artifact. [S-PROD](../docs/references.md#s-prod) · [S-FLOW](../docs/references.md#s-flow)

## DEP

**Deployment authorization** · [K-PROD](../docs/knowledge-register.md#k-prod)

Identify the candidate and target environment, configuration, permissions, isolation and capacity. Define exposure limits, health signals, rollout and abort criteria, and recovery or rollback appropriate to the change.

Before authorizing deployment for operational use, require an accepted [EVAL](#eval) decision covering integrated verification and intended-use validation for the exact candidate and proposed scope. Require [REL](#rel) acceptance as an additional prerequisite wherever a formal release process applies. A deployment to collect validation evidence needs its own [bounded authorization](verification-and-acceptance.md#controlled-validation-deployments). Its authorization covers only the defined validation activity.

**Verify.** Check that authorization matches the deployment purpose, candidate revision, target and scope. For operational use, confirm the accepted EVAL decision and applicable release acceptance. For controlled validation, confirm the approved limits and protective measures. For either purpose, confirm environment readiness and the ability to stop exposure and recover. Check that effective access for people and services, environment isolation, secret handling and security logging meet the applicable [RISK](#risk) criteria in the target configuration. Review applicable unresolved component findings under [INT](#int). Withhold authorization when a critical control fails or lacks evidence. Use an authorized rehearsal or equivalent evidence of recovery under relevant conditions. Record who authorizes the target and any conditions.

Staged rollout and failure-management guidance support bounding exposure and planning recovery. The framework assesses those conditions for the destination environment. [S-PROD](../docs/references.md#s-prod)

## OPS

**Operational reliance** · [K-PROD](../docs/knowledge-register.md#k-prod)

Define operating conditions, reliability and quality indicators, capacity, cost and latency budgets where relevant, observation window, responders and escalation triggers. Specify how to detect material changes such as input drift, unsafe outcomes or dependency failure.

Where alerts are needed, identify the primary and backup or escalation destinations and the acknowledgement expectation for actionable alerts. For maintained data, models and knowledge sources, define investigation triggers, criteria for a refresh, retraining, replacement or continued use, and who owns that decision. Route changes through [CHANGE](#change).

**Verify.** Compare actual operational observations with the agreed criteria for the deployed revision. Exercise applicable alert routes with an authorized test notification and verify delivery, acknowledgement and escalation. Review how material drift or stale data is triaged. Record limits and residual risk. Keep business outcome claims separate and identify their comparison and measurement design.

Google’s SRE guidance uses service indicators and time windows to evaluate reliability objectives. AWS guidance addresses recovery from failures. The framework uses operational observations for the reliance decision and asks for separate measurement evidence for business outcomes. [S-PROD](../docs/references.md#s-prod) · [K-PROD](../docs/knowledge-register.md#k-prod) · [Model maintenance and alerting sources](../docs/references.md#model-maintenance-and-alert-routing)

## CHANGE

**Change, recovery and retirement** · [K-CHANGE](../docs/knowledge-register.md#k-change)

Identify which consumers, permissions, artifacts and accepted decisions depend on a changed input, interface, operating condition or assumption. Plan proportionate revalidation and continuity. For retirement, account for migration, retained assets, retention or authorized disposal, revocation and handover.

Treat a data, model or index refresh, retraining, or a consequential provider model change as a change to the assessed system. Identify the affected revisions, prior evidence that can still be used and criteria to recheck. Resolve the applicable revalidation and acceptance decisions before promotion. Follow EVAL's protected-confirmation boundary and preserve a recovery path to the accepted configuration.

**Verify.** Follow dependencies in both directions and check that changed evidence leads to an explicit disposition of affected decisions. For a refreshed candidate, verify the required new evidence and approvals against its exact revision before promotion. Verify applicable migration or recovery, revocation, retention or disposal and ownership handover before closing continuing obligations.

Lifecycle guidance places AI work within the broader system lifecycle. ML maintenance research identifies dependency and feedback risks that inform the framework’s change review. [S-CHANGE](../docs/references.md#s-change) · [Delivery and maintenance evidence](../docs/references.md#delivery-and-maintenance-evidence) · [Model maintenance and alerting sources](../docs/references.md#model-maintenance-and-alert-routing)

## ADOPT

**Applicability and accountable adoption** · [K-ADOPT](../docs/knowledge-register.md#k-adopt) · [K-FLOW](../docs/knowledge-register.md#k-flow)

Use the [adoption guide](../docs/project-adoption.md) to choose applicable guidance, verify the versions and identify who is responsible and what can be checked. Record the core requirements and overlays that apply, the reasons for significant exclusions and when to reconsider them. For an existing project, document the current state and assign responsibility for gaps, migration work and open requirements before accepting the transition.

Before a material engineering decision, verify the applicable authoritative source or reuse recorded verification when its relevance and currency still hold. Record the source version or edition, section, verification date, applicability and limits. Recheck when the relevant capability, risk, obligation or source changes.

**Verify.** Review the selected pins, obligations and exact candidate against the recorded applicability and evidence. Check that technical and non-technical stakeholders receive the relevant evidence, limitations, risks and current maturity in a form they can use to make their decisions. Preserve decisions and limits in the project's existing systems where possible. Repository policy and development-tool permissions remain with the applicable authorities.

Adoption policy addresses scope and approval, while usability guidance addresses what users can do with the procedure. Integration strategy depends on the project’s constraints. [S-ADOPT](../docs/references.md#s-adopt) · [S-FLOW](../docs/references.md#s-flow)
