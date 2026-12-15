# Expelify

**A crash-exact, contract-checked workflow engine.**

Expelify is a local-first workflow specification and execution engine. A workflow is a readable YAML file of stages, each with an explicit contract: the artifacts it reads, the artifacts it writes and the stages it depends on. Expelify validates the workflow, schedules the stages as a DAG and runs them through local executors (shell commands and Python callables).

Two guarantees set it apart from ordinary task runners:

1. **Crash-exact resume.** A run can crash at any write, rename or fsync, and resuming it always produces a byte-identical artifact tree. Partial output is never accepted.
2. **Enforced contracts.** Every stage runs in a scoped workspace. Its real reads and writes are recorded and diffed against its declared contract, so undeclared dependencies and write races between parallel stages are caught instead of silently producing wrong results.

## The problem

Build pipelines, data jobs and business processes are usually wired together with CI files, Makefiles and scripts. Two classes of bug are common and hard to see:

- **Crash corruption.** A process dies mid-write, leaves a truncated or half-renamed file, and the next run treats it as valid output. Most runners only claim to survive a clean `kill`, and nobody tests every crash point.
- **Contract drift.** A step quietly reads a file it never declared, or two parallel steps write the same path. The pipeline works on one machine and fails or gives different results on another.

## What makes it hard

