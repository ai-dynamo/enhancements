# Dependency-driven CI for frontend-crates with Bazel

**Linear issue:** [DIS-3572](https://linear.app/nvidia/issue/DIS-3572/use-bazel-dependencies-to-select-frontend-crates-ci-builds-and-tests). Its description mirrors this document; edit this DEP first, then copy it there.

**Status**: Draft

**Authors**: [Keiven Chang](https://github.com/keivenchang)

**Category**: Architecture

**Replaces**: N/A

**Replaced By**: N/A

**Sponsor**: TBD

**Required Reviewers**: TBD (frontend-crates maintainers, devops)

**Review Date**: TBD

**Pull Request**: [enhancements#105](https://github.com/ai-dynamo/enhancements/pull/105)

**Implementation PR / Tracking Issue**: [DIS-3572](https://linear.app/nvidia/issue/DIS-3572), [frontend-crates#677](https://github.com/ai-dynamo/frontend-crates/pull/677), [#678](https://github.com/ai-dynamo/frontend-crates/pull/678), [#704](https://github.com/ai-dynamo/frontend-crates/pull/704), [#710](https://github.com/ai-dynamo/frontend-crates/pull/710), [#711](https://github.com/ai-dynamo/frontend-crates/pull/711)

# Summary

Today every push to frontend-crates reruns every test. This proposal uses Bazel's dependency graph so a push reruns only the tests and conformance checks that read something it changed, and reuses the cached results of everything else. Cargo stays the source of truth for dependencies, releases, and local builds; Bazel only decides what CI needs to run.

# Motivation

frontend-crates CI takes about 30 minutes on every push, even for a one-line fix or a README edit. Cargo caches compiled code, but it never remembers that a test already passed, so every push reruns the full suite: about 4,000 Rust tests plus about 20 minutes of Python and browser conformance checks.

The parser count keeps growing. We have 17 v2 tool-call parser families today; vLLM has about 55 and SGLang about 42. A change to one parser shouldn't rerun every parser's tests and conformance.

The usual workaround is hand-written path rules ("if only Markdown changed, skip tests", "if only GLM changed, run GLM tests"). Those rules have to know every file each test reads, they drift as the code changes, and one wrong rule silently skips a test that should have failed.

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

After the first workflow change, tuning which jobs run **SHOULD** happen in repository scripts (`ci/bazel/ci.sh`), not in `.github/workflows`.

# Proposal

## How it works

Bazel keeps a map of what every test reads: source files, crates, and fixture folders. When a push lands, Bazel follows the arrows from the changed files. Everything the arrows reach reruns; everything else is reused from the cache. Splitting the code, tests, and conformance per parser family makes those chains short.

## Example: a Nemotron parser fix plus a Nemotron conformance YAML change

One push fixes the Nemotron parser and updates a Nemotron conformance YAML file (`families/nemotron_v3/`). Only Nemotron's chain reruns: Nemotron's tests and parity check, Nemotron's fixture checks, and the website checks that read the fixtures, plus the registry checks that cover every parser by design. GPT-OSS, GLM, Kimi, DeepSeek, and the 12 other parsers keep their cached results, and so do their tests and conformance. Docs like README.md aren't read by any test.

**Color legend:** red = changed in this push; orange = reruns; green = reused from the cache, no rerun; purple = runs on every push; blue = runs on main only, not on PRs; grey = no test reads it. Each check shows its estimated number of tests and time.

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
  scope["CI action: prepare<br/>ci/bazel/ci.sh scope asks Bazel<br/>which checks this push affects"]:::always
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

**What reruns: a Nemotron code fix plus a Nemotron YAML change**

```mermaid
flowchart LR
  core["Shared parser core"]:::cached
  nemo["Parser: Nemotron (edited)"]:::changed
  gptoss["Parser: GPT-OSS"]:::cached
  glm["Parser: GLM"]:::cached
  kimi["Parser: Kimi"]:::cached
  deepseek["Parser: DeepSeek"]:::cached
  rest["Parsers: 12 others"]:::cached
  nemofix["Data: Nemotron YAML (edited)"]:::changed
  otherfix["Data: other parsers' YAML"]:::cached

  subgraph BazelJob["bazel-rust job"]
    direction TB
    coretests["Shared core tests<br/>~300 tests, cached"]:::cached
    nemocheck["Nemotron tests + parity + clippy<br/>~100 tests, ~1.0 min"]:::rerun
    gptosscheck["GPT-OSS tests + parity<br/>~100 tests, cached"]:::cached
    glmcheck["GLM tests + parity<br/>~100 tests, cached"]:::cached
    kimicheck["Kimi tests + parity<br/>~100 tests, cached"]:::cached
    deepseekcheck["DeepSeek tests + parity<br/>~100 tests, cached"]:::cached
    restcheck["Other parsers' tests + parity<br/>~1,000 tests, cached"]:::cached
    registry["Registry checks (cover every parser)<br/>~50 tests, ~1.0 min"]:::rerun
  end

  subgraph ConfJob["conformance jobs"]
    direction TB
    nemopy["Nemotron fixture checks<br/>~100 tests, ~1.0 min"]:::rerun
    otherpy["Other fixture checks<br/>~2,900 tests, cached"]:::cached
    site["Website build + browser checks<br/>~250 tests, ~6.2 + ~6.0-8.0 min"]:::rerun
  end

  core --> coretests
  core --> nemo & gptoss & glm & kimi & deepseek & rest
  nemo --> nemocheck
  gptoss --> gptosscheck
  glm --> glmcheck
  kimi --> kimicheck
  deepseek --> deepseekcheck
  rest --> restcheck
  nemo & gptoss & glm & kimi & deepseek & rest --> registry
  nemofix --> nemocheck
  nemofix --> nemopy
  otherfix --> otherpy
  nemofix & otherfix --> site

  classDef changed fill:#f8d0d0,stroke:#c33,color:#000
  classDef rerun fill:#fde2b8,stroke:#c80,color:#000
  classDef cached fill:#d4f0d4,stroke:#393,color:#000
```

| What a push changes | Today: tests run | Today: serial time | Today: parallel on CI |   | Bazel: tests run | Bazel: serial time | Bazel: parallel on CI |
| -- | -- | -- | -- | -- | -- | -- | -- |
| Docs only (`*.md`) | ~7,300 | ~225.0 min | 25.0-38.0 min |   | 0 | 0.0 min | 1.0-3.0 min |
| One parser's code only (Nemotron) | ~7,300 | ~225.0 min | 25.0-38.0 min |   | ~150 | 1.0-2.0 min | 5.0-8.0 min |
| One parser's code only (Kimi) | ~7,300 | ~225.0 min | 25.0-38.0 min |   | ~200 | 1.5-2.5 min | 5.0-8.0 min |
| One parser's code only (DeepSeek V4) | ~7,300 | ~225.0 min | 25.0-38.0 min |   | ~150 | 1.0-2.0 min | 5.0-8.0 min |
| One parser's conformance YAML only (`families/nemotron_v3/`) | ~7,300 | ~225.0 min | 25.0-38.0 min |   | ~350 | 70.0-75.0 min | 13.0-16.0 min |
| Nemotron code + Nemotron YAML in one push (the diagram above) | ~7,300 | ~225.0 min | 25.0-38.0 min |   | ~500 | 72.0-77.0 min | 13.0-16.0 min |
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
| `ci/bazel/rust.bzl`, `ci/bazel/python.bzl` | Small macros the BUILD files call, so each crate is a few lines instead of a page. | #677, #678 |
| `conformance/BUILD.bazel` | Declares each conformance family's inputs (`conformance/fixtures-unified-v2/families/<family>/`) and its checks, so Bazel knows what every conformance check reads. | Follow-up after #704 |
| `ci/bazel/ci.sh` | What CI calls: `plan` installs Bazelisk and picks the cache key, `scope` asks Bazel which checks a push affects, `test` runs them. | #677, #678 |
| `.github/workflows/ci.yml`, `.github/workflows/release.yml` | Runs `ci/bazel/ci.sh` in the `prepare` and `bazel-rust` jobs, adds the daily no-cache run on `main`, and syncs `MODULE.bazel.lock` in the release job. This is the one workflow change; later tuning happens in `ci/bazel/ci.sh`. | #677 |

The code reorganization that makes per-parser targets possible lands first, with no Bazel in it: #704 splits the v2 parser core into private modules, groups the v2 tests per family, and makes conformance read explicit inputs instead of calling git.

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

4. **Decide what this push affects.** `ci/bazel/ci.sh scope` lists the files the push changed and asks Bazel `rdeps(//..., <changed files>)`: which targets depend on them. If no conformance target is affected, the conformance jobs are skipped. If Bazel can't answer, everything runs.
5. **Run, reusing the cache.** `bazel test //...` hashes each target's inputs. When the hash matches a passing result in the cache restored from `main`, Bazel reuses it without running the test. Only targets whose inputs changed rerun.
6. **Save the cache on `main`.** Pushes to `main` save the updated cache, so the next PR starts warm.

## What doesn't change

Cargo stays the source of truth: people edit `Cargo.toml`, and Cargo still does releases, publishing, and local builds. External crates already come from Cargo through rules_rust's crate_universe; the links between our own crates will be generated from `cargo metadata`.

How common each row is: in the last 200 commits on `main`, 70 were release-plz commits (64 patch bumps, 6 minor, 0 major) that touch only `Cargo.toml`, `Cargo.lock`, and `CHANGELOG.md`. Of the other 126, 55 were `fix:` commits, and 41 of those changed source in one crate or less. The shared parser core changed more often than any single family during that period because it was being extracted; most upcoming work is per parser.

## Results so far (measured on CI)

* README-only push: the Bazel job reran 0 of 73 tests and finished in 1.3 min.
* A warm-cache Bazel run reran 7 of 112 tests in 5.0 min.
* With the checks moved into Bazel, the remaining Cargo job takes about 10 min instead of 29.
* Today a v2 parser edit still reruns 49 of 119 Bazel test targets because each crate is one target. The per-family split below fixes that.
* Replaying a real release-plz commit (version bumps, `Cargo.lock`, `CHANGELOG.md` only) reran 22 of 119 test targets; with version strings and changelogs dropped from test inputs in #678 it reruns 2 of 119 (`cargo-deny` and `cargo-machete`, which check `Cargo.lock` on purpose), about 0.3 min.
* A per-family Hermes test target (65 tests) runs in 0.2 min, versus 4.6 min for the whole `parsers/v2` test target (1,153 tests). It saves CI time once the parser registry stops naming every parser, so the whole-crate target can move to the daily run.

## Rollout and status

| Step | What | Status |
| -- | -- | -- |
| 1 | [frontend-crates#677](https://github.com/ai-dynamo/frontend-crates/pull/677): add the Bazel job and the one devops-reviewed workflow change, including a `ci/bazel/ci.sh scope` hook so later changes are script-only | Green, waiting for approval |
| 2 | [frontend-crates#678](https://github.com/ai-dynamo/frontend-crates/pull/678): move Cargo's checks into Bazel | Green, lands after #677 |
| 3 | [frontend-crates#704](https://github.com/ai-dynamo/frontend-crates/pull/704): split v2 tests and conformance per parser family and make conformance reproducible from explicit inputs (no Bazel changes) | Draft, waiting for #677's longer conformance time limit |
| 4 | Per-family Bazel targets, generated BUILD files, conformance inputs declared in Bazel, and `ci/bazel/ci.sh scope` asking the graph which checks a push affects | Next |
| 5 | Conformance speedups that help every run: [frontend-crates#710](https://github.com/ai-dynamo/frontend-crates/pull/710) rebalances the slow conformance shards (measured on CI: viewer shards 3.8-6.2 min and native-browser shards 3.1-4.5 min, down from 15.0-17.1 min), and [frontend-crates#711](https://github.com/ai-dynamo/frontend-crates/pull/711) reuses validated inputs for the 13-minute replay test | #710 green as a draft; #711 in progress. The graph-based conformance skip is ready locally, stacked on #678 |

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
