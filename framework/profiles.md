# Profiles and applicability

Use these profiles through [project adoption](../docs/project-adoption.md) or when an existing project changes. Start from intended and excluded uses, who is affected, the system boundary and what the system actually does. Choose requirements from the [catalogue](requirements.md) and select the depth of verification by risk.

## Common core

Address intended use ([REQ](requirements.md#req)), proportionate architecture ([ARCH](requirements.md#arch)), risk ([RISK](requirements.md#risk)), verification and evidence ([EVAL](requirements.md#eval)), and adoption ([ADOPT](requirements.md#adopt)). EVAL applies to the system decision even if no model is fitted and no experiment is performed. Its protected confirmation provisions apply when selection could bias a confirmatory claim.

Apply the accessibility and user communication criteria wherever people use or are affected by the workflow, including fallback paths where relevant. Where the system processes personal data, use the minimization criteria in [DATA](requirements.md#data) and [RISK](requirements.md#risk). Select adversarial resilience checks according to material exposure, including for predictive systems where relevant.

## Capability overlays

Combine relevant rows. Keep shared requirements and criteria in one place and add checks for interactions between overlays. A capability introduced by a dependency or external service still affects the delivered system. The framework uses capability overlays to apply contextual risk and whole-system quality guidance. Each row links to the requirements and their source evidence. [Risk sources](../docs/references.md#s-risk) · [System quality sources](../docs/references.md#s-eval)

| Select when the system… | Add or extend requirements | Check the interaction |
| --- | --- | --- |
| Depends materially on data, streams or managed knowledge | [DATA](requirements.md#data), [INT](requirements.md#int) | Follow source revisions and quality changes into consumers, decisions and fallback. |
| Uses predictive ML, deep learning or comparative experimentation | [DATA](requirements.md#data), [EXP](requirements.md#exp) when developing or comparing candidates, [EVAL](requirements.md#eval) | Check whether applicable data splits, comparators, selection decisions and confirmation support the claimed scope. A fixed predictive component still needs evidence for its role in the system. |
| Uses generative AI to produce content or structured outputs | [GEN](requirements.md#gen), [EVAL](requirements.md#eval), [RISK](requirements.md#risk) | Check generated behavior, trust boundaries, downstream use and fallback in the surrounding workflow. |
| Retrieves information or grounds output in knowledge sources | [DATA](requirements.md#data), [RAG](requirements.md#rag), [INT](requirements.md#int), [EVAL](requirements.md#eval) | Check retrieval access, integrity, freshness and relevance separately from generation. Add GEN when output is generated. |
| Combines or converts modalities | [MODAL](requirements.md#modal), [DATA](requirements.md#data), [EVAL](requirements.md#eval) | Check missing, mismatched and degraded inputs and the coverage of supported combinations. |
| Performs actions or integrates with tools or peers | [AUTH](requirements.md#auth) for actions, [PROTO](requirements.md#proto) for protocol integration, [INT](requirements.md#int), [RISK](requirements.md#risk) | Check whether contracts preserve permissions, audit and safe recovery across boundaries, including when tool output, peer messages or persisted memory influence actions. Apply AUTH even without a named protocol. |
| Relies on material contracts between components, services or dependencies | [INT](requirements.md#int) | Check version compatibility, integration and failure behavior, including for internal systems. |
| Delivers a distributable or promotable artifact | [INT](requirements.md#int), [REL](requirements.md#rel) | Match reviewed behavior and dependencies to the identified release candidate. |
| Is introduced into an operating environment or relied on over time | [DEP](requirements.md#dep) for introduction, [OPS](requirements.md#ops) for ongoing reliance, [CHANGE](requirements.md#change) for reassessment and exit | Verify target readiness, incident response and recovery. Check applicable alert routes and revalidate changed data, models or indexes before promotion. Carry forward the release decision where applicable. |
| Changes, migrates or retires a system with dependent users, evidence or obligations | [CHANGE](requirements.md#change) | Trace the change to consumers, retained assets and authorization or acceptance decisions. |

Assess exposure and consequences even when none of the specialized AI overlays apply. For example, high-consequence advisory outputs can warrant independent verification and stronger operational controls without invoking runtime action requirements.

## Scale verification by risk

Use exposure, consequence, uncertainty and reversibility to apply contextual risk guidance when selecting verification depth. [Risk sources](../docs/references.md#s-risk) · [Approved risk-proportionality principle](../docs/knowledge-register.md#foundational-principles)

| Consider | Use the answer to select depth |
| --- | --- |
| Who is exposed and how far can a failure spread? | Choose relevant environments, populations, slices, dependency paths and exposure bounds. |
| What could fail and who bears the consequence? | Give critical safeguards separate criteria, include failure and fallback checks, and name the decision authority. |
| How uncertain are the assumptions or measurements? | Seek more representative or independent evidence, limit the claim, or defer reliance when a consequential uncertainty remains. |
| How easily can effects be detected and reversed? | Increase recovery evidence and independent scrutiny when a change is hard to undo or failures are hard to detect. |

For a bounded, reversible change with well-supported assumptions, focused checks and existing evidence can suffice. For wider exposure, uncertain outcomes or hard-to-reverse effects, use more representative conditions, appropriate independent human scrutiny, staged exposure and stronger recovery evidence where applicable. Risk tailoring preserves binding rights, approvals and safeguards.

## Record and revisit the selection

Record the revision and intended use, the requirements and parts of each overlay that apply, and the reasons for significant exclusions. Describe the verification depth, criteria and who can accept the evidence. If evidence is missing, record the impact, who will follow up and the next action. A difficult check still applies when its requirement applies.

For example, an internal fixed-model retrieval assistant can combine the data, generation and retrieval overlays while deferring comparative experiments if there is no experimental claim. It still needs intended-use validation and access checks. If it gains the ability to submit a request, reassess its operating conditions and action authority before enabling that path.

Revisit the selection when intended use, capabilities, data rights, dependencies, operating environment or risk assumptions change. Use existing project records. No profile prescribes a provider, file format, development tool, branch strategy or number of records.
