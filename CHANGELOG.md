# Changelog

This file records notable framework and repository changes.

## [Unreleased]

Target release: v3.0.0. This is a migration from v2.1.0 that changes applicability and acceptance decisions. Use the [migration guide](docs/migration.md#what-changes-for-adopters) to assess which evidence can carry forward.

### Added

- A system engineering methodology for predictive ML, deep learning, generative and retrieval systems, agentic and tool-integrated systems, and multimodal systems.
- One adoption entry point for new projects and existing-project transitions, with optional examples and guidance for reusing project evidence.

### Changed

- Select requirements by capability and risk. Use iterative engineering decisions, protect evidence used for independent confirmation, and distinguish release, deployment and operational reliance.
- Consolidate compatibility and release guidance in [CONTRIBUTING.md](CONTRIBUTING.md#framework-versioning).
- Update citation metadata for the v3.0.0 candidate. The original citation remains in the v2.1.0 archive.
- License the cleared v3.0.0 material under Apache-2.0. The v2.1.0 release retains its original MIT and CC BY 4.0 grants and notices.

### Removed

- Retired the legacy framework documents, incomplete case study and its index, and `VERSIONING.md` from the development tree. The [retirement record](docs/migration.md#retirement-outcome) links replacements and the original released material.
- Retired the numbered v2.1.0 engineering forms. The [template crosswalk](docs/migration.md#template-crosswalk) links their original versions and shows how existing project evidence can serve the same purposes.
- Retired the local issue and pull request template overrides in favor of shared defaults. The [adoption record](docs/adoption.md#github-community-templates) records destination evidence and its limits.

Documentation walkthroughs and technical review informed the modernization. Practical adoption validation is deferred. See [release-readiness evidence](docs/adoption.md#issue-18-release-readiness) for outstanding release decisions.

## [2.1.0] - 2026-06-12

### Added

- Initial open-source framework repository foundation
- Eight-stage lifecycle: Problem, Data, Baseline, Advanced AI, Evaluation, Delivery, Production, and Maintenance
- Twenty-step execution roadmap
- Thirty engineering rules
- Stage completion gates and an evidence-oriented rule format
- Practical templates and case study skeletons
- Dual-license setup for code and documentation
- Citation metadata for reuse and attribution

[Unreleased]: https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/compare/v2.1.0...dev
[2.1.0]: https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/releases/tag/v2.1.0
