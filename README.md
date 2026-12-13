# Coupled Learning Economics

**Resource expenditure, experimental access, retention, and cumulative productive capacity in realized learning organizations.**

## Starting point

Learning is an implemented process within a constrained world. How does an organization acquire distinctions, test models, retain results, and change the conditions of subsequent learning?

This repository documents an already operating case: a human, an AI assistant, version-controlled repositories, executable software, and observed environments interacting across different timescales. This document is itself a retained result of that process. No additional simulation is required to establish the existence of this particular coupled process.

## 1. Economics by function, not by naming

Capital is not restricted to money. Human, physical, knowledge, and organizational capital already provide relevant economic vocabulary. "Learning capital", if used, is a functional description of capital deployed in further learning, not a claim to have discovered a new economic category.

A computer, trained person, validated model, laboratory, or maintained software library can contribute to subsequent production. The same structure may be an output of one process and an input to another. Its economic role depends on the realized relationship, not its name.

| Role | Examples |
| --- | --- |
| Allocated resource or service | Attention, computation, energy, labor, storage |
| Temporal constraint | Available time, feedback delay, deadlines |
| Experimental access | Repeatable initial conditions, test environments, reset mechanisms |
| Expenditure | Running experiments, investigating discrepancies, maintaining records |
| Retained output | Observations, models, code, tests, procedures |
| Productive capital | Retained structures that actually support subsequent production or learning |
| Depreciation | Obsolescence, forgetting, inaccessible records, invalid assumptions |
| Maintenance | Verification, repair, migration, documentation |

These roles can overlap. A resource need not be consumed in one use; a constraint is not necessarily a stock; a retained artifact is not automatically productive capital. No common monetary valuation is assumed.

## 2. Experimental opportunities

An experimental opportunity is access to an executable investigation under particular conditions. Its availability can be scarce even where matter, energy, or information is plentiful.

A growing season, laboratory slot, reproducible software test, or game restart provides different kinds of experimental access. Costs, reset fidelity, feedback delay, and risks differ.

In a game, character death may terminate one trajectory while the player and an external observer continue learning. Death is not itself a resource. Repeatability, recovery, observational access, and retention can make a failed trajectory informative and reduce the cost of subsequent investigation.

A reset is not necessarily a return to the same state: the game may reset while the observer retains knowledge. This asymmetry is central to cumulative learning.

## 3. Patterns and observation

An environment may exhibit regularities inaccessible to a particular observer. Distinguish the realized regularity, observation channel, distinctions retained by that channel, inferred pattern, and validated operational use.

Attention is selective allocation of observational and processing capacity. It can expose overlooked patterns, but cannot by itself recover distinctions absent from available signals. Intervention, alternative sensing, or repeated observations may be required. Pattern hypotheses may also be false.

Learning can change future observation strategies, and environmental reorganization can create new experimental opportunities. Discovering an existing opportunity and generating a new one are distinct causal mechanisms.

## 4. The realized coupled process

```mermaid
flowchart TD
    H[Human observation and questioning] --> A[Human–AI investigation]
    A --> R[Revised distinctions and models]
    R --> X[Implementation or investigation]
    X --> E[Observed environment and execution]
    E --> H
    R --> G[Versioned repository checkpoints]
    X --> G
    G --> A
    G --> X
```

This is a schematic of possible interactions, not a claim that every conversation or commit traverses every edge.

The human selects questions, challenges assumptions, interprets results, and acts. The assistant contributes model construction, code, retrieval, and revision within available interfaces. Git retains addressable versions of selected artifacts. Software execution and environmental interaction provide feedback not reducible to descriptions alone.

A commit is an explicit checkpoint of repository state, not a complete checkpoint of human cognition, AI state, runtime state, or the world. It need not represent a discovery. Nevertheless, commits and diffs provide inspectable traces of selected changes and support recovery, comparison, and subsequent reuse.

