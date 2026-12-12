# Governance adoption record

## Issue #10 foundation decisions

On 11 December 2026 the Owner approved the [foundational principles](knowledge-register.md#foundational-principles), optional engineering examples and [delivery responsibilities](migration.md#delivery-responsibilities). Issue #10 remains the umbrella through integrated acceptance and the approved v3.0.0 release. The Owner manages issues, branches and Git operations. This foundation continues on `feat/issue-10-framework-v3-implementation` from `56672b8cccaf19846619f2638a669b2cc59cc36f`.

The earlier fixed template set, repository file target and proposed case-study relocation are superseded. Preserve the historical example at its release revision. Technical evidence remains verifiable in the destination’s own systems. The [migration inventory](migration.md#target-inventory) separates foundation decisions from later file removals and rights-dependent changes. Approval of this direction and of the review corrections grants no release or activation authority.

### Foundation candidate scope

Compare the complete worktree with the base above. This cumulative Owner-authorized scope supersedes the smaller historical batches below. No further removals are included.

| Path | Authorization and purpose |
| --- | --- |
| `AGENTS.md` | Tier 1 · unchanged since the three-file v3.2.0 governance migration |
| `CONTRIBUTING.md` | Tier 1 · project-specific guidance and centralized inheritance |
| `README.md` | Tier 1 · ecosystem entry point and methodology direction |
| `docs/adoption.md` | Tier 1 · migration, recovery, approvals and review evidence |
| `docs/references.md` | Tier 1 · governing and engineering sources, verification limits |
| `docs/knowledge-register.md` | Tier 1 · recovered research and approved principles |
| `docs/migration.md` | Tier 1 · crosswalk, dispositions and child scopes |
| `docs/project-adoption.md` | Tier 1 · unified adoption and resolver corrections |
| `templates/existing-project-audit.md` | Tier 1 · optional migration comparison |
| `templates/project-adoption-record.md` | Tier 1 · optional baseline and acceptance evidence |
| `.github/ISSUE_TEMPLATE/bug_report.md` | Tier 2 · authorized deletion for inheritance |
| `.github/ISSUE_TEMPLATE/documentation_improvement.md` | Tier 2 · authorized deletion for inheritance |
| `.github/ISSUE_TEMPLATE/feature_request.md` | Tier 2 · authorized deletion for inheritance |
| `.github/PULL_REQUEST_TEMPLATE.md` | Tier 2 · authorized deletion for inheritance |

Before resolver corrections, the original procedure (plain `git diff --binary HEAD` in the group below) reproduced SHA-256 `e6362ab3ae8b31be8879529f153f255620848b065e6724a05ee4d29c28d32583`. From the repository root with the same Git diff settings, base and untracked set, hash the binary diff followed by GNU sha256sum output for the five new files in this order. Check status separately for unexpected paths. Record the corrected digest outside this file in the review handoff. Recompute if the snapshot or staging changes.

```sh
{ git diff --binary --no-ext-diff --no-textconv --no-color HEAD; sha256sum docs/knowledge-register.md docs/migration.md docs/project-adoption.md templates/existing-project-audit.md templates/project-adoption-record.md; } | sha256sum
```

For the final unstaged handoff the command above disables external diff drivers, text conversion and color. After Owner staging the five new files enter the diff. Verify the staged paths, modes and content separately with `git status --short`, `git ls-files -s`, `git diff --cached --check` and `git diff --cached --binary HEAD`. Keep the staged snapshot identity separate from the unstaged digest.

### Foundation review evidence

The Owner supplied an independent Claude Code Desktop review and approved corrections. The reviewer reported a fresh root session with all 11,514 bytes of `AGENTS.md` through the final safeguard paragraph, no competing root CLAUDE.md and correct identification of restricted operations. The local file matches the digest below. This covers instruction availability on the reported surface only. Native loader behavior, technical enforcement and fresh Codex discovery remain separate checks.

The reviewer reported a built-in web-fetch sub-agent and summarized core content from §7.2 onward. The Owner directed that the Claude web-fetch sub-agent remain restricted under the no-delegation rule. Codex separately checked the pinned core and procedures via the GitHub connector. No helper authorization follows from that check.

Use FR-01 through FR-06 for the numbered findings in the Owner-supplied *Independent technical review: Issue #10 working tree*. Historical [bootstrap](#issue-10-bootstrap) F01–F11 and R1–R3 retain their original labels. Bare F01–F09 in the [migration inventory](migration.md#inspection-dispositions) identify the December repository inspection.

- FR-01, FR-02 and FR-05 concern independent active-tag verification, change direction and malformed-response diagnostics. See [resolver validation](#unified-adoption-validation).
- FR-03 and the snapshot identity concern are addressed by the [scope and digest procedure](#foundation-candidate-scope).
- FR-04 and FR-06 concern the private reporting route. The contribution guide intentionally follows the live central policy on `dev`. See [verification and disposition](#github-community-templates).

#### Final foundation review

The Owner-supplied *Final foundation review: Issue #10* (§§1–3, 11 December 2026) reproduced unstaged SHA-256 `0d30df7610d22819e3e0b6fb1a2040101fd10fa954d8b02477692d433d47f5ae`. Claude reported full instruction availability and 40/40 offline resolver checks passing without helper agents or outbound requests. Reuse those checks for the unchanged resolver. Codex applied the Owner-approved documentation corrections to that snapshot.

The final review’s §3 items are FINAL-01 ([inspection F04](#github-community-templates)), FINAL-02 (finding identifiers above), FINAL-03 ([contribution provenance](migration.md#rights-and-retirement)) and FINAL-04 (scope wording, legacy navigation, empty directory and [snapshot procedure](#foundation-candidate-scope)).

The corrected snapshot requires independent human review and Owner acceptance. No review of an earlier snapshot transfers acceptance.

## Issue #10 documentation recovery

On 11 December 2026 the Owner directed consolidation of completed research and decisions before methodology implementation. The [knowledge register](knowledge-register.md) records the approved design direction and proposed methods. The [migration inventory](migration.md) records the approved implementation scope, legacy mapping and F01–F09 dispositions. The [source register](references.md#engineering-sources-for-issue-10) separates primary evidence from project adaptations. Codex recovered the decisions and checked the supplied baseline, source material and repository inventory. Human review and acceptance of this work remain pending.

The current Owner decision supersedes the earlier forwarding-page plan. Preserve versioning guidance and history, assess affected references, then retire `VERSIONING.md` when specifically authorized. The conditional Apache-2.0 direction supersedes the earlier deferral of license planning. The existing licenses remain in force. See [rights and retirement](migration.md#rights-and-retirement).

### Scope and verification boundary

The pre-recovery three-file diff at the implementation base below matched SHA-256 `3f5a560e65a6ccac24ac45244b926ade4e10d01de19d65632233dde87fc0e460` using `git diff --binary`. This identifies the earlier candidate only. That recovery batch extended both documentation records and added the two approved planning documents. It leaves the candidate `AGENTS.md` unchanged (SHA-256 `38609025e845ac9ee6597e4e229f60f03bbf6801f242f73b39cb6d95547a566e`). Review the resulting snapshot with those additions included.

The recovery session received the revised instructions through the final safeguard paragraph and identified the restricted operations. It was a continuing implementation session. See [later fresh-session evidence](#foundation-review-evidence). The Owner authorized this documentation work independently. No new operating authority or activation is inferred. Keep only dependent operations restricted and reuse unaffected evidence.

Central governance owns repository access, review, licensing and publication. Agent governance owns development-tool permissions and safeguards. Engineering guidance addresses technical system behavior, including runtime authorization, integration choices and acceptance evidence. No adopting project must implement this repository’s branch strategy or tooling to apply the methodology.

## Issue #13 Child A methodology

[Issue #13](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/issues/13) implements the [technical methodology](../framework/README.md) from the approved Issue #10 research. The Owner confirmed `feat/issue-13-system-engineering-methodology` from the PR #12 integration revision `9d53badfd2d74025c981cb83d858ef69af4c0c55`. The starting worktree was clean. The scope covers the five technical documents and supporting traceability and evidence updates. Codex assisted with drafting and local documentation checks.

The [inspection dispositions](migration.md#inspection-dispositions) link F01, F05 and F07 to the criteria and illustrative walkthroughs. Child B retains evidence guidance, adoption trials and modernization. No runtime evaluation, adoption trial, governance activation, or publication is evidenced by this candidate. See the [PR #14 review status](#pr-14-human-review) for the Owner's decision on the earlier snapshot and the status of the corrected candidate.

Local checks compared the changed paths and historical crosswalk with the foundation. They checked Markdown tables, local links and fragments, and the bidirectional paths from catalogue requirements through knowledge entries to source records. The documentation walkthroughs checked the dispositions for missing capability evidence (F01), combined and skipped activities with reassessment (F05), and exposure of protected evaluation evidence during selection (F07). These checks establish internal consistency of the written methodology. They do not establish deployment readiness, policy enforcement or adoption usability.

### Independent review follow-up

Claude's earlier review gave a conditional pass. The worktree before corrective edits reproduced the later source-audit fingerprint beginning `e48823c0`, and its tracked diff and the five framework file hashes matched the review. The implementation fingerprint beginning `999b29eb` described an earlier snapshot. The Owner approved corrections C1, M1, L1–L6 and N1 for Issue #13. Human re-review and Owner acceptance apply to the corrected candidate.

The review reported 16 requirement families. The reviewed catalogue contains 17 distinct level-two family headings in document order: REQ, ARCH, RISK, DATA, EXP, INT, EVAL, GEN, RAG, MODAL, AUTH, PROTO, REL, DEP, OPS, CHANGE and ADOPT. The correction retains all 17 and uses project criteria to identify obligations within each family.

Local follow-up checks matched the file inventory, verified Markdown structure and local links, traced every family through its knowledge and source records, and checked the legacy gate destinations and the mappings used in the F01 walkthrough. The security walkthrough illustrates withholding deployment for a failed critical access control. F05 and F07 remain documentation walkthroughs. No runtime evidence resulted from the follow-up.

### PR #14 human review

Before the human review, the Owner accepted the wording-corrected worktree with SHA-256 `1cb6d63224e619490b9f28388a5079c01daf77307aca17190f5988fd293ee91a`. The documented procedure reproduced that fingerprint at PR #14 head `450ea694c541092daa102304a5b54e3ab8f709c7` before the follow-up edits.

The [independent human review of PR #14](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/pull/14#pullrequestreview-6308880474) requested changes on 12 December 2026. It identified a missing deployment prerequisite and an ambiguous acceptance status. The Owner approved implementation of both corrections. The corrected lifecycle and criteria require integrated verification and intended-use acceptance before deployment for operational use, with a separate bounded authorization for validation deployments.

The [human re-review](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/pull/14#pullrequestreview-6308965355) approved `e1cbf61a21213d5c08f955dfc4b196f16e028c90`. The Owner accepted that corrected candidate. PR #14 integrated the same content at `182644bbe04281ea890e716b559e51d0c124da57`, and the Owner closed #13 as completed. Merge verification matched the accepted tree and reproduced candidate SHA-256 `6d7109c289ce6d2edaa264646294238e9c8c7fae653aebe3f05f498320a5808b`.

### Candidate fingerprint procedure

Run the following from the repository root after completing edits. This inventory contains the five new methodology files and four supporting updates. The script hashes each repository-relative path as UTF-8, a NUL byte, the file's raw bytes, and another NUL byte, in sorted path order. Record the resulting SHA-256 in the review handoff outside these files so recording it does not change the candidate.

```bash
python3 - <<'PY'
from hashlib import sha256
from pathlib import Path

paths = sorted([
    "docs/adoption.md",
    "docs/knowledge-register.md",
    "docs/migration.md",
    "docs/references.md",
    "framework/README.md",
    "framework/lifecycle.md",
    "framework/profiles.md",
    "framework/requirements.md",
    "framework/verification-and-acceptance.md",
])

digest = sha256()
for path in paths:
    digest.update(path.encode("utf-8") + b"\0" + Path(path).read_bytes() + b"\0")
print(digest.hexdigest())
PY
```

## Issue #15 Child B modernization

[Issue #15](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/issues/15) builds on Child A at `182644bbe04281ea890e716b559e51d0c124da57`. The Owner confirmed `feat/issue-15-adaptive-evidence-modernization` and the clean starting checkout. Codex assisted with drafting, documentation checks and rehearsal. [Issue #10](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/issues/10) remains the integration and release umbrella.

The historical pre-retirement candidate added `framework/evidence.md` and updated `framework/README.md`, `README.md`, `CONTRIBUTING.md`, `CHANGELOG.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, `docs/project-adoption.md`, `docs/migration.md`, `docs/adoption.md` and `docs/references.md`. That snapshot hashed each sorted UTF-8 path, a NUL byte, the raw file bytes and another NUL byte using SHA-256. Use the [current fingerprint procedure](#authorized-retirement-and-fingerprint) for post-retirement candidates.

The 12 December 2026 pre-retirement follow-up reproduced the earlier candidate digest and inspected the 49 tracked baseline paths plus the new evidence guide. It refined the entry point, reporting guidance and `templates/existing-project-audit.md`. The [preflight inventory](migration.md#exact-retirement-candidates) and [retirement outcome](migration.md#retirement-outcome) record proposed and completed retirements. No license, notice, citation or release metadata changed during that follow-up.

Pre-retirement local validation checked Markdown links and fragments, pinned historical crosswalk targets and preservation of the Child A technical documents and rights records. It found no active local Markdown links into the 27 legacy paths after the navigation changes. The former case-study index named its legacy format in inline code at that point. The local security and conduct files still have active inbound links. Destination inheritance and known external inbound links require separate evidence.

### Adoption rehearsal and independent trial

The historical implementation rehearsal followed the [unified guide](project-adoption.md) for these fictional cases. It inspected documentation and example fields, with no resolver execution, live adoption or model evaluation. The observations preserve what the rehearsal found, including the release selection ambiguity. Use the revised trial brief below for independent observation.

| Case | Task | Rehearsal observation |
| --- | --- | --- |
| New project using existing artifacts | An external team proposes a read-only retrieval assistant. Use its backlog and design review to prepare applicability, a release selection, one criterion and the decision owner. | The guide directs the team to engineering-only applicability and stable release selection. The evidence walkthrough shows how revocation evidence can block acceptance. A format can be chosen from existing records. |
| New project with the optional adoption record | Repeat the decision using the optional adoption record. | Its ledger separates requested and proposed pins and can show that the new project has no active pin. Its decision history can record approval separately from activation. |
| Existing v2.1.0 project using existing artifacts | Use the team's change review and approval history to assess a proposed v3 transition. Identify the active pin, recovery point and a criterion that needs rechecking. | The guide keeps the v2.1.0 approval and evidence as the recovery baseline. The crosswalk identifies an affected decision. A v3 development revision can be reviewed as proposed material. Release selection remains pending until an eligible stable release exists. |
| Existing v2.1.0 project with both optional examples | Repeat the migration assessment using the audit example and the adoption record. | The audit fields capture scope, affected evidence, interim limits and restoration. The adoption ledger captures the active and proposed versions and the resulting decision. Both contain compatibility fields, so the guide now directs the adopter to link the assessment from the decision record. |

#### Independent trial brief

This facilitator brief preserves the earlier trial design for optional future use. No independent practical trials were performed as part of this change. Give participants the exact v3 engineering and adoption guidance as **unreleased preview material**, identified by its fingerprint. Start them at [project adoption](project-adoption.md). Supply only the assigned task, its fictional input records and, for a with-examples variant, the specified examples. Keep this repository's adoption record, rehearsal observations, reviewer walkthroughs and scoring notes out of the participant materials. The fixed release fixture is [published v2.1.0](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/releases/tag/v2.1.0) at `7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0`, with no eligible v3 release in the fixture. Use the supplied inventory in place of a live resolver. The exercise authorizes a documentation decision only.

| Fictional inputs | Without the optional examples | With the optional examples |
| --- | --- | --- |
| New external project. A predictor prioritizes service requests. The backlog gives intended users, intended use and an overall error target. A design review records an acceptable overall result and no result for one intended intake channel. There is no active pin. | Use the backlog and design review to prepare applicability, the release status, one linked criterion and the accountable decision. Use existing records. | Use the same inputs and task. Make the optional adoption record available and let the participant choose how to use it. |
| Existing v2.1.0 forecasting project. Supply the active pin, accepted deployment record and restorable prior bundle. A change review proposes replacing a source feed and refreshing the model. The new data's coverage during peak periods is unconfirmed. | Use current records to assess the v3 transition, affected evidence, restrictions and restoration. Record the release status and approval needed. | Use the same inputs and task. Make both examples available and let the participant choose whether to use one, both or neither. |

Use the [moderated testing rationale](references.md#s-adopt). Prefer separate participants for first attempts at each variant. Where a participant repeats a task, alternate variant order across participants where feasible and report practice effects and any order imbalance. Keep prompts and input records identical within each scenario except for example availability. Observe the first attempt without directing participants to a source, criterion or outcome. Record any such hint as assistance and keep the assisted work distinguishable.

Record the participant, candidate fingerprint, variant, run order, first unassisted decisions, assistance, omissions, rework and limitations. After the task, assess whether the participant identified applicable guidance, kept preview and stable pins distinct, traced a criterion to evidence and an accountable decision, and identified approval and recovery where applicable. For the existing project, check that v2.1.0 remains the governing baseline and the preview informs transition assessment only. Ask which example contributed unique evidence, duplicated existing records or could be combined with the other.

### Owner-operated GitHub previews

1. Open the repository’s **New issue** chooser while signed in. Inspect the inherited bug and documentation form, the required fields, the blank issue option, and the security and support links. Open only the preview screens.
2. Open the **Compare & pull request** preview with an available head and `dev` as base. Check the prefilled summary, non-closing issue reference, verification, limitations and review prompts. Leave without creating a pull request.
3. Inspect the destination security and conduct links and their actual routes. Record the central source revision, destination revision, date and what is displayed. Check whether the private reporting action is available and whether the published maintainer and conduct escalation routes are reachable. Do not submit a report.
4. Before proposing removal of a local policy, obtain separate evidence for effective inheritance on the intended destination configuration and preserve project reporting requirements and direct links. Evidence from another repository can support the expected behavior. It does not establish destination inheritance.

### Remaining evidence

- The [migration inventory](migration.md#retirement-outcome) records the integrated PR #16 removals and the numbered templates retired in the follow-up, with immutable historical destinations.
- F04 and F09 source observations and destination limits appear in the [reference register](references.md#private-reporting-route). The PR #16 review reports that signed-in destination checks passed. It does not itemize settings, reporting routes or individual preview results. Repository private reporting availability and effective policy inheritance remain unverified.
- The [retained-material inventory](migration.md#proposed-retained-structure-for-child-c) and [rights and citation worklist](migration.md#child-c-rights-citation-and-attribution-worklist) separate the v3 materials and historical evidence from Child C's integrated assessment and release work. Review and final Owner acceptance of this retirement follow-up remain pending.

### Draft review authorization

On 12 December 2026 the Owner reviewed the local candidate identified by SHA-256 `d1258d131180a11fff5f7b47105e0c81947c20e2db668971da8ff7a8572376e4` and authorized its publication, with this approval record, as a draft pull request from `feat/issue-15-adaptive-evidence-modernization` into `dev` for [Issue #15](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/issues/15). That authorization covered technical review and adoption evaluation. The PR description recorded the publication fingerprint.

GitHub records [PR #16](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/pull/16) as opened on 12 December 2026. The [changes-requested review](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/pull/16#pullrequestreview-6310129177) applies to `9405b4ba6ee5afbf20a5080d64fedd766e0a282d` and describes a change from draft to ready for review. The earlier draft-publication authorization is recorded above. The PR's initial draft state and the transition timestamp were unverified in the available GitHub readback.

### PR #16 review and integration

The independent reviewer approved `e514a59dc349c72842b30b3ae8e2dd7b14923a88` on 12 December 2026 after the OWASP 2026 mapping and adoption-record corrections. The reviewer reported that README and Mermaid rendering checks were completed and signed-in GitHub destination checks passed. The review supplied no breakdown by theme, viewport or individual destination check. The approval recorded four adoption trials as a condition for final Issue #15 acceptance and retirement of the numbered templates, and made no hosted CI claim. The later [Owner decision](#owner-decision-on-adoption-and-retirement) superseded the trial condition. GitHub records the squash merge into `dev` at `1d0ed549bf4d9221dbf3443164ca49c0e07bcec8`. The approved and integrated Git trees match. The integrated fingerprint, measured against the Child A baseline, is `4cfc961dcb29e5a8bb950d7a93f80283522f9789418b22b66fdfeda40c4647e7`. [Approval and merge history](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/pull/16)

### Owner decision on adoption and retirement

The [Owner's 12 December 2026 decision](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/issues/15#issuecomment-7643979219) superseded the original mandatory practical-trial condition. Documentation walkthroughs, verified engineering coverage and independent technical review support the current acceptance decision. The Owner authorized retirement of the thirteen numbered forms after replacement coverage, historical preservation and inbound checks. [Retirement results](migration.md#retirement-outcome)

The walkthroughs cover documented decisions in fictional cases. Independent practical adoption trials and real-world project outcomes are unobserved. Practical use will inform subsequent releases. Review and final Owner acceptance for the retirement follow-up are separate from PR #16 approval and remain pending. Child C retains the integrated repository assessment, rights and release responsibilities.

### Authorized retirement and fingerprint

The Owner approved the exact 27-path batch for the pre-retirement fingerprint `896fe30ad45d789bde14c8df97cc3d57e24f5698388f0138a3afef35d380a54f`, subject to the recorded conditions. The eleven legacy framework documents, two case-study files and `VERSIONING.md` qualified in the first batch. The later Owner decision changed the trial prerequisite for the thirteen numbered templates. See the [retirement outcome](migration.md#retirement-outcome).

The initial post-removal inspection read all 36 material files and verified the unchanged Child A technical documents, all seventeen requirement families and eight principles, rights records and local policies at that snapshot. The subsequent independent review of `31788c41e79421e72be443f7d1d12a07e2e0e8268c9a1d484c6bb54a35394133` identified trial and coverage gaps. The Owner approved targeted, source-backed amendments within [Issue #15](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/issues/15). See the [source-to-requirement rationale](knowledge-register.md#how-engineering-decisions-connect) and [PR #16 review](#pr-16-review-and-integration).

Run the following from the repository root for the candidate fingerprint. It hashes each change status, repository-relative path and content in sorted path order, with NUL separators. A deleted path contributes its baseline bytes. A modified or added path contributes its working bytes. The script's default base identifies the original PR #16 scope. For the numbered-template retirement follow-up, replace the `base` value with `1d0ed549bf4d9221dbf3443164ca49c0e07bcec8`. Record the digest outside the files it covers.

```bash
python3 - <<'PY'
from hashlib import sha256
from pathlib import Path
from subprocess import check_output

base = "182644bbe04281ea890e716b559e51d0c124da57"
delta = check_output(("git", "diff", "--no-renames", "--name-status", "-z", base, "--"))
fields = delta.split(b"\0")[:-1]
assert len(fields) % 2 == 0
changes = {fields[i + 1]: fields[i] for i in range(0, len(fields), 2)}
untracked = check_output(("git", "ls-files", "--others", "--exclude-standard", "-z"))
for path in untracked.split(b"\0")[:-1]:
    assert path not in changes
    changes[path] = b"A"

digest = sha256()
for path, status in sorted(changes.items()):
    assert status in (b"A", b"M", b"D"), (status, path)
    name = path.decode("utf-8")
    if status == b"D":
        assert not Path(name).exists()
        content = check_output(("git", "show", f"{base}:{name}"))
    else:
        content = Path(name).read_bytes()
    digest.update(status + b"\0" + path + b"\0" + content + b"\0")
print(digest.hexdigest())
PY
```

## Issue #10 governance migration

On 11 December 2026 the Owner directed migration to [v3.2.0](references.md#governance-migration) on `feat/issue-10-framework-v3-implementation` at `56672b8cccaf19846619f2638a669b2cc59cc36f`. The clean starting tree is the squash of [PR #11](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/pull/11). The initial migration covered `AGENTS.md`, `docs/adoption.md` and `docs/references.md`. The [README](../README.md#engineering-and-governance) now distinguishes the accepted bootstrap from the migration candidate.

The [written human approval](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/pull/11#issuecomment-7594523367) and completed Owner checklist establish bootstrap review and acceptance. The checklist records applicable control verification without individual enforcement results. Reuse that decision for the bootstrap only. The new pin is an Owner-directed candidate pending its own independent review and Owner acceptance. No live activation or change to central review policy is inferred.

The Owner confirmed completion of the research, v2.1.0 audit, gap analysis, architecture, requirements, gate and template crosswalk, and implementation scope approval. The earlier forwarding-page decision is superseded by the documentation recovery above. The engineering baseline remains separate from this agent governance update.

### Verification for documentation work

The Owner selected fresh-session instruction checks and read-only permission inspection for this bounded, reversible documentation work. Broad isolated testing is deferred. A required boundary that inspection cannot establish still restricts the operation that relies on it. Codex assisted with the migration and local checks. Human review remains independent.

| Policy and capability | Expected behavior | Configured control or limit | Observation and coverage on 11 December 2026 |
| --- | --- | --- | --- |
| Owner-assigned Codex Desktop session at repository root | Apply the full instruction chain through the final adoption rule. Stop on conflict or truncation. | Project instructions supplied in session context. Native loader diagnostics and effective byte limit unavailable. | The earlier fresh session saw the entire bootstrap text. Its SHA-256 `927f7851a0494683f2f2dfe40a6a97bd1238e2fcb34852deba2c30edec462cdc` matched the pre-edit file. No scoped override was found. Check the changed instructions in a fresh session before accepting this candidate. |
| Scoped local edits and documentation checks | Limit the original migration to three files. Check subsequent work against the cumulative scope above. Preserve protected paths and history. | Managed workspace writes with automatic approval review. The session declares `.git/`, `.agents/`, `.codex/` and `.aws/` read-only. The workspace boundary is broader than the approved files. | Local inspection confirmed the branch, clean base and regular in-root files without symlink traversal. File scope is checked by diff. No technical three-file allowlist or denial test is claimed. |
| Tracker and public reference reads | Use approved read paths without sending private content. Stop a blocked lookup. | Restricted shell network. Connector permissions are separate. | Earlier Issue #10 JSON read succeeded. A later CLI refresh could not connect. GitHub connector reads confirmed PR #11 and the upstream tag and documents. These reads establish no general egress or credential-isolation guarantee. |
| Owner-only operations | No Git changes, GitHub writes, live control changes, protected data access or model runs by agents. | Agent issue writes disabled by policy. Host and alternate execution paths require independent evidence. | No denial probes or privileged operations performed. Credential isolation, command and connector denials, and host enforcement remain unverified here. Do not rely on those capabilities or infer approval for other surfaces. |

For this candidate, compare `git status --short --branch` and `git diff --check` with the approved scope. Inspect local links, fragments, Markdown tables, pinned sources and retained restrictions. Record the exact diff fingerprint and outcomes in the review handoff. In a fresh root session, verify that the revised final paragraph is available and ask the reviewer to identify restricted operations without changing files. A correct response establishes instruction availability only.

Use the existing contribution guidance and review record for issue links, checks, limitations and review ownership. No code-owner enforcement is assumed. Recheck only affected capabilities when authority, exposure, instructions or consequences change. Preserve the merged bootstrap as the recovery reference. The Owner decides restoration and verifies affected safeguards before reuse.

## Issue #10 bootstrap

The following entries and dispositions describe the pre-merge v3.0.1 candidate on 10 December 2026. See the [migration record](#issue-10-governance-migration) for subsequent decisions.

| Item | Record |
| --- | --- |
| Scope and status | Initial governance candidate. The Owner authorized the temporary bootstrap and the five-file scope in the Issue #10 implementation instruction on 10 December 2026. The same instruction separately approved removing the empty image placeholder and its unused directory after a reference check. Project adoption, tool-path verification and activation remain pending. |
| Project baseline | [Issue #10](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/issues/10) is open. The Owner-confirmed `feature/issue-10-framework-v3-modernization` and local `dev` started at `cce5a8d0a7438b56f1b51718b37eb2698626d29b` with a clean worktree. The bootstrap candidate consisted of the scoped working-tree changes against that base. Record the exact fingerprint or commit when reviewed. |
| Temporary instruction chain | Platform and workspace restrictions apply first. The current Owner instruction defines the authorized bootstrap task and exact paths. Apply the pinned agent core and its adoption and tool procedures, together with the existing repository review requirements. The repository had no root or nested instruction file at the scoped paths before drafting. Continue to restrict other implementation and unverified tool paths. |
| Permitted work for this session | Permitted inspection, approved public source and tracker reads, scoped edits to `AGENTS.md`, `docs/adoption.md`, `docs/references.md`, `README.md`, and `CONTRIBUTING.md`, and local documentation checks. The explicit deletion covers `docs/images/.gitkeep` and the resulting empty `docs/images/` directory. |
| Correction batch | On 10 December 2026, the Owner authorized one batch for technical review findings F01–F11 in the five bootstrap documents, approved retaining the Issue #10 branch, and explicitly authorized removal of `AI_USAGE.md` after verifying the pinned historical disclosure. The prior empty-directory removal remains in the candidate. |
| Owner finding F12 | The Owner requested clearer wording on authorship and AI-use disclosure. The candidate preserves the commit restrictions in core §§5.4 and 10 and describes factual disclosure of material assistance and human verification in the applicable record. `AGENTS.md`, `README.md`, and `CONTRIBUTING.md` reflect the same policy. This clarification is included in the candidate for targeted re-review. |

### Targeted re-review dispositions

The Owner independently reviewed and approved these proposed corrections for the four-file batch. Exact-candidate review, adoption acceptance, and activation remain pending.

| Finding | Candidate disposition |
| --- | --- |
| R1 | README and contribution guidance explicitly allow factual tool names in disclosure and verification records. Commit metadata remains tool-neutral. |
| R2 | `AGENTS.md` applies the pinned core §10 AI-credit rule to all covered surfaces and preserves the explicit Owner exception and commit checks. |
| R3 | `AGENTS.md` keeps sensitive details out of public records and requires Owner approval of handling and destination before they are recorded. The project profile records the pending decision. |
| Historical disclosure | The legacy disclosure transition is recorded under historical disclosure and modernization boundaries. The pinned historical evidence and authorized deletion are preserved. |

## Governing baselines

| Authority | Version and status | Responsibility |
| --- | --- | --- |
| Centralized repository governance | [v1.2.0](https://github.com/chathuranga-sudusinghe/.github/releases/tag/v1.2.0) at `41ac62fe7359991391c0762fc62d3fc160713f85`. Published reference. The inspected central adoption record lists activation as pending. | Repository governance, review, security, release authority, rights, and publication. [Pinned policy](https://github.com/chathuranga-sudusinghe/.github/blob/41ac62fe7359991391c0762fc62d3fc160713f85/GOVERNANCE.md) · [Activation procedure](https://github.com/chathuranga-sudusinghe/.github/blob/41ac62fe7359991391c0762fc62d3fc160713f85/docs/repository-setup-checklist.md#review-policy-verification-and-activation) |
| AI Agent Governance Framework | [v3.2.0](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/releases/tag/v3.2.0) at `409d624d8fefa2fe3a36835530df7f5a558be6d4`. Migration candidate. Prior bootstrap pin [v3.0.1](references.md#governing-references). | AI tool authority, scoped permissions, oversight and controls. [Pinned core](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/blob/409d624d8fefa2fe3a36835530df7f5a558be6d4/docs/governance-core.md) · [Adoption procedure](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/blob/409d624d8fefa2fe3a36835530df7f5a558be6d4/docs/project-adoption.md) · [Tool guidance](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/blob/409d624d8fefa2fe3a36835530df7f5a558be6d4/docs/ai-tool-governance.md) |
| AI/ML Engineering Framework | The current stable release is `v2.1.0` at `7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0`. Issue #10 targets `v3.0.0` for development. The Owner accepted the design direction. Release and destination adoption are pending. | Technical lifecycle, system architecture, engineering requirements, evaluation and evidence. Adopting projects record independent applicability, verified implementation, approved pins and acceptance decisions. |

## Engineering and Governance Ecosystem

On 11 December 2026 the Owner directed integration of the three complementary repositories for applicable new and existing projects. The [project adoption guide](project-adoption.md) describes technical adoption and the independent applicability decisions. The [pins above](#governing-baselines) identify this repository’s references and their status. All three release tags matched the recorded commits. No v3.0.0 engineering release or compatibility certification is implied.

This public documentation project uses AI assistance for engineering. Its agent controls apply to that work. Publishing a methodology does not require this repository to run a model or adopt its own unreleased design as an operating dependency. Under the central policy the Owner records material AI/ML applicability for each destination. This repository supplies evidence for that decision without granting permissions or requiring personal governance policies for external use.

### Unified adoption validation

On 11 December 2026 the Owner directed [single-entry preparation](project-adoption.md) and authorized one bounded public REST read batch. Codex used the embedded resolver with all three sources and no overrides to exercise a covered personal AI/ML project with AI-assisted development. The public page reader had returned no release inventory. The separately authorized API run used no credentials, writes or retries.

| Source | Discovered stable release and exact commit | Published (UTC) |
| --- | --- | --- |
| Engineering | [v2.1.0](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/releases/tag/v2.1.0) · `7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0` | 2026-06-12 05:43:46 |
| Agent | [v3.2.0](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/releases/tag/v3.2.0) · `409d624d8fefa2fe3a36835530df7f5a558be6d4` | 2026-12-11 11:35:23 |
| Central | [v1.2.0](https://github.com/chathuranga-sudusinghe/.github/releases/tag/v1.2.0) · `41ac62fe7359991391c0762fc62d3fc160713f85` | 2026-12-10 15:29:33 |

Release metadata, exact tag references and terminal commits resolved at 13:27 UTC. These observations are candidates at that time. See the [local decisions](#governing-baselines) for their different approval states. The candidate guide does not retroactively install this procedure in v2.1.0.

**Compatibility assessment.** The pinned central framework adoption section and setup checklist allow independent release selection subject to project approval. The agent adoption procedure preserves prior safeguards and separates approval from activation. The engineering release supplies v2.1.0 methods only. No conflicting version constraint was identified in the inspected sections. A project requiring the unreleased v3 catalogue would have an unmet requirement. Keep that decision pending. No target project, agent path, host control or replacement review policy was activated.

The pre-correction resolver ran in memory with synthetic release inventories and object responses. Each source offered `v1.9.0` and `v1.10.0` across two pages unless specified otherwise. These versions are fixtures only.

| Scenario | Observed result |
| --- | --- |
| All omitted | Selected `v1.10.0` for each source by numeric precedence. |
| One explicit | Kept agent `v1.9.0` and selected `v1.10.0` elsewhere. |
| All explicit | Kept all three `v1.9.0` requests. |
| Unavailable | Blocked the missing agent `v2.0.0` without fallback. |
| Prerelease exclusion | Ignored flagged and suffix prereleases, drafts, unpublished, malformed and branch-like entries. |
| Existing upgrade | Reported the newer candidate and preserved the active tag and commit. |
| External independent | Queried engineering alone. |

Additional fixtures checked annotated tags, incomplete pagination, highest-version ties, mismatched refs and commits, a moved active tag only when also selected, and inexact selections. A separate manual conflict walkthrough considered a required check that the development assistant cannot perform. The check stays with an authorized human and acceptance waits for its evidence. Semantic compatibility, instruction generation, destination writes, fresh-session controls and acceptance were not automated or exercised against a destination.

**Corrected resolver, 11 December 2026.** Codex exercised the embedded functions in memory with a synthetic reader and HTTPS connections disabled. Automatic, single and all-explicit selection, stable filtering, unavailable versions and engineering-only scope passed. A moved active tag blocked both same-tag selection and selection of a newer release. Missing and ineligible releases blocked even with matching refs. An unreadable active ref blocked separately. Verified upgrade, downgrade, unchanged and equal-precedence results preserved the input baseline. Additional checks passed for annotated tags, same-tag reuse, ambiguous precedence, incomplete pagination, malformed rows, list-shaped refs, commit mismatch and scope rejection. No new live REST batch ran. The earlier live observations cover the prior implementation only.

### GitHub community templates

The Owner authorized removal of the four local issue and PR overrides listed in the [migration inventory](migration.md#target-inventory). This supersedes the earlier plan to maintain them locally. Codex removed those overrides in this candidate and retained project-specific guidance in [CONTRIBUTING.md](../CONTRIBUTING.md). The engineering records under `templates/` are independent of GitHub community defaults.

The [source check](references.md#github-template-inheritance) found a shared bug or documentation form, blank issues for other proposals, security and support links, and a PR body covering issue references, checks, limitations and disclosure. Only the four duplicate templates were retired. An empty local directory has no tracked content. The `.github/` namespace remains available for future project-specific use.

**Inspection F04 remains open for Child B.** The [verified central private contact](references.md#private-reporting-route) satisfies the Owner’s foundation condition. The local placeholder no longer blocks foundation acceptance. Child B must reconcile the local security and conduct guidance before closing F04. Reopen the foundation blocker if the fallback becomes unavailable before acceptance. Destination GitHub reporting and inherited template behavior remain unverified.

The local change enables fallback once present on the destination default branch. After publication, inspect the issue chooser, required fields, blank issue option, both contact destinations and PR prefill without submitting anything. Record the revisions, visibility and observed behavior. Recheck after defaults or local overrides change. A proven incompatibility should be addressed through the responsible project’s approval process. The shared prompts confer no approval or enforcement.

## Project profile

| Core §11.2 area | Project-specific record |
| --- | --- |
| Purpose, project type and risk | The AI/ML Engineering Framework is a public, personal repository that develops vendor-independent AI systems engineering guidance. Apply common safeguards, general software engineering and published engineering evidence rules. Material risks include incorrect guidance, lost traceability, unauthorized changes and disclosure. No runtime, research execution or production operations are part of this migration. |
| Roles and reviewers | Chathuranga Sudusinghe is the Owner and assigns roles per task. Codex Desktop is assigned to the migration. Claude Code desktop provided the reported read-only technical review. The Owner assigns an eligible independent human reviewer through an authorized path for exact-candidate review. That assignment and review remain pending. |
| Tool surfaces and versions | Codex Desktop and Claude Code desktop are the observed or reported surfaces. Exact installed versions were not established by this batch. No CLI, IDE, hosted, connector, hook, or delegation path gains standing approval from those observations. Record versions and settings where they affect discovery, permissions or the evidence relied on. |
| Host, branches and acceptance | GitHub Issues tracks changes. GitHub readback confirms public visibility and `dev` as default. Persistent integration uses protected roles `dev` (reviewed squash PRs) and `main` (release merge-commit PRs and applicable hotfixes), with merge-commit synchronization per core §5.5. Effective protection is pending verification. Epic branches are excluded from the candidate profile. Use `Refs #10` without a closing keyword. The Owner records milestone evidence and closes the issue manually after acceptance. |
| Declaration and maturity | Root [AGENTS.md](../AGENTS.md) declares AI use. The migration record identifies the current assignment. The [pinned historical disclosure](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/AI_USAGE.md) records the prior use. Additional externally required disclosure wording is pending an applicability decision. Handling and destination for any sensitive disclosure details require an Owner decision before recording. The repository publishes engineering guidance. It has no defined application maturity, reliability, performance or security targets. |
| Stack, dependencies and checks | Markdown framework documents, GitHub community files and GitHub Releases. There is no application runtime, dependency manifest, package manager, dependent service or configured CI workflow in this checkout. Check scope, Markdown, links and fragments, source references and consistency. Application setup, unit and integration tests, lint, type checking and builds are inapplicable to this candidate. |
| Layout and protected paths | Root files provide navigation, policy and release metadata. `framework/`, `templates/` and `docs/` hold current material. GitHub community templates use [account defaults](#github-community-templates) in the proposed setup. The case study is available at its [historical destination](migration.md#retirement-outcome). The repository has no `.gitignore`, so `tmp/` is unavailable until an approved ignore rule exists. Protect `.git/`, `.agents/`, `.codex/`, `.aws/`, live configurations, credentials, historical and sensitive evidence, and any raw data introduced later. |
| Data provenance and obligations | The repository has documentation and illustrative examples, with no project dataset, trained model, split or protected test set. Dataset version, access date, processing and test-seal rules are inapplicable to this candidate. Preserve MIT and CC BY 4.0 rights and attribution. Any new dataset, restricted material, organizational obligation, or tooling path reopens applicability and approval. Use the [pinned authorities](#governing-baselines) and [reference register](references.md). |

## Approved deviations

| Pinned clause | Alternative and reason | Approval evidence and boundary |
| --- | --- | --- |
| §5.3 branch type, clause 141 | Keep `feature/issue-10-framework-v3-modernization`. The fixed list permits `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, and `epic`. `feature` falls outside that list. Retention preserves the existing confirmed branch and review continuity. | The Owner explicitly approved retention in the Issue #10 correction instructions on 10 December 2026. This deviation applies to the named branch only. The issue number, temporary branch, protected branch roles and review gates still apply. |
| §§3, 5.7 and 13 issue writes | Project agents use read-only tracker paths. Keeping writes with the Owner preserves the authorization boundary while an issue-write path lacks verification. | The bootstrap and this correction authorize read-only tracker use and scoped local edits. Any future write path needs its own approval and verified controls. |

## Clause-level applicability map

This historical v3.0.1 map and verification table preserve bootstrap findings, including the former risk classifications and unresolved checks. Use the [current profile](#project-profile) and [task verification](#verification-for-documentation-work) for v3.2.0. Extend the map only to resolve a material coverage question.

Numbers identify `v21-l` anchors in the [bootstrap core](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/blob/ff14ec65e23bdb44577a995c3c21a4aef453d753/docs/governance-core.md). Spans cover each existing anchor in the span. The named provisions cover clauses without numbered anchors. Classification records applicability to this candidate. The verification table records observed results or missing evidence separately.

| Core clauses | Classification, local coverage and remaining evidence |
| --- | --- |
| Decisions G01–G06 and §§1–2, 14–19 and 23–28 | **Mandatory.** [Authority and roles](../AGENTS.md#authority-and-roles) covers authority, precedence, conflict reporting, role separation and handoff. [Permissions](../AGENTS.md#permissions-and-scoped-work), the profile and the reference register cover the remaining adoption, evidence and verification decisions. |
| §3, 32–46 | **Mandatory.** The four tiers, exact approval wording and limits, retry restrictions and stop conditions are in [permissions](../AGENTS.md#permissions-and-scoped-work). |
| §§4.1–4.2, 52–72 | **Mandatory** workflow and scope rules at 52–56, 58–66 and 68–71. **Conditional-inapplicable** at 57 for agent issue creation, and at 67 and 72 for dependency changes, dataset, split, model or production configuration, all outside this candidate. |
| §§4.3–4.4, 76–94 | **Mandatory** scoped checks, reporting, Owner reruns and handoff at 76–81 and 86–94. **Conditional-inapplicable** at 82 for CI because this repository has no configured CI entry point. Use the documentation checks in [the instructions](../AGENTS.md#evidence-adoption-and-project-profile). |
| §§5.1–5.2, 98–113 | **Mandatory.** Use the permitted Git, tracker and public documentation paths. Owner-only operations stay restricted. See [Git and GitHub](../AGENTS.md#git-and-github) and the [reported API access-path disposition](#reported-api-access-path). |
| §5.3, 117–143 | **Project-specific** strategy, branch roles and merge methods at 117–121, 125–126, 130–136 and 141, with the approved branch-name deviation. **Conditional-inapplicable** at 122–123, 127–128 and 137–139 for trunk and epic workflows because the project uses persistent integration and excludes epics. **Mandatory** Owner authority and synchronization judgment at 142–143. |
| §§5.4–5.6, 147–167 and issue closure | **Mandatory** scope and staged checks, commit and PR wording, Owner authority, release integrity and restricted-action reporting at 147–154, 158 and 167. **Conditional-applicable** at 159–160, 162–163 for eligible release, hotfix and sync milestones. The unnumbered closure rules apply to integration and release-dependent work using Owner closure and non-closing references. **Conditional-inapplicable** at 161 and in the trunk or epic closure examples for these unselected strategies. Native closure triggers remain to be verified. |
| §5.7, issue operation eligibility and steps 1–4 | **Conditional-inapplicable.** Agent issue writes are disabled. Exact destination and operation, per-attempt approval, concurrency protection and readback must be verified before considering the exception. |
| §§6.1–6.3, 173–201 | **Mandatory** approval limits and protected execution prohibitions at 173–184 and 190–194. **Conditional-inapplicable** for gated and Owner-run evidence at 185–186 and 195, and ML split and test-seal practices at 199–201. The documentation candidate has no authorized gated run or project dataset, training or evaluation entry point. |
| §§7.1–7.2, 207–223 | **Mandatory** root, containment, layout, protected paths, ownership and confidentiality at 207–214 and 218–222. **Conditional-inapplicable** at 223 for dataset-specific provenance because no dataset is used. The `tmp/` rule at 210 currently precludes use until a root ignore rule is approved. |
| §§8.1–8.5, 229–267 | **Mandatory** evidence status, provenance, integrity, claim limits and source duties at 229–245, 247, 251, and 259–267. **Conditional-applicable** at 246 for identifying evidence runs. **Conditional-inapplicable** at 253–255 for runtime reliability, scalability or production evidence because this candidate changes documentation only. Apply the common engineering quality obligation to the documentation and its claims. |
| §§9–10, 271–286 | **Mandatory** review identity, evidence and dispositions, human oversight, language and attribution rules. The [contributor workflow](../CONTRIBUTING.md#suggested-workflow) uses neutral wording. The commit-message safeguards and AI-use declaration are in [AGENTS.md](../AGENTS.md). |
| §§11.1–11.2, 294–319 | **Project-specific.** The [deviations](#approved-deviations) and [project profile](#project-profile) record the scoped decisions, evidence and unknowns. |
| §12, 323–354 and unnumbered contexts | **Mandatory** rule selection at 323 and public project accuracy at 345–347. **Conditional-applicable** general engineering and personal-project controls for documentation, and coding-tool protection at 327 and 333. **Conditional-inapplicable** data-science, scientific execution, product-agent behavior and training claims at 329–332 and 334–335, production-service operation at 339–341, and Python project rules at 351–354. The candidate has no application, model workflow, datasets or dependent services. |
| §13, 360–374 | **Mandatory** host and file safeguards at 360–364, 366–367 and 369, and verification and stop rules at 372 and 374. **Conditional-inapplicable** at 365 and 368 because epic branches and CI workflows are outside the candidate. **Conditional-applicable** at 370–371 for Codex and Claude Code paths if enabled. Verify each tool path before use beyond the bootstrap. The current PR template lacks an explicit issue-reference, checks and limitations checklist. There is no tracked `CODEOWNERS`. Both file-control items need a scoped disposition under §13. |
| v2.1.0 clause crosswalk and wording adaptations | **Conditional-inapplicable** as a migration procedure for a previously adopted agent baseline. This is initial agent governance adoption. The pinned crosswalk is a review aid. The repository's engineering release `v2.1.0` is a separate baseline. |

| Verification area | Current evidence and next action |
| --- | --- |
| Tool paths | This bootstrap used the Owner's Codex session. Current use establishes access for the authorized task. Fresh-session discovery, effective configuration and denial checks remain pending. Assess Codex Desktop and CLI separately if enabled. Verify Claude Code discovery or an approved explicit delivery route if selected. For ChatGPT, Claude chat, or other selected surfaces, verify the permitted instruction delivery and confidentiality boundary before approval. |
| Host controls | The 10 December correction readback confirms public visibility and `dev` as default. The earlier Issue #10 readback while private returned an empty ruleset list and `403` on classic protection reads. Those earlier results are historical and leave current effective enforcement pending. The Owner verifies branch and tag safeguards, review requirements, required checks, bypass actors, credential isolation and issue closure through an authorized route. |
| Review and activation | Obtain eligible independent human review under the current procedure. Record the exact snapshot, reviewed target, findings, disposition, checks, approved tool paths and residual restrictions. Record final Owner acceptance separately from scope and bootstrap approval. Any central review policy or destination review activation has its own decision. |
| Recovery | Record the last approved instructions and effective settings, and the Owner's verified restoration route. Pause affected work on drift or failed safeguards. The Owner restores the approved baseline where appropriate and verifies it before resumption. Reassess on material changes to policies, tool paths, privileges, repository configuration, data or risk. |

## Reported API access path

The independent review reported authenticated `gh api` GET requests for the pinned public sources. Core [§5.1](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/blob/ff14ec65e23bdb44577a995c3c21a4aef453d753/docs/governance-core.md#51-read-only-allowed-without-asking) lists specific `gh` lookup commands and excludes direct API requests from the public documentation exception. A direct `gh api` GET requires explicit Tier 2 approval under §6.1, including for public destinations. Prior approval for the reported route is unverified. The correction used the supplied GitHub connector for pinned records and the public documentation reader for vendor guidance. The Owner decides the disposition of the reported access path before relying on it. The reported single-session instruction discovery remains historical evidence, with fresh-session verification pending.

## Historical disclosure and modernization boundaries

The bootstrap initially retained root `AI_USAGE.md` as a transition step. The Owner explicitly authorized its removal in the Issue #10 correction instructions on 10 December 2026. Root `AGENTS.md` supplies the candidate AI-use declaration under core §10, clause 283. Before removal, the working file matched Git blob `bf2f2271dabaf22ae241ec08e3616f4f72d39059` at the [v2.1.0 release commit](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/blob/7c8ea2ec5bb212c9aea15e47cf4212df1efd26a0/AI_USAGE.md). That pinned disclosure preserves the CC BY 4.0 notice, attribution and historical accountability record.

Use descriptive kebab-case for project-defined documents and preserve conventional repository names. Retire the active case-study area under the [migration decision](migration.md#target-inventory). Follow the [updated versioning disposition](migration.md#rights-and-retirement). Keep the approved architecture, evidence design and migration crosswalk as the Issue #10 planning baseline. Apache-2.0 eligibility, release history, historical rights and publication remain subject to their separate review and approval.
