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

Every milestone ends with a bar that is checked by automated tests on a single offline machine.

| # | Milestone | Scope | Done when |
| --- | --- | --- | --- |
| 1 | Spec v1 and storage layer | Written spec with explicit read/write contracts, executable stage definitions (shell, Python), filesystem interface, content-addressed artifact store, staging and atomic commit. | 500 generated valid and invalid workflows are classified correctly with precise error locations, and the artifact store round-trips byte-identically. |
| 2 | Execution engine | Parallel DAG scheduler, scoped stage workspaces, fsynced run journal, resumable run state, enforced approval gates. | Runs of 1,000 generated workflows produce the same artifact hashes as a reference sequential executor, at every parallelism level. |
| 3 | Crash-exact resume | Simulated filesystem that crashes after any chosen write, rename or fsync, plus a crash-point enumerator. | For a corpus of generated workflows, a crash at **every** write, rename and fsync point followed by resume yields a byte-identical artifact tree, no partial output is ever committed, and no completed stage reruns. |
| 4 | Contract checker | Per-stage I/O recording, diff against declared contracts, race detection between concurrent stages. | On a generated corpus of workflows with seeded bugs (undeclared reads, undeclared writes, write-write and read-write races), every seeded bug is reported and correct workflows produce zero false alarms. |
| 5 | Run records and replay | Append-only provenance log, replay and diff of runs. | Every committed artifact traces to the stage and input hashes that produced it, and replaying 200 recorded runs reproduces identical hashes. |

Secondary, after the core: converters from Makefiles and GitHub Actions workflows, and a local web page showing the DAG, run timeline and contract violations.

## License

Expelify is released under the [MIT License](LICENSE).
