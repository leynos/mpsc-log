# Developer Guide

This guide explains the contributor workflow for the generated mpsc-log project.

## mpsc-log implementation architecture

`mpsc-log` is planned as a small domain core surrounded by adapters. The domain
owns the record model and the write, rotation, and retention policy. Adapters
own every external format and effect. The authoritative specification is the
[design document](mpsc-log-design.md); this section summarizes the boundary it
defines so contributors can place new code correctly.

`src/main.rs` owns process startup and `sysexits` mapping only. It constructs
the adapters, runs the domain, and translates the semantic error type into an
exit code. It carries no parsing, merging, rotation, or filesystem logic.

### Planned modules

| Module    | Layer       | Responsibility                                                                                                                        |
| --------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `args`    | Adapter     | Read process arguments and hand on the journal path and the raw selected `jo` field tail in order.                                    |
| `fields`  | Domain      | Interpret field words, object paths, coercion flags, and file-value forms into domain `Value` results.                                |
| `config`  | Adapter     | Parse and validate the sidecar TOML at the input boundary, converting `[defaults]` and `[schema]` data into domain types.             |
| `record`  | Domain      | Build the `Record`: merge defaults and CLI fields, apply coercion policy and object-path updates, and insert the generated timestamp. |
| `journal` | Domain      | Plan tail repair, rotation, retention, and append, and drive them through the `JournalStore` port.                                    |
| `errors`  | Domain      | Define the semantic error type. Exit-code mapping belongs to `src/main.rs`, not here.                                                 |
| `clock`   | Domain port | Declare the `Clock` port; an infrastructure implementation supplies the real instant.                                                 |
| `fs`      | Adapter     | Implement `JournalStore` over the real filesystem, alongside the fault-injection test double.                                         |

### The adapter boundary

The domain never names an external API. It works only with the domain `Record`
and `Value` types and with ports. Everything that reaches outside the process,
or that encodes an external format, is an adapter concern:

- CLI argument reads.
- TOML parsing of the sidecar.
- JSON serialization of the record.
- Filesystem operations.
- Locking.
- Compression.
- Process exit mapping.

The domain reaches time and persistence-related effects through two ports.
`Clock` supplies the invocation instant used for the generated `timestamp`
field. `JournalStore` performs every journal-directory effect: creating parent
directories, reading the sidecar, acquiring and releasing the journal lock,
inspecting and repairing the active tail, appending, truncating, renaming,
writing compression output, and syncing metadata.

Because both are traits, tests substitute a fixed clock and a fault-injecting
store without mutating global process state. See
[reliable testing in Rust via dependency injection](reliable-testing-in-rust-via-dependency-injection.md)
for the injection patterns this repository expects.

When adding code, put format and effect handling in an adapter and keep policy
in the domain. If a domain module needs a new external effect, add a port
rather than importing the concrete API.

### Further reading

- [Design](mpsc-log-design.md) specifies the CLI contract, record model,
  ports, adapters, write protocol, and rotation protocol.
- [ADR 001: Lock file naming](adrs/adr-0001-lock-file-naming.md) records how the
  journal lock path is derived and which suffixes are reserved.
- [ADR 002: Testing strategy](adrs/adr-0002-testing-strategy.md) records how the
  required testing prongs apply to this design.
- [ADR 003: `jo` field syntax and duplicate keys](adrs/adr-0003-jo-field-syntax-and-duplicate-keys.md)
  records the selected field syntax and last-wins duplicate-path semantics.

## Spelling policy

Run `make spelling` to enforce en-GB-oxendict prose spelling. The target runs
the shared `typos-config-builder` gate, which regenerates `typos.toml` on every
run from the live shared estate dictionary and the `typos.local.toml` overlay.
A word added to the shared dictionary therefore needs no change here, and
because the dictionary is live, `typos.toml` is never drift checked in
continuous integration.