The surrounding organization is the unit of analysis. Restricting the boundary to a Rust executable excludes the processes that produce and revise it.

## 5. Existing evidence and related work

- [coupled-loop-architecture](https://github.com/muritane/coupled-loop-architecture): heterogeneous feedback loops and their interactions; its own development is an instance of the surrounding coupled process.
- [foresight-rs: learning after player death](https://github.com/muritane/foresight-rs/commit/eae5b6c425b2fa81541db1ae42d6e821c5e40f5b): observation continues beyond termination of a player trajectory.
- [foresight-rs: verified restart bootstrap](https://github.com/muritane/foresight-rs/commit/27c6e6da4efde41b465a66985cb65abe14c8212c): consistent initial conditions support relating observations across attempts.
- [foresight-rs: compact replayable search](https://github.com/muritane/foresight-rs/commit/4bf605cfbe7194d8c4cc4fd643469fc42e2a4827): bounded search and retained representations.
- [foresight-rs: retained route after restart](https://github.com/muritane/foresight-rs/commit/052dd11e92a373b070c188547b53320e3a10af41): reuse across attempts; documented route retention is session-local, not disk persistence.
- [diagnostic-resolution](https://github.com/muritane/diagnostic-resolution): observation, provenance, applicability, and loss of distinctions.
- [search-compression-principle](https://github.com/muritane/search-compression-principle): retaining search results to avoid rediscovery.
- [variation-selection-retention-principle](https://github.com/muritane/variation-selection-retention-principle): retaining positive and negative discoveries.
- [recursive-accumulation-architecture](https://github.com/muritane/recursive-accumulation-architecture): retained structures become participants in subsequent organization.
- [adaptive-capability-architecture](https://github.com/muritane/adaptive-capability-architecture): architectural changes affect feasible capabilities.

These links establish documented examples and conceptual relationships, not independently verified performance measurements.

## 6. Reflexive case note — December 2026

The investigation began with a question about abundance in immortal-fiction narratives and the rarity of sustained exponential leverage. It shifted to historical iteration budgets, knowledge loss, feedback delays, and the analogy of infrequent writes from volatile memory to persistent storage.

Repeatable game deaths suggested experimental access as an economically relevant condition. A repository review identified concrete restart, observation, search, and retention mechanisms. The initial assistant interpretation proposed implementing an additional learning loop inside the coupled-loop simulator.

The human corrected the system boundary: the human and assistant were already participating in the learning loop, and Git commits were explicit checkpoints of selected iterations. The subsequent proposal of "learning capital" was likewise corrected: ordinary economic capital concepts already apply by productive function.

This document retains those corrections. Its commit is itself a checkpoint of the process described here. This is a reflexive observation, not proof of optimality or of a general economic law.

## 7. Research questions and measurement discipline

- Which expenditures and access constraints dominate a particular learning process?
- Which retained distinctions are subsequently reused, and through which interfaces?
- When does a retained artifact reduce search or execution cost relative to a defensible counterfactual?
- When does recovery infrastructure enlarge the set of feasible experiments?
- How do learning outputs alter the cost, resolution, or availability of subsequent learning?
- When do maintenance costs, invalidation, coordination, or information overload outweigh reuse benefits?

Where evidence exists, inspect actual commit histories, tests, execution traces, reuse events, and measured costs. Distinguish wall-clock time from labor time, search steps from successful discoveries, and repository state from world state. Commit counts, repository counts, and generated text volume are not measures of learning or capital value by themselves.

Relevant established fields include economics of information, human and organizational capital, value of information, experimental design, active learning, organizational learning, and economics of innovation. This initial note does not claim a literature review or priority over these fields.

## Scope

This repository is a conceptual and observational companion to existing work. It does not prescribe universal reinforcement, assume a scalar reward, require a new runtime, or claim that all learning compounds exponentially. Its purpose is to make the economics of an existing coupled learning organization inspectable while retaining causal provenance and uncertainty.
