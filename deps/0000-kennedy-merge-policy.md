# Merging Dynamo pull requests with Kennedy

**Status**: Draft

**Authors**: [@saturley-hall](https://github.com/saturley-hall)

**Category**: Process

# Summary

Dynamo is becoming a community-managed project. Contributors outside NVIDIA who demonstrate leadership in an area will be able to approve work in that area or request changes.

We propose two paths for merging pull requests (PRs) into `main` in `ai-dynamo/dynamo`. Reviewers use GitHub for both. Only Kennedy, a GitHub App, performs the squash merge.

| Path | When to use it | Who can request it? |
| --- | --- | --- |
| [Standard](#the-standard-path) · `/merge <sha>` | Use this for routine changes and urgent fixes that have the required reviews and pass continuous integration (CI). | In Phase 1, any verified NVIDIA employee, including the author. |
| [Urgent](#the-urgent-path) · `/force-merge <sha> <reason>` | Reserve this for exceptional cases where waiting for review or CI puts a release or service recovery at risk. | An authorized NVIDIA release manager or project leader who did not author the PR. A different employee must approve. |

If a standard request fails, Kennedy explains the blocker. Only a new, explicit emergency command can request an exception.

<details>
<summary>Contents</summary>

- [Motivation](#motivation)
- [Proposal](#proposal)
  - [The standard path](#the-standard-path)
    - [Who needs to approve?](#who-needs-to-approve)
    - [How do I get my PR merged?](#how-do-i-get-my-pr-merged)
    - [How Kennedy chooses reviewers](#how-kennedy-chooses-reviewers)
    - [How a PR becomes mergeable](#how-a-pr-becomes-mergeable)
    - [What sends a PR back?](#what-sends-a-pr-back)
    - [Who can request a merge?](#who-can-request-a-merge)
    - [What happens during a merge?](#what-happens-during-a-merge)
  - [The urgent path](#the-urgent-path)
    - [Who can request an exception?](#who-can-request-an-exception)
    - [What can Kennedy waive?](#what-can-kennedy-waive)
    - [How do we report an emergency merge?](#how-do-we-report-an-emergency-merge)
  - [Table of changes](#table-of-changes)
  - [Proposed implementation](#proposed-implementation)
    - [GitHub is the source of truth](#github-is-the-source-of-truth)
    - [Which webhooks does Kennedy handle?](#which-webhooks-does-kennedy-handle)
    - [GitHub App permissions](#github-app-permissions)
    - [From a comment to a squash merge](#from-a-comment-to-a-squash-merge)
    - [Logging and recovery](#logging-and-recovery)
  - [Rollout](#rollout)
- [Alternate Solutions](#alternate-solutions)
- [Worked examples](#worked-examples)
  - [Who’s who](#whos-who)
  - [The same fix from two branches](#the-same-fix-from-two-branches)
  - [A pull request from a fork](#a-pull-request-from-a-fork)
  - [Who can ask Kennedy to merge the same PR?](#who-can-ask-kennedy-to-merge-the-same-pr)
  - [Which reviews count?](#which-reviews-count)
  - [Which areas need a maintainer?](#which-areas-need-a-maintainer)
  - [What can change after approval?](#what-can-change-after-approval)
  - [Why did the PR fail to merge?](#why-did-the-pr-fail-to-merge)
  - [When can an emergency merge proceed?](#when-can-an-emergency-merge-proceed)
  - [Who gets a review request?](#who-gets-a-review-request)
  - [What if GitHub does not confirm the merge?](#what-if-github-does-not-confirm-the-merge)
- [References](#references)

</details>

# Motivation

NVIDIA manages the repository. Its internal controls limit who can write to it. [GitHub requires code owners to have write access](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners) to the repository. We need a way for an external maintainer’s review to count without granting them that access.

Consider a change to `deploy/operator/Dockerfile`. Operator and Ops share that file. Today, either team can satisfy GitHub’s code owner rule. We want both areas to have a say. Authors need to see whose approval is missing.

Now suppose the same file needs a fix to restore service during a release freeze. The Ops maintainer is unavailable and the CI runners are down. We need a way to act quickly while recording who reviewed the change, who authorized it and which requirements they waived.

# Proposal

Kennedy handles merges into `main`. It ignores PRs targeting `release/*`, including queries and merge commands. Other target branches are ineligible.

Both paths require the Developer Certificate of Origin (DCO) App, ID `1861`, to report `success` on the current commit. Skipped or neutral DCO results and results from another App with the same name block the merge.

## The standard path

An employee opens a PR from a branch in Dynamo. Another employee who maintains every affected area approves the latest commit. Once CI passes, the author posts `/merge 7ad316bf`. Kennedy squashes the reviewed commit and replies with the merge commit ID. The same change from a fork needs a second qualifying reviewer.

### Who needs to approve?

Kennedy uses the author and the source branch to set the minimum for a standard merge. A qualifying reviewer is a maintainer or designated reviewer for at least one affected area. Only approvals on the latest PR commit count.

| Who opened the PR? | Where is the source branch? | Minimum qualifying reviewers |
| --- | --- | --- |
| A verified NVIDIA employee | In the same repository as the target branch | 1 |
| Anyone, including an NVIDIA employee | In a fork | 2 |
| An external contributor, bot or unverified author | In the target repository | 2 |
| Anyone | GitHub cannot establish the source repository | 2 |

Kennedy compares GitHub’s numeric repository IDs and looks up the human author in the configured employee team. Organization membership alone cannot lower the minimum. If Kennedy cannot read the employee team, it blocks the merge.

Three rules apply at either minimum.

- A maintainer must approve for each affected area. One person can cover several areas. A designated area reviewer counts toward the minimum but cannot supply maintainer coverage.
- An NVIDIA employee other than the author must explicitly approve the latest commit. That person can also supply an area review.
- Each person counts once. Kennedy uses the latest approval, request for changes or dismissal from each human reviewer. An outstanding request for changes blocks the merge. The author and bots cannot supply approvals.

For the shared Dockerfile, one employee who maintains both Operator and Ops can approve a same-repository PR from another employee. If the author opens the identical change from a fork, a second qualifying reviewer must approve. If both qualifying reviewers are external, a third person must supply the employee review.

### How do I get my PR merged?

1. Mark the PR ready for review. Kennedy requests reviewers for the files you changed.
2. Post `/mergeable?` in a new PR comment. Anyone who can comment can ask. Kennedy’s signed status shows the minimum, the reviewers who count and any remaining blockers.
3. Resolve outstanding review threads. Wait for required CI and DCO to pass. If you push a fix, ask reviewers to approve the new commit.
4. Ask a verified employee to post `/merge <sha>` as a new comment. Replace `<sha>` with the latest commit ID or a prefix of 8 to 40 hexadecimal characters. If the ID starts with `7ad316bf`, post `/merge 7ad316bf` by itself.
5. Read Kennedy’s reply. It gives the squash commit ID on success or explains what blocked the merge. After you fix a blocker, post a new command for the current commit.

For required checks other than DCO, Kennedy accepts a completed result of `success`, `neutral` or `skipped`. If GitHub specifies which App must report a result, only that App’s result counts.

### How Kennedy chooses reviewers

An area is a set of files with shared maintainers. Kennedy reads `.github/codeowners/areas.yaml` and the root `contributors.yaml` from the same commit on `main`. It requests reviews from the affected teams, named maintainers and area reviewers. It uses current team membership to decide whose reviews count. For a rename, both paths matter. For a deletion, the old path matters.

A core maintainer covers all areas except Ops and Process. A project leader covers all areas. Trusted contributor status alone does not qualify someone to review an area.

### How a PR becomes mergeable

Reviews and CI can finish in either order. Follow a row to the right when CI passes. Follow a column down when someone approves. The outside arrows show how one approval can complete all outstanding review requirements.

![PR state diagram. Opening a PR starts it in Blocked. Clean CI and Approved can arrive in either order. Once both hold and GitHub permits the merge, a valid command starts the merge.](./kennedy-merge-policy/review-and-ci.svg)

“Awaiting NVIDIAN” means the PR meets the area and reviewer requirements but still needs a non-author employee’s approval. “Approved” means all review requirements pass. The PR becomes “Mergeable” when required CI, DCO and the other GitHub rules also pass. It waits there until someone requests the merge.

### What sends a PR back?

These transitions apply before Kennedy sends the squash request. Several conditions can block a PR at once. Rerunning a failed job preserves valid reviews on the same commit. Pushing a fix requires fresh approvals and CI. An active request for changes stays open until the reviewer approves or someone with permission dismisses it.

![Interruptions and recovery. A push resets review and CI. Change requests, failed checks, lost roles, drafts, conflicts and closed PRs each have a specific route back.](./kennedy-merge-policy/interruptions.svg)

Anyone who can comment can refresh the decision with `/mergeable?`. A push to `main` also triggers a fresh decision for open PRs targeting it. A membership change can happen without a push. Kennedy reads current membership again when it evaluates a command.

Reopening a PR starts a new evaluation. Kennedy can count reviews that still apply to the current commit. A previous command cannot start another merge.

### Who can request a merge?

We have several development paths for deciding who can request a standard merge. We can grant that permission through GitHub team membership or a contributor’s role in the project.

- `org-members` uses the `ai-dynamo/access-nvidian` team. GitHub organization membership alone is insufficient.
- `project-members` uses the target project’s team. For Dynamo, this is `ai-dynamo/team-dynamo`, even for a PR from a fork.
- `maintainers` allows any area maintainer, core maintainer or project leader.
- `area-maintainers` requires authority over at least one affected area. The same rules for core maintainers and project leaders apply.

Each deployment selects one policy with `KENNEDY_MERGE_ACTOR_POLICY`. An eligible author can issue `/merge` on their own PR. Other people must supply the required approvals under every policy.

Kennedy includes members of child teams when it reads GitHub team membership. It rejects bots and denies team-based commands when it cannot read the required team. The `anyone` setting is invalid.

### What happens during a merge?

Kennedy checks the requester’s identity, the commit ID and the PR requirements again. A stale SHA or an unauthorized request can fail even when the PR itself is ready.

![Standard merge state diagram. An authorized /merge starts final validation. Changed evidence stops the attempt. A lost response leads to a GitHub lookup and a confirmed result.](./kennedy-merge-policy/merge-in-process.svg)

GitHub compares the full PR commit ID when it accepts the squash. A role or policy can change after Kennedy’s last read. Once Kennedy sends the request, it must learn the result from GitHub. Retrying a status lookup or a confirmation comment never repeats the squash.

## The urgent path

For the Dockerfile fix, the release manager first determines whether service can wait for the Ops review and CI runners. If waiting prolongs the outage and the project permits those exceptions, the release manager can request them on the PR.

### Who can request an exception?

The requester must be an NVIDIA employee in the target GitHub organization and someone other than the PR author. They must belong to a configured emergency team or be a project leader listed in `contributors.yaml` on `main`.

A different NVIDIA employee must approve the PR. The author cannot supply that approval. The employee reviewer can also supply the qualifying area review.

Post a new, one-line PR comment in the form `/force-merge <sha> <reason>`. Use 8 to 40 hexadecimal characters from the current commit ID. Include a ticket, incident or issue reference in the public reason. Keep the entire comment within 512 UTF-8 bytes.

```text
/force-merge 7ad316bf INC1234 Restore service while the CI runners are offline
```

![Emergency merge state diagram. Kennedy validates the requester, reason, independent review and permitted exceptions. A signed audit write precedes any squash. Denials and uncertain outcomes have separate exits.](./kennedy-merge-policy/force-merge.svg)

### What can Kennedy waive?

Kennedy evaluates each blocker against the project’s exception policy. If even one blocker falls outside it, the PR stays open.

| What is blocking the PR? | When can Kennedy grant an exception? |
| --- | --- |
| A second qualifying review is missing | At least one qualifying review must remain. The independent employee can supply that review or approve separately. |
| An area lacks maintainer approval | An eligible maintainer or designated area reviewer must still approve a changed area. The exception can include Ops or Process. Every file must have a known owner. |
| A mechanical rebase or branch update changed the SHA | With CI passing, Kennedy can reuse an independent employee review only after proving the patch is identical. It compares paths, file modes and Git object IDs against each revision’s merge base. |
| Required CI failed, stalled or never reported | Every affected check must appear by exact name in the configured list. The independent employee must approve the current commit, even if a review exception also applies. |

Kennedy still requires a successful DCO result, an open PR ready for review, known ownership and a conflict-free merge. An active request for changes, missing required evidence or an unexplained GitHub block stops the attempt.

### How do we report an emergency merge?

Kennedy rechecks the PR, the employee reviewer and the requester’s authority. Before it asks GitHub to squash, Kennedy signs the audit record and saves it to persistent storage. If the write or sync fails, Kennedy stops.

Every live attempt must trigger a Slack or audit alert. The alert tells the release team that Kennedy is attempting an emergency merge. GitHub can still reject the request.

Kennedy reports the outcome on the PR. Its signed reply and status comment identify the requester, independent reviewer, reason, commit, decision, evidence digest and exceptions. If GitHub confirms the merge, the reply includes the merge commit ID. If the response is lost, Kennedy reads the outcome from GitHub without sending a second squash request.

## Table of changes

The middle column describes Dynamo’s GitHub rules as of December 14, 2026. The last column describes the proposed rollout on `main`. Emergency merges require separate activation.

| Policy | Dynamo main today | Proposed Kennedy policy |
| --- | --- | --- |
| Minimum approvals | GitHub requires one approval and a code owner review. One code owner can satisfy both. Unattributed Copilot PRs need an extra approval. | Standard merges require one qualifying reviewer for an employee’s branch in the same repository. All other PRs need two. |
| Area ownership | GitHub requests reviews from the generated `CODEOWNERS` file. It requires write access even for an external co-owner’s review to count. | Kennedy uses `areas.yaml`, `contributors.yaml` and current team membership. Maintainer approvals must cover every affected area. |
| Shared file example | An Operator or Ops owner can approve a change to `deploy/operator/Dockerfile`. | Maintainers must cover both areas. One employee can cover both, subject to the PR’s minimum reviewer count. |
| Employee approval | Dynamo limits merge access to NVIDIA employees. The person merging can rely on another code owner’s approval. GitHub has no separate employee review rule. | An employee other than the author must approve. That approval can also count toward the minimum. |
| New commits | GitHub can retain earlier approvals after a push. The rules allow a merge without approval of the latest push. | Standard merges need fresh approvals and a new command. An employee push or Update branch action supplies no review. |
| Who can merge | Users with write access can merge. Branch rules also list who can bypass them. | Only Kennedy can merge. In Phase 1, a verified employee can request a standard merge, even on their own PR. |
| How to merge | Once the rules pass, select Squash and merge in GitHub and confirm. | Post `/merge <sha>` in a new PR comment. Kennedy checks the latest commit, reviews and permissions before it squashes. |
| Role removal | GitHub uses repository permissions and the base branch’s `CODEOWNERS` file. | Kennedy rechecks the author, reviewers and requester. Losing employee status as the author can raise the minimum from one to two. |
| CI and conflicts | GitHub requires eight status checks, resolved review threads and a conflict-free PR. On a fork, `/ok to test <sha>` can start CI. | Standard merges require passing checks. Both commands require a conflict-free PR and a successful DCO check from GitHub App `1861`. |
| Emergency merges | GitHub rulesets specify which users and teams can bypass each rule. | The optional `/force-merge` command requires a reason, a separate employee reviewer and a signed record of any exceptions. |

## Proposed implementation

Kennedy runs as a containerized application in a Kubernetes cluster. It uses a GitHub App to receive webhooks, request reviews, publish decisions and merge eligible PRs.

### GitHub is the source of truth

A webhook tells Kennedy which PR to revisit. GitHub supplies the current state. Suppose Heidi approves commit `7ad316bf` and Fred pushes `92ce45ab` before Kennedy receives the approval event. Kennedy reads the PR again and sees that Heidi reviewed the earlier commit. Her approval cannot satisfy a standard merge of `92ce45ab`.

Kennedy reads the PR, changed files, reviews, team memberships, branch rules, check runs and commit statuses through GitHub’s REST API. It queries GitHub’s GraphQL API for mergeability, merge state and the review decision. It matches people by numeric GitHub user ID and checks which App supplied each required result.

Kennedy reads `contributors.yaml` and `.github/codeowners/areas.yaml` from the same commit at the tip of `main`. A PR that proposes adding a maintainer cannot use that appointment to authorize its own merge. Kennedy recalculates eligibility from GitHub each time, even if its last comment said the PR was ready. If required evidence is unavailable, Kennedy stops the merge.

### Which webhooks does Kennedy handle?

Kennedy’s FastAPI receiver uses the webhook secret to compute an HMAC-SHA256 signature over the original request body. It compares that signature with GitHub’s `X-Hub-Signature-256` header and checks the repository and App installation against the enrollment lists. Kennedy stores accepted work in SQLite before returning HTTP `202 Accepted`. A worker processes queued events one at a time.

| GitHub event | What Kennedy does |
| --- | --- |
| `pull_request` | Refreshes PR status. On a ready PR targeting `main`, Kennedy requests missing reviewers for `opened`, `reopened`, `ready_for_review`, `synchronize` and edits to the target branch. It ignores changes to the reviewer request list itself. |
| `pull_request_review` | Recalculates which approvals and requests for changes count after a review submission, edit or dismissal. |
| `pull_request_review_thread` | Refreshes GitHub’s merge state when someone resolves or reopens a conversation. |
| `issue_comment` | Reads new top-level PR comments for `/mergeable?`, `/merge` and `/force-merge`. Editing a comment cannot start a merge. |
| `workflow_run` | Refreshes affected PRs on `completed`. If GitHub omits the PR list, Kennedy looks up open PRs by commit SHA. |
| `status` | Refreshes open PRs associated with the commit whose status changed. |
| `push` to `main` | Revisits open PRs targeting `main` because the base code or ownership rules can change. |
| `ping`, `installation`, `installation_repositories` | Acknowledges connectivity and installation events without making a PR decision. |

Kennedy reads individual check results from GitHub during evaluation. It ignores `check_run` and `check_suite` deliveries to avoid repeating a full evaluation for every CI job.

### GitHub App permissions

Kennedy verifies that the App installation matches the repository named in the webhook. It requests separate, short-lived installation tokens for reading GitHub, publishing comments and submitting merges.

| GitHub App permission | Access | What Kennedy uses it for |
| --- | --- | --- |
| Metadata and Issues | Read | Identify the repository and receive comments on the PR conversation. |
| Contents and Pull requests | Read | Read policy files, PR commits, changed files and reviews. |
| Actions, Checks and Commit statuses | Read | Find workflow runs and evaluate required results for the latest commit. |
| Organization Members | Read | Resolve organization membership, area teams, employee status and command permissions. |
| Pull requests | Write | Request reviewers, publish signed comments and react to commands. |
| Contents | Write | Submit a squash with a separate token restricted to the target repository. |

Comment publication and merge execution require separate authorization. A repository can receive signed previews with merge execution disabled. GitHub enforces branch rules when Kennedy submits the request. To override an approved CI check, Kennedy also needs bypass permission on the ruleset that requires it.

### From a comment to a squash merge

The example below follows a standard `/merge` request. The HTTP acknowledgment means Kennedy accepted the delivery. GitHub confirms the merge later.

```mermaid
sequenceDiagram
    participant GH as GitHub
    participant K as Kennedy
    participant DB as SQLite
    GH->>K: Signed issue_comment delivery
    K->>DB: Queue the authenticated delivery
    K-->>GH: 202 Accepted
    K->>DB: Reserve the command by PR and comment ID
    K->>GH: Read the current PR, policy, reviews and CI
    GH-->>K: Current evidence and merge state
    K->>DB: Save the decision and evidence digest
    opt Initial decision allows a merge
        K->>GH: Recheck permissions, reviews, CI and commit IDs
        GH-->>K: Latest evidence
    end
    alt A requirement fails or the commit changes
        K->>GH: Post a signed reply explaining the blocker
    else All requirements still pass
        K->>DB: Record one attempt and queue the result lookup
        K->>GH: Request a squash for the full head SHA
        GH-->>K: Merge result
        K->>DB: Save the outcome
        K->>GH: Post a signed result
    end
```

Execution requires an enabled repository and a new command after activation. Kennedy matches the comment author’s numeric ID to the webhook sender and the current GitHub account. Only a human can request the merge.

The worker compares the PR head, base and policy commit IDs across both evaluations. It records the attempt and queues the result lookup in one SQLite transaction. Kennedy then calls `PUT /repos/{owner}/{repo}/pulls/{number}/merge` with `merge_method` set to `squash` and the full head SHA. GitHub rejects the request if the head changed.

### Logging and recovery

Operational logs include a UTC timestamp and severity. They show when Kennedy accepted a delivery, what it decided and why a request failed. Operators can trace a request by delivery ID, repository, PR number, commit IDs and decision ID.

SQLite holds the queue, command history, decisions and results. Kennedy uses GitHub’s delivery ID to recognize redeliveries. It also records the command’s comment ID so a second delivery of the same comment cannot initiate another squash.

Each decision includes the commit IDs, reviewers, CI results, blockers and a SHA-256 digest of the evidence. In audit mode, Kennedy appends signed JSON Lines records to a file. Changing the operational log level leaves audit recording active.

In GitHub mode, Kennedy signs the status comment and individual replies with Ed25519. Before updating a comment, Kennedy verifies the App identity, signature and matching entry in its local event log.

Before an emergency squash, Kennedy also saves a signed audit record and logs a `force_merge_attempt` warning for [alerting](#how-do-we-report-an-emergency-merge).

If a restart interrupts a reserved command before the merge attempt, Kennedy abandons it and asks for a new command. If the outcome of a recorded attempt is unknown, Kennedy reads the PR from GitHub. It retries the lookup or the reply with increasing, randomized delays and honors GitHub’s `Retry-After` header. It never repeats the squash automatically.

## Rollout

### Standard merges

Map existing owners to contributor roles. Connect the employee team to a directory that tracks current employees. In staging, demonstrate that a valid command merges the reviewed commit and a manual merge fails.

Only the Kennedy App can update `main` under the proposed rules. Both the organization and the repository require a code owner review. We need to replace both requirements with Kennedy’s area reviews. We also need to adapt the CI job that checks the generated `CODEOWNERS` file. GitHub will still enforce required CI, review thread resolution and squash merges.

### Manual trials

The governance repository keeps the walkthrough, driver and tester assignments together in `kennedy/tests/manual/`. The staging repository holds the sample files and the actual ownership policy. Run `python3 kennedy/tests/manual/trials.py plan C01` from a governance checkout to preview the first case offline.

Use `--config <file>` before the command to substitute logins, area labels and expected reviewers for a run. Kennedy still reads the target branch and live GitHub teams. The driver can open or reuse a staging PR, inspect it and preview cleanup. Testers submit their own reviews and commands.

The 37 manual variants exercise `area-maintainers`. Also test the Phase 1 default with an employee branch and an employee fork. One employee maintainer can satisfy the first PR while the fork needs a second person.

### Emergency activation

Emergency merges are off by default. Keep `KENNEDY_FORCE_MERGE_TEAMS` empty until the project approves the emergency policy. An empty team list disables the command for everyone, including project leaders. For Dynamo, the proposed team is `ai-dynamo/release-managers`. An empty `KENNEDY_FORCE_MERGE_CI_CHECKS` list disables CI exceptions.

GitHub grants bypass rights across an entire ruleset. Put the approved CI checks in a separate ruleset before granting Kennedy a bypass. Keep DCO and the other protections outside that ruleset. Scope the update restriction to `main`.

Route Kennedy’s `force_merge_attempt` warning to the release team’s Slack or audit channel. Test both commands in staging with a failing check on the approved list. The standard request must stop. A qualified emergency request can proceed. Make sure that the team receives the alert and can find the outcome on the PR.

Repeat with a failed DCO check. Both commands must stop. Test recovery from an audit backup before activation.

# Alternate Solutions

## Raise the GitHub approval count to two

Two Operator reviewers can approve the shared Dockerfile before anyone from Ops sees it. Counting approvals alone cannot tell us which areas reviewed the change.

## Let a person merge after Kennedy reports success

A push or role change can make the comment stale. Asking Kennedy to perform the squash lets it read the current state again and tell GitHub exactly which commit to merge.

# Worked examples

These examples use a simplified ownership map with just three areas (Runtime, Ops and Process). For a real PR, use [Dynamo’s current ownership map](https://github.com/ai-dynamo/dynamo/blob/main/.github/codeowners/areas.yaml) to identify every area responsible for each changed file.

## Who’s who

Each example starts with these nine fictional contributors. Unless we name another author, Fred opens a PR from his fork. Only reviews from people other than the author count.

| Person | NVIDIA employee? | Role | What their approval covers | Other teams |
| --- | --- | --- | --- | --- |
| Alice | No | Maintainer | Maintainer approval for Runtime. | Neither |
| Bob | No | Maintainer | Maintainer approval for Ops. | Neither |
| Charles | No | Area reviewer | One Runtime review. Runtime still needs a maintainer. | Neither |
| Diane | No | Area reviewer | One Runtime review. Runtime still needs a maintainer. | Neither |
| Eric | No | Core maintainer | Maintainer approval for Runtime. His role excludes Ops and Process. | Neither |
| Fred | No | Trusted contributor | No assigned area. His review cannot count toward the minimum. | Neither |
| Grace | Yes | No area role | Employee approval only. | Access and Project |
| Heidi | Yes | Maintainer | Runtime and Process through their area teams. Her approval also counts as an employee review. | Access and Project |
| Ivy | Yes | Project leader | Every area, including Ops and Process. Her approval also counts as an employee review. | Access |

### What do the team names mean?

Access means `ai-dynamo/access-nvidian`. Project means `ai-dynamo/team-dynamo`. External contributors get their roles from `contributors.yaml` and belong to no GitHub teams in the organization. Only Grace, Heidi and Ivy belong to the employee team.

### Who can ask Kennedy to merge?

In Phase 1, Grace, Heidi and Ivy can request a standard merge. For examples that use `area-maintainers`, Alice, Eric, Heidi and Ivy can request a merge on a Runtime PR. Bob can request one if the PR also touches Ops.

## The same fix from two branches

Grace works for NVIDIA. Heidi also works for NVIDIA and maintains Runtime. In each example, Heidi approves the latest commit of a Runtime fix. Assume DCO, CI and the other GitHub rules pass.

| Where does the fix come from? | What does Kennedy report? |
| --- | --- |
| Grace opens a branch in the Dynamo repository. | One qualifying reviewer required. Heidi covers Runtime and supplies the employee review. Grace can request the merge under Phase 1. |
| Grace submits the same change from her fork. | Two qualifying reviewers required. Charles can approve as a Runtime reviewer to complete the reviews. |
| GitHub reports a same-repository branch but Kennedy cannot verify the author as an employee. | Two qualifying reviewers required. A branch in Dynamo alone cannot give an external author the lower minimum. |

### One qualifying review can still leave a gap

Grace opens a same-repository PR. Alice approves as the external Runtime maintainer. The minimum and Runtime coverage are complete, but the PR still needs an employee review. Ivy can supply it. If Heidi approves first, her approval alone meets all three requirements.

Now change a file shared by Runtime and Ops. Heidi approves. The minimum is one, but Heidi cannot cover Ops. Bob can approve as the Ops maintainer. If a required job fails, the standard merge still waits for CI.

### The author leaves the employee team

Heidi approves Grace’s same-repository Runtime change. Before Kennedy sends the squash, Grace loses employee membership. The minimum rises to two. Charles can supply the second review. Under Phase 1, Heidi or Ivy can then request the merge.

## A pull request from a fork

Fred, an external trusted contributor, opens a PR to fix a Runtime bug. The latest commit starts with `7ad316bf`. Alice and Heidi both maintain Runtime. Heidi works for NVIDIA and Alice is external. This example uses the Phase 1 employee policy.

### Can we merge with two approvals?

Alice approves. Fred posts `/mergeable?` to see what remains. Kennedy still needs a second Runtime review and an employee review. Heidi approves the same commit, which satisfies both. Once CI passes and all threads are resolved, Grace, an employee without an area role, can post `/merge 7ad316bf`.

### What if both reviewers are external?

Charles, an external Runtime reviewer, approves instead of Heidi. Alice supplies the maintainer approval and Charles supplies the second review. Both reviewers are external. When Grace posts `/merge 7ad316bf`, Kennedy still needs an employee review. Grace selects Approve in GitHub and posts the command again.

### Can the author request the merge?

Grace opens a Runtime PR from her fork. Alice, the Runtime maintainer, and Eric, the core maintainer, approve it. Both are external. Grace can request a merge as an employee, but she cannot approve her own PR. Heidi can supply the missing employee approval. Grace can then post `/merge` with the latest commit ID.

### What does a thumbs up mean?

Kennedy uses the eyes reaction while it processes a command. A thumbs up on `/mergeable?` means the query succeeded, even if the PR is blocked. For a live merge, look for the reply with the squash commit ID. A thumbs down means Kennedy denied the request or could not complete it.

## Who can ask Kennedy to merge the same PR?

Fred’s Runtime PR has approvals from Alice and Heidi. Both maintain Runtime, and Heidi also supplies the employee approval. The PR is ready. Now change only the policy that determines who can send `/merge`.

### Employees only

Under `nvidia-employees`, Grace can request the merge without a Runtime role. Kennedy declines requests from Alice, Fred and Charles. None belongs to the employee team.

### Access team or project team

Under `org-members`, Ivy can request the merge because she belongs to the access team. Under `project-members`, Grace can request it and Ivy cannot. Only Grace and Heidi belong to the project team. Fred can ask `/mergeable?`, but his trusted contributor role gives him no `/merge` authority under any of the five policies.

### Any maintainer or an affected maintainer

Under `maintainers`, Bob can request a merge for Runtime. Charles cannot, because he is an area reviewer. Under `area-maintainers`, Alice can request the merge and Bob cannot. Alice maintains Runtime. Bob maintains Ops.

### What if access changes while Kennedy is working?

Grace sends the command. She then leaves the employee team before Kennedy’s final review. Kennedy declines her command even though Heidi’s employee approval still counts. The same result applies if Grace loses access team membership under `org-members` or project membership under `project-members`.

### Can a bot send the command?

A bot account belongs to all three teams and maintains Runtime. Kennedy rejects its command under all five policies. A human who qualifies under the selected policy must post the comment.

### What if Kennedy cannot read the employee team?

Alice and Heidi approve. GitHub cannot return the employee team, so Kennedy cannot establish Heidi’s employee status or Grace’s permission to issue the command. Area review requests can still go out. Restore team access and run `/mergeable?` again.

## Which reviews count?

The following standard merge examples use `area-maintainers`. Alice can request a merge for Runtime because she maintains it. Under Phase 1, a verified NVIDIA employee must send that command. The author and source branch still determine the minimum.

### Two ways to approve Fred’s fix

Alice and Heidi approve Fred’s Runtime fix. Alice asks `/mergeable?` first. She posts `/merge 7ad316bf` once the PR is ready. Kennedy squashes the PR once. If Charles approves instead of Heidi, Grace can supply the separate employee review. Alice can then request the same merge.

### Two approvals from one person

Heidi approves Fred’s change twice. Kennedy counts one reviewer. Her approval already covers Runtime and the employee requirement. Alice or Charles can supply the missing review.

### A trusted contributor approves

Bob opens a Runtime PR. Heidi and Fred approve. Fred is a trusted contributor, but he has no Runtime review role. Kennedy still needs a second person who maintains or reviews Runtime.

### Two area reviewers approve

Charles and Diane, both external Runtime reviewers, approve Fred’s PR. Grace supplies employee approval. These three approvals still leave a gap. Neither reviewer maintains Runtime, and Grace has no area role. Alice can supply the missing maintainer approval.

### An employee leaves a comment

Alice and Eric, both external maintainers, approve Fred’s change. Grace, an NVIDIA employee, writes “Looks good.” Kennedy still needs an employee to select Approve in GitHub. A comment by itself supplies no approval.

### A reviewer requests changes

Alice and Heidi approve. Charles, an external reviewer, selects Request changes. Even with two approvals, Kennedy blocks the merge. Charles reviews the author’s explanation and approves the same commit. Alice can now ask Kennedy to merge.

### Someone dismisses an approval

Alice and Heidi approve. Someone dismisses Alice’s approval. Heidi’s review still counts, so the author needs one more Runtime reviewer.

## Which areas need a maintainer?

### The PR changes only Runtime

Eric is a core maintainer. He can cover Runtime without a separate Runtime assignment. Eric and Heidi approve Fred’s PR. Heidi also supplies the employee review, and Eric can request the merge.

### A file moves from Runtime to Ops

Fred moves a file without changing its contents. Kennedy requests both teams because the old path belongs to Runtime and the new path belongs to Ops. Eric covers Runtime, Bob covers Ops and Grace supplies the employee approval. Eric can request the merge.

### A single file belongs to both teams

Fred edits a file shared by Runtime and Ops. Alice and Heidi both maintain Runtime. Neither maintains Ops, so Kennedy still needs Bob’s approval for Ops. Eric, Bob and Grace can also satisfy the requirements together. In that case Bob can request the merge.

### The PR changes only Ops or only Process

Bob and Ivy approve an Ops change. Heidi and Ivy approve a separate Process change. Ivy is an employee and a project leader. She can request either merge. Eric cannot request either one because his core maintainer role excludes both areas.

### A new path has no owner

Fred adds a file outside every declared area. Even if Eric and Ivy approve, Kennedy reports that the file has no owner. Establish ownership on `main` first. For a deletion, Kennedy uses the original path.

### GitHub cannot find an area team

A Runtime change needs the Runtime team, but GitHub cannot return it. Kennedy names the team, requests the available reviewers and blocks the merge. If only an unrelated team is missing, Kennedy warns the author. It counts known maintainers and excludes any area reviewer whose role it cannot establish.

## What can change after approval?

### The author adds a fix after approval

Fred pushes a new commit, `92ce45ab`. Alice and Heidi approve it. Alice uses the old command, `/merge 7ad316bf`. Kennedy declines even though the reviews are current. A new comment with `/merge 92ce45ab` targets the reviewed commit.

### An employee pushes to someone else’s branch

Ivy, an NVIDIA employee, opens a Runtime PR from a branch in Dynamo. Grace, another employee, approves it and then pushes a fix. Alice and Charles approve the fix. Their reviews cover Runtime, but Grace’s earlier approval belongs to the old commit. Grace can approve again because Ivy is the author. Alice can then request the merge.

### Someone clicks Update branch

Heidi approves Ivy’s PR. Grace clicks Update branch after `main` moves. Alice and Charles approve the resulting commit. Kennedy still needs an employee review of the new commit. Heidi can review the new commit, even though Grace updated the branch. Alice can then request the merge.

### A reviewer leaves a team

Alice and Heidi approve Fred’s Runtime PR. Heidi then leaves the Runtime team. She still belongs to the employee and Process teams, so her employee review counts. Only Alice still qualifies for Runtime. Charles, a Runtime reviewer, can supply the missing second review.

### The person requesting the merge loses access

Alice and Eric cover Runtime, and Grace supplies employee approval. Heidi leaves the Runtime team before she sends `/merge`. The PR is still ready. Kennedy declines Heidi’s command because this example requires an affected maintainer. Alice or Eric can request the merge.

### An employee leaves the employee team

Alice, Charles and Grace approve. Grace then leaves the employee team. Her review stays visible on GitHub. Kennedy now needs a current employee, such as Heidi, to approve the latest commit.

### A PR changes the contributor list

Fred proposes adding Grace as a Process maintainer in `contributors.yaml`. Heidi and Ivy approve. Grace cannot use the proposed role to merge this PR. Kennedy reads roles from `main`. After an update to `main`, Kennedy reevaluates open PRs.

### The contributor list changes after a review

Alice approves Fred’s Runtime fix. An update to `contributors.yaml` on `main` removes her only maintainer role. Kennedy now needs a replacement reviewer. Heidi can still approve for Runtime through her GitHub team, even if her name is absent from `contributors.yaml`. Removing Fred’s trusted contributor role alone leaves the PR eligible if all other rules pass.

## Why did the PR fail to merge?

### CI is still running or a job failed

Alice and Heidi approve while a required job runs. Alice requests a merge. Kennedy declines. The job later fails, so a second request also fails. Fix the failure. If the fix changes the commit, get fresh reviews. Send a new command when CI passes.

### The PR is a draft

Fred converts an approved PR to a draft. Kennedy declines the command. Mark the PR ready again. Read the current status before sending a new command.

### A conflict appears

Another change lands on `main` after the reviews. GitHub reports a conflict. Resolve it on the PR branch and ask for reviews of the resulting commit. Use that commit’s SHA in the next command.

### The PR closed, reopened or changed its target

Fred closes his PR before Alice comments. Kennedy leaves it closed. Fred reopens it. Kennedy checks which reviews and CI results still apply. Alice must post a new command. If Fred instead targets `release/1.8.0`, Kennedy ignores the PR and its commands. A different target such as `scratch` is ineligible.

### CI passed, but nobody posted a valid command

A green run, an approval and `/mergeable?` can all update status. Each merge requires a new command. Editing an old comment or adding “please” to `/merge 7ad316bf` cannot start a merge. Post `/merge 7ad316bf` by itself in a new comment.

### The PR is ready, but the commenter lacks permission

Diane opens a Runtime PR. Alice and Heidi approve. Grace can refresh the status. Fred is a trusted contributor, Charles reviews Runtime and Bob maintains Ops. Kennedy declines their three merge requests because none of them maintains Runtime.

### Kennedy says “would merge”

The repository allows preview comments only. Alice sends a valid command and Kennedy reports a passing evaluation. The PR stays open. Even a thumbs up on a preview means only that the request passed evaluation.

## When can an emergency merge proceed?

For these examples only, the project enables emergency merges. Grace is a release manager on the configured team. Ivy is the project leader. Both are NVIDIA employees and organization members. Fred opens the PR from his fork.

### One area review and a CI outage

Fred changes a file shared by Runtime and Ops. Heidi approves the latest commit. She covers Runtime and supplies the independent employee review. The Ops maintainer is unavailable, and a runner outage blocks `pre-merge-status-check`. The DCO App reports success.

A standard `/merge` fails. If the project allows an exception for that exact CI check, Grace can post this command.

```text
/force-merge 7ad316bf INC1234 Restore service during the runner outage
```

Kennedy records the missing second review, the missing Ops approval and the named CI check as exceptions. If another required job fails outside the approved list, Kennedy stops.

### A release manager approved the change

Grace approves Fred’s change and then sends the emergency command herself. Her own approval cannot provide the independent employee review for her command. Heidi can approve the current commit as a Runtime maintainer and employee. If Grace authored the PR, only another authorized person such as Ivy can request the emergency merge.

### A branch update changes the SHA

Heidi approves Fred’s Runtime change. An update from `main` changes the commit ID but leaves the patch identical. With passing CI, Kennedy can use Heidi’s earlier approval for a review exception after comparing both patches. A change to the patch or a request to waive CI requires a fresh employee approval.

### A required protection fails

A skipped DCO check, an open change request or a merge conflict stops the attempt. So does a missing incident or issue reference. If the audit file cannot record the attempt, Kennedy stops before contacting GitHub to squash.

## Who gets a review request?

Alice, a Runtime maintainer, opens a draft PR in her own area. Someone manually requests Fred, the trusted contributor. Charles, a Runtime reviewer, reviews the draft. Kennedy waits until Alice marks it ready. Alice later adds a file shared with Ops.

### All reviewers

With `all`, Kennedy requests the Runtime team and Diane, the other Runtime reviewer. Alice is the author, and Charles already reviewed that commit. After the push, Kennedy adds the Ops team, Bob and Charles. Bob maintains Ops. Charles’s earlier review applies to the old commit.

### Maintainers and teams

With `maintainers`, Kennedy requests the Runtime team first. After the push it adds Bob and the Ops team. It skips the individual requests to Charles and Diane.

### Teams only

With `teams-only`, Kennedy requests the Runtime team and later the Ops team. All three options preserve Fred’s manual request. In each case, Bob and Heidi can approve the new commit and Bob can ask Kennedy to merge.

### One name in the request is invalid

GitHub rejects a batch of requests because one person is unavailable. Kennedy retries the remaining requests individually and names the failed recipient. If Kennedy cannot resolve a declared contributor’s login, fix the entry on `main` before the PR can merge.

## What if GitHub does not confirm the merge?

### GitHub delivers the same command twice

GitHub delivers Alice’s comment a second time after the squash. Kennedy recognizes the comment and keeps the original result. It makes one merge attempt. If the confirmation comment fails, Kennedy retries the reply.

### The connection drops during the squash

Kennedy reads the PR state instead of repeating the squash request. If GitHub confirms the merge, Kennedy reports the commit and who merged it. If GitHub still shows the PR open, inspect it before sending another command. The original request can finish after that first status update.

### The PR changes while Kennedy is deciding

If the PR or `main` changes during evaluation, refresh the status and issue a new command. GitHub also checks the PR commit at the instant of the squash. Membership and role changes can arrive after Kennedy’s final lookup. Directory updates can take time to reach GitHub.

# References

- [GitHub webhook events and payloads](https://docs.github.com/en/webhooks/webhook-events-and-payloads)
- [Validating webhook deliveries](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries)
- [GitHub App permissions](https://docs.github.com/en/rest/authentication/permissions-required-for-github-apps)
- [Installation access tokens](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-an-installation-access-token-for-a-github-app)
- [GitHub’s squash merge API](https://docs.github.com/en/rest/pulls/pulls#merge-a-pull-request)
- [GitHub code owner requirements](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)
- [Dynamo main rules](https://github.com/ai-dynamo/dynamo/rules?ref=refs%2Fheads%2Fmain)
- [Dynamo CODEOWNERS guide](https://github.com/ai-dynamo/dynamo/blob/f62a7608940d7809e12278ca7e2a94aa73a3ef7b/.github/codeowners/README.md)
- [Dynamo area definitions](https://github.com/ai-dynamo/dynamo/blob/f62a7608940d7809e12278ca7e2a94aa73a3ef7b/.github/codeowners/areas.yaml)
- [Fork CI policy](https://github.com/ai-dynamo/dynamo/blob/f62a7608940d7809e12278ca7e2a94aa73a3ef7b/CONTRIBUTING.md)
