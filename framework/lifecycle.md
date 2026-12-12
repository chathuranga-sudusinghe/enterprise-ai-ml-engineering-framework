# Lifecycle and dependencies

Use the next unresolved engineering decision to choose work. Each activity may occur within a small change or span releases. Teams can work in parallel where interfaces, assumptions and allowed exposure are clear. A decision still needs its applicable evidence even when several activities share a review or a record. This arrangement applies systems lifecycle and integration guidance to the dependencies below. [Lifecycle sources](../docs/references.md#s-req) · [Integration sources](../docs/references.md#s-integration)

Start from [applicable requirements](profiles.md) and use the [acceptance criteria](verification-and-acceptance.md#decision-criteria) at the points where project commitments, distribution, exposure or reliance change. The [requirements catalogue](requirements.md) defines the obligations.

## From discovery to a candidate

| Activity | Inputs and work | Result and feedback |
| --- | --- | --- |
| Frame the intended use | Identify stakeholders, affected groups, the existing process, intended and excluded uses, outcome criteria and failure costs. | A measurable need, boundaries and initial risk criteria. If the outcome cannot be measured, clarify it before committing to a design. See [REQ](requirements.md#req) and [RISK](requirements.md#risk). |
| Explore architecture | Use the intended use and risks to compare current, target and transition designs. Walk through normal, degraded and failure scenarios across people, components and environments. | A justified architecture, an initial validation plan and known assumptions. Reopen scope if feasible options cannot satisfy a material criterion. See [ARCH](requirements.md#arch). |
| Establish input readiness | Check early, with authorization, whether data and knowledge sources meet the proposed use. Examine permitted representative inputs when full originals are unavailable. | A readiness decision with lineage, rights, quality and coverage limits. Change the design or narrow the claim if a required input is unsuitable or unavailable. See [DATA](requirements.md#data). |
| Compare approaches | Define a credible comparator and a comparison contract. For applicable experiments, use development evidence to test the hypothesis that more complexity is worthwhile. | A defensible comparison. Revisit requirements, architecture or inputs if the approaches are incomparable or the improvement does not justify the costs. See [EXP](requirements.md#exp) and [EVAL](requirements.md#eval). |
| Build and integrate | Implement the selected design with versioned contracts, tracking the revisions that determine behavior. Exercise relevant component, workflow and failure paths. | An identifiable, assessable candidate. Return contract failures to integration and material design failures to architecture or scope. See [INT](requirements.md#int). |
| Verify and validate | With an identified candidate and agreed criteria, combine component checks, applicable capability checks and whole-system evaluation. Preserve independent confirmation where required. | A decision about contracts and intended use for this revision. Keep failures and unavailable evidence visible. Reopen affected decisions after correction or evidence exposure. See [EVAL](requirements.md#eval). |

Questions of success and risk begin in discovery and recur when assumptions change. Data readiness has its own prerequisites. In the [legacy gate crosswalk](../docs/migration.md#gate-crosswalk), Gate 2 covers success and risk. Its decision follows from the intended use and design risks, regardless of when input readiness is assessed.

## From candidate to reliance

Canary guidance supports bounded exposure, service-objective guidance supports measuring reliability, and lifecycle guidance covers operation and retirement. The decisions and dependencies below are how this framework applies those ideas. Use the requirement linked in each row for its specific evidence. [Production engineering sources](../docs/references.md#s-prod) · [Lifecycle change sources](../docs/references.md#s-change)

| Activity | Prerequisite | Decision and feedback |
| --- | --- | --- |
| Prepare release | Identified artifact with applicable integration, evaluation and review evidence. | Decide whether it can be distributed or promoted. Resolve candidate or provenance gaps before release. See [REL](requirements.md#rel). |
| Deploy for operational use | Accepted integrated verification and intended-use validation for the exact candidate, plus target-specific readiness. Also require release acceptance where a formal release process applies. | Authorize a bounded rollout to a named environment if health, exposure and recovery criteria are satisfied. Pause or recover if rollout conditions fail. See [EVAL](requirements.md#eval) and [DEP](requirements.md#dep). |
| Operate and assess reliance | Known deployed revision and configuration, appropriate indicators and assigned responders. | Decide whether the system meets reliance criteria over a stated window. Operational evidence may reopen design, limit exposure or require rollback. Track business outcome evidence separately. See [OPS](requirements.md#ops). |
| Change or retire | Known consumers, dependent evidence, retained assets and continuing obligations. | Revalidate affected decisions, verify migration or recovery, or confirm continuity and closure of retirement obligations. See [CHANGE](requirements.md#change). |

A [controlled validation deployment](verification-and-acceptance.md#controlled-validation-deployments) can collect evidence before intended-use acceptance. Obtain authorization for the validation scope, safeguards and exposure limits. Return its findings to integrated verification and intended-use validation before requesting deployment for operational use.

## Combining, skipping and reopening work

- **Combine related work.** One discovery review can cover intended use, a quality scenario and early input readiness. Retain the outcome and prerequisites of each decision.
- **Skip by applicability.** A fixed-model retrieval workflow without model selection can omit comparative model experiments. Its corpus rights, access enforcement, retrieval behavior and intended-use evidence still apply. If using experiments to select a retrieval approach, assess experiment and confirmation requirements for that claim.
- **Reopen affected decisions.** A source permission change reopens data readiness, retrieval access and any workflow decision that relied on the previous permission. If a critical safeguard can no longer be established, suspend the affected reliance or narrow the intended use. Record the successor decision and preserve the earlier evidence.

Record why an activity is inapplicable, which obligations remain and what change would make the decision stale. The [profiles](profiles.md) give rules for that selection. The [documentation walkthroughs](verification-and-acceptance.md#documentation-walkthroughs) show the resulting decisions.