`TYPOS_CONFIG_BUILDER_VERSION` in the `Makefile` pins the
`typos-config-builder` release the gate runs (currently `v0.1.3`). Raise it
together with the regenerated `typos.toml`, never on its own. The builder
requires Python 3.14 or newer, so the target passes `--python 3.14` and `uv`
fetches that interpreter when the host lacks one.

Add narrow repository-specific identifier, API, proper-name, or fixture
exceptions to `typos.local.toml`. Hand-editing `typos.toml` is not supported
and any edits are overwritten on the next run.

## Local Workflow

Use `make all` as the public entrypoint for formatting, linting, and tests.
`make lint` runs rustdoc, Clippy, and Whitaker. `make test` prefers
`cargo nextest run` and falls back to `cargo test` when cargo-nextest is not
available. `make audit` derives the Rust workspace root with `cargo metadata`,
logs workspace member manifests, and runs `cargo audit` once from the workspace
root. `make coverage` uses `cargo llvm-cov` with `lld`.

Cognitive complexity is not gated by Clippy. Clippy's `cognitive_complexity`
scores code after macro expansion, so it counts branching a macro generated,
and neither `Cargo.toml` nor `clippy.toml` enables it. Whitaker's experimental
`macro_aware_cognitive_complexity` gates it at `max_complexity = 9`,
CodeScene's ceiling. `dylint.toml` opts in with
`[whitaker] experimental = ["macro_aware_cognitive_complexity"]`. Fix a finding
by extracting named helpers, never by raising the threshold.

The test suite runs once per pull request, in `ci.yml`'s coverage step. That
step runs the same tests `make test` runs except the doctests, which
`build-test` runs in a step of its own with
`cargo test --doc --workspace --all-features`. The repository used to carry an
`act-validation.yml` workflow that ran `make test WITH_ACT=1`, but nothing reads
`WITH_ACT` and no test is gated on Act, so that workflow ran the whole suite a
second time and was removed. The crate declares no features, so `make test`'s
`--all-features` selects the same tests as the coverage run's default.
`tests/workflow_suite_contract.rs` holds the split.

The contract reads workflows through the readers in
`tests/workflow_suite/reading.rs` (`Command`, `Workflow`, `Job`, `Step` and
`Manifest`) and `tests/workflow_suite/shell.rs`, which splits a command the way
the shell does and decides whether it runs the suite. The readers are private
to the `workflow_suite_contract` integration-test crate: its `reader_cases`,
`properties` and Linux-only `make_probe` modules call them, no other test does,
and no production code depends on them. Callers ask a value what it holds (a
job for its steps, a step for its condition, a command whether it runs the
suite) and pass the Makefile's default goal in, so a bare `make` counts as a
suite run only where that goal runs the suite. Extend the readers by adding a
spelling case to the contract, and prove it with a mutation of `ci.yml` that
the previous reader missed.

A bare `make` runs the Makefile's default goal, so the suite-once contract
reads that goal from the Makefile (`default_goal_of` in
`tests/workflow_suite/reading.rs`). It applies the `.DEFAULT_GOAL` assignments
in order, as GNU make does (manual, "Other Special Variables"). `=` and `:=`
replace the value, so the last one wins. `?=` changes nothing, because make
defines `.DEFAULT_GOAL` itself, empty, before it reads a makefile. `+=` appends
a word, and an empty `+=` keeps the current value. An empty `=` or `:=`
assignment clears the value. A value of several words, which make refuses, is
not read, and the reader falls back to the first rule that is not a special or
pattern target. A tab-indented line is recipe text, not an assignment. The
reader keeps each right-hand side as written and does not expand variable
references, so `.DEFAULT_GOAL = $(GOAL)` reads as `$(GOAL)` where make would
expand it; the fixtures that pin the reader to make use literal goals.

