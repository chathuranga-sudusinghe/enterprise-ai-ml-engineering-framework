# Engineering requirements

The catalogue defines technical obligations for the intended system. Select applicable requirements using the [profiles](profiles.md). Each catalogue ID identifies a family. Give each applicable obligation a project criterion with a stable identifier or link and stated check conditions. Record partial applicability at that level so a failure or exception can be traced to the affected obligation and decision. Revisit applicability and the criteria when the intended use, design, risks or operating conditions change.

For a consequential claim, link the source finding and its limits through the framework rationale, requirement ID, applicability, design or implementation, criterion, observed evidence and decision. Links must work in both directions. Record the assessed revision, method, limitations, owner and disposition so reviewers can follow the chain from a failed check back to the affected decision, or from a changed dependency forward to evidence that needs renewal. The [knowledge register](../docs/knowledge-register.md#traceability-and-ownership) interprets the findings in the [source register](../docs/references.md#engineering-sources-for-issue-10). The requirements below are framework adaptations.

Each verification prompt describes evidence to inspect or produce under the project's applicable authority. Use the [decision criteria](verification-and-acceptance.md#decision-criteria) to assess the result. Reuse existing artifacts and retain negative and superseded results. Every example template is optional.

## REQ

**Intended use and requirements** · [K-REQ](../docs/knowledge-register.md#k-req)

Define the decision or workflow, affected people, the current process, intended and excluded uses, responsibilities and material constraints. Specify measurable outcome criteria and guardrails for failure costs and harms. Where relevant, allocate cost, latency, capacity and reliability budgets. Define how the outcome would be measured against current practice and who owns each claim.

**Verify.** Trace a stakeholder need to a design choice and a measurable check, then back from the check to the intended decision. Return criteria with unclear populations, ownership or measurement to discovery.

Lifecycle and requirements guidance connects stakeholder needs to engineering work. The outcome and guardrail criteria are the framework’s application of that connection. [S-REQ](../docs/references.md#s-req)

## ARCH

**Architecture and trade-offs** · [K-ARCH](../docs/knowledge-register.md#k-arch)

Describe system context, interfaces, data and state flows, trust boundaries, dependencies, human handoffs and responsible parties. Compare the current, target and transition designs, including retaining the existing process and simpler alternatives. Justify consequential technology and complexity choices. Define measurable responses for important normal, degraded and failure scenarios, including substitution, capacity and recovery where relevant.

**Verify.** Walk an important scenario through the affected components and environments. Inspect what triggers it, the conditions, expected measurable response, trade-offs, rejected options and outstanding assumptions. Treat measured performance as separate evidence from the design review.

Architecture description and scenario-based trade-off analysis serve different purposes. The framework uses both to examine choices and reserves performance conclusions for measured evidence. [S-ARCH](../docs/references.md#s-arch)

## RISK

**Risk and safeguards** · [K-RISK](../docs/knowledge-register.md#k-risk)

Identify material threats, foreseeable misuse, privacy and rights obligations, affected groups and harms. Assign prevention, detection, response and human fallback. Specify the approved operating envelope and the conditions for stopping or escalating. Record residual risks and who can accept them.

Review access to sensitive data, services and environments. Apply least privilege to people, service identities and workloads. Define how credentials and secrets are stored, distributed, rotated and revoked. Specify security events to record, how logs are protected from unauthorized access or modification, and retention and authorized deletion criteria for sensitive data and logs. Apply [AUTH](#auth) where the system can take actions.

**Verify.** Trace each material harm to its criteria, controls and observed effectiveness. Review access grants and denial cases, the applicable credential lifecycle and security-log evidence, and whether retention and deletion controls work as specified. Redact secrets and sensitive data from verification evidence. Escalate unresolved authority and missing or failed critical safeguards before authorizing the affected use.

Contextual AI risk management and secure development guidance support selecting safeguards and reviewing their effectiveness for the intended use. [S-RISK](../docs/references.md#s-risk)

## DATA

**Input readiness and integrity** · [K-DATA](../docs/knowledge-register.md#k-data)

Identify intended uses and permissions for datasets, streams and knowledge sources. Inspect early using authorized inputs. Record source and version, schema and semantics, lineage through transformations and splits, quality, freshness, representativeness, retention and recovery. Preserve authorized source records or traceable references and explain access, copying or reconstruction limits for restricted and streamed inputs.

**Verify.** Follow a source through its consumers and check applicable missing, stale, shifted, leaking or unauthorized inputs. Review label meaning and quality where labels are used, and assess known collection biases and their effect on the intended populations. Document readiness and limit the use or claim where evidence is incomplete.

Breck et al. describe pipelines that can keep running despite unexpected inputs or training–serving skew. The framework extends input readiness checks to rights, lineage and the conditions of intended use. [S-DATA](../docs/references.md#s-data) · [K-DATA](../docs/knowledge-register.md#k-data)

## EXP

**Comparators and experiments** · [K-EXPERIMENT](../docs/knowledge-register.md#k-experiment)

Choose a credible simple comparator or current process. Define the comparison contract before interpreting results. Include the hypothesis, comparable populations, splits, metrics, constraints and stopping criteria. Record relevant versions, configuration, variation, compute, deviations and reasons for added complexity. Apply independent confirmation through [EVAL](#eval).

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

**Verify.** Use revision-specific pass, fail and unavailable results. Inspect consequential slices and whether independence was preserved. A failed system criterion blocks the corresponding acceptance even if a component improves. Carry limitations forward and recheck decisions affected by a correction.

Product quality extends beyond model accuracy, and selection can bias performance estimates. The framework uses separate system criteria and protects independent confirmation. [S-EVAL](../docs/references.md#s-eval) · [S-EXPERIMENT](../docs/references.md#s-experiment)

## GEN

**Generated output** · [K-GEN](../docs/knowledge-register.md#k-gen)

Identify the model or service, prompts or instructions, settings, output contract, safety limits, and fallback or escalation. Define task-specific quality and failure criteria for the conditions of intended use.

**Verify.** Assess task success, unsupported output and applicable safety, abstention and fallback behavior. When automated judges supply decision evidence, check their agreement and relevant failure modes against suitable human judgments.

NIST describes how generative AI risks can vary with context. In the RAG setting studied by ARES, the authors use human annotations to account for prediction errors from automated judges. The framework applies these findings through task-specific checks and local validation of any automated judge used as decision evidence. [S-GEN](../docs/references.md#s-gen)

## RAG

**Retrieval and knowledge systems** · [K-GEN](../docs/knowledge-register.md#k-gen) · [K-DATA](../docs/knowledge-register.md#k-data)

Track corpus rights, index and source revisions, provenance, access enforcement and freshness. Define retrieval quality and coverage separately from grounding and answer relevance when generation is present. Define behavior for absent, stale, conflicting or inaccessible evidence.

**Verify.** Check retrieval and access independently of answer quality. Verify that revoked or out-of-scope material stays inaccessible and that missing evidence produces the agreed fallback. A comparator result alone supplies no evidence for those criteria.

ARES evaluates retrieved-context relevance, answer faithfulness and answer relevance as separate dimensions. Breck et al. describe input anomalies and training–serving skew. The framework uses these findings to define separate evaluation and input-readiness checks, and adds retrieval access checks as a local safeguard. [S-GEN](../docs/references.md#s-gen) · [S-DATA](../docs/references.md#s-data) · [K-GEN](../docs/knowledge-register.md#k-gen)

## MODAL

**Multimodal behavior** · [K-MODAL](../docs/knowledge-register.md#k-modal)

Define supported modality combinations, alignment and pairing assumptions, availability and relevant representation gaps. Specify the behavior when a modality is missing, mismatched or degraded.

**Verify.** Compare appropriate individual and combined paths under representative conditions and failures. Limit the accepted use to supported combinations and conditions.

The image–text study associated training distribution with robustness in its setting. The framework uses that observation to motivate checks on supported combinations and records the limits of transfer. [S-MODAL](../docs/references.md#s-modal)

## AUTH

**Runtime action authority** · [K-AUTH](../docs/knowledge-register.md#k-auth) · [K-RISK](../docs/knowledge-register.md#k-risk)

Enforce identity, scope, current state and required human approval at the execution boundary outside the model. Bound execution time, retries and side effects. Provide auditable decisions, safe interruption and recovery.

**Verify.** Use authorized inert cases to check denied authority, expired approval, repeated requests and interrupted actions. Inspect audit evidence and recovery. A correct recommendation supplies no action authority.

Tool misuse and excess privileges are distinct risks. The framework uses contextual risk guidance to set externally enforced execution limits and approval checks. [S-AUTH](../docs/references.md#s-auth) · [S-RISK](../docs/references.md#s-risk)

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

**Verify.** Compare actual operational observations with the agreed criteria for the deployed revision. Record limits and residual risk. Keep business outcome claims separate and identify their comparison and measurement design.

Google’s SRE guidance uses service indicators and time windows to evaluate reliability objectives. AWS guidance addresses recovery from failures. The framework uses operational observations for the reliance decision and asks for separate measurement evidence for business outcomes. [S-PROD](../docs/references.md#s-prod) · [K-PROD](../docs/knowledge-register.md#k-prod)

## CHANGE

**Change, recovery and retirement** · [K-CHANGE](../docs/knowledge-register.md#k-change)

Identify which consumers, permissions, artifacts and accepted decisions depend on a changed input, interface, operating condition or assumption. Plan proportionate revalidation and continuity. For retirement, account for migration, retained assets, retention or authorized disposal, revocation and handover.

**Verify.** Follow dependencies in both directions and check that changed evidence leads to an explicit disposition of affected decisions. Verify applicable migration or recovery, revocation, retention or disposal and ownership handover before closing continuing obligations.

Lifecycle guidance places AI work within the broader system lifecycle. ML maintenance research identifies dependency and feedback risks that inform the framework’s change review. [S-CHANGE](../docs/references.md#s-change) · [Delivery and maintenance evidence](../docs/references.md#delivery-and-maintenance-evidence)

## ADOPT

**Applicability and accountable adoption** · [K-ADOPT](../docs/knowledge-register.md#k-adopt) · [K-FLOW](../docs/knowledge-register.md#k-flow)

Use the [unified adoption entry point](../docs/project-adoption.md) to select applicable guidance, resolved versions, owners and verification boundaries. Record the common core and overlays, consequential exclusions and reasons, and reassessment triggers. For existing projects, inventory the current state and assign gaps, migrations and unresolved obligations before accepting transition.

Before a material engineering decision, verify the applicable authoritative source or reuse recorded verification when its relevance and currency still hold. Record the source version or edition, section, verification date, applicability and limits. Recheck when the relevant capability, risk, obligation or source changes.

**Verify.** Review the selected pins, obligations and exact candidate against the recorded applicability and evidence. Check that technical and non-technical stakeholders receive the relevant evidence, limitations, risks and current maturity in a form they can use to make their decisions. Preserve decisions and limits in the project's existing systems where possible. Repository policy and development-tool permissions remain with the applicable authorities.

Adoption policy addresses scope and approval, while usability guidance addresses what users can do with the procedure. Integration strategy depends on the project’s constraints. [S-ADOPT](../docs/references.md#s-adopt) · [S-FLOW](../docs/references.md#s-flow)
