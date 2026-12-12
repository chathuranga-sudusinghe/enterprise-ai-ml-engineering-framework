# Contributing

Contributions that make the AI/ML Engineering Framework clearer and easier to apply are welcome. Explain the engineering problem and give readers enough evidence to assess the advice.

## Useful contributions

Useful contributions include:

- Documentation improvements
- Clearer explanations of engineering requirements
- Practical improvements to evidence guidance or optional adoption examples
- Short, technology-independent examples of engineering decisions
- Typo, grammar, link, and formatting fixes

For a defect or documentation problem, identify the affected file or section, observed behavior, expected result and impact. For an improvement or feature proposal, explain the use case, suggested change, affected requirements or templates, alternatives and trade-offs. Use a blank issue when the shared form does not fit and the chooser offers that option.

Use the [project security policy](SECURITY.md) for sensitive reports. Keep confidential material out of issues and pull requests. The [adoption record](docs/adoption.md#github-community-templates) identifies the shared issue and pull request templates.

### Project-specific reporting

For unsafe guidance or examples, send a sanitized summary through the private route. Include the affected file or revision, likely impact and a safe example if available. Report issues confined to a third-party system to its maintainer. Use the [code of conduct](CODE_OF_CONDUCT.md) for conduct concerns and escalation.

## Contribution principles

- Explain the engineering decision, the evidence needed to verify it and where the advice applies. Distinguish requirements from optional examples and allow equivalent project records.
- Match claims about maturity, readiness, safety or compliance to the available evidence. Label hypothetical results and state important limits.
- Write original text, cite material sources and preserve required attribution. Respect licensing and copyright.
- In the contribution review or applicable disclosure record, describe material AI assistance and the human checks. Name tools when they clarify the evidence or are required. Follow applicable confidentiality rules.

## Suggested workflow

1. Confirm the issue, acceptance criteria and scope before implementation. External contributors can propose changes from a fork. For work in the upstream repository, use the issue branch confirmed by Chathuranga Sudusinghe.
2. Follow the [repository operating instructions](AGENTS.md). The [adoption record](docs/adoption.md#governing-baselines) identifies the accepted baseline and pending update.
3. Update the affected guidance within scope. Record material sources in the [reference register](docs/references.md), and document checks, results, trade-offs and limits.
4. Target implementation pull requests to `dev` with a non-closing reference to the relevant issue, such as `Refs #10`. Follow the [existing independent human review procedure](docs/adoption.md#owner-verification-of-branch-and-tag-protection) while replacement review activation is pending. Chathuranga Sudusinghe verifies reviews, checks and acceptance before merging or closing the issue. The `main` branch serves approved stable releases.

## Review checklist

Before opening a pull request, confirm that:

- [ ] The change has a clear practical purpose.
- [ ] The change is focused and does not include unrelated edits.
- [ ] Claims are proportionate to the available evidence.
- [ ] No third-party wording has been copied without permission.
- [ ] Framework terminology, lifecycle decisions and evidence references remain consistent.
- [ ] Relevant documentation, templates, or checklists are updated.
- [ ] Examples distinguish observed results from hypothetical outcomes and permit equivalent evidence in other formats.
- [ ] Licensing and attribution requirements are respected.
- [ ] Markdown structure, links, and formatting have been reviewed.

Maintainers may request revisions to improve clarity, scope, evidence, consistency, or licensing compliance.

## Framework versioning

Version numbers identify public releases of the framework and its supporting materials. Classify proposed changes by what adopting projects must do.

| Change | Compatibility impact |
| --- | --- |
| Correction | Wording, links or minor example refinements that preserve the existing obligations, applicability and evidence expectations. |
| Compatible extension | New optional examples or guidance that leaves existing adoption decisions valid. |
| Change requiring migration | Restructured lifecycle decisions or changed requirements, applicability, acceptance or evidence expectations that require adopters to reassess prior decisions. |

The v2.1.0-to-v3.0.0 transition changes how teams select applicable engineering obligations and connect evidence to acceptance decisions. Review the [migration crosswalk](docs/migration.md#legacy-disposition) against the active baseline before adopting a published v3 release. Existing approval and recovery records remain useful within their verified scope.

Prepare the dated changelog and citation for the approved edition. In the release notes, record notable changes, affected versions, migration implications, verification, limitations and licensing. Publish from the accepted commit on `main` under the [release procedure](docs/adoption.md#release-acceptance-and-publication). The [historical versioning guide](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/VERSIONING.md) records the original release-line examples.

## Licensing

For this edition, contributions intentionally submitted for inclusion are subject to §5 of the [Apache License 2.0](LICENSE). Submit material you have the right to contribute. Identify any third-party material, its applicable terms and permissions, required notices, and changes. See [NOTICE](NOTICE) for project attribution and the [migration record](docs/migration.md#rights-and-retirement) for historical grants.