`the_reader_agrees_with_gnu_make` pins this to make itself and not to a reading
of its manual. It runs `make -f - -pn` on each fixture and compares the goal
make settles on (the `.DEFAULT_GOAL` line of the variable database) with the
reader's. The test is compiled on Linux only. It needs GNU make on `PATH` and
skips, printing the reason, on a host where `make` is absent or is not GNU
make. CI runs it on Linux, where GNU make is the make in use. The probe removes
`MAKEFLAGS`, `GNUMAKEFLAGS` and `MAKELEVEL` from make's environment first: a
`-q` in any of them makes make exit non-zero for a target that needs updating,
and an accepted fixture would read as refused.

The contract is split so each file stays under 400 lines:
`tests/workflow_suite_contract.rs` holds the workflow and manifest contracts,
`tests/workflow_suite/reader_cases.rs` the cases that drive the readers, and
`tests/workflow_suite/make_probe.rs` the comparison with GNU make. In its
sibling `make_skip.rs` the probe (`make_version`), the decision
(`require_gnu_make`, which returns a `Skip` reason as an error) and the report
(`report_skip`, which writes to a writer the caller supplies) are separate
units, each tested on its own.

`make_skip.rs` and `make_child.rs` are Linux-only support for the GNU make
comparison and do not call the readers. `make_child.rs` runs this test binary
as a child, with `PATH` naming no `make` or with it present, and requires every
make-backed test in `make_probe` to skip with its reason or run; the child gets
none of make's flag variables, and its selection never matches the child-run
tests, so it cannot recurse; a test holds that.

`tests/workflow_suite/properties.rs` holds the exhaustive bounded checks that
stand in for generated property tests: a suite command is found after every
harmless command, joiner and prefix; two harmless commands are never a suite
run; single-quoted text never adds one; and the default goal equals a reference
fold of every sequence of up to three assignments. `make_probe.rs` compares the
reader with real GNU make over the same sequences. The vocabularies are small
and closed, so enumeration is complete and needs no generator or extra
dependency.

## Tooling

Development builds use the build standard described below: `-Zthreads=8` and,
on Linux, linking with `mold` (driven by clang on `x86_64-unknown-linux-gnu`;
other Linux targets use their default driver), from `.cargo/config.toml`, which
leaves the backend at the LLVM default (the Cranelift selection is commented
out). `rust-toolchain.toml` retains the `llvm-tools-preview` and
`rustc-codegen-cranelift-preview` components so a Cranelift opt-in and LLVM
coverage both work without an extra `rustup component add`. Coverage generation
uses `lld` because LLVM coverage tooling expects LLVM-compatible linker
behaviour.

### The build standard

Development, test, lint, and typecheck builds use the parallel `rustc` frontend
(`-Zthreads=8`) and, on Linux, the `mold` linker (`-Clink-arg=-fuse-ld=mold`).
These are defaults in `.cargo/config.toml`, which Cargo discovers on its own,
so a bare `cargo build` gets them. `mold` ships for Linux only, so the linker
flag lives in a Linux-only table and macOS and Windows keep their platform
linker. Cargo selects one `rustflags` source rather than merging them, so every
source repeats the same flags apart from the linker.

An assigned `RUSTFLAGS` replaces the configuration's flags, so the Makefile
recipes that set it compose the standard's flags onto any inherited value (CI's
`setup-rust` exports one). Two builds are deliberately excluded: coverage
assigns `RUSTFLAGS` without the fast flags, because a measurement should not
depend on them, and the release recipe and workflow keep the platform linker,
because they assign `RUSTFLAGS` (even an empty value displaces the
configuration). Cargo has no per-profile `rustflags`, so a direct
`cargo build --release` takes the configuration's flags unless `RUSTFLAGS` is
assigned too. The CI doctest step restates the flags beside its deny.

On Linux, install `mold` before building: the configuration names it, so a
build without it fails at link time. CI installs it through `setup-rust`'s
`install-mold` input. The Concordat `rust-build-defaults` rule is the check for
the standard: it reads the configuration sources, the Makefile recipes and the
workflow steps, so a flag lost through a recipe or workflow edit fails there.