- **Exhaustive crash testing.** The engine runs on a simulated filesystem that can crash after every individual write, rename and fsync. Recovery must be correct at every one of those points, not at a sample of them. That requires a commit protocol (staging directories, content-addressed artifacts, atomic renames, an fsynced journal) whose correctness is checked mechanically.
- **Precise I/O tracing without false alarms.** Recording what a stage actually touches, distinguishing real undeclared dependencies from harmless accesses (temp files, the stage's own scratch space), and detecting write-write and read-write races between stages that ran concurrently.
- **Determinism.** Parallel scheduling, recovery and replay must all converge on the same artifact hashes regardless of timing.

## Current status

**Early foundation (v0.1).** This repository currently provides:

- A Python CLI with `init`, `inspect`, and `validate` commands.
- A YAML workflow schema with stage instructions, inputs, outputs, dependencies, and approval metadata.
- Validation of required fields, nonblank contracts, unique stage identifiers, dependency references, and dependency cycles.
- Safe initialization, an example workflow, regression tests, and GitHub Actions CI.

The execution engine, crash simulation, contract checker and run records are **planned, not implemented**. See the roadmap below.

## Architecture

| Subsystem | Responsibility |
| --- | --- |
| Workflow specification | Stage contracts (reads, writes, dependencies), approval points and output conventions. |
| Parser and validator | Safe parsing, schema and contract checks, dependency graph validation. |
| Storage layer | Content-addressed artifact store, staging directories, atomic commit, fsynced run journal. All I/O goes through a filesystem interface so a crash-injecting simulated filesystem can replace the real one. |
| Execution engine | DAG scheduler with parallel stages, resumable run state and enforced approval gates. |
| Executors | Local stage runners: shell commands and Python callables, each in a scoped workspace. |
| Contract checker | Records each stage's actual reads and writes, diffs them against its declared contract, and detects races between concurrent stages. |
| Run records | Append-only log linking every artifact hash to the inputs and stage that produced it. |

## Requirements

- Python 3.12+

## Installation

From the repository root:

```bash
python -m venv .venv
# Linux/macOS:
source .venv/bin/activate
# Windows PowerShell:
# .venv\Scripts\Activate.ps1
python -m pip install -e '.[dev]'
```

## Quick start

```bash
expelify init workflow.yaml
expelify inspect workflow.yaml
expelify validate workflow.yaml
expelify validate examples/workflow.yaml
python -m pytest -q
```

`init` defaults to `workflow.yaml`, refuses to overwrite any existing file, and requires the destination directory to exist. `validate` and `inspect` return exit code 1 with an error message for invalid or unreadable files. Approval flags are metadata; this milestone does not execute stages or enforce approval gates.

## Workflow format

A workflow is a YAML document containing a schema version, name, and stages. Each stage specifies an instruction, output artifacts, optional input artifacts, dependencies, and whether human approval is required. Stage dependencies must refer to existing stages and cannot contain cycles. See [`examples/workflow.yaml`](examples/workflow.yaml).

```yaml
schema_version: '0.1'
name: sales-report
description: Aggregate made-up sales data and publish a reviewed report.
stages:
  - id: aggregate
    instruction: Aggregate daily sales rows into monthly totals per region.
    inputs: [sales.csv]
    outputs: [monthly_totals.csv]
  - id: publish
    instruction: Render the monthly totals into a report for sign-off.
    inputs: [monthly_totals.csv]
    outputs: [report.md]
    depends_on: [aggregate]
    approval_required: true
```

Instructions, workflow names, and artifact references must be nonblank. Each stage needs at least one output. Artifact names declare contracts; validation does not require those files to exist. Dependencies can reference stages anywhere in the document; inspection displays document order rather than an execution schedule.

## Development and architecture

Run `python -m pytest -q` after installing the development dependencies. CI runs the tests and CLI smoke checks on Python 3.12, 3.13, and 3.14.

- `src/expelify/models.py`: canonical Pydantic contracts and dependency graph validation.
- `src/expelify/io.py`: safe YAML parsing and exclusive file creation.
- `src/expelify/cli.py`: file-oriented commands and user-facing errors.
- `tests/`: model, parsing, and CLI regression coverage.
- `examples/`: a small sales-report workflow on made-up data.

The execution engine, executors and contract checker consume the canonical workflow models, keeping parsing and validation independent of how stages are executed.

## Implementation roadmap

Each milestone builds on the previous ones and ends with a bar that automated tests check on a single offline machine. All test data is generated or made up.

### Core engine

| # | Milestone | Scope | Done when |
| --- | --- | --- | --- |
| 1 | Spec v1 | Executable stages (`run:` shell or Python), read/write contracts with globs, parameters, JSON Schema export, located error messages, written spec. | 500 generated valid and invalid workflows are classified correctly with exact error locations, and parse/serialize round-trips are byte-stable. |
| 2 | Filesystem layer and artifact store | Filesystem interface with real and in-memory backends, content-addressed store, staging directories, atomic commit, garbage collection. | 10,000-operation property tests give identical results on both backends, and GC never removes a referenced object. |
| 3 | Sequential executor and run journal | Shell and Python executors in scoped workspaces, timeouts, exit-code handling, fsynced append-only journal, run state machine, resume after clean stop. | 300 generated workflows produce their expected outputs, replaying the journal rebuilds identical state, and resume never reruns a committed stage. |
| 4 | Parallel DAG scheduler | Worker pool, resource limits, priorities, failure and cancellation policies. | 1,000 generated workflows give hash-identical artifacts to the sequential executor at parallelism 1 to 8, recorded traces never violate a dependency, and CPU-bound synthetic workflows reach at least 3x speedup on 4 cores. |

### Crash-exact resume

| # | Milestone | Scope | Done when |
| --- | --- | --- | --- |
| 5 | Crash-injecting filesystem | Simulated filesystem modeling unsynced data loss, rename atomicity and directory fsync; enumerator of every write, rename and fsync point. | 50 known-unsafe write patterns (missing fsync, missing directory fsync, rename before fsync) are each shown to lose or corrupt data, and 20 safe patterns survive every crash point. |
| 6 | Exhaustive crash-exact resume | Run the engine on the simulated filesystem, crash at every point, resume, compare. | For 200 generated workflows, every crash point resumes to a byte-identical artifact tree with no partial output committed and no committed stage rerun, and 5 deliberately broken commit protocols are all caught. |
| 7 | Approval gates and incremental reruns | Journaled approve/reject gates, cache keys from input hashes and stage definitions, rerun only what changed. | In 500 change scenarios exactly the affected downstream stages rerun, and gate decisions survive a crash at every point. |

### Contract checker

| # | Milestone | Scope | Done when |
| --- | --- | --- | --- |
| 8 | I/O tracing | Record every file a stage opens, creates, renames or deletes: Python audit hooks plus an `LD_PRELOAD` shim (C, gcc) for shell stages and subprocesses. | Traces of 100 scripted stages, including subprocesses, renames and symlinks, match their ground truth exactly. |
| 9 | Contract diffing | Compare traces to declared contracts; report undeclared reads and writes and unused declarations; allowlist scratch space. | On 1,000 generated workflows with seeded contract bugs every bug is reported, and 1,000 correct workflows produce zero alarms. |
| 10 | Race detection | Happens-before relation from the DAG, write-write and read-write overlap detection, schedule fuzzing to reproduce races. | Every seeded race in a generated corpus is detected and reproduced by the fuzzer, with zero false alarms on race-free workflows. |
| 11 | Provenance and replay | Provenance graph, `expelify why <artifact>`, run replay and run diff. | Every committed artifact traces to its stage and input hashes, and 200 recorded runs replay to identical hashes. |

### Secondary

| # | Milestone | Scope | Done when |
| --- | --- | --- | --- |
| 12 | Makefile converter | GNU make subset (explicit and pattern rules, variables, phony targets) compiled into Expelify workflows with contracts from prerequisites; unsupported constructs reported. | 30 made-up Makefile projects build identical outputs under make and Expelify, and the contract checker flags every seeded missing prerequisite. |
| 13 | GitHub Actions converter | `needs`, `if`, matrix expansion and `run` steps compiled to workflows; `uses:` actions and other unsupported features reported. | 100 generated workflow files expand to the reference job count, run locally with outputs identical to a reference runner, and report every unsupported feature. |
| 14 | Local web UI | DAG view, live run timeline, approval queue, contract and race violations, provenance browser. | A 50-scenario Playwright suite passes, including approve, reject, crash and resume flows. |
| 15 | Scale and performance | 10,000-stage workflows, million-object artifact store, scheduler and validator profiling. | A 10,000-stage workflow validates in under 2 seconds, scheduling overhead stays under 5 ms per stage, and peak memory stays under 1 GB. |

## License

Expelify is released under the [MIT License](LICENSE).
