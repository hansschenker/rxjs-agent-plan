# RxJS Agent — Project Plan

> From business intention to a formally specified, constructed and verified reactive workflow.

**Planning repository:** [rxjs-agent-plan](https://github.com/hansschenker/rxjs-agent-plan)  
**Implementation repository:** [rxjs-agent](https://github.com/hansschenker/rxjs-agent)  
**Planning baseline:** 2026-12-08  
**Target runtime:** RxJS 7.8.2 · TypeScript  
**Status:** Agreed architectural direction; this plan does not assert milestone completion.

## 1. Separation of planning and implementation

| Repository | Responsibility |
| --- | --- |
| rxjs-agent-plan | Architecture, roadmap, milestone objectives, architectural decisions, acceptance criteria and references to knowledge repositories |
| rxjs-agent | All M01–M09 implementation packages, integration, tests, examples, Explorer and implementation documentation |

The planning repository is documentation-only. The implementation repository is a modular monorepo. Do not create a separate implementation repository for each milestone. Record architectural changes in this plan and link implementation evidence to the relevant milestone. The existing research repositories remain independent sources of knowledge.

**Develop together. Design independently. Integrate continuously. Distribute independently when needed.**

## 2. Mission and intention transformation architecture

The RxJS Agent translates a business intention into a semantically correct, composable and executable reactive workflow. The Agent should not invent operator chains directly from natural language; it should progressively formalize intention and construct workflows from explicit knowledge.

```mermaid
flowchart TD
    B["Business Language — Express intention"] --> S["Semantic Grammar — Interpret intention"]
    S --> RIL["RIL — Formalize intention"]
    RIL --> RIM["RIM — Represent intention"]
    RIM --> CG["Construction Grammar — Realize intention"]
    CG --> W["Constructed RxJS workflow"]
    RIM --> V["Verification — Check intended behavior"]
    W --> V
    V -->|"Accepted construction"| X["Explicit connection — Execute intention"]
```

| Layer | Responsibility | Output |
| --- | --- | --- |
| Business Language | Express | Informal business intention |
| Semantic Grammar | Interpret | Semantic elements, relationships, ambiguities |
| RIL (Reactive Intention Language) | Formalize | Typed intention expression |
| RIM (Reactive Intention Model) | Represent | Canonical, normalized intention model |
| Construction Grammar | Realize | Valid composition rules and workflow construction |
| RxJS Runtime | Execute | Observable workflow behavior after connection |

Three architectural subsystems:

- **Understanding Engine:** Business Language → Semantic Grammar. What does the user mean?
- **Intention Engine:** RIL → RIM. What behavior is required?
- **Construction Engine:** RIM → Construction Grammar → RxJS workflow. How is that behavior realized?

Verification spans every stage. The LLM interpretation is probabilistic; normalization, construction and applicable validation should be deterministic.

| Technology | Responsibility |
| --- | --- |
| LLM | Understand business language and propose a formal intention |
| TypeScript | Formalize, constrain and construct intention |
| RxJS | Execute reactive computation with explicit policies |

## 3. Architectural decisions

### ADR-001 — Modular implementation monorepo

All M01–M09 implementation work belongs in hansschenker/rxjs-agent. Use npm workspaces, explicit package exports, acyclic dependencies and TypeScript project references where appropriate. Shared contracts evolve atomically. Package boundaries can be refined as the first vertical slice develops. Independent npm publication is possible later.

### ADR-002 — TypeScript Embedded DSL

RIL uses TypeScript literal types, discriminated unions, generics, function signatures and type constraints. Do not maintain a separate EBNF grammar, parser or general-purpose language compiler.

TypeScript verifies structural and type relationships but does not prove arbitrary semantic and temporal properties. Generated or untrusted input requires runtime validation; semantic normalization, construction and behavioral verification remain project responsibilities.

### ADR-003 — Strategy before implementation

**Topology → Family → Strategy → Parameterization → Implementation**

A strategy captures desired behavior. An operator realizes it in a particular context. Construction Grammar must account for topology, compatibility, ordering, time, cancellation, lifetime and sharing, not just operator-name lookup.

### ADR-004 — Progressive integration

M09 completes integration rather than starting it. Establish a minimal end-to-end vertical slice early and extend its capabilities throughout the milestones. Keep main buildable and tested.

### ADR-005 — Preserve knowledge repositories

Extract and adapt relevant concepts and implementations into rxjs-agent rather than merging entire research repositories. Track provenance and avoid unnecessary duplication. Audit source repositories before incorporating their contents.

### ADR-006 — Explicit reactive execution policies

A constructed Observable describes a computation; execution occurs on connection. Preserve independent execution unless sharing is explicitly selected. Identify time sources, cancellation, concurrency, recovery, termination, subscription ownership and teardown. Separate domain functions and external effects from general construction rules. Surface behavior-changing ambiguities instead of silently resolving them.

## 4. Target implementation repository layout

```text
rxjs-agent/
├── packages/
│   ├── semantic-vocabulary/       # M01
│   ├── semantic-grammar/          # M02
│   ├── ril/                       # M03
│   ├── rim/                       # M04
│   ├── construction-vocabulary/   # M05
│   ├── construction-grammar/      # M06
│   ├── construction-engine/       # M07
│   ├── verification-engine/       # M08
│   └── agent/                     # M09
├── apps/
│   └── explorer/
├── examples/
│   ├── live-search/
│   ├── shopping-cart/
│   └── state-management/
├── tests/
│   └── integration/
├── docs/
│   ├── architecture/
│   ├── milestones/
│   └── .vitepress/
├── package.json
├── tsconfig.json
├── vitest.config.ts
└── README.md
```

This is the proposed target, not an audit of the existing implementation. Each package owns a public interface, implementation, specification and tests. Domain functions and adapters enter through typed boundaries.

## 5. Roadmap — M01 through M09

| Milestone | Deliverable | Objective |
| --- | --- | --- |
| M01 | Semantic Vocabulary | Define fundamental semantic elements and strategy vocabulary |
| M02 | Semantic Grammar | Define relationships and interpret intentions |
| M03 | RIL Embedded DSL | Formalize reactive intentions in TypeScript |
| M04 | RIM | Normalize and represent reactive intentions |
| M05 | Construction Vocabulary | Associate strategies with typed construction primitives |
| M06 | Construction Grammar | Define valid composition rules |
| M07 | Construction Engine | Construct RxJS workflows from validated RIM |
| M08 | Verification Engine | Check types, invariants and temporal behavior |
| M09 | RxJS Agent | Complete integrated intention-to-workflow system |

Milestone numbering expresses development focus, not a strict waterfall. Prototype RIL/RIM contracts together and begin verification at M01.

### M01 — Semantic Vocabulary

Define source, trigger, value, condition, transformation, state, coordination, concurrency, timing, cancellation, lifetime, recovery, sharing and effect concepts.

Acceptance: typed vocabulary, consistent terminology, representative scenarios and tests for supported alternatives.

### M02 — Semantic Grammar

Define valid relationships between semantic elements. Distinguish explicit requirements, ambiguities and proposed defaults.

Acceptance: equivalent live-search expressions yield equivalent interpreted intentions; missing behavior-changing policies are surfaced.

### M03 — RIL

Create the TypeScript Embedded DSL with typed composition and strategy parameterization. Keep operator names outside the intention-facing language.

Acceptance: valid expressions type-check, invalid relationships fail type-level tests, and generated/untrusted input has a runtime validation boundary.

### M04 — RIM

Define an inspectable canonical representation of topology, operations, policies, parameters and domain references. Normalize equivalent RIL expressions. Use typed identifiers and an explicit binding mechanism rather than assuming closures are serializable.

Acceptance: equivalent supported intentions normalize equivalently and unresolved ambiguities are represented or rejected.

### M05 — Construction Vocabulary

Define construction primitives, signatures and constraints. Start with concurrency strategies and extend to projection, selection, state, coordination, timing, recovery, sharing and lifetime.

Acceptance: supported mappings are explicit, type-compatible and behaviorally tested; unsupported strategies produce diagnostics.

### M06 — Construction Grammar

Specify how construction primitives compose, including type compatibility, graph structure, ordering, lifecycle, cancellation, sharing and scheduling. A valid local operator is not necessarily a valid global construction.

Acceptance: accept supported valid workflows, reject known invalid compositions and preserve required policies.

### M07 — Construction Engine

Transform validated RIM into a lazy RxJS workflow description. Resolve domain functions through an explicit binding boundary. Separate construction from connection and effects.

Acceptance: deterministically construct the Live Search workflow without implicit subscription; diagnose unsupported models.

### M08 — Verification Engine

Combine type checks, runtime validation, TestScheduler tests, property-based and model-based tests as appropriate. Draw on state-transition specifications and temporal obligations.

Acceptance: check representative cancellation, ordering, completion, error and sharing requirements; identify checked and unchecked obligations. Tests are evidence, not a universal proof.

### M09 — RxJS Agent

Integrate interpretation, formalization, normalization, construction and verification. Show the interpreted intention, assumptions, RIM, construction and diagnostics in the Explorer. Keep execution an explicit boundary.

Acceptance: demonstrate the supported full path on multiple business scenarios, document scope and limitations, pass CI and release a coordinated version when ready.

## 6. Branch and milestone strategy

Use short-lived milestone or feature branches from main, pull requests and continuous integration. Larger milestones may have several branches and pull requests. Do not accumulate eight divergent branches until M09.

| Milestone | Proposed development branch | Proposed completion tag |
| --- | --- | --- |
| M01 | milestone/m01-semantic-vocabulary | m01-complete |
| M02 | milestone/m02-semantic-grammar | m02-complete |
| M03 | milestone/m03-ril | m03-complete |
| M04 | milestone/m04-rim | m04-complete |
| M05 | milestone/m05-construction-vocabulary | m05-complete |
| M06 | milestone/m06-construction-grammar | m06-complete |
| M07 | milestone/m07-construction-engine | m07-complete |
| M08 | milestone/m08-verification-engine | m08-complete |
| M09 | milestone/m09-agent-integration | v1.0.0 (target, subject to readiness) |

GitHub Milestones track **what we want to achieve**; branches track **what we are developing**; tags preserve **what we have achieved**. Remove merged development branches when no longer needed. Run type-checks, tests and documentation builds in GitHub Actions.

## 7. First vertical slice — Live Search

> Whenever the search term changes, search for matching products. If another search term arrives during a search, abandon the previous search and display only the latest results.

| Stage | Representation |
| --- | --- |
| Semantic Grammar | Trigger + dependent computation + latest-only strategy + effect |
| RIL | Typed expression of the trigger, computation, policy and effect |
| RIM | Dynamic 1→1 topology; concurrency family; onlyLatest strategy; source, computation and effect references |
| Construction Grammar | Select compatible construction and preserve lifecycle semantics |
| RxJS | Compose a switchMap workflow |
| Verification | On newer input, the earlier inner subscription ends and cannot forward subsequent values |

Illustrative RIL syntax (proposed API, not implemented):

```ts
workflow("ProductSearch")
  .whenever(searchTermChanges)
  .perform(searchProducts)
  .withConcurrency("onlyLatest")
  .effect(displayProducts)
```

| Strategy | RxJS realization |
| --- | --- |
| Allow overlap | mergeMap |
| Only latest | switchMap |
| Queue | concatMap |
| Ignore while busy | exhaustMap |

Illustrative construction with supplied typed domain adapters:

```ts
const products$ = searchTerm$.pipe(
  switchMap(searchProducts$)
)

const connection = products$.subscribe({
  next: displayProducts,
  error: reportError
})

// At the owning application lifetime boundary:
// connection.unsubscribe()
```

A new input unsubscribes the previous inner Observable. Aborting the actual underlying network request depends on the adapter's teardown. Example assumptions: immediate execution, no implicit sharing, source-driven timing, propagated errors and explicit disconnection. These are example policies, not universal Agent defaults.

Use this slice early to validate RIL → RIM → Construction Grammar contracts.

## 8. Existing knowledge repositories

| Repository | Architectural contribution | Milestones |
| --- | --- | --- |
| [rxjs-from-first-principles](https://github.com/hansschenker/rxjs-from-first-principles) | Reactive computation model | M01–M09 |
| [rxjs-vocabulary](https://github.com/hansschenker/rxjs-vocabulary) | Topology, family, strategy, parameterization | M01, M05 |
| [rxjs-semantic-topology](https://github.com/hansschenker/rxjs-semantic-topology) | Structural and semantic relationships | M01, M02, M06 |
| [rxjs-55-strategies](https://github.com/hansschenker/rxjs-55-strategies) | Strategy families and operator knowledge | M01, M05, M06 |
| [rxjs-semantic-grammar](https://github.com/hansschenker/rxjs-semantic-grammar) | Interpretation knowledge; adapt to Embedded DSL direction | M02 |
| [rxjs-ril](https://github.com/hansschenker/rxjs-ril) | Reactive Intention Language | M03 |
| [rxjs-rim](https://github.com/hansschenker/rxjs-rim) | Reactive Intention Model | M04 |
| [rxjs-formal-way](https://github.com/hansschenker/rxjs-formal-way) | Formal behavior and composition | M06, M08 |
| [rxjs-operator-mealy-tuples](https://github.com/hansschenker/rxjs-operator-mealy-tuples) | State transitions and actions | M05, M08 |
| [rxjs-ltl](https://github.com/hansschenker/rxjs-ltl) | Temporal properties and obligations | M08 |

These are intended knowledge sources, not verified statements of implementation readiness or API compatibility.

## 9. Definition of Done

- [ ] Architectural responsibility and supported scope specified.
- [ ] Functional, class-free TypeScript implementation and explicit typed contracts.
- [ ] Unit, behavioral and applicable integration tests passing.
- [ ] Representative business scenarios and examples included.
- [ ] Time, cancellation, lifecycle, errors and sharing documented where relevant.
- [ ] VitePress documentation updated.
- [ ] Pull request reviewed and CI passing.
- [ ] Integrated into main without known regressions in supported workflows.
- [ ] Completion tag recorded.

**Intuition → Specification → Verification.**

## 10. Technology foundation

| Technology | Responsibility |
| --- | --- |
| GitHub | Repository, milestones, pull requests, version control |
| npm workspaces | Modular package management |
| TypeScript | Embedded DSL, static constraints, construction |
| RxJS 7.8.2 | Reactive Computation Model |
| Vitest | Automated verification |
| RxJS TestScheduler | Deterministic virtual-time verification |
| fast-check | Property-based and model-based verification |
| Vite | Interactive Agent Explorer |
| VitePress | Architecture and educational documentation |
| GitHub Actions | Continuous integration |
| GitHub Pages | Documentation and demonstrations |

These are planned implementation tools; rxjs-agent-plan remains documentation-only.

## 11. Next development session

1. Inspect the existing rxjs-agent implementation and relevant knowledge repositories.
2. Establish or adapt workspace and package boundaries without discarding existing work.
3. Specify the shared vocabulary and minimal typed RIL/RIM contract for Live Search.
4. Prototype the vertical slice and verify latest-only behavior with virtual-time tests.
5. Refine contracts and proceed through M01/M02 in small reviewed increments.

## 12. Guiding principle

We are moving from operator-centric programming to intention-centric programming, and from descriptive knowledge to constructive, machine-actionable knowledge.

**The LLM understands. TypeScript formalizes and constructs. RxJS executes. Verification establishes evidence against specified requirements.**

---

Project direction and concepts: Hans Schenker.  
Architecture, roadmap and documentation developed collaboratively with **ChatGPT (GPT-6.2, OpenAI)**.
