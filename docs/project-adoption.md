# Project adoption

Use this guide to adopt the framework in a new project or assess a change to an existing one. Have an authorized person or tool check the applicable guidance and versions, and bring the proposal and evidence together for the person who can approve adoption.

Check the [release status](../README.md#release). Record this guide's revision separately from the engineering release you select. For unpublished guidance, follow the [preview procedure](#review-unreleased-methodology). The [optional resolver](#read-only-resolver) can check public release tags and commits without installing anything in the project.

Use existing project records. Adapt or omit the [optional adoption example](../templates/project-adoption-record.md) as needed. Link evidence wherever it is maintained, including exact versions and any evidence required by the applicable policies. The [v2.1.0 crosswalk](migration.md#template-crosswalk) shows how to reuse evidence from retired forms.

## Decide what applies

Start with the project revision, responsibilities, intended behavior, existing approvals and use of development assistants. For projects covered by the central policy, consider all three sources together and explain any exclusions. If scope is unclear, flag the affected decision and continue checks that can proceed independently.

| Key and release source | When applicable | What to read at the verified commit |
| --- | --- | --- |
| [engineering](https://github.com/chathuranga-sudusinghe/ai-ml-engineering-framework/releases) | Material AI/ML behavior, deliverables or claims, including evaluation, or voluntary methodology use | Released engineering methods, applicability, evidence, decision criteria and migration limits |
| [agent](https://github.com/chathuranga-sudusinghe/ai-agent-governance-framework/releases) | Covered AI assistance during engineering, review or validation | Project adoption procedure, core safeguards, applicable tool guidance and verification needs |
| [central](https://github.com/chathuranga-sudusinghe/.github/releases) | Projects within the personal repository policy’s scope | Governance, setup and pending-adoption procedures, rights, review and publication boundaries |

For covered projects, use the central policy to confirm scope and the selected AI-use procedure to prepare local instructions. Reuse the verified versions and the same adoption record when the sources refer to each other.

External teams can use the engineering guidance with their own platform, tools and policies. Include companion sources when expressly adopted. Assess the system's runtime behavior and action permissions separately from development-tool use. A prediction service needs system evidence, and an assistant used to build ordinary software calls for development-tool checks where applicable.

## Resolve versions

You can request an exact release tag for each applicable source using `engineering`, `agent` or `central`. Discover the latest stable release for any omitted source in scope. Use the active pin for comparison and flag any selection outside the assessed scope.

1. For each applicable repository, use an authorized reader to enumerate the complete published release inventory, including pagination. Keep publication evidence and retrieval time. Exclude drafts, unpublished entries, prereleases, branch heads and tags without releases.
2. For automatic selection, interpret **latest stable** as the highest numeric SemVer major, minor and patch among eligible releases. Accept an optional lowercase `v` tag prefix. Reject malformed cores, leading zeroes and prerelease suffixes even when GitHub labels the release stable. Build metadata does not rank versions. Report equal highest precedence as ambiguous unless an exact tag selects one. Never infer order from dates, response order or a branch name.
3. For an explicit selection require the exact published stable tag, including prefix and metadata. An unavailable, ineligible or unverifiable choice stays blocked. Do not change a requested tag, downgrade an incompatible candidate or substitute a different repository. Report the highest stable alternatives separately for upgrade awareness.
4. Verify the active pin independently, even when selecting a different candidate. Distinguish a missing or ineligible release from a moved or unreadable tag. Read the exact `refs/tags/<tag>` reference for each distinct tag. Follow annotated tag objects to a commit and verify the full commit identifier against that repository. Reject other targets, partial results, inconsistent identities and a changed target for an active tag. Preserve the release URL, original tag and commit. Use commit-addressed documents thereafter.
5. For each failed lookup or unresolved conflict, state which decision it blocks and what evidence would resolve it. Keep adoption pending until all required releases are verified. Repeat affected checks before approval if the source or project changed. See [source limitations](references.md#release-discovery-and-version-ordering).

### Review unreleased methodology

Record the exact development revision or worktree fingerprint as **preview only**, separately from release pins. Use it to assess the proposed methodology and its migration impact. Leave release selection pending when the needed edition is unavailable. Preserve the existing approved baseline where one exists and keep the preview out of activation decisions.

Where an applicable policy specifies a pending-adoption procedure, use it. Otherwise, record the unavailable edition, affected work, interim restrictions, accountable person and the event that will reopen selection. Recheck publication, the exact revision and affected evidence before approving adoption.

<a name="prepare-a-single-candidate"></a>

## Prepare the adoption proposal

### New project

Establish intended use, affected people, measurable outcomes, constraints, a credible alternative and risks. Select applicable requirements from the verified edition. Connect an important requirement to the design, its verification evidence and the person who can accept the result. Choose an [integration strategy](knowledge-register.md#integration-strategy-selection) that fits the project’s controls. Identify who may approve release, deployment and operational reliance.

Reuse the backlog, design records or reviews you already have to prepare this decision. The [v3 evidence example](../framework/evidence.md#worked-example) illustrates a trace from a criterion to a result and decision. Apply the criteria of the selected stable edition for adoption, or the exact preview edition for an explicitly unreleased review.

### Existing project

Assess the current baseline using existing records or the [optional audit example](../templates/existing-project-audit.md). Preserve active pins, instructions, controls, historical evidence and the recovery point. Compare the discovered stable releases and any requested targets to the active set. Report upgrades, requested downgrades, changed tag targets and gaps separately. Use the [legacy mapping](migration.md#legacy-disposition) for a proposed v2.1.0 transition. Reuse evidence only within its original coverage. Prioritize remediation by exposure and consequence. Keep the approved baseline until the exact migration is authorized, verified and accepted.

Use an existing change or migration review if it already records impact, evidence gaps and restoration. The optional audit covers that narrower assessment. Link it from the consolidated adoption decision, where the applicable pins, compatibility conclusions and approvals belong.

### Instructions and community defaults

Where agent governance applies, inspect the existing root and scoped instruction chain. Derive a proposed `AGENTS.md` or minimal migration diff from the selected agent release. Include its commit-pinned authority, local roles and approvals, allowed tasks and checks, protected inputs and paths, stop conditions, disclosure, review and recovery references. Preserve stricter local safeguards. Resolve conflicts before affected use. Verify representative fresh-session loading and effective technical boundaries independently under the selected procedure. An unverified assistant cannot authorize its own bootstrap.

For eligible GitHub destinations, inspect account ownership, public defaults, actual default branches and local issue, chooser and PR overrides. Compare security and support routes. Prefer [inherited community templates](references.md#github-template-inheritance) where compatible. Verify the chooser, links and PR prefill without submitting. Record a needed exception for approval. Local instructions, engineering templates and licenses do not transfer through this mechanism.

## Compatibility and updates

| Check the proposed versions and project changes | Evidence required to proceed |
| --- | --- |
| Central policy ↔ destination | Scope, effective policy, permitted releases, rights, review and activation conditions agree with local authority. |
| Central policy ↔ agent governance | Applicable instructions and permissions preserve mandatory controls on the intended paths. Resolve any conflicting approval or delegation rule. |
| Engineering ↔ governance | The selected edition supports the proposed methods. Identify who may run each required check and what evidence they must collect. Assign restricted checks to the person authorized to run them. |
| Candidate ↔ active baseline | Identify changed requirements, consumers, invalidated evidence, transition tests and a restorable prior state. |

For each check, record the source section, reason and result. A result can be supported, conflicting, unverified or inapplicable. Assess what the source actually requires and how it applies to this project. Retain existing safeguards, refer unresolved conflicts to the person who can decide them and keep [adoption pending](#review-unreleased-methodology) if a required release is unavailable. A proposal does not authorize changes.

Bring the exact versions, proposed changes, evidence, restrictions and open decisions together in one proposal. Read-only preparation can return a draft in chat. Save records and apply files only within the approved scope. Leave deletions, settings, credentials, enforcement changes and publication to the people authorized to handle them. Obtain any required independent review and explicit acceptance of the exact revision. Record activation separately with its date and recovery plan. Reassess the affected decisions when a release, capability, risk or obligation changes.

## Read-only resolver

This optional Python 3 standard-library example implements discovery only. Any reader meeting the contract above can replace it. Run the block as one unit only with permission for public GitHub REST reads. The last line illustrates a covered personal AI/ML project using assistants. For external engineering-only use, replace that line with `prepare(("engineering",))`. Supply `overrides` as a mapping of keys to exact tags and `current` as a mapping to `(tag, full_commit)` pairs. Omit unused keys.

The example prints one JSON result per source. Transfer those results to the project record and complete the compatibility review above. It sends no destination files or credentials and performs no writes, retries or redirects. It stops each lookup after three pages of 100 releases or three annotated objects, reporting incomplete coverage. Allow for separate tag and commit reads for an active pin and a candidate, up to five object requests per distinct tag. Only send public framework tags to the public service. The limits are example safeguards, not limits on the methodology.

For existing projects, inspect `active_release` (eligible, missing from the visible inventory or ineligible) separately from `active_ref` (verified, moved or unverified). Any unsatisfied active check blocks the transition. `direction` compares numeric precedence, including equal precedence with a different tag. A downgrade is a proposal requiring review, never an automatic rollback. Retain the approved baseline on all failures.

<details>
<summary>Show the executable discovery example</summary>

```python
import http.client, json, re
from datetime import datetime, timezone
from urllib.parse import quote

sources = {"engineering": "ai-ml-engineering-framework",
           "agent": "ai-agent-governance-framework", "central": ".github"}
stable = re.compile(r"v?(0|[1-9][0-9]*)\.(0|[1-9][0-9]*)\.(0|[1-9][0-9]*)(?:\+[0-9A-Za-z-]+(?:\.[0-9A-Za-z-]+)*)?")

def read(repo, path):
    conn = http.client.HTTPSConnection("api.github.com", timeout=15)
    try:
        conn.request("GET", "/repos/chathuranga-sudusinghe/" + repo + "/" + path,
                     headers={"User-Agent": "project-adoption-readback",
                              "Accept": "application/vnd.github+json"})
        response = conn.getresponse()
        if response.status != 200:
            raise ValueError(f"{path}: HTTP {response.status}")
        return json.load(response), 'rel="next"' in response.getheader("Link", "")
    finally:
        conn.close()

def release_inventory(repo, get):
    seen, eligible = set(), {}
    for page in range(1, 4):
        rows, more = get(repo, f"releases?per_page=100&page={page}")
        if not isinstance(rows, list) or not isinstance(more, bool):
            raise ValueError(f"malformed release page {page}")
        for number, row in enumerate(rows, 1):
            if (not isinstance(row, dict) or not isinstance(row.get("tag_name"), str)
                    or not row["tag_name"] or not isinstance(row.get("draft"), bool)
                    or not isinstance(row.get("prerelease"), bool)
                    or "published_at" not in row
                    or (row["published_at"] is not None and not isinstance(row["published_at"], str))):
                raise ValueError(f"malformed release row {number} on page {page}")
            tag = row["tag_name"]
            if tag in seen:
                raise ValueError("duplicate release: " + tag)
            seen.add(tag)
            match = stable.fullmatch(tag)
            if match and not row["draft"] and not row["prerelease"] and row["published_at"]:
                if not isinstance(row.get("html_url"), str) or not row["html_url"]:
                    raise ValueError(f"missing release URL for {tag}")
                eligible[tag] = (tuple(map(int, match.groups())), row)
        if not more:
            return seen, eligible
    raise ValueError("incomplete release inventory")


def tag_commit(repo, tag, get):
    ref, _ = get(repo, "git/ref/tags/" + quote(tag, safe=""))
    if not isinstance(ref, dict) or ref.get("ref") != "refs/tags/" + tag:
        raise ValueError(f"reference not exact for {tag}")
    obj = ref.get("object")
    for depth in range(4):
        if not isinstance(obj, dict) or not isinstance(obj.get("sha"), str):
            raise ValueError(f"malformed tag target for {tag}")
        sha = obj["sha"]
        if not re.fullmatch("[0-9a-f]{40}", sha):
            raise ValueError(f"invalid object SHA for {tag}")
        if obj.get("type") == "commit":
            commit, _ = get(repo, "git/commits/" + sha)
            if not isinstance(commit, dict) or commit.get("sha") != sha:
                raise ValueError(f"commit mismatch for {tag}")
            return sha
        if obj.get("type") != "tag" or depth == 3:
            raise ValueError(f"non-commit target or excessive tag depth for {tag}")
        annotated, _ = get(repo, "git/tags/" + sha)
        if not isinstance(annotated, dict) or annotated.get("sha") != sha:
            raise ValueError(f"tag object mismatch for {tag}")
        obj = annotated.get("object")


def resolve(repo, requested, active, get):
    seen, eligible = release_inventory(repo, get)
    best = max((rank for rank, row in eligible.values()), default=None)
    leaders = sorted(t for t, (rank, row) in eligible.items() if rank == best)
    result = dict(highest_stable_tags=leaders)
    problems = []
    if active:
        old, expected = active
        state = "eligible" if old in eligible else "ineligible" if old in seen else "missing"
        result["active_release"] = state
        if state != "eligible":
            problems.append(f"active release {old} {state} in visible inventory")
        try:
            actual = tag_commit(repo, old, get)
            result["active_commit"] = actual
            result["active_ref"] = "verified" if actual == expected else "moved"
            if actual != expected:
                problems.append(f"active tag changed target: {old}")
        except (OSError, http.client.HTTPException, ValueError) as error:
            result["active_ref"] = "unverified"
            problems.append(f"cannot verify active tag {old}: {error}")

    if requested is not None and requested not in eligible:
        problems.append(f"unavailable or ineligible explicit tag: {requested!r}")
    elif not eligible:
        problems.append("no eligible stable release")
    elif requested is None and len(leaders) != 1:
        problems.append(f"ambiguous highest precedence: {leaders}")
    if problems:
        return dict(result, blocked=" / ".join(problems))

    tag = leaders[0] if requested is None else requested
    rank, row = eligible[tag]
    same = bool(active and old == tag)
    sha = result["active_commit"] if same else tag_commit(repo, tag, get)
    direction = "unchanged" if same else "initial"
    if active and not same:
        previous = eligible[old][0]
        direction = ("upgrade" if rank > previous else
                     "downgrade" if rank < previous else "equal precedence")
    return dict(result, tag=tag, commit=sha, published=row["published_at"],
                release=row["html_url"], direction=direction,
                change=bool(active and not same), explicit=requested is not None,
                status="candidate only, compatibility pending")


def prepare(scope, overrides=None, current=None, get=read):
    overrides, current = overrides or {}, current or {}
    if not scope or len(set(scope)) != len(scope) or not (set(overrides) | set(current)) <= set(scope) <= set(sources):
        raise ValueError("unknown or out-of-scope inputs")
    if any(not isinstance(tag, str) or not tag for tag in overrides.values()):
        raise ValueError("supply an exact tag or omit the key")
    for pin in current.values():
        if (not isinstance(pin, (list, tuple)) or len(pin) != 2
                or not isinstance(pin[0], str) or not stable.fullmatch(pin[0])
                or not isinstance(pin[1], str) or not re.fullmatch("[0-9a-f]{40}", pin[1])):
            raise ValueError("expected an active stable tag and full commit SHA")
    for key in scope:
        repo = sources[key]
        try:
            result = resolve(repo, overrides.get(key), current.get(key), get)
        except (AttributeError, OSError, http.client.HTTPException, LookupError, ValueError, TypeError) as error:
            result = {"blocked": str(error)}
        print(json.dumps(dict(source=repo, checked=datetime.now(timezone.utc).isoformat(),
                              requested=overrides.get(key), active=current.get(key), **result)))

prepare(("engineering", "agent", "central"))
```

</details>
