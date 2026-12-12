# AI/ML Engineering Framework

The AI/ML Engineering Framework helps teams design, verify, deliver and operate AI/ML systems. It draws on published research and engineering practice to connect software, data, models, infrastructure and operations to the system's intended use. Teams choose requirements and checks that fit their system and its risks, across tools, vendors and architectures.

Use it for predictive ML, deep learning, generative AI, agentic AI, multimodal AI and systems that combine these capabilities. Select applicable requirements based on what the system does, who is affected and the consequences of failure. Combine [capability profiles](framework/profiles.md) when system components interact.

Start with [project adoption](docs/project-adoption.md) or explore the [engineering methodology](framework/README.md). See [release status](#release) before adopting an edition.

## Engineering methodology

```mermaid
flowchart TB
    accTitle: Integrated AI/ML engineering methodology
    accDescr: Intended outcomes, engineering and verification inform each other. Operational deployment requires authorization. Operational evidence feeds back into engineering and informs change or retirement. Shared concerns apply throughout.
    subgraph Practice["Integrated AI/ML engineering methodology"]
        Direction["Intended outcomes, research and requirements"]
        subgraph Engineering["Integrated system architecture and engineering"]
            direction TB
            Software["Software<br/>engineering"]
            Data["Data<br/>engineering"]
            Predictive["Predictive ML<br/>and deep learning"]
            Generative["Generative AI"]
            Agentic["Agentic AI"]
            Multimodal["Multimodal AI"]
            Infrastructure["Cloud and<br/>infrastructure"]
            DevOps["DevOps"]
            MLOps["MLOps"]

            %% Invisible links align the domain boxes.
            Software ~~~ Generative ~~~ Infrastructure
            Data ~~~ Agentic ~~~ DevOps
            Predictive ~~~ Multimodal ~~~ MLOps
        end
        Verify["Integrated verification and acceptance"]
        Operate["Deployment, monitoring and operational reliance"]
        Change["Change, recovery or retirement"]
        Direction <--> Engineering
        Engineering <--> Verify
        Verify -->|Operational deployment authorized| Operate
        Operate -->|Feedback and continuous improvement| Direction
        Operate --> Change
        Change -->|Reassess affected decisions| Direction
    end
    Practice -.- Shared["Cross-cutting concerns<br/>Security · Privacy · Risk · Reliability · Accessibility<br/>Governance · Quality · Evidence · Accountability"]
```

Engineering activities can overlap, and new evidence can reopen earlier decisions. The [decision criteria](framework/verification-and-acceptance.md#decision-criteria) distinguish release, deployment and ongoing operation. Deployment for operational use requires accepted integrated verification and intended-use validation for the exact version being deployed. [Controlled validation deployments](framework/verification-and-acceptance.md#controlled-validation-deployments) require separate authorization and defined limits. Plan [recovery and retirement](framework/requirements.md#change) around the people, evidence and obligations affected.

### Foundational principles

- Start from the problem and available research. Assess the whole workflow, including the people, components and failure paths.
- Specify observable behavior and replaceable interfaces. Adapt the work to capabilities and operating conditions, and scale verification to risk.
- Agree on criteria and link each acceptance decision to evidence for the exact candidate. Preserve meaningful failures and limitations.
- Reuse existing project records. Adapt the optional examples when they help.

The [design rationale](docs/knowledge-register.md#foundational-principles) explains the principles. The [research references](docs/references.md#engineering-research-continuity) describe what the sources support and how the framework applies them.

## Adopt the framework

- **New projects.** Define the intended use, affected people and success criteria. Select the applicable requirements and verification depth. Use [existing project evidence](framework/evidence.md) to connect criteria, results and accountable decisions.
- **Existing projects.** Record the current release and approvals, then compare the proposed edition against that baseline. Use the [migration guide](docs/migration.md#what-changes-for-adopters) to decide which evidence remains valid, what needs rechecking and how to restore the accepted baseline.

The [adoption guide](docs/project-adoption.md) explains how to select a release or assess a preview. The [migration crosswalk](docs/migration.md#template-crosswalk) connects each retired form to current evidence guidance and its original v2.1.0 file.

<a name="engineering-and-governance"></a>

## Centralized Engineering and Governance Ecosystem

Three complementary frameworks support projects covered by the account policy:

| Framework | What it covers |
| --- | --- |
| [AI/ML Engineering Framework](framework/README.md) | How to design, verify, deliver and operate AI/ML systems and document the evidence for engineering decisions. |
| [Centralized Repository Governance](https://github.com/chathuranga-sudusinghe/.github) | Repository review, security and publication for projects within the account policy's scope. |
| [AI Agent Governance Framework](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework) | Permissions, safeguards and human oversight for AI tools used in engineering work. |

```mermaid
flowchart TB
    subgraph ECO["Centralized Engineering and Governance Ecosystem"]
        EF["AI/ML Engineering Framework<br/>Architecture · Methodology · Evidence"]
        AG["AI Agent Governance Framework<br/>AI Assistance · Authority · Safeguards"]
        CG["Centralized Repository Governance<br/>Policies · Security · IP · Releases"]

        EF --> UA
        AG --> UA
        CG --> UA

        UA["Unified Project Adoption"]
        UA --> AP["Applicability Assessment"]
        AP --> VR["Version Resolution and Compatibility"]
        VR --> PV["Project-specific Integration and Verification"]
    end

    PV --> NP["New Projects"]
    PV --> EP["Existing Projects"]

    NP --> IS["Integrated AI Systems Engineering"]
    EP --> IS
```

The [unified adoption guide](docs/project-adoption.md#decide-what-applies) helps teams decide which guidance applies. An [optional resolver](docs/project-adoption.md#read-only-resolver) can automatically discover stable releases and verify their tag and commit identities. Teams check the selected versions for compatibility and decide how to apply and verify the relevant requirements and controls.

New projects establish an initial baseline. Existing projects compare the proposed versions with their current baseline and decide what evidence and controls to recheck. Adoption and activation require explicit approval, and enforcement depends on controls the project configures and verifies.

External teams can adopt the engineering methodology independently under their own policies. The [repository adoption record](docs/adoption.md#governing-baselines) lists the versions used here and distinguishes approved baselines from pending changes.

<a name="release"></a>

## Releases and contributions

- **v3.0.0.** See the [changelog](CHANGELOG.md#300---2026-12-12) and [migration guide](docs/migration.md#what-changes-for-adopters). The [v3.0.0 release page](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/releases/tag/v3.0.0) becomes available upon publication. [Issue #18](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/issues/18) tracks release preparation under [Issue #10](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/issues/10).
- **v2.1.0.** See the [published release](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/releases/tag/v2.1.0) and its [commit-pinned release tree](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/tree/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0).

Use the [contribution guide](CONTRIBUTING.md) to report documentation problems or propose changes. Follow the [security policy](SECURITY.md) for private reporting.

<a name="ai-assisted-development"></a>

### Authorship and review

Chathuranga Sudusinghe created and maintains the framework and leads its research and engineering decisions. AI tools assisted with implementation, drafting, documentation checks and supplementary technical review. Independent human reviewers assessed specific changes, as documented in the [review record](docs/adoption.md). See the [current AI-use declaration](AGENTS.md) and the [v2.1.0 disclosure](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/AI_USAGE.md).

## Licensing

The v3.0.0 project material is licensed under the [Apache License 2.0](LICENSE). See [NOTICE](NOTICE) for copyright and historical attribution.

The published v2.1.0 edition retains its original [MIT](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/LICENSE-CODE-MIT) and [CC BY 4.0](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/LICENSE-DOCS-CC-BY-4.0) terms.

## Attribution

For material from the historical edition, preserve applicable notices and change indications. Its original notice gives this attribution:

> Based on the Enterprise AI/ML Engineering Framework by Chathuranga Sudusinghe.

Use [CITATION.cff](CITATION.cff) to cite the v3.0.0 edition. When citing development material, include the exact revision. The [historical citation](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/CITATION.cff) records the published v2.1.0 edition.

## Disclaimer

This repository provides general educational and engineering guidance. It is provided without warranties and should be reviewed against the needs, policies, controls, and laws applicable to each project and organization.
