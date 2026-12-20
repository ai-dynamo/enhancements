# Dependency-driven CI for frontend-crates with Bazel

**Linear issue:** [DIS-3572](https://linear.app/nvidia/issue/DIS-3572/use-bazel-dependencies-to-select-frontend-crates-ci-builds-and-tests). It tracks the work and points back here.

**Status**: Draft

**Authors**: [Keiven Chang](https://github.com/keivenchang)

**Category**: Architecture

**Replaces**: N/A

**Replaced By**: N/A

**Sponsor**: TBD

**Required Reviewers**: TBD (frontend-crates maintainers, devops)

**Review Date**: TBD

**Pull Request**: [enhancements#105](https://github.com/ai-dynamo/enhancements/pull/105)

**Implementation PR / Tracking Issue**: [DIS-3572](https://linear.app/nvidia/issue/DIS-3572), [frontend-crates#677](https://github.com/ai-dynamo/frontend-crates/pull/677), [#678](https://github.com/ai-dynamo/frontend-crates/pull/678), [#711](https://github.com/ai-dynamo/frontend-crates/pull/711), [#739](https://github.com/ai-dynamo/frontend-crates/pull/739), [#710](https://github.com/ai-dynamo/frontend-crates/pull/710), [#711](https://github.com/ai-dynamo/frontend-crates/pull/711)

# Summary

frontend-crates CI got about 5 times slower since June, and every push pays for it. This DEP makes CI rerun only the tests a push actually affects, using Bazel's dependency graph. Everything else comes back from a cache, already known to pass.

![CI time, CI runs, and PRs per week, through 2026-12-11](NNNN_images/ci_summary_3up_2026-12-11_382ce38.png)

* **The problem:** a typical CI run went from about 5 minutes in June to about 28 in early December. Most runs are re-pushes to an open PR (1,974 of 2,546 PR runs), and each one reruns everything.
* **Early results:** on today's `main`, a full CI run with [#678](https://github.com/ai-dynamo/frontend-crates/pull/678) took 16.9 minutes instead of 26.5 with [#677](https://github.com/ai-dynamo/frontend-crates/pull/677) alone, before Bazel had any cache. A re-push that changed nothing reran 0 of 105 Bazel test targets, and `bazel-rust` took 1.2 minutes instead of 13.5. A README-only push reran 0 tests. A release-plz version bump reruns 2 of 119 test targets instead of 22. With conformance fixtures moved into per-family Bazel targets, the latest #678 run took 13.5 minutes.
* **What stays the same:** Cargo still owns dependencies, releases, and local builds. A daily run on `main` still runs every test with no cache, plus the full Cargo suite.
* **What's next:** land #677 and #678 so `main` builds a Bazel cache. Conformance fixtures now run as one Bazel target per parser family, so a push only reruns the families it touches. That leaves the trimmed Cargo `rust` job (11.8 minutes on the latest #678 run) as the longest job. Next is moving its capture tests, which need git history, into Bazel.

The full CI history and how it was measured are in [Appendix B](#appendix-b-frontend-crates-ci-build-time-may-to-december-2026).

# Motivation

Every push pays the full cost, even a one-line fix or a README edit. Cargo caches compiled code, but it doesn't remember that a test already passed. So it reruns about 4,000 Rust tests plus about 20 minutes of conformance checks every time.

It gets worse as we add parsers. We have 17 v2 tool-call parser families today; vLLM has about 55 and SGLang about 42. Fixing one parser shouldn't rerun all of them.

The usual workaround is hand-written path rules ("skip tests if only Markdown changed"). Those drift as the code changes, and one wrong rule silently skips a test that should have failed. Bazel builds the graph from what each test declares it reads, and its sandbox fails a test that reads anything else.

## Goals

* A push reruns only the tests and conformance checks whose inputs changed; everything else is reused from a cache.
* The decision comes from a dependency graph, not hand-written rules.
* Cargo stays the only place people declare dependencies.
* Adding a parser family doesn't make every push slower.

### Non Goals

* Replacing Cargo for releases, publishing to crates.io, or local development.
* Moving the browser-based conformance checks into Bazel in the first phase.
* Remote build execution.

## Requirements

### REQ 1 Safe Reuse

A test result **MUST** be reused only when every declared input is byte-for-byte identical to a run that passed. Any change to an input **MUST** rerun the test.

Tests **MUST** run in Bazel's sandbox with no network, a private `/tmp`, and no absolute paths into the source tree, so a read of an undeclared file fails instead of passing on a stale input. A scheduled run on `main` **MUST** execute every test at least once a day with no cached results (`--nocache_test_results`), so an undeclared input can't hide behind a cached pass.

### REQ 2 Cargo Stays the Source of Truth

`Cargo.toml` and `Cargo.lock` **MUST** remain the only files people edit for dependencies. Bazel's crate links **MUST** be generated from Cargo, and CI **MUST** fail if they drift. `MODULE.bazel.lock` **MUST** stay in sync with `Cargo.lock`: the release job regenerates it before it commits a version bump, and Bazel CI **MUST** fail with the fix command when a PR leaves it stale.

The Bazel files people edit by hand are listed here. For now that is the per-family source lists (one file, `parsers/v2/families.bzl`, guarded by a test that fails when a `parsers/v2` source file is in no list) and per-test settings such as time limits. The goal is to generate the family lists from the parser registry ([frontend-crates#663](https://github.com/ai-dynamo/frontend-crates/pull/663)) once each parser declares the modules it owns.

### REQ 3 Fail Safe

If the graph can't answer which checks a change affects (query error, unknown file, missing baseline), CI **MUST** run everything. Pushes to `main` **MUST** select every target; they may reuse cached passes under REQ 1, and the daily no-cache run from REQ 1 is what executes every test.

### REQ 4 Same Coverage

The set of tests and checks **MUST** be the same as today when nothing is cached. The accounting that proves every required check ran **MUST** accept "passed with identical inputs" as a result. Because consumers build with Cargo, the daily run on `main` **MUST** also run the full Cargo `nextest` suite with the workspace features, so the Bazel and Cargo test runs can't quietly diverge.

### REQ 5 Minimal Workflow Changes

After the first workflow change, tuning which jobs run **SHOULD** happen in repository scripts (`tools/bazel/ci.sh`), not in `.github/workflows`.

# Proposal

## How it works

Bazel keeps a map of what every test reads: source files, crates, and fixture folders. When a push lands, Bazel follows the arrows from the changed files. Everything the arrows reach reruns; everything else is reused from the cache. Splitting the code, tests, and conformance per parser family makes those chains short.

A measured example, where a v1 parser change runs no v2 tests and a v2 change runs no v1 tests, is in [Appendix A](#appendix-a-worked-example-and-what-has-to-land).

## Results so far (measured on CI)

* Whole CI run on today's `main`: 16.9 min with #678 versus 26.5 min with #677 alone, one run each, both with an empty Bazel cache.
* Conformance fixtures in Bazel (#678 head `0f4124a8f`, [run 49198393979](https://github.com/ai-dynamo/frontend-crates/actions/runs/49198393979)): the whole run took 13.5 min. `bazel-rust` ran 42 of 229 test targets in 10.1 min and reused the rest from the PR's cache. The leftover `conformance-fixtures` job only runs the 40 test functions Bazel can't sandbox yet (they need git history, Node, or a browser), and it took 1.3 min instead of 9.8 to 18.0 min. Cargo `rust` took 11.8 min and is now the longest job.
* Conformance skip (local prototype, stacked on #678): replayed over the last 100 non-release commits on `main`, 35 would skip `conformance-fixtures`, which averaged 17.1 min over 5 recent `main` runs. A Bazel query error or an unmapped path runs conformance, so 35 is conservative.
* README-only push: the Bazel job reran 0 of 73 tests and finished in 1.3 min.
* PR re-pushes, with each PR keeping its own Bazel cache: `bazel-rust` reran 7 of 105 test targets in 5.0 min after a CI-script change, and 0 of 105 in 1.2 min after a push that changed nothing, versus 13.5 min with no cache. The whole run stayed at about 19.7 min both times, because the Cargo `rust` job (14.0 and 17.9 min) and `conformance-fixtures` (18.0 and 9.8 min) are now the long jobs.
* Cache budget: the repository's GitHub Actions cache limit went from 10 GB to 50 GB on 2026-12-01. Each open PR keeps one pruned Bazel entry (about 1.4 GB). A workflow that never runs PR code deletes a PR's older entries after each run and all of them when the PR closes, so the PR entries don't push out `main`'s. Cargo's own caches are about 6.4 GB each and are most of the 47.5 GB in use today.
* With the checks moved into Bazel, the remaining Cargo job takes about 10 min instead of 29.
* A v2 parser edit still reruns all of v2's test targets (28 of 29 in the [Appendix A](#appendix-a-worked-example-and-what-has-to-land) example) because v2 is one crate. The per-family targets in step 4 of the rollout fix that.
* Replaying a real release-plz commit (version bumps, `Cargo.lock`, `CHANGELOG.md` only) reran 22 of 119 test targets; with version strings and changelogs dropped from test inputs in #678 it reruns 2 of 119 (`cargo-deny` and `cargo-machete`, which check `Cargo.lock` on purpose), about 0.3 min.
* A per-family Hermes test target (65 tests) runs in 0.2 min, versus 4.6 min for the whole `parsers/v2` test target (1,153 tests). It saves CI time once the parser registry stops naming every parser, so the whole-crate target can move to the daily run.

## Replaying the last 20 PRs before Bazel (measured on one machine)

On the same machine, the old Cargo `rust` job took 22.6 min on average and Bazel plus the smaller Cargo job took 8.7 min, about 2.6x faster. I took the last 20 PRs merged before #677 and replayed the files each one changed onto today's `main`. Both versions ran on one machine (an i9-14900K held to 8 CPUs, like the CI runner), and every run started from `main`'s cached results, like CI does. For each PR, the "before" run used the same `rust` job mode CI used back then: `all` for most PRs, and the smaller `multimodal` mode for the two multimodal-only PRs.

| 17 PRs (3 left out, see below) | `rust` job on CI back then (range) | This machine, before Bazel (average) | This machine, after Bazel (average) |
| -- | -- | -- | -- |
| All 17 | 13.0-47.9 min | 22.6 min | 8.7 min |
| Rust code (10 PRs) | 13.0-47.9 min | 21.0 min | 8.6 min |
| `Cargo.toml` or `Cargo.lock` (2 PRs) | 27.7-41.3 min | 25.0 min | 10.3 min |
| CI scripts, workflow, or `CODEOWNERS` (3 PRs) | 26.3-41.5 min | 24.7 min | 6.8 min |
| Python (1 PR) | 23.0 min | 24.8 min | 10.4 min |
| Conformance fixture data (1 PR) | 38.2 min | 24.7 min | 10.3 min |
| Re-push with nothing changed | not measured | 24.2 min | 11.9 min |

The CI column swings a lot, so I don't compare against its average. In 7 of the 15 full runs, CI found an exact cached build and the job averaged 29.5 min. In the other 8 it didn't, and the job averaged 38.2 min. The two multimodal-only PRs ran the smaller job and took 13.0 and 15.4 min. The job also picked up more steps between Dec 11 and Dec 15, and runs landed on 5 different runners. On one machine with a warm cache, the same old job took 24.6 to 25.2 min every time, so the before and after columns from this machine are the fair comparison.

The Cargo job that's left is now the slow part. It took about 10.3 min in 14 of the 17 PRs, while the Bazel job averaged 3.6 min. The two multimodal PRs (#792, #793) and the `CODEOWNERS` change (#819) didn't need the Cargo job at all and finished in 0.1 to 1.8 min, versus 5.0 to 24.6 min before. Moving the rest of that Cargo job into Bazel is the next big cut. Per-PR numbers are in [Appendix C](#appendix-c-per-pr-replay-numbers).

Caveats:

* #780, #805, and #822 are left out. The replay appends a blank line or comment to each changed file, and those PRs change fixtures that tests compare byte for byte, so the replay itself broke those tests.
* Several Rust PRs reran only the formatting and doc tests in Bazel (0.4 min). I think Bazel reused the rest because an appended comment didn't change the compiled crate. A real code change would take longer, about 4 to 8 min like the examples in Appendix A. That doesn't change the after column for those PRs, because the 10.3 min Cargo job is longer either way. It does for #792 (1.1 min), which would be closer to #793's 1.8 min.
* This covers the `rust` job only. The conformance jobs aren't in these numbers.

## Modeled over the last 8 weeks

This is a model, not a CI measurement. I replayed the 1,717 CI runs from the last 8 weeks against the #678 graph at `0f4124a8f`. For each run, it works out which Bazel targets would rerun and which jobs would skip, and it uses per-target test times from run 49198393979.

* Median whole run: 20.2 min instead of 25.5. Re-pushes: 18.7 min instead of 25.6.
* That's slower than the 13.5 min green run. Most pushes change Rust code, so Bazel rebuilds and reruns Rust targets too.
* Bazel is now the longest job in 42% of runs, Cargo `rust` in 37%, and conformance in 21%.
* Two targets cost the most, at 27.7 test-minutes each. `fixture_cross_family` reruns whenever any parser family's YAML changes, and `parsers_v1_unit_test` reruns on any v1 parser change. Splitting them would cut the most Bazel time.

## Rollout and status

| Step | What | Status |
| -- | -- | -- |
| 1 | [frontend-crates#677](https://github.com/ai-dynamo/frontend-crates/pull/677): add the Bazel job and the one devops-reviewed workflow change, including a `tools/bazel/ci.sh scope` hook so later changes are script-only | Green, waiting for approval |
| 2 | [frontend-crates#678](https://github.com/ai-dynamo/frontend-crates/pull/678): move Cargo's checks into Bazel | Green, lands after #677 |
| 3 | [frontend-crates#711](https://github.com/ai-dynamo/frontend-crates/pull/711), which absorbed #704: split v2 tests and conformance per parser family, make conformance reproducible from explicit inputs, and reuse a passing replay on repeat pushes (no Bazel changes) | Merged 2026-12-04 |
| 4 | Per-family Bazel targets, generated BUILD files, conformance inputs declared in Bazel, and `tools/bazel/ci.sh scope` asking the graph which checks a push affects | Next |
| 5 | Conformance speedups: [frontend-crates#710](https://github.com/ai-dynamo/frontend-crates/pull/710) rebalances the slow conformance shards (measured on CI: viewer shards 3.8-6.2 min and native-browser shards 3.1-4.5 min, down from 15.0-17.1 min), and [frontend-crates#739](https://github.com/ai-dynamo/frontend-crates/pull/739) fixes the post-merge capture job, whose last 8 runs failed after 114.8 to 155.5 min each | #710 merged 2026-12-02; #739 in progress. The graph-based conformance skip is ready locally, stacked on #678 |

## What doesn't change

Cargo stays the source of truth: people edit `Cargo.toml`, and Cargo still does releases, publishing, and local builds. External crates already come from Cargo through rules_rust's crate_universe; the links between our own crates will be generated from `cargo metadata`.

## Acceptance criteria

- [ ] Pin Bazel and `rules_rust` through Bzlmod, use Bazelisk on GitHub-hosted Ubuntu and Fastchecker, and pin the workspace Rust toolchain. Verify sandbox admission on both. Import dependencies from Cargo and validate the dependency pin update workflow.
- [ ] Declare normal, dev, and build dependencies and fixture runfiles. Preserve nextest-equivalent coverage, doctests, ignored XGrammar runs, package checks, protocol schema and recovery feature modes, PyO3 import ABI, and multimodal all-features coverage across the applicable CI targets. Cargo-specific packaging and [crates.io](http://crates.io) release continue through Cargo.
- [ ] Declare separate authored, native v2, latest v1, peer and historical input groups. Move checkout-relative discovery to declared runfiles and action outputs. The current Rust materializer selects both native v2 and latest vLLM Rust for shared consumers, so give the native replay its own narrow input set. Pass release provenance explicitly and keep per-SHA stamping downstream of reusable generation.
- [ ] Shadow the selector on exact historical PR diffs and live mirror runs. Verify an isolated multimodal edit selects multimodal checks, a root README edit selects only any declared docs checks, peer or historical YAML selects report checks, current native v2 YAML selects strict replay and report checks, and shared structural grammar selects dependent parser tests. Include additions, deletions, moves, build definitions, toolchain or lock changes, and a missing or ambiguous baseline. Use exhaustive validation when selection cannot be established.
- [ ] Prove coverage by comparing executed test IDs, feature modes, capture receipts, and reader-visible publication output against the existing gate. Preserve full-history qualification on the initial cutover. Check every selected result and required receipt in a stable required check. Keep an explicit full-suite fallback.
- [ ] Replace frontend-crates#670's path rule only after parity and savings are demonstrated. Preserve mirror authorization, source SHA binding, artifact retention/recovery, release preview rules, deployment controls, and cleanup isolation. Verify Bazel-only metadata changes do not initiate crate version bumps.

# Alternate Solutions

## Alt 1 Hand-written path rules in CI

**Pros:** Small, no new tool.

**Cons:** Rules must list every file each test reads, drift as code changes, and a wrong rule silently skips a failing test.

**Reason Rejected:** Not safe at the size frontend-crates is heading to.

## Alt 2 Split the Cargo job into parallel jobs

**Pros:** No new build system; cuts wall clock when runners are free.

**Cons:** Still runs every test on every push and costs more runner time. Busy runners hurt this the same as any build system; Bazel's gain is skipping tests whose inputs didn't change, with no hand-written skip rules. Conformance shard rebalancing ([frontend-crates#710](https://github.com/ai-dynamo/frontend-crates/pull/710)) is this kind of speedup and works alongside Bazel.

**Reason Rejected:** Doesn't reduce work, only spreads it.

## Alt 3 A changed-crate script on top of Cargo

**Pros:** Simple, uses `cargo metadata`.

**Cons:** Crate-level only; doesn't track fixtures, data files, or `include_str!` inputs; no memory of earlier passes across branches.

**Reason Rejected:** Too coarse and can miss test inputs.

## Alt 4 Cargo-only speedups combined

A docs-only path filter, parallel lint and test jobs, `cargo nextest run --partition` across runners, sccache on the Actions cache, and a prebuilt CI image.

**Pros:** No new build system; each piece is well known.

**Cons:** Still runs every affected crate's full test suite; partitioning adds runners and setup cost per push; the docs-only filter is the only part that skips work.

**Reason Rejected:** Cuts wall clock, not work. Pieces of it (the docs-only filter, sccache) can still be used next to Bazel.

## Alt 5 Crate split plus dep-info test selection

Split `parsers/v2` into a core crate and one crate per family, and select affected test binaries from `cargo metadata` and rustc dep-info.

**Pros:** Cargo stays the only build system; family granularity matches what ships.

**Cons:** A large public crate restructure for consumers; selection logic and result caching across runs still have to be built and maintained by hand.

**Reason Rejected:** The crate split is worth considering on its own merits, and Bazel would follow it one-to-one. Building our own selection and cache on top of Cargo is the part Bazel already does.

## Alt 6 Tiered CI

Run the fast affected checks per push, and the full suite in a merge queue or on `main`.

**Pros:** Doesn't depend on cached results being correct for safety.

**Cons:** Still needs a way to pick the affected checks per push.

**Reason Rejected:** Not rejected: this proposal is a tiered design. Bazel picks the affected checks per push, and the daily no-cache Bazel and Cargo run on `main` is the full tier.

## Alt 7 Coverage-based test selection

Build a per-test coverage map (for example from `cargo llvm-cov`) and run only tests that covered the changed files.

**Pros:** Works inside one crate.

**Cons:** The map goes stale and needs periodic rebuilds; it misses data files and `include_str!` inputs; coverage runs are slow.

**Reason Rejected:** Less precise than declared inputs and harder to trust.

## Other graph-based build tools

Buck2 with reindeer and Nix with crane can also cache per crate from Cargo metadata. Bazel was picked because rules_rust and crate_universe are widely used, and Bazel's sandbox enforces declared inputs. We haven't measured the other two on this repository.

# Appendix A: worked example and what has to land

## Example: a v1 parser change runs no v2 tests, and the reverse

A push that changes one v1 parser file reruns 15 of 237 Bazel test targets in 4.2 min, and none of them are v2 tests. A push that changes one v2 parser file reruns 43 of 237 in 7.5 min, and none of them are v1 tests. Before Bazel, both pushes ran the whole Cargo job, every crate and every test, in about 25 min.

That works because `parsers/v1` and `parsers/v2` are separate crates, and Bazel's graph shows that nothing in v2 reads v1's code. A v1 change reruns v1's tests and the `server` tests, because `server` uses v1. A v2 change reruns v2's tests, the conformance checks that call v2, and the `server` and `renderer` tests that use v2.

I measured both on one machine (an i9-14900K held to 8 CPUs, like the CI runner), starting from `main`'s cached results. The v1 file is `parsers/v1/src/tool_calling/xml/minimax_m3_parser.rs` and the v2 file is `parsers/v2/src/tool_calling/qwen3_coder.rs`.

**Color legend:** red = changed in this push; orange = reruns; green = reused from the cache, no rerun; purple = runs on every push; blue = runs on main only, not on PRs; grey = no test reads it. Each box shows the measured number of test targets and time.

**Legend**

```mermaid
flowchart LR
  L1["Changed in this push"]:::changed ~~~ L2["Reruns"]:::rerun ~~~ L3["Reused from cache, 0.0 min"]:::cached ~~~ L4["Runs on every push"]:::always ~~~ L5b["Runs on main only, not on PRs"]:::mainonly ~~~ L5["No test reads it"]:::neutral
  classDef changed fill:#f8d0d0,stroke:#c33,color:#000
  classDef rerun fill:#fde2b8,stroke:#c80,color:#000
  classDef cached fill:#d4f0d4,stroke:#393,color:#000
  classDef always fill:#e6dcf5,stroke:#73c,color:#000
  classDef mainonly fill:#d6e4f5,stroke:#36c,color:#000
  classDef neutral fill:#eeeeee,stroke:#999,color:#000
```

**How CI runs a push**

```mermaid
flowchart LR
  push(["Push or PR update"]):::always
  setup["Runner start, checkout with LFS,<br/>cache restore, Bazel startup<br/>~1.0-2.0 min"]:::always
  prchecks["PR title + DCO sign-off checks<br/>~0.1 min"]:::always
  scope["CI action: prepare<br/>tools/bazel/ci.sh scope asks Bazel<br/>which checks this push affects"]:::always
  bazeljob["CI job: bazel-rust<br/>Rust tests, parity, rustfmt, clippy,<br/>cargo-deny, cargo-machete"]:::always
  confjob["CI job: conformance<br/>Python fixture checks, website build,<br/>browser checks"]:::always
  release["main only: release changed crates<br/>to crates.io (Cargo + release-plz)"]:::mainonly
  pages["main only: deploy the conformance<br/>website to GitHub Pages"]:::mainonly

  push --> setup
  push --> prchecks
  docs["Docs-only push (README.md, other *.md):<br/>no test reads them, so only the<br/>purple steps run, ~1.0-3.0 min"]:::neutral
  push -.-> docs
  setup --> scope
  scope --> bazeljob
  scope --> confjob
  bazeljob --> release
  confjob --> pages

  classDef always fill:#e6dcf5,stroke:#73c,color:#000
  classDef neutral fill:#eeeeee,stroke:#999,color:#000
  classDef mainonly fill:#d6e4f5,stroke:#36c,color:#000
```

**What reruns: one v1 parser file changed**

```mermaid
flowchart LR
  v1src["parsers/v1: MiniMax M3 parser (edited)"]:::changed
  v2src["parsers/v2"]:::cached
  fix["Conformance YAML"]:::cached

  subgraph BazelJob["bazel-rust job: 15 of 237 targets, 4.2 min"]
    direction TB
    v1t["v1 tests<br/>10 of 14 targets rerun<br/>longest: parsers_v1_unit_test, 3.6 min"]:::rerun
    srv["server tests (server uses v1)<br/>3 targets rerun"]:::rerun
    v2t["v2 tests<br/>0 of 29 targets, cached"]:::cached
    conf["Conformance checks<br/>0 of 51 targets, cached"]:::cached
    hyg["rustfmt + cargo-machete<br/>2 targets"]:::always
  end

  v1src --> v1t
  v1src --> srv
  v2src --> v2t
  v2src --> conf
  fix --> conf

  classDef changed fill:#f8d0d0,stroke:#c33,color:#000
  classDef rerun fill:#fde2b8,stroke:#c80,color:#000
  classDef cached fill:#d4f0d4,stroke:#393,color:#000
  classDef always fill:#e6dcf5,stroke:#73c,color:#000
```

**What reruns: one v2 parser file changed**

```mermaid
flowchart LR
  v1src["parsers/v1"]:::cached
  v2src["parsers/v2: Qwen3 Coder parser (edited)"]:::changed
  fix["Conformance YAML"]:::cached

  subgraph BazelJob["bazel-rust job: 43 of 237 targets, 7.5 min"]
    direction TB
    v1t["v1 tests<br/>0 of 14 targets, cached"]:::cached
    v2t["v2 tests<br/>28 of 29 targets rerun"]:::rerun
    conf["Conformance checks that call v2<br/>8 of 51 targets rerun"]:::rerun
    srv["server + renderer tests (use v2)<br/>5 targets rerun"]:::rerun
    hyg["rustfmt + cargo-machete<br/>2 targets"]:::always
  end

  v1src --> v1t
  v2src --> v2t
  v2src --> conf
  v2src --> srv
  fix --> conf

  classDef changed fill:#f8d0d0,stroke:#c33,color:#000
  classDef rerun fill:#fde2b8,stroke:#c80,color:#000
  classDef cached fill:#d4f0d4,stroke:#393,color:#000
  classDef always fill:#e6dcf5,stroke:#73c,color:#000
```

| What a push changes (measured) | Before Bazel: Cargo `rust` job | After: Bazel targets rerun | v1 targets | v2 targets | Conformance targets | After: Bazel time | After: test time, added up |
| -- | -- | -- | -- | -- | -- | -- | -- |
| One v1 parser file | 25.1 min, every test | 15 of 237 | 10 of 14 | 0 of 29 | 0 of 51 | 4.2 min | 5.1 min |
| One v2 parser file | 24.6-25.2 min, every test | 43 of 237 | 0 of 14 | 28 of 29 | 8 of 51 | 7.5 min | 18.4 min |
| One Kimi K2 conformance YAML file | 24.6-25.2 min, every test | 10 of 237 | 0 of 14 | 0 of 29 | 10 of 51 | 6.6 min | 10.2 min |
| Multimodal only (#793) | 5.4 min, multimodal tests only | 9 of 237 | 0 of 14 | 0 of 29 | 0 of 51 | 1.8 min | 1.9 min |
| Nothing cached yet (all of `main`) | 24.2 min, every test | 237 of 237 | 14 of 14 | 29 of 29 | 51 of 51 | 14.7 min | 33.2 min |

The smaller Cargo job still runs next to Bazel for the v1 and v2 changes and took 10.3 min for the v1 change, so today it sets the wait. A multimodal-only push doesn't need it. "Test time, added up" is every rerun target's time as if they ran one after another.

Splitting per parser family already works for test files and fixtures. The Kimi K2 YAML change reran 10 of 51 conformance targets: Kimi's own fixture check, the shared parity checks, and `fixture_cross_family`. That last one took 5.5 min and reruns on any family's YAML, so it's the next target to split. Inside v2, any source change still reruns all of v2's tests, because v2 is one crate. The per-family targets in step 4 of the rollout fix that.

**Estimate for the end state of the rollout (not measured)**

| What a push changes | Today: tests run | Today: serial time | Today: parallel on CI |   | Bazel end state (estimate): tests run | Bazel end state (estimate): serial time | Bazel end state (estimate): parallel on CI |
| -- | -- | -- | -- | -- | -- | -- | -- |
| Docs only (`*.md`) | ~7,300 | ~225.0 min | 25.0-38.0 min |   | 0 | 0.0 min | 1.0-3.0 min |
| One parser's code only (Nemotron) | ~7,300 | ~225.0 min | 25.0-38.0 min |   | ~150 | 1.0-2.0 min | 5.0-8.0 min |
| One parser's code only (Kimi) | ~7,300 | ~225.0 min | 25.0-38.0 min |   | ~200 | 1.5-2.5 min | 5.0-8.0 min |
| One parser's code only (DeepSeek V4) | ~7,300 | ~225.0 min | 25.0-38.0 min |   | ~150 | 1.0-2.0 min | 5.0-8.0 min |
| One parser's conformance YAML only (`families/nemotron_v3/`) | ~7,300 | ~225.0 min | 25.0-38.0 min |   | ~350 | 70.0-75.0 min | 13.0-16.0 min |
| Nemotron code + Nemotron YAML in one push | ~7,300 | ~225.0 min | 25.0-38.0 min |   | ~500 | 72.0-77.0 min | 13.0-16.0 min |
| Shared parser code | ~7,300 | ~225.0 min | 25.0-38.0 min |   | ~1,700 | ~11.0 min | 10.0-14.0 min |
| Nothing cached yet (cold start) | ~7,300 | ~225.0 min | 25.0-38.0 min |   | ~7,300 | ~225.0 min | 25.0-30.0 min |

Serial test time adds up the time of every test as if they ran one after another; it is the compute a push costs. Parallel on CI is the wall-clock time you wait for the whole CI run, with jobs running side by side. Today's numbers come from CI logs of a recent `main` run: the Cargo job ran 3,961 Rust tests with 44.3 min of serial test time (measured, summed per test), and the Python conformance jobs ran about 3,300 tests with about 3 hours of serial time (estimated from each shard's pytest wall time times its worker count). A YAML change stays expensive in serial time because the browser checks cover the whole website; splitting those per family is a later step.

Even a docs-only push takes 1.0-3.0 min: CI still starts a runner, checks out the repository with its LFS files, restores the cache, starts Bazel, and runs the PR title and DCO checks. Rust style checks (rustfmt and clippy) and Cargo hygiene checks (cargo-deny and cargo-machete) are cached per crate, so they rerun only when that crate's code or the Cargo files change. Publishing the conformance website and releasing crates run on `main` only. Today every push pays the full run, because nothing is skipped; the range is runner speed, measured on recent `main` and PR runs, not counting time waiting for a runner. The Bazel estimates assume the end state of the rollout below: per-parser targets, conformance inputs declared in Bazel, the remaining Cargo-only checks moved into Bazel, and the slow browser shards rebalanced. A YAML change still rebuilds the conformance website (6.2 min measured) and reruns the browser checks that read it, which is why it costs more than a code change.

## What has to land, and how Bazel picks it up

Bazel only knows what the build files tell it. This is the list of files, what each one does, and how Bazel reads them on a CI run.

| File | What it does | Lands in |
| -- | -- | -- |
| `.bazelversion` | Pins the Bazel version. Bazelisk reads it and downloads that exact Bazel, checked against a SHA-256. | #677 |
| `.bazelrc` | Shared flags, plus a `ci` config that turns on the rustfmt and clippy checks for every Rust target. | #677, #678 |
| `MODULE.bazel` | Declares Bazel's own dependencies (rules_rust, rules_python) and points rules_rust's crate_universe at the existing `Cargo.toml` and `Cargo.lock`. | #677, #678 |
| `MODULE.bazel.lock` | Generated record of the resolved external crates, so every machine resolves the same versions. The release job regenerates it with `bazel mod deps --lockfile_mode=update` before committing a version bump, and Bazel CI fails with that command when it's stale. | #677 |
| `BUILD.bazel` in each crate folder | Declares the targets: one library, one test target per parser family (`parsers/v2/tests/<family>/`), the registry tests, and the shared-core tests. Crate links are generated from `cargo metadata`, with a CI check that fails on drift. The per-family source lists are hand-kept for now in `parsers/v2/families.bzl`, with a test that fails when a file is in no list. | #678, then the per-parser follow-up |
| `tools/bazel/rust.bzl`, `tools/bazel/python.bzl` | Small macros the BUILD files call, so each crate is a few lines instead of a page. | #677, #678 |
| `conformance/BUILD.bazel` | Declares each conformance family's inputs (`conformance/fixtures-unified-v2/families/<family>/`) and its checks, so Bazel knows what every conformance check reads. | #678 |
| `tools/bazel/ci.sh` | What CI calls: `plan` installs Bazelisk and picks the cache key, `scope` asks Bazel which checks a push affects, `test` runs them. | #677, #678 |
| `.github/workflows/ci.yml`, `.github/workflows/release.yml` | Runs `tools/bazel/ci.sh` in the `prepare` and `bazel-rust` jobs, adds the daily no-cache run on `main`, and syncs `MODULE.bazel.lock` in the release job. This is the one workflow change; later tuning happens in `tools/bazel/ci.sh`. | #677 |

The code reorganization that makes per-parser targets possible landed first, with no Bazel in it: #711 (which absorbed #704) splits the v2 parser core into private modules, groups the v2 tests per family, and makes conformance read explicit inputs instead of calling git. #677 follows that layout: each `tests/<family>/main.rs` is its own Bazel test target, and a test fails if Bazel's list of explicit `[[test]]` targets drifts from `Cargo.toml`.

How a CI run uses these files:

1. **Pick Bazel.** Bazelisk reads `.bazelversion` and starts that Bazel.
2. **Load the external crates.** Bazel reads `MODULE.bazel`. rules_rust's crate_universe reads `Cargo.toml` and `Cargo.lock` (checked against `MODULE.bazel.lock`) and makes every external crate available as `@crates//:<name>`. Adding or bumping a crate in Cargo is enough; no Bazel file is edited by hand for dependencies.
3. **Load the targets.** Bazel reads every `BUILD.bazel`. Each target lists its exact inputs: its source files, the targets it depends on, and any fixture folders. For example, the Kimi test target lists the shared core sources plus Kimi's own files:

   ```python
   rust_test(
       name = "kimi_k2_test",
       srcs = ["bazel_test.rs"] + _COMMON_PARSER_SOURCES + _KIMI_K2_SOURCES,
       deps = _COMMON_PARSER_DEPS,
   )
   ```

4. **Decide what this push affects.** `tools/bazel/ci.sh scope` lists the files the push changed and asks Bazel `rdeps(//..., <changed files>)`: which targets depend on them. If no conformance target is affected, the conformance jobs are skipped. If Bazel can't answer, everything runs.
5. **Run, reusing the cache.** `bazel test //...` hashes each target's inputs. When the hash matches a passing result in the cache restored from `main`, Bazel reuses it without running the test. Only targets whose inputs changed rerun.
6. **Save the cache on `main`.** Pushes to `main` save the updated cache, so the next PR starts warm.

How common each row is: in the last 200 commits on `main`, 70 were release-plz commits (64 patch bumps, 6 minor, 0 major) that touch only `Cargo.toml`, `Cargo.lock`, and `CHANGELOG.md`. Of the other 126, 55 were `fix:` commits, and 41 of those changed source in one crate or less. The shared parser core changed more often than any single family during that period because it was being extracted; most upcoming work is per parser.

# Appendix B: frontend-crates CI build time, May to December 2026

Measured from GitHub Actions data on 2026-12-05 and 2026-12-06.

## Early numbers from #677 and #678 (preliminary)

Bazel stops the Rust part of the growth. It doesn't stop the conformance part yet.

| One CI run each, both rebased on `main` `71e386cc4` (2026-12-06) | Whole CI run | Slowest Rust job | Slowest conformance job |
| -- | -- | -- | -- |
| #677 (Bazel added, Cargo still runs everything) | 26.5 min | `rust` 25.0 min | `conformance-fixtures` 18.6 min |
| #678 (Bazel takes over most Rust checks) | 16.9 min | `bazel-rust` 15.5 min, empty cache | `conformance-fixtures` 10.4 min |

* That's about 10 minutes off every push, from one run each. An earlier pair, before the rebase, took 29.4 and 19.2 minutes. I'll measure again after #677 merges, since `main` has no Bazel cache yet. On an earlier head with a warm cache, `bazel-rust` took 5 minutes and reran 7 of 112 test targets.
* Both heads include #710, which brought the `conformance-check` shards down to about 6 minutes. `conformance-fixtures` took 10.4 to 18.6 minutes on these runs and 12.0 to 19.1 minutes on 5 recent `main` runs, and it runs on every push. The conformance skip prototype asks Bazel whether a push touches any conformance input. Replayed over 100 recent non-release commits on `main` (`ca4d92563` to `71e386cc4`), 35 would skip it. README, docs, multimodal, and renderer-only changes skip; parser source, fixtures, the viewer, lock files, and build files run it; a query error, an unmapped or deleted path, a missing base, or a push to `main` runs it.
* #739 (in progress) fixes the post-merge conformance capture job. Its last 8 runs failed after 114.8 to 155.5 minutes each and held up crate releases. Once it merges, a merge with no new Dynamo release should take about 3 minutes. That's expected, not measured on CI yet. It's the post-merge job, so it doesn't change per-push CI time.
* Release-plz commits now rerun 2 of 119 test targets instead of 22.

## Answer

CI is much slower than it was. The median wall-clock time of a PR CI run in frontend-crates went from 4.9 minutes in June 2026 (235 runs) to 24.1 minutes in November (462 runs). In the last full three days of data (Dec 3 to Dec 5, 44 runs) it was 28.2 minutes, with a p90 of 49.1 minutes. The work done per run grew faster than the wait: median job-minutes per run (sum of all job durations, shards run in parallel) went from 5.1 in June to 109.3 in November. This strengthens the case for this DEP. It confirms the "about 30 minutes on every push" claim and shows the cost is still rising. It does not show that Bazel is the only fix: the largest single drop in the data came from a Cargo-side change (#415), which is the point reviewer nv-anants raised in the alternatives.

## Method

<!-- Agent note: the raw data and scripts behind this section's numbers and both charts are on keivenc-linux under /mnt/sda/keivenc/ci-buildtime-research/ (not in this repo). runs.jsonl holds one GitHub Actions run per line for the ci workflow, jobs/<run_id>.json holds that run's jobs, and prs.tsv and prs_fresh.tsv list PRs with created, merged, and closed times. analyze.py classifies runs (new PR, existing-PR push, main push, rerun) and computes wall-clock time. weekly.py writes weekly.json, and monthly.json holds the monthly table. combo_chart.py <end-date> <out.png> draws ci_summary_3up (use its venv/). fetch_all.sh and fetchjobs.sh refresh the data with gh api. The script that drew ci_build_time_weekly.png was not kept; redraw it from weekly.json. -->

* Date range: first CI run on 2026-05-13 to 2026-12-05 (Pacific Time). Weeks start Monday.
* Source: `gh api` on ai-dynamo/frontend-crates, read-only. All 16,288 workflow runs were listed. 3,378 of them are the `ci` workflow. I pulled the jobs for all 3,378. No sampling was used, so there is no seed.
* Build time = last job `completed_at` minus first job `started_at` in a run. Queue time = job `started_at` minus job `created_at`, averaged per run, then the median across runs.
* Time stats use runs that finished as success or failure (3,296 of 3,378). 72 cancelled runs and 2 startup failures are counted but not timed. 11 runs had no job data.
* Kinds: "new PR" is the first CI run for a PR number (572). "Push to existing PR" is a later run on the same PR with a new head SHA (1,974). "Rerun" is attempt above 1, or a repeat of a SHA already seen on that PR (51). "Main push" is a push event on main (686). Manual dispatches (65) and pushes to branches with no PR (30) are counted separately.
* The PR number comes from the `pull-request/N` mirror branch (used since mid July), the run's pull_requests field, or the PR list by head SHA or branch name.
* Reruns are excluded from time stats. A rerun of failed jobs keeps the start time of the first attempt, so wall-clock is wrong for them (some show hours).
* Failed runs are included in the headline numbers, as asked. Success-only PR medians are within 1.0 minute of the all-runs medians in every month (for example 12.2 versus 11.2 in September and 34.5 versus 33.5 in December).

## Results

![Weekly median and p90 CI build time](NNNN_images/ci_build_time_weekly.png)

Monthly, in minutes. "PR" = new PR plus push to existing PR. Counts are all runs of that kind. May starts 05-13 and December covers only 12-01 to 12-05.

| Month | New PR runs | Existing-PR pushes | Main pushes | Reruns | PR timed runs | PR median | PR p90 | New PR median | Existing-PR median | Main median | Median job-minutes per run | Failed runs |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| May | 5 | 7 | 3 | 2 | 11 | 3.1 | 9.2 | 4.3 | 3.0 | 4.9 | 4.6 | 0% |
| Jun | 66 | 169 | 79 | 8 | 235 | 4.9 | 5.2 | 4.8 | 4.9 | 5.0 | 5.1 | 9% |
| Jul | 68 | 295 | 86 | 5 | 361 | 6.2 | 8.2 | 6.1 | 6.2 | 6.3 | 10.4 | 18% |
| Aug | 30 | 207 | 41 | 2 | 237 | 8.8 | 10.4 | 9.7 | 8.4 | 9.7 | 10.2 | 18% |
| Sep | 80 | 317 | 95 | 6 | 397 | 11.2 | 19.4 | 11.0 | 11.2 | 11.3 | 14.4 | 23% |
| Oct | 166 | 531 | 181 | 10 | 671 | 19.5 | 32.7 | 18.9 | 19.8 | 19.3 | 36.2 | 19% |
| Nov | 124 | 352 | 159 | 14 | 462 | 24.1 | 42.4 | 23.5 | 24.2 | 26.8 | 109.3 | 20% |
| Dec 1-5 | 33 | 96 | 42 | 4 | 123 | 33.5 | 60.9 | 29.9 | 35.1 | 31.3 | 136.0 | 12% |

Notes on the table. "Failed runs" and job-minutes cover PR and main runs that finished as success or failure. New-PR and existing-PR runs take about the same time in every month, so the cost is per push, not per kind. The median PR has 2 distinct pushes (575 PRs).

Queue time is small. The median of per-run average job queue delay is 0.0 to 0.1 minutes in every month, 0.4 in December. Runner contention happened on a few days: the daily median was 2.1 minutes on Oct 30, 2.6 on Nov 3, 1.8 on Nov 30 and 2.0 on Dec 1. Nov 30 and Dec 1 are why the week of Nov 30 shows a median of 37.6 minutes and a p90 of 65.0 (all PR runs). From Dec 3 to Dec 5 the median was 28.2 minutes.

## Pull requests opened and merged per week

* In graph 3 at the top, each bar is the PRs opened that week, colored by what happened to them later: merged (green), closed without merging (red), or still open (gray). The line is the PRs merged that week, no matter when they were opened.
* Of all 629 PRs, 470 merged (75%), 85 were closed without merging (14%), and 74 are still open (12%). Of the PRs that are finished, 85% merged.
* PR volume roughly doubled in late September. Before then, 1 to 24 PRs were opened a week and 0 to 20 merged. Since the week of 2026-09-21, 25 to 57 were opened a week and 16 to 38 merged.
* More PRs, each pushed several times, means more CI runs. That is on top of each run getting slower (see Results).
* The last week (starting 2026-11-30) is not over yet, so its gray "still open" part will shrink as those PRs land or close.
* Data: GitHub PR list for ai-dynamo/frontend-crates, pulled 2026-12-06, weeks start Monday in Pacific Time.

## Bottlenecks

Based on 2,602 successful PR and main runs with job data. Duration is the longest shard of each job group, median and p90 across runs.

| Job | Runs | Median | p90 |
| -- | -- | -- | -- |
| conformance-utils (Oct to early Nov only) | 136 | 16.0 | 20.5 |
| bazel-rust (shadow job on #677 and #678 only; 27 runs in total) | 18 | 13.9 | 16.4 |
| conformance-check (shard matrix) | 556 | 13.5 | 18.9 |
| rust | 2,602 | 11.9 | 26.0 |
| conformance-fixtures | 697 | 10.3 | 17.3 |
| conformance-browser (Oct to mid Nov only) | 292 | 6.1 | 18.0 |
| pages-build | 697 | 4.2 | 6.5 |

* The `rust` job is the last job to finish in 1,688 of 2,602 runs. `finalize-publication` is last in 504 and `conformance-table` in 259.
* `rust` median by month: 4.9 min in June, 9.4 in August, 12.2 in September, 17.5 in October, 19.8 in November, 23.3 in December. It was the only long job until October.
* Steps inside `rust`, median: "Run tests" 1.9 min in June, 5.6 in August, 8.4 in September, 12.4 in October, 7.1 in November. A step named "Rust checks" is 9.1 min in October, 15.3 in November and 18.2 in December. I did not read the workflow to confirm what moved between those two step names.
* December `conformance-fixtures` is 17.2 min median, almost all in the step "Fixture-only checks", 16.1 min. It was 4.3 min in that step in October and 9.2 in November. `conformance-check` (the matrix) is 16.4 min for the slowest shard, and each shard's "Run planned validation" step is 3.6 min median. `pages-build` is 6.2 min.
* The conformance jobs first appear in runs on 2026-10-12 (browser) and 2026-10-14 to 2026-10-21 (others). The current layout (`prepare`, `conformance-check`, `finalize-publication`) first appears on 2026-10-31 and 2026-11-03.

## Changes that helped or hurt

Dates are the merge time in Pacific Time. "Before / after" is the median of PR runs (new PR plus existing-PR push) in the 3 days before and after, with run counts. These windows are not matched for what each PR changed, so treat them as hints.

| Change | Date | Before | After | Reading |
| -- | -- | -- | -- | -- |
| [#229 publish conformance report to GitHub Pages](<https://github.com/ai-dynamo/frontend-crates/pull/229>) | 2026-09-11 | 10.4 min (37 runs) | 11.2 min (25 runs) | Small increase. |
| [#415 reduce Rust test job time with targeted test optimization](<https://github.com/ai-dynamo/frontend-crates/pull/415>) | 2026-10-15 | 31.3 min (74) | 18.7 min (41) | Largest step down in the data. Daily median fell from 30.2 min on Oct 14 to 16.8 on Oct 15. |
| [#444 pin runners to ubuntu-24.04](<https://github.com/ai-dynamo/frontend-crates/pull/444>) | 2026-10-20 | 19.8 min (28) | 18.2 min (111) | No clear effect. |
| [#447 speed up Rust and conformance utility checks](<https://github.com/ai-dynamo/frontend-crates/pull/447>) and [#456 Fastchecker runners and cargo-nextest](<https://github.com/ai-dynamo/frontend-crates/pull/456>) | 2026-10-20, 2026-10-21 | 19.6 min (67) | 17.8 min (96) | Modest. The weekly median fell from 19.4 to 12.5 by the week of Oct 26. |
| [#470 optimize conformance reports for speed and space](<https://github.com/ai-dynamo/frontend-crates/pull/470>) | 2026-10-27 | 15.4 min (36) | 13.7 min (115) | Modest. |
| [#521 restore conformance CI and reduce repeated work](<https://github.com/ai-dynamo/frontend-crates/pull/521>) | 2026-11-01 | 13.7 min (71) | 22.2 min (111) | Increase of about 8.5 min. It restored conformance publishing in CI. |
| [#670 skip conformance jobs for multimodal-only PRs](<https://github.com/ai-dynamo/frontend-crates/pull/670>) | 2026-11-25 | 26.1 min (91, Nov 18 to 24) | 26.5 min (20, Nov 26 to 29) | No visible change. Few runs touch only multimodal files. |
| [#710 rebalance browser shards, \~17 min to \~6 min](<https://github.com/ai-dynamo/frontend-crates/pull/710>) | 2026-12-02 | 28.4 min (64, Nov 25 to Dec 2, excluding the Nov 30 and Dec 1 contention days) | 28.2 min (44, Dec 3 to 5) | No visible change in total wall-clock. The `rust` and `conformance-fixtures` jobs, 20 to 23 and 17 minutes, now set the finish time. |

Also: the daily median dipped to about 12 minutes on Oct 27 and Oct 28, then rose again. By the week of Nov 9 the weekly PR median was back to 24.1 minutes.

## This DEP's claims vs the data

* Claim: "CI takes about 30 minutes on every push." Data: PR run median 24.9 min (p90 30.2, 226 runs) from Nov 10 to Nov 29, and 28.2 min (p90 49.1, 44 runs) from Dec 3 to Dec 5. Main pushes: 26.8 min median in November (159 runs). Supported for the last 4 weeks. It was 5 minutes until early July, so the "30 minutes" is recent, not long-standing.
* Claim: every push reruns everything. Data: new-PR and existing-PR runs have the same time distribution in every month, and 9% to 23% of runs fail each month, so many pushes are retries on the same PR. Consistent.
* Claim: about 4,000 Rust tests plus about 20 minutes of conformance. Data: `rust` job 23.3 min median in December, conformance chain 16 to 17 min per stage. Consistent in size. I did not check test counts.
* Claim: Bazel job runs reuse cache and finish fast (README-only push 1.3 min, warm run 5.0 min). Data: the `bazel-rust` job ran 27 times, only on #677 and #678. Median 13.7 min, range 1.2 to 17.6, 6 runs under 6 minutes. These are branches that were changing build files, so this is not a fair sample of the final design. On #678 the `rust` job fell to 8 to 12 minutes in the same runs as the checks moved to Bazel.
* Reviewer nv-anants left 10 inline comments (the DEP author replied to each). Points that data can speak to:
  * "Cargo-only speedups combined should be evaluated (Alt 4)." The data shows Cargo and runner changes gave the biggest drops (#415, then #447 and #456), so Alt 4 is worth a measured comparison. The data also shows the median returning to about 24 minutes within about 5 weeks of those changes, after the conformance jobs were restored (#521).
  * "Busy runners hurt the Bazel job too." Queue time was only 0.0 to 0.1 min median in 7 of 8 months, but days with 1.8 to 2.6 min of queue delay added roughly 20 to 30 minutes to wall-clock on those days (Nov 30 median 59.3 min). Supported as a risk for any approach.
  * "#710 is one of the biggest measured gains." Wall-clock did not change after #710 (see table), because other jobs set the finish time.
  * The questions about undeclared inputs, cache correctness, lock file sync and Cargo versus Bazel test runs are about correctness, not time. This data does not speak to them.

## Caveats and not measured

* Wall-clock starts at the first job start, so it excludes any delay before the run was created (for example, the time for the `pull-request/N` mirror push to appear after a PR push). I did not measure that delay.
* Before 2026-07-14, PR runs were `pull_request` events. After, they are pushes to `pull-request/N` branches. I treated both as PR runs.
* Failed runs are included. A run that fails fast looks fast. The success-only medians are in the data folder but not charted.
* Before/after windows for changes overlap with other merges and with runner contention. They are not causal.
* Not measured: time spent by humans waiting for review, Bazel cache hit rates, cost in dollars, which files each PR touched (so the share of docs-only or single-parser pushes is not measured here), and test counts. The DEP's own numbers (70 of 200 commits are release-plz, etc.) were not re-checked.
* Job minutes are the sum of job durations. They are a compute proxy, not a billing figure.

# Appendix C: per-PR replay numbers

Measured on one machine (an i9-14900K held to 8 CPUs), each run starting from `main`'s cached results. "CI" is the `rust` job time from each PR's last CI run, and "cache" says whether that run found an exact cached build. "Before" is the old Cargo `rust` job in the mode CI used for that PR. "After" is the longer of the Bazel job and the smaller Cargo job, which run side by side; the smaller Cargo job only runs when the push needs it.

| PR | What it changed | CI, before | CI cache | This machine, before | Bazel targets rerun | Bazel time | Smaller Cargo job | This machine, after |
| -- | -- | -- | -- | -- | -- | -- | -- | -- |
| #820 | renderer, Rust | 39.6 min | miss | 25.0 min | 14 of 237 | 0.4 min | 10.3 min | 10.3 min |
| #824 | v2 feature gate, `Cargo.toml` | 41.3 min | miss | 25.1 min | 78 of 237 | 8.4 min | 10.4 min | 10.4 min |
| #844 | tokenizers, Rust | 47.9 min | miss | 25.0 min | 7 of 237 | 0.4 min | 10.4 min | 10.4 min |
| #795 | conformance captures, YAML | 38.2 min | hit | 24.7 min | 42 of 237 | 5.8 min | 10.3 min | 10.3 min |
| #838 | renderer, Rust | 38.5 min | miss | 24.7 min | 14 of 237 | 0.4 min | 10.2 min | 10.2 min |
| #807 | tokenizers, `Cargo.toml` | 27.7 min | miss | 24.8 min | 49 of 237 | 6.4 min | 10.3 min | 10.3 min |
| #780 | v2 + fixtures (left out) | 36.4 min | hit | invalid | 78 of 237 | invalid | invalid | invalid |
| #793 | multimodal, Rust + JSON | 15.4 min | hit | 5.4 min (multimodal mode) | 9 of 237 | 1.8 min | not needed | 1.8 min |
| #816 | conformance, Python | 23.0 min | hit | 24.8 min | 42 of 237 | 5.4 min | 10.4 min | 10.4 min |
| #808 | renderer, Rust | 37.0 min | hit | 24.7 min | 14 of 237 | 0.4 min | 10.2 min | 10.2 min |
| #778 | v2 registry, Rust | 32.1 min | hit | 24.9 min | 80 of 237 | 7.8 min | 10.4 min | 10.4 min |
| #822 | v1 fixtures (left out) | 30.8 min | hit | invalid | 10 of 237 | invalid | invalid | invalid |
| #805 | v1 parser + fixtures (left out) | 35.4 min | hit | invalid | 86 of 237 | invalid | invalid | invalid |
| #817 | v2 structural tag, Rust | 33.7 min | miss | 25.1 min | 43 of 237 | 3.5 min | 10.4 min | 10.4 min |
| #800 | renderer, Rust | 23.7 min | hit | 25.1 min | 14 of 237 | 0.4 min | 10.3 min | 10.3 min |
| #818 | CI workflow | 41.5 min | miss | 24.8 min | 35 of 237 | 4.8 min | 10.2 min | 10.2 min |
| #799 | CI script | 35.7 min | miss | 24.6 min | 42 of 237 | 5.9 min | 10.2 min | 10.2 min |
| #819 | `CODEOWNERS` | 26.3 min | hit | 24.6 min | 0 of 237 | 0.1 min | not needed | 0.1 min |
| #792 | multimodal, Rust | 13.0 min | miss | 5.0 min (multimodal mode) | 3 of 237 | 1.1 min | not needed | 1.1 min |
| #754 | v2 Solar Open2 parser + fixtures | 26.2 min | hit | 25.2 min | 78 of 237 | 8.3 min | 10.4 min | 10.4 min |
