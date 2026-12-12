# AI/ML systems engineering methodology

This guide is part of the v3.0.0 development candidate. The [migration inventory](../docs/migration.md) explains its relationship to v2.1.0, which remains available as the stable edition.

Start with the decision or work the system must support, the people affected and the consequences of failure. Describe the current workflow and what improvement would justify changing it. Use that context to compare architecture choices, select the applicable engineering requirements and agree on evidence before asking anyone to rely on the system. [Requirements and lifecycle sources](../docs/references.md#s-req) · [Architecture and trade-off sources](../docs/references.md#s-arch)

The unit of engineering is the delivered system in its intended operating conditions. Product quality guidance covers ICT components beyond a model, and the ML Test Score paper includes tests and monitoring for production ML. The framework uses these findings to assess the whole workflow, including people and handoffs, interfaces, data, infrastructure, fallback and recovery. Reliance requires evidence for applicable contracts, safeguards and intended outcomes. [Product quality and production testing sources](../docs/references.md#s-eval)

## Use the guide

| If you need to decide… | Start here |
| --- | --- |
| How the framework applies to a new or existing project | [Unified project adoption](../docs/project-adoption.md) |
| Which requirements apply and how much evidence they need | [Profiles and applicability](profiles.md) |
| What engineering work to do next or reopen | [Lifecycle and dependencies](lifecycle.md) |
| What the system or project must demonstrate | [Requirements catalogue](requirements.md) |
| How to assess evidence and make an accountable decision | [Verification and acceptance](verification-and-acceptance.md) |
| How to use existing artifacts to demonstrate an obligation | [Engineering evidence](evidence.md) |

Use the [knowledge register](../docs/knowledge-register.md) for the design rationale and the [reference register](../docs/references.md#engineering-sources-for-issue-10) for the underlying findings and their limits.

## Foundational principles

This summary describes the [approved principles](../docs/knowledge-register.md#foundational-principles) that apply throughout the work.

- **Research-driven methodology.** Use relevant evidence and make clear where the framework adapts it to an engineering problem. Revisit sources when their applicability changes.
- **Integrated system engineering.** Judge the whole workflow, including human decisions and failure paths.
- **Technology and vendor independence.** Describe observable behavior and replaceable contracts. Track concrete versions in project evidence.
- **Adaptive practice.** Select activities by capability and operating context, and revisit the selection after changes.
- **Risk-proportionate requirements.** Scale depth and independence with consequences, uncertainty, exposure and reversibility. Preserve applicable safeguards.
- **Evidence-driven verification.** Set decision criteria in advance and retain observations, limits and accountable decisions for the candidate assessed.
- **Minimal documentation overhead.** Use existing records wherever they provide verifiable evidence. Adapt, combine, replace or omit every engineering template.
- **Unified adoption.** Prepare applicable engineering and governance decisions through one entry point. External adopters retain their own tools, governance and authorities.

This guide addresses technical system behavior, including runtime action authority. Applicable repository and development-agent policies still govern how work is performed and who may approve it. Following the guide does not confer approval, certification or readiness.
