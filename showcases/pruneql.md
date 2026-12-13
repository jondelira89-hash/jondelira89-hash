# PruneQL — CI Test Selection Showcase

PruneQL is a local-first CI/CD tool that analyzes code changes and their
dependencies to select relevant test files instead of rerunning an entire test
suite for every change.

> This overview describes the project at a high level and contains no
> proprietary source. The repository's reported performance results are
> project claims and should be reproduced with representative workloads before
> being presented as general guarantees.

## Architecture

```mermaid
flowchart LR
    Diff[Git change set] --> Select[Changed source files]
    Select --> Parse[AST-based source analysis]
    Parse --> Resolve[Resolve imports, aliases, and barrel exports]
    Resolve --> Graph[In-memory dependency DAG]
    Graph --> Impact[Find impacted test files]
    Config[Always-run and test-pattern config] --> Impact
    Impact --> Runner[Invoke selected test command]
    Graph --> Cycle[Cycle protection]
    Cycle --> Impact
```

The tool reads a Git diff, parses supported source files into abstract syntax
trees, resolves dependency paths, and builds an in-memory directed acyclic
graph. It uses that graph to identify tests affected by changed files. Project
configuration can identify test patterns and files that should always trigger
the broader test suite.

## Engineering considerations

- **AST-based dependency discovery:** analyzes source structure instead of
  relying only on filename patterns.
- **Import resolution:** accounts for configured TypeScript path aliases and
  barrel-file re-exports, which can hide indirect dependencies.
- **Graph traversal:** uses cycle protection when mapping changed files to
  impacted tests.
- **Local-first workflow:** operates on repository changes and invokes a
  caller-provided test command, making it suitable for CI integration without
  a remote analysis service.
- **Safe fallback configuration:** supports always-run paths and configurable
  test-file patterns for cases where selective execution is not appropriate.

## Example workflow

```text
Git diff -> dependency analysis -> affected test selection -> test command
```

The project documentation describes potential reductions in test-matrix
overhead of up to 70%. Actual savings depend on repository structure, test
coverage, dependency resolution, and the CI workload; benchmark results should
be validated independently for each adoption.

## Project status

This showcase is an overview, not a production-readiness or compatibility
guarantee. Confirm the currently supported languages, test runners, and
dependency patterns against the implementation before adopting the tool.
