# AI/ML systems engineering methodology

This guide describes the v3.0.0 methodology. See the [release status](../README.md#release) before selecting an edition and the [migration guide](../docs/migration.md#what-changes-for-adopters) when moving from v2.1.0.

Start with the decision or work the system must support, the people affected and the consequences of failure. Describe the current workflow and what improvement would justify changing it. Use that context to compare architecture choices, select the applicable engineering requirements and agree on evidence before asking anyone to rely on the system. [Requirements and lifecycle sources](../docs/references.md#s-req) · [Architecture and trade-off sources](../docs/references.md#s-arch)

Assess the delivered system in the conditions where people will use it. Product quality research informs how the framework checks interfaces, data, infrastructure and human handoffs. Production ML research informs how it checks and monitors the system in operation. Include evidence that applicable contracts and safeguards work and that the workflow meets its intended outcomes. [Product quality and production testing sources](../docs/references.md#s-eval)

## Use the guide

| If you need to decide… | Start here |
| --- | --- |
| How to use the framework in a new or existing project | [Project adoption](../docs/project-adoption.md) |
| Which requirements apply and how much evidence they need | [Profiles and applicability](profiles.md) |
| What engineering work to do next or reopen | [Lifecycle and dependencies](lifecycle.md) |
| What the system or project must demonstrate | [Requirements catalogue](requirements.md) |
| How to assess evidence and decide whether to accept the result | [Verification and acceptance](verification-and-acceptance.md) |
| How to show that the project meets a requirement using existing records | [Engineering evidence](evidence.md) |

Use the [knowledge register](../docs/knowledge-register.md) for the design rationale and the [reference register](../docs/references.md#engineering-sources-for-issue-10) for the underlying findings and their limits.

## Foundational principles

The [design rationale](../docs/knowledge-register.md#foundational-principles) explains these principles.

- **Research-driven methodology.** Use relevant evidence and make clear where the framework adapts it to an engineering problem. Revisit sources when their applicability changes.
- **Integrated system engineering.** Judge the whole workflow, including human decisions and failure paths.
- **Technology and vendor independence.** Describe observable behavior and replaceable contracts. Track concrete versions in project evidence.
- **Adaptive practice.** Select activities by capability and operating context, and revisit the selection after changes.
- **Risk-proportionate requirements.** Scale depth and independence with consequences, uncertainty, exposure and reversibility. Preserve applicable safeguards.
- **Evidence-driven verification.** Set criteria in advance. Record the version assessed, the results, their limits and the resulting decision.
- **Minimal documentation overhead.** Use existing records wherever they provide verifiable evidence. Adapt, combine, replace or omit every engineering template.
- **Unified adoption.** Use one adoption review to bring together the engineering decisions and applicable project policies.

The methodology covers system behavior, including the actions it may take at runtime. Follow the project's applicable policies for performing and approving engineering work. Verify readiness against project criteria. Certification follows its own applicable requirements.
