<div align="center">

# lvlath

### **Prometheus’ Gift — the Stolen Fire of the Gods, No Longer Concealed.**

**Algorithm engineering for mathematics that must remain explainable, reproducible, and falsifiable.**

</div>

---

Mathematics becomes dangerous software when its assumptions disappear.

A shortest path is not merely a number. It depends on topology, admissible
weights, tie-breaking, unreachable-state semantics, and the evidence returned
to the caller.

A maximum flow without its residual network is an answer without a witness.

A fast algorithm without a reproducible benchmark is a story.

A green test suite without oracles and invariants is confidence without proof.

**lvlath exists to keep the mathematics visible.**

We build algorithm libraries in which domain restrictions, deterministic policy,
numeric semantics, complexity, errors, witnesses, and reproducibility are parts
of the public contract—not details buried inside an implementation.

> **Same input. Same policy. Same observable result. No hidden mathematics.**

## The first forge: Go

[`lvlath/go`](https://github.com/lvlath/go) is the first maintained
implementation: a pure-Go library for graph structure, traversal, routing,
flow, optimization, dense graph algebra, deterministic fixtures, and temporal
alignment.

| Domain | Packages | Published evidence |
|:--|:--|:--|
| Graph substrate | [`core`](https://github.com/lvlath/go/tree/main/core), [`builder`](https://github.com/lvlath/go/tree/main/builder) | deterministic topology, explicit capabilities, reproducible fixtures |
| Traversal and structure | [`bfs`](https://github.com/lvlath/go/tree/main/bfs), [`dfs`](https://github.com/lvlath/go/tree/main/dfs) | traversal order, paths, components, finish order, cycle witnesses |
| Weighted routing | [`dijkstra`](https://github.com/lvlath/go/tree/main/dijkstra), [`gridgraph`](https://github.com/lvlath/go/tree/main/gridgraph) | distances, path witnesses, explicit unreachable states, generated worlds |
| Connectivity and capacity | [`mst`](https://github.com/lvlath/go/tree/main/mst), [`flow`](https://github.com/lvlath/go/tree/main/flow) | spanning structures, cuts, residual networks, optimization artifacts |
| Dense mathematics | [`matrix`](https://github.com/lvlath/go/tree/main/matrix) | adjacency and incidence artifacts, metric closure, statistics, factorization |
| Combinatorial routing | [`tsp`](https://github.com/lvlath/go/tree/main/tsp) | exact and heuristic tours, deterministic tie-breaking, bounded search |
| Temporal alignment | [`dtw`](https://github.com/lvlath/go/tree/main/dtw) | alignment cost, optional path recovery, window and memory policies |

The repository is not a catalogue of textbook snippets.

Each package is expected to state:

- what problem it solves;
- what input domain it accepts;
- what input it rejects;
- what behavior it guarantees;
- what evidence it returns;
- how the result can be reproduced;
- how much time and memory it requires.

## The laws of the forge

### 1. Determinism is observable

Ordering and tie-breaking are API behavior whenever callers can observe them.

Map iteration, incidental heap order, goroutine scheduling, and unstable
equal-cost choices must not leak into published results.

### 2. Assumptions are executable

Directedness, weighting, loops, multiplicity, metricity, finiteness,
non-negativity, window restrictions, and memory modes are validated contracts,
not prose hidden in a tutorial.

### 3. Results carry witnesses

Paths, predecessor maps, cycle witnesses, residual graphs, cuts, trees, tours,
alignments, and matrices make an answer inspectable.

A scalar result alone is insufficient when the caller needs to verify how it
was obtained.

### 4. Errors form a protocol

Callers should be able to distinguish:

- invalid input;
- unknown entities;
- known unreachable states;
- disabled result tracking;
- cancellation;
- exhausted resource limits;
- unavailable witnesses.

Error identity is part of the API. Error prose is diagnostic.

### 5. Correctness is evidenced, never proclaimed

Unit tests are only one layer.

Serious algorithm engineering also uses:

- independent witness validators;
- mathematical invariants;
- differential oracles;
- metamorphic properties;
- fuzzing;
- deterministic regression fixtures;
- adversarial and degenerate inputs.

### 6. Performance is measured under a contract

Benchmarks identify the workload, exclude setup, validate their fixtures,
report allocations where useful, pin the toolchain and environment, and
preserve historical comparability.

“Fast” is not a permanent property of a function. It is the result of a
specified experiment.

### 7. Documentation and code describe the same object

Package documentation, tutorials, examples, tests, benchmarks, and
implementation must not invent different semantics.

A documented guarantee without a test is fragile.

A tested guarantee without documentation is hidden.

## Direction

[`lvlath/go`](https://github.com/lvlath/go) is the first and currently
the only maintained implementation.

Future implementations will be published only when they can meet the same
standards of mathematical clarity, deterministic behavior, correctness
evidence, documentation, and release discipline.

## Enter the project

- **Use and study the Go library:** [`lvlath/go`](https://github.com/lvlath/go)
- **Read the engineering contracts:** [`lvlath/go/docs`](https://github.com/lvlath/go/tree/main/docs)
- **Report a reproducible defect:** [`lvlath/go/issues`](https://github.com/lvlath/go/issues)
- **Propose an API or algorithm:** [open an API proposal](https://github.com/lvlath/go/issues/new/choose)
- **Report a vulnerability privately:** [security policy](https://github.com/lvlath/go/security/policy)
- **Contribute:** [contribution guide](https://github.com/lvlath/go/blob/main/CONTRIBUTING.md)

## License

The maintained Go implementation is distributed under
[`AGPL-3.0-only`](https://github.com/lvlath/go/blob/main/LICENSE).
Individual repositories and third-party files retain the notices committed with them.

---

<div align="center">

**The fire is powerful. The contract makes it usable.**

</div>