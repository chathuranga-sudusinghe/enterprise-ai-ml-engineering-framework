# AI/ML Engineering Framework

The AI/ML Engineering Framework is a research-driven, adaptive methodology for designing, verifying, delivering and operating AI/ML systems. It brings software, data, AI, infrastructure and operations together around the intended use and the evidence needed to rely on the delivered system. It is technology-independent, so teams can apply the same engineering criteria across different tools, vendors and architectures.

Use it for predictive ML, deep learning, generative AI, agentic AI, multimodal AI and systems that combine these capabilities. Select applicable requirements based on what the system does, who is affected and the consequences of failure. Combine [capability profiles](framework/profiles.md) when system components interact.

**Start with [project adoption](docs/project-adoption.md) or explore the [v3 development methodology](framework/README.md).**

## Engineering methodology

```mermaid
flowchart TB
    accTitle: Centralized AI/ML engineering methodology
    accDescr: Outcomes, integrated engineering and verification inform one another. Authorized operations feed lessons back into the work. Shared concerns apply throughout.
    subgraph Practice["Centralized AI/ML engineering methodology"]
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
        Operate["Authorized deployment, operations and monitoring"]
        Direction <--> Engineering
        Engineering <--> Verify
        Verify --> Operate
        Operate -->|Feedback and continuous improvement| Direction
    end
    Practice -.- Shared["Cross-cutting concerns<br/>Security · Privacy · Risk · Reliability · Accessibility<br/>Governance · Quality · Evidence · Accountability"]
```

Engineering activities can overlap and decisions reopen as evidence changes. Deployment for operational use requires accepted integrated verification and intended-use validation for the exact candidate. Separately authorized [controlled validation deployments](framework/verification-and-acceptance.md#controlled-validation-deployments) can collect evidence within bounded conditions.

### Foundational principles

- Start from the problem and available research. Assess the whole workflow, including the people, components and failure paths.
- Specify observable behavior and replaceable interfaces. Adapt the work to capabilities and operating conditions, and scale verification to risk.
- Agree on criteria and link each acceptance decision to evidence for the exact candidate. Preserve meaningful failures and limitations.
- Reuse existing records and keep templates optional. Use one adoption entry point for the engineering and governance decisions that apply.

The [knowledge register](docs/knowledge-register.md#foundational-principles) records the approved principles and design rationale. The [reference register](docs/references.md#engineering-research-continuity) identifies source findings, how they informed the methodology and where their evidence is limited.

## Adopt the framework

- **New projects.** Define the intended use, affected people and success criteria. Select the applicable requirements and verification depth. Use [existing project evidence](framework/evidence.md) to connect criteria, results and accountable decisions.
- **Existing projects.** Record the current release and approvals, then compare the proposed edition against that baseline. Use the [migration guide](docs/migration.md#what-changes-for-adopters) to decide which evidence remains valid, what needs rechecking and how to restore the accepted baseline.

Follow the [unified adoption guide](docs/project-adoption.md) to resolve published releases or record an unreleased review separately. Use your own engineering records or adapt the optional adoption examples. The [migration crosswalk](docs/migration.md#template-crosswalk) links each retired form to current evidence guidance and its original v2.1.0 file.

## Engineering and governance

This framework defines what the delivered system must demonstrate. Where applicable, [Centralized Repository Governance](https://github.com/chathuranga-sudusinghe/.github) governs repository review and publication, and the [AI Agent Governance Framework](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework) governs development-assistant use and oversight.

External teams can adopt the engineering methodology under their own governance. This repository records its [exact pins, approvals and activation status](docs/adoption.md#governing-baselines) in the adoption record.

<a name="release"></a>

## Releases and contributions

- **Stable release.** [v2.1.0](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/releases/tag/v2.1.0), with its [immutable release tree](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/tree/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0).
- **In development.** v3.0.0 under [Issue #10](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/issues/10). See the [changelog](CHANGELOG.md) and [compatibility and versioning guidance](CONTRIBUTING.md#framework-versioning).

Use the [contribution guide](CONTRIBUTING.md) to report documentation problems or propose changes. Follow the [security policy](SECURITY.md) for private reporting.

### AI-assisted development

Development is human-led and AI-assisted. Accountable humans review and approve changes. See the [current AI-use declaration](AGENTS.md) and the [v2.1.0 disclosure](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/AI_USAGE.md).

## Licensing

- **Code, scripts, and automation files:** MIT License. See [LICENSE-CODE-MIT](LICENSE-CODE-MIT).
- **Documentation, framework text, templates, checklists, diagrams, and case studies:** Creative Commons Attribution 4.0 International (CC BY 4.0). See [LICENSE-DOCS-CC-BY-4.0](LICENSE-DOCS-CC-BY-4.0).

See [NOTICE](NOTICE) for the repository's licensing and attribution summary.

## Attribution

When adapting or reusing the documentation, use the following attribution from the v2.1.0 notice and indicate material changes:

> Based on the Enterprise AI/ML Engineering Framework by Chathuranga Sudusinghe.

See [CITATION.cff](CITATION.cff) for citation metadata.

## Disclaimer

This repository provides general educational and engineering guidance. It is provided without warranties and should be reviewed against the needs, policies, controls, and laws applicable to each project and organization.
