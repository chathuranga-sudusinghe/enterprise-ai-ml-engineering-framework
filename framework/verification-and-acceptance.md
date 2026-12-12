# Verification and acceptance

Verification asks whether the system meets stated criteria. Intended-use validation asks whether people can rely on it for the specified work under the stated conditions. The framework keeps component, interface, workflow and system results distinct when applying product quality and production testing guidance. [Product quality and production testing sources](../docs/references.md#s-eval)

Service indicators and observation windows support reliability judgments for the period measured. For business outcome claims, the framework also asks for a measurement design that addresses attribution. [Service-objective guidance](../docs/references.md#s-prod) · [Project rationale for separate outcome claims](../docs/knowledge-register.md#k-prod)

## Plan and assess evidence

Before confirmation, identify the [applicable requirements](profiles.md), candidate and environment, supported use, accountable decision maker and verification method. Define success, failure and stop criteria, including units, conditions, populations, slices, guardrails and uncertainty where relevant. Agree how evidence will be collected within applicable permissions, and which decisions require independent review.

For each criterion, record the expected behavior, assessed revision, method and conditions, observed result, and limits. Use distinct statuses for pass, fail, unavailable and justified inapplicability. Retain negative and superseded results and link them to the affected requirements and decisions. Existing project artifacts can satisfy this evidence chain without a prescribed template.

An accountable decision maker records the exact revision, scope and conditions of the disposition. Accept only the supported scope. Defer, return for correction, or stop the affected use if a prerequisite or critical safeguard fails or lacks evidence. Where an authorized exception is available, record its rationale, remaining risk, authority, bounds and reassessment trigger. An exception cannot bypass a binding safeguard. After a correction or scope change, recheck affected criteria and preserve the earlier decision.

Assign responsibility by decision. Identify who represents the intended users, who can accept technical and residual risk, who can authorize release and target exposure, and who owns ongoing reliance. Identify who produces and who reviews the evidence. A person may hold several responsibilities where policy and risk permit it. Record required independent review and keep it separate from implementation.

## Decision criteria

| Decision | Evidence needed to proceed | If the evidence fails or is missing |
| --- | --- | --- |
| Requirements and design | [REQ](requirements.md#req), [ARCH](requirements.md#arch), [RISK](requirements.md#risk) and [ADOPT](requirements.md#adopt) establish intended use, measurable criteria, options, applicable requirements, design boundaries, verification plan and residual risk. Document input feasibility where the design depends on it. | Reopen scope, assumptions or architecture before depending on the proposed design. |
| Input and integration readiness | Applicable [DATA](requirements.md#data) and [INT](requirements.md#int) criteria establish permitted usable inputs, traceable dependencies, revision identity and integration contracts. | Correct the input or integration issue, or constrain the supported conditions and recheck. |
| Comparator or experiment acceptance | Applicable [EXP](requirements.md#exp) and [EVAL](requirements.md#eval) criteria establish a credible comparator, comparable conditions and limits on conclusions. | Correct the comparison, obtain additional evidence or retain only an exploratory claim. |
| Integrated verification and intended-use validation | [EVAL](requirements.md#eval), [INT](requirements.md#int), [RISK](requirements.md#risk) and applicable overlays establish the exact candidate's contracts, safeguards, workflow performance and intended-use criteria. Check applicable adversarial resilience, accessibility, notices and recourse in the integrated workflow. | Return to the affected requirement or activity. Strong component results cannot compensate for a failed consequential system criterion. |
| Release acceptance | Applicable verification results, [REL](requirements.md#rel) evidence, known limitations and identified approval establish whether an artifact can be distributed or promoted. | Hold the release or reassess the distribution scope, artifact and evidence. |
| Deployment authorization | For operational use, the exact candidate needs accepted integrated verification and intended-use validation under [EVAL](requirements.md#eval), plus release acceptance when a formal release applies. [DEP](requirements.md#dep) establishes target readiness, permissions, exposure, health and recovery. For validation only, assess readiness against the [controlled validation criteria](#controlled-validation-deployments). | Hold or pause deployment if the applicable prerequisites are missing or fail. Recover if exposure conditions fail. |
| Operational acceptance | [OPS](requirements.md#ops) observations for the deployed revision over the agreed window justify reliance within operating bounds, with responders and residual risks identified. Confirm applicable alert-path checks and maintenance decision triggers. | Defer reliance, limit exposure or recover. Reopen design or operational criteria as appropriate. |
| Change or retirement | [CHANGE](requirements.md#change) establishes impact, revalidation, continuity, revocation, asset disposition and handover where applicable. Match new evidence and authorizations to the exact candidate before promoting a changed data, model or index revision. | Keep continuing obligations open. Hold affected promotion until the applicable decisions are resolved. |

Review related decisions together when convenient and preserve their distinct dispositions. A release can be accepted while deployment to a particular environment remains unauthorized. A successful rollout can precede the observation needed for operational acceptance.

### Controlled validation deployments

Authorize a validation deployment separately when evidence must be collected in the target environment or a representative one. Record the exact revision, validation objectives, environment, permitted participants and data, exposure and time limits, safeguards, monitoring, stop and recovery criteria, and accountable authorization. Require evidence that the critical safeguards for the validation scope work before exposing participants or systems. Keep the authorized use within those limits and return the observations to the integrated verification and intended-use decision. Operational use requires a separate deployment decision after intended-use acceptance and any applicable release acceptance.

## Protected evaluation

Apply this procedure when development or candidate selection could bias an independent confirmation. Research on model selection supports the bias concern. The access record and reconfirmation rules are the framework’s response to F07 and apply through [EXP](requirements.md#exp) and [EVAL](requirements.md#eval). [Experimentation and model-selection sources](../docs/references.md#s-experiment) · [Approved protected evaluation design](../docs/knowledge-register.md#protected-evaluation-design)

1. Use development evidence to choose and refine the system. Before independent confirmation, identify the candidate revision, protected holdout or prospective observation window, access and decision authorities, metrics, slices, limits, and stopping and reuse conditions.
2. Protect the inputs and results against premature exposure. Record who could access which information and when, actual exposures and any permitted use. Record the identity and conditions of the protected evidence without distributing restricted material.
3. Check the exposure history before relying on a result. If a protected result informs further selection, optimization or criteria changes, preserve the exposure record and classify the affected claim as exploratory. If independence cannot be established, withhold the confirmatory claim.
4. Obtain independent confirmation for the affected claim using an appropriate new holdout or prospective window under authorized conditions, or narrow the claim to the evidence available. Revisit any downstream acceptance that relied on the original result. Preserve both the earlier result and the new disposition.

## Documentation walkthroughs

These illustrative cases check how the written criteria lead to a decision. They supply no runtime, model, deployment or operational evidence.

### F01 evidence for distinct obligations

Assume a retrieval assistant generates answers, can request an external action and exchanges messages through a declared tool protocol. Assume an experiment record reports an improvement over a comparator. The legacy rule crosswalk maps rule 11 to ARCH and EXP, rule 12 to RAG, DATA and EVAL, rule 13 to GEN, EVAL and RISK, rule 14 to AUTH, and rule 15 to PROTO, INT and AUTH. [Rule crosswalk](../docs/migration.md#rule-crosswalk)

With no retrieval access check, no generation fallback check, no denied-action audit and no peer compatibility evidence, [RAG](requirements.md#rag), [GEN](requirements.md#gen), [AUTH](requirements.md#auth) and [PROTO](requirements.md#proto) each have unavailable evidence. The comparator result can inform the complexity decision. It leaves integrated acceptance of those behaviors open. Record and resolve each gap separately.

### F05 decisions after combining or skipping activities

Assume a fixed-model retrieval workflow combines intended-use, risk and input-readiness discussion and makes no comparative experiment claim. Record the success and risk decision against REQ, ARCH and RISK, and separately record authorized corpus readiness against DATA. Skip comparative experiments with a documented reason. Keep retrieval, intended-use and safeguard checks. If source permissions change later, return to input readiness, retrieval access and affected acceptance. The order and grouping of meetings do not change these prerequisites.

### F07 reuse of a protected result

Assume reviewers see protected results for candidate A and use them to select candidate B. The exposure changes the use of that evidence. Record who saw the results, the affected claim and the selection decision. The evidence is exploratory for the affected claim. Defer confirmatory acceptance of B pending independent evidence or limit the claim and reconsider any decision that relied on confirmation. Rerunning on the exposed holdout does not restore independence.

### Release, deployment and reliance

Assume a reviewed artifact is approved for distribution, but the destination lacks evidence that recovery works under its configuration. Record release acceptance and withhold deployment authorization. Once the applicable recovery evidence is supplied and rollout is authorized, assess operational reliance over the agreed window. A processing-time improvement supports an efficiency claim in that window. An improvement to the underlying business outcome needs its own evidence.

Assume an internal workflow has no formal release step and still lacks intended-use evidence. A controlled deployment may collect that evidence under separately approved safeguards, exposure limits and stop criteria. Withhold authorization for operational use until integrated verification and intended-use validation are accepted for the candidate and the target meets deployment readiness criteria. Assess ongoing reliance after the authorized rollout.

### Security evidence at deployment

Assume a candidate passes its functional checks. Its dependency review records an unresolved vulnerability, and its target service identity has write access where the approved design permits only reads. Handle the affected dependency version under [INT](requirements.md#int) and record the excess permission against the [RISK](requirements.md#risk) access criterion. Withhold deployment under [DEP](requirements.md#dep) while that critical access control fails. Reassess the exact configuration after correction and check the required secret handling and security logs using redacted evidence.

### Tool output and action authority

Assume an authorized test supplies inert tool output containing a request outside the current approval. Check that the workflow handles the output as data and that the [AUTH](requirements.md#auth) boundary denies the proposed action without side effects. If the test cannot establish denial or a persisted copy later changes execution behavior, keep acceptance open for that affected scope. Recheck the corrected candidate with the relevant scope, approval and recovery criteria.
