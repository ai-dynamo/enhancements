# Merging Dynamo pull requests with Kennedy

**Status**: Draft

**Authors**: [@saturley-hall](https://github.com/saturley-hall)

**Category**: Process

## Contents

- [Summary](#summary)
- [Motivation](#motivation)
- [Proposal](#proposal)
  - [Who needs to approve?](#who-needs-to-approve)
  - [How do I get my PR merged?](#how-do-i-get-my-pr-merged)
  - [How Kennedy chooses reviewers](#how-kennedy-chooses-reviewers)
  - [Table of changes](#table-of-changes)
  - [Who can request a merge?](#who-can-request-a-merge)
  - [Rollout](#rollout)
- [Alternate Solutions](#alternate-solutions)
- [Worked examples](#worked-examples)
  - [Who’s who](#whos-who)
  - [A pull request from a fork](#a-pull-request-from-a-fork)
  - [Who can ask Kennedy to merge the same PR?](#who-can-ask-kennedy-to-merge-the-same-pr)
  - [Which reviews count?](#which-reviews-count)
  - [Which areas need a maintainer?](#which-areas-need-a-maintainer)
  - [What can change after approval?](#what-can-change-after-approval)
  - [Why did the PR fail to merge?](#why-did-the-pr-fail-to-merge)
  - [Who gets a review request?](#who-gets-a-review-request)
  - [What if GitHub does not confirm the merge?](#what-if-github-does-not-confirm-the-merge)
- [References](#references)

# Summary

Dynamo is becoming a community-managed project. Contributors outside NVIDIA who demonstrate leadership in an area will be able to approve work in that area or request changes.

We propose using Kennedy, a GitHub App, to enforce those decisions on pull requests (PRs) in `ai-dynamo/dynamo`. Reviewers still use GitHub. In Phase 1, a verified NVIDIA employee posts `/merge <sha>` on the PR. Only Kennedy can squash and merge into `main`.

# Motivation

NVIDIA manages the repository. Its internal controls limit who can write to it. [GitHub requires code owners to have write access](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners) to the repository. We need a way for an external maintainer’s review to count without granting them that access.

Consider a change to `deploy/operator/Dockerfile`. Operator and Ops share that file. Today, either team can satisfy GitHub’s code owner rule. We want both areas to have a say. Authors need to see whose approval they still need.

# Proposal

## Who needs to approve?

Two different people must approve the latest commit. Each must be a maintainer or a designated reviewer for at least one affected area. The author and bots cannot supply either approval. An open request for changes blocks the merge even when two people approve.

Every affected area needs a maintainer’s approval. One person can cover several areas. An area reviewer can supply the second approval once maintainers cover all areas.

An NVIDIA employee other than the author must also approve that commit. If one of the two reviewers is an employee, two reviews can be enough. If both reviewers are external, ask an employee for a third review.

For the Dockerfile, an Operator maintainer and an Ops maintainer can cover both areas. If either is an employee, those two approvals are enough.

## How do I get my PR merged?

1. Mark the PR ready for review. Kennedy requests reviewers for the files you changed.
2. Post `/mergeable?` in a new PR comment. Kennedy lists the approvals that count and any remaining blockers. Anyone who can comment can ask.
3. Resolve outstanding review threads. Wait for required CI to pass. If you push a fix, ask reviewers to approve the new commit.
4. Ask a verified employee to post `/merge <sha>` as a new comment. Replace `<sha>` with the latest commit ID or a prefix of 8 to 40 hexadecimal characters. If the ID starts with `7ad316bf`, post `/merge 7ad316bf` by itself.
5. Read Kennedy’s reply. It gives the squash commit ID on success or explains what blocked the merge. After you fix a blocker, post a new command for the current commit.

## How Kennedy chooses reviewers

An area is a set of files with shared maintainers. Kennedy reads `.github/codeowners/areas.yaml` and the root `contributors.yaml` from the same commit on `main`. It requests reviews from the affected teams, named maintainers and area reviewers. It uses current team membership to decide whose reviews count. For a rename, both paths matter. For a deletion, the old path matters.

A core maintainer covers all areas except Ops and Process. A project leader covers all areas. Trusted contributor status alone does not qualify someone to review an area.

## Table of changes

As of December 13, 2026, Kennedy logs decisions for Dynamo. GitHub enforces the rules in the middle column. The last column describes Phase 1.

| Policy | Dynamo main today | Proposed Kennedy policy |
| --- | --- | --- |
| Minimum approvals | GitHub requires one approval and a code owner review. One code owner can satisfy both. Unattributed Copilot PRs need an extra approval. | Two people who maintain or review an affected area must approve the latest commit. Each person counts once. Kennedy excludes the author and bots. |
| Area ownership | GitHub requests reviews from the generated `CODEOWNERS` file. It requires write access even for an external co-owner’s review to count. | Kennedy uses `areas.yaml`, `contributors.yaml` and current team membership. Maintainer approvals must cover every affected area. |
| Shared file example | An Operator or Ops owner can approve a change to `deploy/operator/Dockerfile`. | Both areas need a maintainer’s approval. One person can cover both, but a second qualified person still needs to approve. |
| Employee approval | Dynamo limits merge access to NVIDIA employees. The person merging can rely on another code owner’s approval. GitHub has no separate employee review rule. | An employee other than the author must approve in GitHub. A qualified employee can also count toward the two area reviews. |
| New commits | GitHub can retain earlier approvals after a push. The rules allow a merge without approval of the latest push. | Every new commit requires fresh approvals and a new command. An employee push or Update branch action supplies no review. |
| Who can merge | Users with write access can merge. Branch rules also list who can bypass them. | Only the Kennedy App can merge. In Phase 1, a verified employee can request the merge, even on their own PR. |
| How to merge | Once the rules pass, select Squash and merge in GitHub and confirm. | Post `/merge <sha>` in a new PR comment. Kennedy checks the latest commit, reviews and permissions before it squashes. |
| Role removal | GitHub uses repository permissions and the base branch’s `CODEOWNERS` file. | Kennedy reads current roles again before merging. If a person loses their only qualifying role, their review or command stops counting. |
| CI and conflicts | GitHub requires eight status checks, resolved review threads and a conflict-free PR. On a fork, `/ok to test <sha>` can start CI. | Use `/mergeable?` to refresh the status. Kennedy blocks a merge if GitHub reports a conflict or a required check is pending or failing. |

## Who can request a merge?

Each deployment uses one policy. The policy governs who can post a valid `/merge` command. Authors who qualify can request a merge for their own PR. Other people must supply the same approvals in every mode.

- `nvidia-employees` is the proposed Phase 1 default. It uses the team in `KENNEDY_NVIDIA_EMPLOYEE_TEAM`.
- `org-members` uses the `ai-dynamo/access-nvidian` team. GitHub organization membership alone is insufficient.
- `project-members` uses the target project’s team. For Dynamo, this is `ai-dynamo/team-dynamo`, even for a PR from a fork.
- `maintainers` allows any area maintainer, core maintainer or project leader.
- `area-maintainers` requires authority over at least one affected area. The same rules for core maintainers and project leaders apply.

## Rollout

First, map existing owners to contributor roles. Connect the employee team to a directory that tracks current employees. In staging, we need to demonstrate that a valid command merges the reviewed commit and a manual merge fails.

Only the Kennedy App can update `main` under the proposed rules. Both the organization and the repository require a code owner review. We need to replace both requirements with Kennedy’s area reviews. We also need to adapt the CI job that checks the generated `CODEOWNERS` file. GitHub will still enforce required CI, review thread resolution and squash merges.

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
| Fred | No | Trusted contributor | No assigned area. His review cannot count toward the required two. | Neither |
| Grace | Yes | No area role | Employee approval only. | Access and Project |
| Heidi | Yes | Maintainer | Runtime and Process through their area teams. Her approval also counts as an employee review. | Access and Project |
| Ivy | Yes | Project leader | Every area, including Ops and Process. Her approval also counts as an employee review. | Access |

### What do the team names mean?

Access means `ai-dynamo/access-nvidian`. Project means `ai-dynamo/team-dynamo`. External contributors get their roles from `contributors.yaml` and belong to no GitHub teams in the organization. Only Grace, Heidi and Ivy belong to the employee team.

### Who can ask Kennedy to merge?

In Phase 1, Grace, Heidi and Ivy can request a merge. For examples that use `area-maintainers`, Alice, Eric, Heidi and Ivy can request a merge on a Runtime PR. Bob can request one if the PR also touches Ops.

## A pull request from a fork

Fred, an external trusted contributor, opens a PR to fix a Runtime bug. The latest commit starts with `7ad316bf`. Alice and Heidi both maintain Runtime. Heidi works for NVIDIA and Alice is external. This example uses the Phase 1 employee policy.

### Can we merge with two approvals?

Alice approves. Fred posts `/mergeable?` to see what remains. Kennedy still needs a second Runtime review and an employee review. Heidi approves the same commit, which satisfies both. Once CI passes and all threads are resolved, Grace, an employee without an area role, can post `/merge 7ad316bf`.

### What if both reviewers are external?

Charles, an external Runtime reviewer, approves instead of Heidi. Alice supplies the maintainer approval and Charles supplies the second review. Both reviewers are external. When Grace posts `/merge 7ad316bf`, Kennedy still needs an employee review. Grace selects Approve in GitHub and posts the command again.

### Can the author request the merge?

Grace opens her own Runtime PR. Alice, the Runtime maintainer, and Eric, the core maintainer, approve it. Both are external. Grace can request a merge as an employee, but she cannot approve her own PR. Heidi can supply the missing employee approval. Grace can then post `/merge` with the latest commit ID.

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

The remaining examples use `area-maintainers`. Alice can now request a merge for Runtime because she maintains it. Under Phase 1, a verified NVIDIA employee must send that command. The review requirements stay the same.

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

Ivy, an NVIDIA employee, opens a Runtime PR. Grace, another employee, approves it and then pushes a fix. Alice and Charles approve the fix. Their reviews cover Runtime, but Grace’s earlier approval belongs to the old commit. Grace can approve again because Ivy is the author. Alice can then request the merge.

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

Alice approves a Runtime fix. An update to `contributors.yaml` on `main` removes her only maintainer role. Kennedy now needs a replacement reviewer. Heidi can still approve for Runtime through her GitHub team, even if her name is absent from `contributors.yaml`. Removing the author’s role alone does not disqualify the PR.

## Why did the PR fail to merge?

### CI is still running or a job failed

Alice and Heidi approve while a required job runs. Alice requests a merge. Kennedy declines. The job later fails, so a second request also fails. Fix the failure. If the fix changes the commit, get fresh reviews. Send a new command when CI passes.

### The PR is a draft

Fred converts an approved PR to a draft. Kennedy declines the command. Mark the PR ready again. Read the current status before sending a new command.

### A conflict appears

Another change lands on `main` after the reviews. GitHub reports a conflict. Resolve it on the PR branch and ask for reviews of the resulting commit. Use that commit’s SHA in the next command.

### The PR closed or changed its target

An approved PR closes before Alice comments. Kennedy leaves it closed. On a different PR, Fred changes the target from `main` to a test branch. Kennedy declines because this policy applies only to `main`.

### CI passed, but nobody posted a valid command

A green run, an approval and `/mergeable?` can all update status. Each merge requires a new command. Kennedy ignores edits to old comments, `/force-merge 7ad316bf` and `/merge 7ad316bf please`. Post `/merge 7ad316bf` by itself in a new comment.

### The PR is ready, but the commenter lacks permission

Diane opens a Runtime PR. Alice and Heidi approve. Grace can refresh the status. Fred is a trusted contributor, Charles reviews Runtime and Bob maintains Ops. Kennedy declines their three merge requests because none of them maintains Runtime.

### Kennedy says “would merge”

The repository allows preview comments only. Alice sends a valid command and Kennedy reports a passing evaluation. The PR stays open. Even a thumbs up on a preview means only that the request passed evaluation.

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

- [GitHub code owner requirements](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)
- [Dynamo main rules](https://github.com/ai-dynamo/dynamo/rules?ref=refs%2Fheads%2Fmain)
- [Dynamo CODEOWNERS guide](https://github.com/ai-dynamo/dynamo/blob/f62a7608940d7809e12278ca7e2a94aa73a3ef7b/.github/codeowners/README.md)
- [Dynamo area definitions](https://github.com/ai-dynamo/dynamo/blob/f62a7608940d7809e12278ca7e2a94aa73a3ef7b/.github/codeowners/areas.yaml)
- [Fork CI policy](https://github.com/ai-dynamo/dynamo/blob/f62a7608940d7809e12278ca7e2a94aa73a3ef7b/CONTRIBUTING.md)
