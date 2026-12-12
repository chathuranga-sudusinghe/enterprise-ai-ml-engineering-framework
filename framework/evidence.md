# Engineering evidence

Use the [applicability profiles](profiles.md) to select obligations and the [decision criteria](verification-and-acceptance.md#decision-criteria) to decide what evidence is sufficient. Reuse the records your team already maintains. A requirement in a backlog, a design decision, a test result and an approval can form one reviewable chain. A single record can also work when it carries the same information. [Evidence design rationale](../docs/knowledge-register.md#evidence-without-a-prescribed-format)

## Build the evidence chain

1. Identify the applicable [requirement family](requirements.md) and the project criterion that makes the particular obligation checkable. Link the need, source and applicability rationale where consequential.
2. Link the design or implementation and identify the candidate revision, including the relevant versions of inputs, configuration and environment. State the method and expected result in advance where confirmation is required.
3. Record what happened under the stated conditions, including important failures, missing evidence and limits. Preserve the result with enough context for an authorized reviewer to assess it.
4. Link the accountable decision, reviewer and date, scope, conditions and follow-up trigger. Keep the responsible person, backup or escalation route and deadlines for open actions where needed. Retain superseded decisions so a changed input, interface or configuration can be traced to the claims that need rechecking.

Resolve links in both directions. A test result should identify the criterion it addresses. A criterion should lead a reviewer to the result and the decision it supports. Keep records accessible to their authorized reviewers and redact secrets and sensitive data from shared evidence.

## Reuse evidence at each decision

| Decision or obligation | Examples of existing evidence | What to inspect |
| --- | --- | --- |
| Intended use, design and risk | Stakeholder brief, backlog, architecture views, design decision and risk register | Defined population and outcome, alternatives, measurable quality scenarios, trust boundaries, safeguards, residual risk and decision owner |
| Data and knowledge readiness | Source catalogue, access decision, schema and data-quality reports, lineage records | Source and split identity, collection and label assumptions, rights, freshness, coverage, defects and recovery limits |
| Comparator and experiment | Baseline decision, experiment tracker and comparison report | Credible comparator, comparable conditions, settings and revisions, variation, exceptions and uncertainty |
| Integrated verification and intended-use validation | Build and contract results, evaluation record, workflow checks and review decision | Exact candidate and applicable criteria, critical safeguards, intended conditions, adverse cases, and missing evidence |
| Release acceptance | Review record, package manifest, provenance, release notes | Approved artifact identity, verification, compatibility, migration implications and limitations |
| Deployment authorization | Environment inventory, rollout plan, recovery rehearsal and change approval | Applicable prerequisites, target configuration and permissions, exposure limits, stop conditions and recovery. Record controlled validation separately. |
| Operational acceptance | Monitoring history, service objectives, incident records and reliance decision | Deployed revision, observation window, coverage, responders, cost and reliability limits. Link separate evidence for business outcomes. |
| Change, retirement or adoption | Impact review, recovery record, asset inventory, adoption decision and approval history | Affected decisions, active and proposed pins, revalidation, continuity, permissions and asset disposition as applicable |

For input evidence, link permitted training, evaluation and serving uses separately when they differ. A source manifest or validation report can identify necessary personal data fields and destinations, duplicates, label ambiguity, split boundaries, target or temporal leakage risks and alignment between training and serving definitions. Link checks on what prompts, retrieved context, tool calls and logs retain or disclose where relevant. Use redacted evidence rather than copying protected inputs.

For release and recovery, reuse records that name the responsible person, consulted specialists and affected users. Link the run or build specification, artifact and target configuration, prior versions and compatible data, tested backups or restore evidence, recovery objectives, and applicable communication and post-incident follow-up. Record when each decision was made and who can reopen it.

For a user-facing workflow, link the accessibility criteria and representative checks, plus any notices about intended use, AI involvement, material limitations and recourse. Record the versions and audiences covered. For systems exposed to adversarial inputs, link the relevant threat and the evidence that outputs, retrieval, tool calls and permission boundaries behaved within the approved criteria.

For ongoing reliance, a runbook and an alert rehearsal can show the intended and actual destination, acknowledgement and escalation. To assess a refresh or retraining decision, link the trigger and its triage, previous and proposed revisions, affected validation evidence and the decision to hold or promote. Preserve protected confirmation and the recovery reference.

For development-assistant disclosure, use the applicable [project adoption procedure](../docs/project-adoption.md#instructions-and-community-defaults) and governing authority. Existing review and disclosure records can identify material assistance, retained outputs, human checks, security or rights concerns, unresolved limitations and the accountable decision. Review what is safe to share before linking evidence. Runtime security evidence follows the engineering requirements.

Context matters when selecting measures. Specify the population, conditions, units, observation window and decision threshold. For example, a service owner can set a latency target for a named workflow and expected load, and separately check recovery within the time available to affected users. A population-level accuracy result cannot establish acceptable errors in a consequential slice. Use the agreed limits and uncertainty to state how far the result supports the decision. [System evaluation sources](../docs/references.md#s-eval) · [Operational evidence sources](../docs/references.md#s-prod)

### Choose measures and decision thresholds

| Question | Example measures | Basis for a threshold |
| --- | --- | --- |
| Does the workflow improve on current practice? | Time saved, loss avoided, successful completions | Agree on a meaningful change and a credible comparison. Record how the measurement addresses attribution and uncertainty. |
| Does the model meet task-specific needs? | Ranking recall at a review depth, classification precision and recall at an operating point, forecast error and interval coverage, groundedness or citation accuracy | Use the intended workflow, comparator, operating conditions and error costs. Check consequential slices and define critical-error limits separately. |
| Can the service operate within its constraints? | Availability, timeout rate, upper-percentile latency, cost per request or outcome | Use service objectives, expected load, fallback and unit-cost budgets. Record warning and critical thresholds with a response owner. |
| Is the evidence still valid? | Missingness, freshness, schema failures, distribution change, serious safety failures | Define when a change invalidates an assumption, triggers investigation or requires a stop. Identify the affected claims and the evidence needed to resume. |

Record why each threshold applies and what change requires review. Mark provisional thresholds and the evidence needed to finalize them. Capture likelihood and impact where used to select risk depth. Keep the metric definition, comparator, assessment window and reviewer with the decision. For reproducible comparisons, retain random seeds or explain their limits where they materially affect the result.

## Handle failures and limits

| Evidence status | What to record and do |
| --- | --- |
| Pass | Record the revision and conditions covered. Carry material limits into the decision. |
| Fail | Preserve the result, link the affected criterion and record the consequence. Return for correction or narrow the supported scope under the applicable decision rules. |
| Unavailable | Record the missing evidence, impact, owner, next action and due date or review trigger. Withhold the affected acceptance when a prerequisite or critical safeguard lacks evidence. |
| Inapplicable | Explain why the obligation does not apply and when to reassess that decision. |
| Authorized exception | Link the decision, authority, rationale, scope, limits, residual risk and expiry or reassessment trigger. Preserve binding safeguards. |

Keep development evidence separate from independent confirmation. For protected evaluation, link the candidate and protected evidence identifiers, access and exposure history, criteria, observed result and disposition through records with appropriate permissions. If protected results influence selection, preserve the prior result as exploratory and obtain independent confirmation or narrow the claim. [Protected evaluation procedure](verification-and-acceptance.md#protected-evaluation)

## Worked example

Consider an illustrative internal retrieval assistant with no ability to take actions. Its proposed use is to answer questions from material each employee is authorized to read.

| Link in the chain | Illustrative existing record |
| --- | --- |
| Need and applicability | Backlog item Q-17 records the intended use. [RAG](requirements.md#rag), [DATA](requirements.md#data) and [EVAL](requirements.md#eval) apply to the retrieval and validation claim. |
| Criterion and design | Criterion Q-17a requires a source whose permission was revoked to stay out of the answer and citations. A design decision identifies the permission check and the expected fallback. |
| Candidate and method | A test report identifies illustrative revisions app-r3, index-r2 and access-policy-r4, the test environment and the revoked-access case. |
| Result and limits | In the scenario the answer omits the passage but its citation exposes the restricted title. The result fails Q-17a. The check covers only the recorded revocation case and configuration. |
| Accountable decision | The intended-use approver withholds acceptance for the affected scope, links the defect and assigns a recheck for the corrected revision. Deployment for operational use stays on hold. |

This example describes a possible evidence trail and decision. It records no measured project result. Optional adoption examples and the [unified adoption guide](../docs/project-adoption.md) offer starting points for teams that need them.

## Report outcomes and lessons

For a project report or case example, state the problem, context, constraints, maturity and supported use. Link the design, comparison method, results, adverse findings, limitations and accountable decisions. Explain what changed and what would justify revisiting the decision. Keep measured results, operational observations and business outcomes distinct. Preserve attribution and use only material authorized for the audience.
