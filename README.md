# Expelify

**Turn complex processes into structured, verifiable, executable workflows.**

Expelify is a local-first workflow specification, compiler and execution engine. It turns multi-stage processes into portable, human-readable workflow files with explicit stage contracts, then validates, schedules and executes them with resumable state, enforced approval gates and a full provenance record.

Expelify separates the definition of a process from the tools that perform its steps. A workflow declares its stages, artifact contracts, dependencies and approval points. Pluggable local executors (shell commands, Python callables, scripted human-review steps) do the work, and Expelify guarantees ordering, isolation, recovery and traceability.

## The problem

Business and engineering processes are usually encoded implicitly inside CI files, Makefiles, scripts and ad hoc tooling. Dependencies are implicit, intermediate results are hard to inspect, a crash halfway through means starting over, and nobody can say exactly which inputs produced which outputs.

Expelify makes those boundaries explicit: readable files, declared inputs and outputs per stage, a validated dependency graph, crash-safe execution, approval gates that actually block, and an append-only record linking every artifact to the exact inputs and configuration that produced it.

## What makes it hard

- **Crash-safe execution:** a run killed at any point (including `kill -9` mid-write) must resume and produce byte-identical artifacts, without rerunning completed stages or accepting partial output.
- **Correct scheduling:** independent stages run in parallel on a DAG with conditional branches, while honoring dependencies, approval gates and resource limits.
- **Deterministic provenance:** content-addressed artifacts and an append-only log must let any run be replayed and diffed, and every artifact traced back to its inputs.
- **Faithful conversion:** importing existing workflow formats (GitHub Actions, Makefiles, DAG-style pipelines) must preserve semantics or explicitly flag what cannot be converted. Nothing may be silently dropped.

## Current status

**Early foundation (v0.1).** This repository currently provides:

- A Python CLI with `init`, `inspect`, and `validate` commands.
- A YAML workflow schema with explicit stage instructions, inputs, outputs, dependencies, and approval metadata.
- Validation of required fields, nonblank contracts, unique stage identifiers, dependency references, and dependency cycles.
- Safe initialization, a document review example, regression tests, and GitHub Actions CI.

Execution, approval gate enforcement, execution records, converters and the web UI are **planned, not implemented**. See the roadmap below.

## Architecture

Definition, validation and execution are separate layers. A workflow is inspectable, editable, versionable and validatable before it runs. Everything is local-first and filesystem-based.

| Subsystem | Responsibility |
| --- | --- |
| Workflow specification | Portable stage contracts, metadata, dependencies, conditions and output conventions. |
| Parser and validator | Safe parsing, schema and contract checks, dependency graph validation. |
| Converters | Import supported workflow formats into the specification and flag unsupported constructs. |
| Execution engine | DAG scheduling, parallel stages, file-based handoffs, resumable state, enforced approval gates. |
| Executors | Pluggable stage runners: shell commands, Python callables, scripted review steps. |
| Traceability | Content-addressed artifacts, append-only run log, provenance graph, replay and diff. |
| Web UI | Local dashboard for DAGs, run timelines, approval queue and artifact diffs. |

The design borrows from filesystem-based methodologies such as Interpretable Context Methodology (ICM) and Model Workspace Protocol (MWP): explicit stage contracts, scoped inputs, file-based handoffs, inspectable intermediate results, and separation of stable reference material from working artifacts.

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
name: content-review
description: Draft and review a document from a business brief.
stages:
  - id: draft
    instruction: Write a first draft based on the supplied brief.
    inputs: [brief.md]
    outputs: [draft.md]
  - id: review
    instruction: Review the draft for clarity and completeness.
    inputs: [draft.md]
    outputs: [review.md]
    depends_on: [draft]
    approval_required: true
```

Instructions, workflow names, and artifact references must be nonblank. Each stage needs at least one output. Artifact names declare contracts; validation does not require those files to exist. Dependencies can reference stages anywhere in the document; inspection displays document order rather than an execution schedule.

## Development and architecture

Run `python -m pytest -q` after installing the development dependencies. CI runs the tests and CLI smoke checks on Python 3.12, 3.13, and 3.14.

- `src/expelify/models.py`: canonical Pydantic contracts and dependency graph validation.
- `src/expelify/io.py`: safe YAML parsing and exclusive file creation.
- `src/expelify/cli.py`: file-oriented commands and user-facing errors.
- `tests/`: model, parsing, and CLI regression coverage.
- `examples/`: a portable document review workflow.

Converters, executors and the execution engine consume the canonical workflow models, keeping parsing and validation independent of how stages are executed.

## Implementation roadmap

Each milestone ends with a bar that can be checked by tests on a single offline machine.

| # | Milestone | Scope | Done when |
| --- | --- | --- | --- |
| 1 | Specification and validator v1 | Written spec, JSON Schema export, typed artifact contracts, conditional stages, richer error reporting. | 500 generated valid and invalid workflows are classified correctly with precise error locations, and parse/serialize round-trips are byte-stable. |
| 2 | Execution engine | Parallel DAG scheduler, file-based handoffs, content-addressed artifacts, resumable run state, enforced approval gates, shell and Python executors. | Across 1,000 generated workflows, runs match a reference sequential executor, and `kill -9` at random points always resumes to byte-identical artifacts without rerunning completed stages. |
| 3 | Traceability and replay | Append-only run log, provenance graph, run replay and run diff. | Every artifact traces to its exact inputs and configuration, and replaying 200 recorded runs reproduces identical artifact hashes. |
| 4 | Converters | Import GitHub Actions workflows, Makefiles and DAG-style pipeline definitions; report unsupported constructs. | A corpus of openly licensed workflow files converts, validates and executes with zero silently dropped steps, and every unsupported construct is reported. |
| 5 | Local web UI | DAG view, live run timeline, approval queue, artifact and run diffs. | A Playwright suite drives scripted runs end to end, including approving and rejecting gated stages. |

## License

Expelify is released under the [MIT License](LICENSE).
