# Contributing

Contributions that make the AI/ML Engineering Framework clearer and easier to apply are welcome.

This public repository provides engineering guidance. Use the applicable standards and consult your organization's governance, security, privacy and regulatory requirements when applying it.

## Useful contributions

Useful contributions include:

- Documentation improvements
- Clearer explanations of engineering requirements
- Practical improvements to evidence guidance or optional adoption examples
- Short, technology-independent examples of engineering decisions
- Typo, grammar, link, and formatting fixes

For a defect or documentation problem, identify the affected file or section, observed behavior, expected result and impact. For an improvement or feature proposal, explain the use case, suggested change, affected requirements or templates, alternatives and trade-offs. Use a blank issue when the shared form does not fit and the chooser offers that option.

Use the [project security policy](SECURITY.md) and the [account’s private reporting guidance](https://github.com/chathuranga-sudusinghe/.github/blob/dev/SECURITY.md) for sensitive reports. Keep confidential material out of issues and pull requests. See the [template decision](docs/adoption.md#github-community-templates) for the source of the shared prompts.

### Project-specific reporting

For unsafe framework guidance or examples, send a sanitized summary through the private route. Identify the affected file or revision, likely impact and a safe example if available. Report issues confined to a third-party system to its maintainer. For conduct concerns, use the [account conduct reporting and escalation routes](https://github.com/chathuranga-sudusinghe/.github/blob/dev/CODE_OF_CONDUCT.md). The [local conduct policy](CODE_OF_CONDUCT.md) describes moderation in this project.

## Contribution principles

- Prefer practical evidence and clear engineering guidance over buzzwords.
- Do not overclaim maturity, readiness, safety, compliance, or general applicability.
- Explain the engineering decision and verification criteria before suggesting an example. Avoid prescribing a document layout or duplicating a shared GitHub form.
- Write original content. Do not copy text from external frameworks or publications.
- Keep framework content clear, reusable, and understandable across different organizations and regions.
- Respect licensing, copyright, citation, and attribution requirements.
- Keep changes focused and avoid unrelated restructuring.
- Distinguish requirements from examples or optional guidance.
- Disclose material AI assistance and describe how a person verified the work in the applicable contribution review or project disclosure record. Include factual tool names when they clarify the evidence or meet a disclosure requirement, and follow the project’s disclosure and confidentiality requirements.

## Suggested workflow

1. Confirm the issue, acceptance criteria and scope before implementation. External contributors can propose changes from a fork. For work in the upstream repository, use the issue branch confirmed by Chathuranga Sudusinghe.
2. Follow the applicable operating instructions. For AI-assisted work, consult the [governance adoption record](docs/adoption.md) for the approved bootstrap, applicable safeguards and verification status. The [candidate `AGENTS.md`](AGENTS.md) documents the proposed project instructions.
3. Keep changes focused. Update affected documentation, templates or checklists within scope. Record material sources in the [reference register](docs/references.md).
4. Review Markdown, links, headings and formatting. Record applicable checks, results, trade-offs and limitations.
5. Prepare implementation pull requests for `dev`. Include the actual issue with a non-closing reference such as `Refs #10`. Keep `main` for approved stable releases. Chathuranga Sudusinghe verifies the applicable reviews, checks and acceptance criteria before merging or closing the issue.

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

For a public release, record the date, notable changes, affected versions and migration implications in [CHANGELOG.md](CHANGELOG.md) and the release record. Update relevant version references and preserve accurate licensing and attribution. The [historical versioning guide](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/VERSIONING.md) records the original release-line examples.

## Licensing

By contributing, you agree that your contribution may be distributed under the repository's applicable license:

- Code, scripts, and automation files: MIT License
- Documentation, framework text, templates, checklists, diagrams, and case studies: Creative Commons Attribution 4.0 International (CC BY 4.0)

Contributors must have the right to submit their work. Where attribution is required, include it clearly and indicate material adaptations.