### Cranelift

The estate standard is LLVM, so LLVM is the default backend here. The Cranelift
selection in `.cargo/config.toml` is commented out; the
`rustc-codegen-cranelift-preview` component stays in `rust-toolchain.toml` for
an opt-in. See the
[concordat decision record](https://github.com/leynos/concordat/blob/main/docs/adrs/adr-0004-cranelift-is-not-part-of-the-rust-build-standard.md),
with review due 14 May 2027. An inherited `CARGO_PROFILE_*_CODEGEN_BACKEND`
variable can still select Cranelift. Cranelift does not unwind, so no test may
rely on a caught panic under an opt-in. Coverage selects LLVM explicitly, since
Cranelift cannot instrument coverage.

### Development build footprint

The repository follows the estate's `rust-dev-build-footprint` rule.
`Cargo.toml`'s default development profile sets `incremental = false` and
`debug = 0`, and the test profile inherits both, so builds keep no incremental
state and no debug information and write far fewer intermediate artefacts. The
trade-off is that a debugger sees no symbols or line tables in a default
development build and every rebuild recompiles whole crates. To debug, run with
`CARGO_PROFILE_DEV_DEBUG=true`; to rebuild incrementally, set
`CARGO_INCREMENTAL=1`. `.cargo/config.toml` also sets
`[unstable] embed-metadata = false`, the native Cargo key for nightlies from
2026-07-31, so Cargo coordinates metadata output itself. No raw rustc metadata
flags are used, and the pin is not moved to suit the key. Whoever moves the pin
across a boundary of the rule must switch the key to match the new pin family.
The release builds on the pinned nightly, so it reads the `[unstable]` table
too. The Concordat `rust-dev-build-footprint` rule is the check for these
settings.

Install `clang`, `lld`, `mold`, `python3`, and `cargo-audit` before running the
full generated workflow locally on Linux.

CI does not install the linkers with its own `apt-get` step. The `Setup Rust`
step in `.github/workflows/ci.yml` passes `install-mold: 'true'` and
`install-clang-lld: 'true'` to the pinned `leynos/shared-actions` `setup-rust`
action, which installs `mold`, `clang`, and `lld` on Linux and fails the job
unless each tool resolves on `PATH`. Both inputs skip with a notice on other
platforms. The action sets no linker flag, so `.cargo/config.toml` and the
coverage step's environment still choose which linker runs.

### Security audit ignores

Security audit jobs may set `CARGO_AUDIT_IGNORES` for narrowly scoped RustSec
advisories that affect unused or tooling-only dependency paths. Keep each
ignore tied to a documented runtime impact analysis, and remove it when the
affected dependency leaves the graph or the project starts using the advised
runtime path.

## Lint baseline

`Cargo.toml` carries the estate's phase 2 lint baseline directly under
`[lints.clippy]`, `[lints.rust]`, and `[lints.rustdoc]`; mpsc-log is a single
crate with no `[workspace]` table, so there is no separate `[workspace.lints]`
table to inherit from. `Cargo.toml` is the authoritative list — consult it
rather than this guide when checking whether a specific lint is enabled or at
what level.

Treat every denied lint as a real constraint. Where a violation is a genuine,
scheduled deferral rather than something to fix immediately, annotate the site
with `#[expect(clippy::<lint>, reason = "...")]`, never `allow`: an `expect`
that goes unfulfilled once the site is fixed becomes a compiler warning, so the
deferral backlog removes itself instead of rotting silently.

`clippy.toml` sets the complexity and nesting thresholds and the
`disallowed-methods` list that forbids calling `std::env::var`,
`std::env::var_os`, `std::env::set_var`, `std::env::remove_var`,
`std::env::set_current_dir` and similar functions directly; inject an
environment reader instead, so tests can stub it. A directory a test needs goes
in as an argument, or to a child process through `Command::current_dir`,
because changing the process's own working directory forces tests to run one at
a time. The pinned nightly toolchain (`rust-toolchain.toml`) supplies the
`rustfmt`, `clippy`, and `rust-analyzer` components the baseline and this
workflow depend on.

## CodeScene coverage and the CV-005 contract

Main owns coverage publication (estate rule CV-005). A pull request measures
coverage for its own ratchet check only, in the `build-test` job of `ci.yml`
(`with-ratchet: 'true'`, `publish-artefact: 'false'`); it never contacts
CodeScene. `.github/workflows/coverage-main.yml` runs on every push to `main`
in the `codescene` environment, generates coverage again and uploads it with
`mode: upload`, guarded on `github.ref == 'refs/heads/main'` alone. The token
reaches the uploader only through its `access-token` input, never an `env`.
When the repository has no `CS_ACCESS_TOKEN` (no CodeScene project yet) the
uploader records a `CodeScene upload skipped` notice and a step-summary line
and the run still succeeds.

`make test-workflow-contracts` checks that shape. It runs the shared
`cv005-contracts check --repository .` from the commit named by
`CV005_CONTRACTS_REF` in the `Makefile` (a bump of that pin is a reviewed
change, never a silent upgrade), then the local wiring tests in
`tests/workflow_contracts`. It needs `uv`, Python 3.13 for the checker, and
`pytest` and `pyyaml`, pinned in the `Makefile`. Both runs go through the
vendored `scripts/uv_gate.py` helper (`UV_GATE`), which needs `python3` 3.9 or
newer, finds `uv` on `PATH` (outside `~/.lody`) and runs offline first with at
most one online attempt; there is no `UV` override. `make all` and CI run the
target; `.github/cv005.toml` holds the repository name and nothing else. A
Dependabot pull request merged by the automerge workflow fires no push event,
so that merge publishes nothing until the next push to `main` (shared-actions
issue 518 tracks the fix).

A `uv` that reports only `Git operation failed` for a Git source missing from
the cache is not retried online by the helper: warm the cache once by running
`uv tool run` on that source, or use a `uv` that names the offline reason.

`make lint` runs `make interrogate`, which requires a docstring on every
definition under `INTERROGATE_TARGETS` (`scripts` and `tests` by default)
through the vendored helper. Add any new Python directory to the variable, and
run `make interrogate INTERROGATE_TARGETS="-vv scripts tests"` to list each
undocumented definition.

## YAML lint

`make lint` runs `make yamllint` and `make actionlint` as prerequisites.
`make yamllint` runs `yamllint --strict` over every tracked `.yml` and `.yaml`
file, reading `.yamllint.yml`, which extends the estate base
`.yamllint-estate.yml` (a verbatim copy of the concordat canon; do not edit
it). The base ignores Helm chart templates (`**/charts/**/templates/`), so a
tracked file there is passed to yamllint but not checked, and a local `ignore`
in `.yamllint.yml` replaces that entry rather than adding to it. Run it from
the repository root, because yamllint resolves `extends` against the current
directory. `make actionlint` checks the GitHub Actions workflows, accepting the
runner labels in `.github/actionlint.yaml`, and runs ShellCheck over their Bash
and `sh` `run:` scripts when it is on `PATH` (it skips PowerShell steps).

Install the tools locally at the versions CI uses:
`uv tool install yamllint==1.38.0`, and the `actionlint` 1.7.12 and
`shellcheck` 0.11.0 release binaries (a package manager's builds can differ and
change what the lint reports). CI installs the same pinned versions with the
`install-yaml-lint` action of `leynos/shared-actions` before it runs
`make lint`. The `YAMLLINT` and `ACTIONLINT` variables name the commands when
they are not on `PATH`.

## Mutation testing

`.github/workflows/mutation-testing.yml` runs cargo-mutants daily over what
changed, and over everything when started by hand, through the shared
`shared-actions` workflow. It is informational: a surviving mutant points at a
test gap and blocks nothing.
