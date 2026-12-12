# RxJS Agent — Project Plan

> From business intention to a formally specified, constructed and verified reactive workflow.

**Planning repository:** [rxjs-agent-plan](https://github.com/hansschenker/rxjs-agent-plan)  
**Implementation repository:** [rxjs-agent](https://github.com/hansschenker/rxjs-agent)  
**Planning baseline:** 2026-12-08  
**Target runtime:** RxJS 7.8.2 · TypeScript  
**Status:** Agreed architectural direction; this plan does not assert milestone completion.  
**Revision:** Completion of the Conceptual Foundations (ADR-011, 2026-12-12); retains ADR-009 and ADR-010.

## 1. Separation of planning and implementation

| Repository | Responsibility |
| --- | --- |
| rxjs-agent-plan | Architecture, roadmap, milestone objectives, architectural decisions, acceptance criteria and references to knowledge repositories |
| rxjs-agent | All M01–M09 implementation packages, integration, tests, examples, Explorer and implementation documentation |

The planning repository is documentation-only. The implementation repository is a modular monorepo. Do not create a separate implementation repository for each milestone. Record architectural changes in this plan and link implementation evidence to the relevant milestone. The existing research repositories remain independent sources of knowledge.

**Develop together. Design independently. Integrate continuously. Distribute independently when needed.**

## 2. Mission and intention transformation architecture

The RxJS Agent translates a business intention into a semantically correct, composable and executable reactive workflow. The Agent should not invent operator chains directly from natural language; it should discover behavior, formalize intention, justify semantic decisions with evidence, and construct workflows from explicit knowledge. Every realization must be traceable to the originating business requirement and its verification obligations.

```mermaid
flowchart TD
    B["Business Language — Express intention"] --> D["Reactive BDD — Discover intention"]
    D --> S["Semantic Grammar — Interpret intention"]
    S --> RIL["RIL — Formalize intention / typed behavioral AST"]
    RIL --> E["Evidence-based resolution — Justify decisions"]
    E -->|"Unresolved behavior"| D
    E -->|"Supported decisions"| RIM["RIM — Represent intention and provenance"]
    SV["Canonical semantic vocabulary registry"] --> S
    SV --> E
    SV --> CV["Construction vocabulary registry"]
    RIM --> CG["Construction Grammar — Determine admissible compositions"]
    CV --> CG
    CG --> P["Pipeline Plan — Represent construction decisions"]
    P --> C["Construction Engine — Realize intention"]
    C --> W["Constructed RxJS workflow"]
    RIL --> V["Verification — Check intended behavior"]
    RIM --> V
    P --> V
    W --> V
    V -->|"Diagnostics / failed obligations"| CG
    V -->|"Accepted construction within supported scope"| X["Explicit connection — Execute intention"]
    RIL --> G["Reactive Gherkin — Human-readable view"]
```

| Layer / step | Responsibility | Output |
| --- | --- | --- |
| Business Language | Express | Informal business intention |
| Reactive BDD | Discover | Business rules, scenarios, clarification questions |
| Semantic Grammar | Interpret | Semantic elements, relationships, ambiguities |
| RIL (Reactive Intention Language) | Formalize | Typed behavioral AST, renderable as Reactive Gherkin |
| Evidence-based resolution | Justify | Supported, ambiguous, invalid or unsupported decisions with provenance |
| RIM (Reactive Intention Model) | Represent | Canonical, normalized intention model with evidence and unresolved diagnostics |
| Construction Grammar | Determine admissible compositions | Typed, policy-preserving Pipeline Plan |
| Construction Engine | Realize | Constructed, lazy RxJS workflow |
| Verification Engine | Verify | Scenario results, checked obligations, diagnostics and remaining limitations |
| RxJS Runtime | Execute | Observable workflow behavior after explicit connection |

Three architectural subsystems:

- **Understanding Engine:** Business Language → Reactive BDD → Semantic Grammar. What does the user mean, and what is not yet specified?
- **Intention Engine:** RIL → evidence-based resolution → RIM. What behavior is required, and which evidence justifies each decision?
- **Construction Engine:** RIM → Construction Grammar → Pipeline Plan → RxJS workflow. Which constructions preserve the required behavior?

Reactive Gherkin is the controlled user-facing view of the typed behavioral specification. Use the standard Gherkin parser when importing supported .feature files; do not implement a custom parser or second language. The user selects fixed intention sentences and parameterizes only the business placeholders (ADR-008). The semantic vocabulary registry is shared across interpretation and resolution; the construction registry references it without duplicating semantic definitions.

Verification and traceability span every stage. The LLM interpretation is probabilistic; normalization, supported resolution rules, construction and applicable validation should be deterministic. Unresolved required behavior blocks construction until clarified or explicitly accepted as a documented assumption. Failed checks block acceptance; finite tests do not establish universal correctness.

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

### ADR-007 — Reactive Behavioral Language adoption

Adopt the following seven concepts from [rxjs-behavioral-language](https://github.com/hansschenker/rxjs-behavioral-language), as agreed on 2026-12-08. These enhance the existing M01–M09 roadmap, not add new milestones, packages or repositories.

| Adopted concept | Architectural contract | Primary milestones |
| --- | --- | --- |
| Reactive BDD | Discover requirements by asking business-facing questions organized around topology and policy families. Capture rules and scenarios; identify missing policies. | M02, M09 |
| Reactive Gherkin semantics | Feature = capability; Rule = behavioral requirement; Scenario = concrete trace; Given = context; When = stimulus; Then = observable consequence; And/But extend or constrain the clause. Render standard Gherkin from the typed AST. | M02, M03 |
| Typed behavioral AST | Use domain symbols, typed clauses, scenarios and rules in the RIL TypeScript Embedded DSL. Separate authored behavior from resolved decisions; preserve business-domain independence. | M03 |
| Evidence-based resolution | Resolve policies from context, stimuli and consequences; record references to supporting rules, scenarios and clauses. Return explicit ambiguity, conflict or unsupported diagnostics where evidence is insufficient. | M02, M04 |
| Canonical vocabulary registry | Maintain one semantic registry for topology, family, strategy and parameterization; derive types and documentation where possible. Keep operator mappings in a separate construction registry referencing semantic strategy identifiers. | M01, M05 |
| Pipeline Plan | Represent admissible construction decisions, typed stages, ports, dependencies and policies before constructing Observables. Validate global composition rather than merely selecting operators. | M06, M07 |
| Traceability | Link business rules and scenario evidence to RIM decisions, plan stages, RxJS realizations and verification obligations. Preserve trace references throughout the workflow. | M02–M09 |

#### Behavioral discovery and resolution

The Agent asks what should happen in a business situation, not which operator should be selected. Use the existing vocabulary hierarchy and policy families to identify missing information about concurrency, coordination, timing, state, recovery, sharing and lifetime.

For a new trigger arriving while work is active, distinguish evidence for overlap, replacement, waiting and ignoring. Do not infer an operator from isolated words such as "latest" or "together". In particular, suppressing obsolete results does not necessarily imply cancellation of the underlying computation. Distinguish the required domain-observable behavior from execution-level guarantees.

Resolution must preserve alternatives when evidence is incomplete, distinguish inconsistent requirements from unsupported features, and record accepted assumptions with provenance. A proposed default is not automatically an accepted business requirement.

#### Traceability contract

```text
Business Rule
  -> Scenario / Clause Evidence
  -> Topology / Family / Strategy / Parameterization
  -> RIM Decision
  -> Pipeline Plan Stage
  -> RxJS Realization
  -> Verification Obligation / Result
```

Use stable identifiers for rules, scenarios, clauses, decisions, plan stages and obligations. Keep trace metadata separate from normalized semantic identity: equivalent intentions may have distinct provenance. The Explorer should expose the trace so a user can inspect why a construction was selected, which assumptions were accepted and what was actually verified.

#### Explicit non-goals

- No custom Gherkin or EBNF parser, independent BDD engine, or competing Embedded DSL. Reuse the standard Gherkin parser and Cucumber in their respective roles.
- No keyword-to-operator shortcuts, silent behavior-changing defaults, or duplicate semantic registries.
- No unconstrained LLM operator-chain generation in place of the Construction Engine.
- No claim that passing individual scenarios proves general temporal correctness.

Source: [Foundational Analysis](https://github.com/hansschenker/rxjs-behavioral-language/blob/main/docs/analysis.md) and [Typed DSL Specification](https://github.com/hansschenker/rxjs-behavioral-language/blob/main/docs/typed-dsl.md). The source repository credits Hans Schenker and Microsoft 365 Copilot (GPT-5 reasoning model) for the initial analysis and design. This adoption adapts the concepts to the existing RxJS Agent architecture; the source is a design draft rather than verified executable code.

### ADR-008 — Controlled Reactive Gherkin as the user-facing RIL

**Decision (2026-12-08):** RIL has two representations: a user-facing controlled Reactive Gherkin representation and a canonical typed behavioral AST in TypeScript. Gherkin syntax remains unchanged; reactive semantics are supplied by fixed sentence patterns, not new keywords. Reuse the standard Gherkin parser for importing supported .feature files and Cucumber for scenario execution in M08. No custom parser or separate language implementation.

The business user is offered only the predefined sentence choices, selects one, and fills in its placeholders. Sentence selection and parameterization preserve the fixed reactive language; scenario assembly and semantic validation are subsequent responsibilities.

#### Intention Sentence Template v0.1

- When [event] arrives
- Then [source] emits [value]
- Given [process] is active
- Then [event] is ignored while [process] is active
- Then [new process] supersedes [previous process]
- Then [process] waits until [condition]
- Then [process A] overlaps [process B]
- Then [event] is ignored
- When [duration] of silence elapses
- When [process] completes
- When [process] fails
- Then [state] remembers [information]
- Then [consumer] shares [execution] with [other consumer]

**Select → Parameterize → Compose.**

Each M01 sentence definition has a stable ID, literal template, reactive term, role (context, stimulus, outcome), placeholder schema, semantic meaning, canonical family/strategy hints and clarification notes. Derive the typed placeholder names from the template. Validate untrusted values at runtime; do not reinterpret substituted business text as an operator or new Gherkin step. These templates are the supported initial sublanguage, not an exhaustive grammar for all reactive behavior. In particular, a reactive phrase does not justify a strategy by itself.

Use the existing [canonical vocabulary](https://github.com/hansschenker/rxjs-vocabulary/tree/b3bf982dd375bf14e684d2f0c6307a3de7bcb695): 10 topologies, 11 families, 55 strategies, 15 parameterization categories. M01 implements this registry and the 13 sentence patterns; the first bounded parameter contracts cover dynamic concurrency projection. Extend other parameter schemas as support grows. M02 handles sentence composition and context; M03 builds the typed authored AST, renders Reactive Gherkin and uses the standard parser for import of the supported subset; M04 resolves evidence and unresolved policies. M08 connects Cucumber step definitions to RxJS TestScheduler fixtures and assertions. M09 exposes the interactive sentence selector and scenario composition experience. Cucumber executes steps sequentially, so reactive stimuli and observations must be arranged in a controlled virtual-time harness.

The implementation is developed in [rxjs-agent](https://github.com/hansschenker/rxjs-agent), not this planning repository. Milestone completion requires verification and review, not just presence of code.

### ADR-009 — Formal Behavioral Foundation of Reactive BDD

**Decision (2026-12-08):** Adopt Mealy-style state transitions and time-aware event semantics as a formal behavioral foundation for Reactive BDD. This decision is named **Reactive Behavioral Semantics — From Human Intention to Reactive Computation**.

#### Conceptual chain of abstraction

```mermaid
flowchart TD
    B["Reactive BDD — Human-readable behavioral specification"]
    M["Mealy State Machine — Formal behavioral semantics"]
    R["Reactive Intention Model — Structured representation of intentions"]
    X["RxJS Reactive Computation Model — Executable reactive workflow"]
    B --> M --> R --> X
```

| Abstraction | Responsibility |
| --- | --- |
| Reactive BDD | Express expected behavior in clear, domain-specific language |
| Mealy State Machine | Define local state-transition and output semantics |
| Reactive Intention Model (RIM) | Represent normalized intentions, policies, domain bindings, evidence and unresolved decisions |
| RxJS Reactive Computation Model | Realize the intended behavior through a lazy, composable workflow with explicit execution policies |

This is a conceptual relationship, not a replacement for the intention transformation architecture in Section 2. Mealy-style semantics inform the Semantic Grammar, typed RIL behavioral AST and RIM; they do not introduce a separate compiler, runtime or mandatory intermediate package. Evidence-based resolution, Construction Grammar, Pipeline Plan, verification and explicit connection remain necessary.

#### State, time and behavior

| Reactive Gherkin | Behavioral meaning |
| --- | --- |
| Given | Context: current state, preconditions and guards |
| When | Incoming event or stimulus: what triggers a reaction and when it occurs |
| Then | Expected behavior: state transition, outgoing events, workflow policy or observable effect |
| And / But | Extend or qualify the role of the most recent preceding Given, When or Then |

Consecutive And clauses inherit the same grammatical role until a new primary keyword occurs. An And or But without an antecedent in the supported scenario subset produces a diagnostic. Grammatical inheritance alone does not specify conjunction of asynchronous sources, temporal ordering, simultaneity or a particular RxJS operator. Keep standard Gherkin syntax unchanged (ADR-008).

A Mealy machine has a transition function T: S × E → S and an output function G: S × E → O. We generalize the local transition to permit zero or more outgoing event or action descriptions:

```text
f : S × E_in → S × O*
f(currentState, incomingEvent) = (newState, outgoingEvents)
```

The next state becomes the current state for the next transition. An outgoing event is not a state transition or the execution of an external effect. A pure computation may produce event or action descriptions, which the surrounding workflow distributes to explicit effect consumers. The local transition is deterministic for given state and input when its domain functions are pure; the complete asynchronous workflow also depends on source ordering, scheduling, concurrency, lifetime and other policies.

#### Time-aware reactive triggers

Conceptually, Observable next notifications form an ordered, potentially infinite sequence of time-value pairs (t, a) within a connection. Completion, error and unsubscription are additional lifecycle events; timestamps need not be stored in the values, emissions can be synchronous, and a source need not emit periodically.

Every supported reactive scenario must identify its trigger through When. It can be an explicit clock tick, a source emission, an external event, a derived domain event, a temporal boundary or a lifecycle notification. Examples include "When time ticks", "When the next value is emitted by [source]", and "When [process] completes". A domain event is already time-aware by its occurrence; requiring an explicit clock in every scenario would introduce unintended implementation constraints.

In a recurring guarded workflow, each relevant incoming event initiates evaluation of the current context; if the guard holds, perform the specified transition and produce its outgoing descriptions. A Given can also describe initial setup or an existing connection rather than a guard reevaluated on every emission. The specification order (Given → When → Then) is distinct from the recurring evaluation order (receive event → check context → compute behavior). A trigger may be detected by a domain predicate during a clock-driven computation rather than requiring a separate Observable.

#### Workflow, Computation and Effects

Grammatical role and architectural responsibility are independent dimensions.

| Responsibility | Question | Realization |
| --- | --- | --- |
| Workflow | When and under which execution policies? | Sources, RxJS operator composition, state accumulation, time, sharing, cancellation and lifecycle |
| Computation | What domain value or state must be calculated? | Pure predicates, projections and transition functions supplied to operators |
| Effects | What must happen in the environment? | Explicit adapters and consumers for rendering, sound, HTTP, persistence or other interactions |

When always specifies a reactive stimulus, but detection of that stimulus may itself be a domain computation. Then can describe a computation, a workflow policy (for example supersession) or an externally observable effect. Do not equate Gherkin keywords with RxJS operators. Keep domain computations pure, make effect dependencies explicit, and distinguish an effect request from successful external execution.

#### Illustrative scenario — Mario collects a coin

```gherkin
Feature: Coin collection

  Scenario: Mario touches an available coin
    Given a coin is available
    When Mario touches the coin
    Then Mario collects the coin
    And Mario's score increases
    And the collection sound is played
```

The domain-facing When may be realized by evaluating a collision predicate on each game tick. If the user explicitly requires tick-based detection, an execution-oriented scenario can specify "When time ticks" followed by "And Mario touches the coin" (the latter interpreted as a collision condition evaluated on the tick). Do not silently substitute polling for an event source if their behavior differs.

| Element | Example |
| --- | --- |
| Current state | Mario's position, available coins and score |
| Incoming event | Game tick (for the chosen tick-driven realization), with collision determined by a pure predicate |
| New state | Remove the touched available coin and increase the score |
| Outgoing event | CoinCollected(coinId) |
| Effect | Consume CoinCollected and play collection sound |

The workflow may use scan for the accumulated game state and explicit sharing for multiple consumers. Do not replay transient collection events merely to replay the current game state. The connection remains active after collection; removing the coin prevents subsequent ticks from collecting the same coin. Cancellation and effect lifetime remain explicit.

Verification obligations include no collection without contact and availability, one score increase and one collection-event emission per collected coin, no recollection on later ticks, and a sound request for each collection event. Actual audio playback success requires separate adapter verification. These are proposed obligations, not executed tests.

#### Integration with existing milestones

| Milestone | Contribution |
| --- | --- |
| M01 — Semantic Vocabulary | Foundation for state, stimulus, output, timing and effect terms; retain the existing 13 templates as the bounded initial vocabulary |
| M02 — Semantic Grammar | Interpret context, incoming events and consequences; normalize And/But inheritance; distinguish grammatical roles and architectural responsibilities; diagnose ambiguous temporal coordination |
| M03 — RIL | Typed authored representation of contexts, stimuli and expected behavior, with domain references and standard Gherkin rendering |
| M04 — RIM | Normalize and resolve supported intentions with evidence, policy choices and state-transition/output contracts where applicable |
| M05–M07 — Construction | Select admissible realizations; compose and construct lazy workflows with pure domain bindings, explicit effects and execution policies |
| M08 — Verification | Derive independent state-transition, output and temporal obligations; test using virtual time and applicable model-based methods |
| M09 — Agent | Explain the trace from business-readable scenarios to verified behavior within supported scope |

This decision does not add a milestone or declare existing implementation support for the illustrative sentences. Extending the M01 sentence registry and defining typed relationships are subsequent, reviewed implementation work. Reuse the existing [Mealy operator research](https://github.com/hansschenker/rxjs-operator-mealy-tuples) and [behavioral test derivation research](https://github.com/hansschenker/rxjs-mealy-to-testcase) as conceptual knowledge sources.

**Given: State and context. When: Incoming event in time. Then: New state and outgoing behavior.**

### ADR-010 — The Composition of Reactive Behavior

**Decision (2026-12-08):** Adopt behavior-first semantic composition as a foundation for operator discovery and construction. Derive specialized reactive operators from fundamental Reactive Elements instead of treating operator names as an independent vocabulary to memorize or search. The **Operator Periodic System (OPS)** exposes this structure to both RxJS users and the Agent.

ADR-009 establishes how reactive behavior is described and formally specified; ADR-010 establishes how reactive behavior is derived and composed. It refines ADR-003 without replacing the canonical topology, family, strategy and parameterization hierarchy or the intention transformation architecture in Section 2.

#### Reactive Elements and Reactive Compounds

| Concept | Responsibility |
| --- | --- |
| Reactive Element — Family | Base behavior: what the transformation does |
| Reactive Element — Suffix | Use-case-specific behavioral strategy: how the base behavior is controlled or specialized |
| Reactive Element — Option | Further behavioral specialization; part of the name, not a configuration property |
| Reactive Compound | A semantically valid combination of Reactive Elements with one distinct behavioral contract |
| Reactive Operator | A Reactive Compound parameterized with concrete values, domain functions, control Observables or scheduling dependencies; or a parameterized computational primitive |
| Reactive Semantic Vocabulary | Meaning and stable identifiers of the reusable semantic concepts |
| Reactive Semantic Grammar | Rules, constraints and valid combinations of those concepts |
| Reactive Semantic Matrix | Structural representation of the permitted combinations |
| Operator Periodic System (OPS) | Human- and Agent-facing navigation, discovery and explanation of Reactive Compounds |

```text
Reactive Compound = Family + Suffix + Option
Operator name     = canonical name of the Reactive Compound

Analyze the use case
  -> Identify the base behavior (Family)
  -> Identify the use-case-specific strategy (Suffix)
  -> Identify any further specialization (Option)
  -> Validate the combination
  -> Derive the canonical operator name
  -> Parameterize the operator
```

An Option is omitted when the Family and Suffix fully determine the contract; a canonical option token or ordered sequence of tokens can express multiple independent specializations when necessary. The four atomic computational operators map, filter, scan and reduce are exceptions to the compound naming rule.

The naming Family is the base-behavior verb, not necessarily the same classification level as one of the existing 11 canonical policy families. Family, Suffix and Option tokens reference the canonical semantic identifiers and strategy constraints. They do not create a competing semantic registry. The mapping between the canonical vocabulary and the naming grammar must be explicit.

#### Behavior first — names last

**One canonical operator name per distinct normalized behavioral contract within the supported naming grammar.** Each non-primitive operator name expresses its Family, Suffix and any required Option. Names are results of semantic analysis, not its starting point.

Behavioral selection belongs in the name; function arguments parameterize the selected behavior. Do not expose public operator configuration objects, behavioral boolean switches or ambiguous overloads that select different contracts. Domain records and internal typed representations (including RIL, RIM and Pipeline Plan) are not prohibited by this decision. Native RxJS configuration objects may remain encapsulated in implementation adapters. No change to the RxJS 7.8.2 library itself is required.

Each contract must define the relevant input and output topology, value and cardinality, triggers, state, temporal boundaries, concurrency, cancellation, sharing, error and completion semantics. Arguments specialize that contract, and explicit scheduling and control-source dependencies remain inspectable. A short semantic name is not a substitute for a behavioral specification.

The Agent must resolve intended behavior from scenario evidence before deriving a name. Required unresolved policies produce diagnostics; do not invent a default merely to obtain a name. A valid compound name does not by itself prove that an implementation exists or that it is compatible with the surrounding workflow.

The number of specialized operators may increase. This is intentional: the measure of conceptual complexity is the number of fundamental semantic concepts and their combination rules, not the number of derived names.

#### Operator Periodic System (OPS)

The chemical analogy distinguishes reusable elements from the compounds formed by combining them. The OPS is a navigable, generative semantic classification, not a claim of a literal periodic law. It helps developers anticipate a specialized operator they have never encountered, and helps the Agent derive it using the same knowledge.

| Use-case intention | Family | Suffix | Option | Derived operator (illustrative) |
| --- | --- | --- | --- | --- |
| Retain five incoming values, then terminate | take | N | — | takeN(5) |
| Suppress the first five incoming values | skip | N | — | skipN(5) |
| Batch incoming values in groups of five | buffer | N | — | bufferN(5) |
| Batch incoming values every second | buffer | Time | — | bufferTime(1000) |
| Close each batch when an external control emits | buffer | Signal | — | bufferSignal(boundary$) |
| Emit the first value and suppress subsequent values during a one-second interval | throttle | Time | Leading | throttleTimeLeading(1000) |
| Retain the latest pending value and emit at the interval boundary | throttle | Time | Trailing | throttleTimeTrailing(1000) |
| Replay one value with active-source reference counting | share | ReplayN | RefCount | shareReplayNRefCount(1) |

These names are illustrative normalized construction vocabulary, not a claim that each function already exists in RxJS or rxjs-agent. For example, bufferN(5) can realize native bufferCount(5), which emits a final nonempty partial batch on successful completion. If the domain requires only full batches, the Agent must resolve that distinct behavior before deriving a realization. Cancellation does not flush an unfinished buffer. Likewise, the share replay contract must specify cache lifetime and terminal reset behavior independently of active connection lifetime.

The OPS must distinguish valid supported compounds, valid but not yet implemented compounds, and invalid or undefined combinations. For instance, buffer + N is meaningful; take + N + RefCount is not a valid compound in the proposed grammar. A grammar entry is not admitted solely because its name can be concatenated. Each supported entry has a canonical name, typed signature, contract, semantic identifiers, admissible realizations and verification obligations.

#### Three levels of composition

| Level | Composition | Result |
| --- | --- | --- |
| I — Semantic Composition | Reactive Elements (Family + Suffix + Option) | Reactive Compound |
| II — Functional Composition | Parameterized reactive operators | Reactive Workflow |
| III — Architectural Composition | Reactive workflows with explicit ports and dependencies | Reactive Application |

```mermaid
flowchart TD
    E["Reactive Elements — Family + Suffix + Option"] -->|"Semantic Composition"| C["Reactive Compound — one behavioral contract"]
    C -->|"Parameterization"| O["Reactive Operators"]
    O -->|"Functional Composition"| W["Reactive Workflow"]
    W -->|"Architectural Composition"| A["Reactive Application"]
    A --> V["Verification of required behavior"]
    V -->|"Accepted within supported scope"| X["Explicit connection — Reactive Computation"]
```

All construction levels describe behavior without connecting to the runtime. Execution of the described Observable workflow begins through explicit connection. Domain computations remain separate from reactive execution policies, and external effects are realized through explicit adapters and consumers. A valid local compound does not guarantee a valid global workflow; Construction Grammar must validate composition, topology, ordering, cancellation, lifetime and sharing.

#### Integration with the existing roadmap

| Milestone | Contribution of ADR-010 |
| --- | --- |
| M01 — Semantic Vocabulary | Define reusable Reactive Elements using canonical semantic identifiers; retain the existing bounded Intention Sentence Templates. Keep concrete operator names outside the semantic registry. |
| M02 — Semantic Grammar | Interpret intentions and define valid relationships among behavioral concepts; diagnose missing, conflicting or unsupported specializations. |
| M03 — RIL | Preserve the authored intention and typed behavioral specification without requiring the business user to select an operator. |
| M04 — RIM | Represent resolved behavioral choices, parameters, evidence and unresolved decisions independently of generated names. |
| M05 — Construction Vocabulary | Derive canonical Reactive Compound names and typed signatures from admissible semantic combinations; link to native RxJS realizations and contracts. |
| M06 — Construction Grammar | Validate functional and architectural composition of parameterized operators and workflows in the Pipeline Plan. |
| M07 — Construction Engine | Realize the validated plan as lazy RxJS 7.8.2 workflows; encapsulate native configuration objects behind specialized functional interfaces. |
| M08 — Verification Engine | Verify local behavioral contracts and global workflow obligations independently of the generated name, using types, virtual-time traces and applicable model-based tests. |
| M09 — Agent | Expose the Operator Periodic System in the Explorer for intention-driven operator discovery, navigation, explanation and traceability. |

Acceptance criteria for this direction: a supported, fully resolved semantic combination deterministically derives its canonical name; invalid or unsupported combinations are diagnosed; equivalent normalized contracts do not produce competing canonical names; public specialized operator APIs expose parameterization rather than behavioral configuration; each admitted realization links to its contract and evidence; and local and global behavior are tested separately. Use the existing TypeScript Embedded DSL approach (ADR-002), not a separate parser or compiler.

This decision adds no milestone, package or repository. It is an architectural contract, not an assertion that the OPS, naming grammar or adapters have been implemented or verified. Extend the supported vocabulary incrementally through reviewed implementation work.

> **The Composition of Reactive Behavior**
>
> Reactive Elements are learned.  
> Reactive Compounds are derived.  
> Reactive Operators are parameterized.  
> Reactive Workflows are composed.  
> Reactive Applications are assembled.  
> Reactive Computations are verified and connected.

**Learn the elements, not every compound. Understand the behavior, and let the operator emerge.**

### ADR-011 — Completion of the Conceptual Foundations

**Decision (2026-12-12):** Establish a dedicated Conceptual Foundations (CF) workstream in [rxjs-cf](https://github.com/hansschenker/rxjs-cf), approved by Hans Schenker. Consolidate the remaining system-level conceptual contracts for the RxJS Construction Engine (CSE), targeting RxJS 7.8.2. This is a complementary research workstream, not a renumbering or replacement of M01–M09.

The goal of 100% conceptual foundations means reviewed and accepted conceptual closure for the declared CSE scope, not exhaustive correctness of all RxJS programs, complete operator coverage, or completed runtime implementation. The previous 90% estimate is qualitative, not a measured metric.

| ID | Foundation | Deliverable and acceptance focus | Existing knowledge |
| --- | --- | --- | --- |
| CF-01 | Causality and Consistency | Distinguish time, order, causal identity and observation boundaries; define coherence requirements; explain the diamond glitch and conditional remedies; derive a consistency obligation. | [Flapjax](https://github.com/hansschenker/rxjs-inspired/blob/main/research/flapjax-2009.md), [First Principles](https://github.com/hansschenker/rxjs-from-first-principles) |
| CF-02 | Reactive Composition Algebra | Consolidate conditional composition laws, preconditions, preserved observations and counterexamples; distinguish type compatibility from semantic compatibility. | [Topology and Policy Algebra](https://github.com/hansschenker/rxjs-topology-policy/blob/main/ALGEBRA.md), ADR-010 |
| CF-03 | Global Workflow Semantics | Specify connected-machine state, action routing, initialization, reverse cancellation, dynamic connections, sharing, scheduling, ownership and reentrancy boundaries; distinguish supported macro-step scope from general execution. | [ROB-SN](https://github.com/hansschenker/rob-sn), [Formal Way M03](https://github.com/hansschenker/rxjs-formal-way/blob/main/docs/M03-COMPOSITIONAL-PIPELINES.md) |
| CF-04 | Feedback and Control Theory | Distinguish recurrence, value feedback, subscription feedback and regulation; explain desired/actual state, delay, hysteresis, termination, stability assumptions and effects. | [Control Theory preview](https://github.com/hansschenker/rxjs-from-first-principles/blob/main/docs/guide/08-control.md) |
| CF-05 | Semantic Equivalence | Define observational equivalence under explicit environment and observation assumptions; demonstrate valid substitution and a counterexample where identical values hide different lifecycle or timing. | [Topology and Policy Algebra](https://github.com/hansschenker/rxjs-topology-policy/blob/main/ALGEBRA.md), [Formal Way](https://github.com/hansschenker/rxjs-formal-way) |
| CF-06 | Semantic Correctness and Verification | Define refinement and independent verification contracts from business intention to RIM, Pipeline Plan, realization and observed behavior; distinguish safety/liveness, finite evidence and proof. | [RxJS LTL](https://github.com/hansschenker/rxjs-ltl), [Reactive BDD](https://github.com/hansschenker/rxjs-bdd), this plan |

**Common acceptance gate:** Each milestone must record intuition, terminology, scope, assumptions, a precise semantic contract, representative examples and counterexamples, verification obligations, CSE implications, provenance, limitations and explicit review/acceptance. Do not claim universal glitch freedom, stability, equivalence or correctness without sufficient evidence. Unsupported capabilities remain explicit. At workstream inception all six gates were open; subsequent acceptance and evidence are recorded below.

**Three complementary workstreams:**

- CF — conceptual foundations and synthesis in rxjs-cf.
- OP — operator knowledge in [rxjs-rag](https://github.com/hansschenker/rxjs-rag), [rxjs-rku](https://github.com/hansschenker/rxjs-rku) and [rxjs-ops](https://github.com/hansschenker/rxjs-ops).
- RIL / CSE — typed intention, construction, integration and verification in [rxjs-ril](https://github.com/hansschenker/rxjs-ril) and [rxjs-cse](https://github.com/hansschenker/rxjs-cse).

CF may proceed alongside bounded implementation and OP reviews. Each accepted CF contract informs the existing CSE milestones rather than introducing a competing runtime or vocabulary. The new repository is the home for CF analyses; specialized repositories retain authority for their models, implementations and evidence. Architecture adoption and acceptance decisions belong in this plan. The [RxJS Knowledge Web](https://github.com/hansschenker/rxjs-knowledge-web) links these responsibilities.

**CF progress — 2026-12-12:** CF-01, [Causality and Consistency](https://github.com/hansschenker/rxjs-cf/blob/main/docs/CF-01.md), CF-02, [Reactive Composition Algebra](https://github.com/hansschenker/rxjs-cf/blob/main/docs/CF-02.md), CF-03, [Global Workflow Semantics](https://github.com/hansschenker/rxjs-cf/blob/main/docs/CF-03.md), CF-04, [Feedback and Control Theory](https://github.com/hansschenker/rxjs-cf/blob/main/docs/CF-04.md), and CF-05, [Semantic Equivalence](https://github.com/hansschenker/rxjs-cf/blob/main/docs/CF-05.md), are accepted within their declared conceptual scopes. CF-06, [Semantic Correctness and Verification](https://github.com/hansschenker/rxjs-cf/blob/main/docs/CF-06.md), is implemented and verified. The [combined CI](https://github.com/hansschenker/rxjs-cf/actions/runs/48958802433) passed all 152 model/native groups (22 new CF-06 groups); the independent reference suite covers five scenarios, ten business rules and 36 obligations, with six deliberate faulty variants rejected. CF-06 unifies assume–guarantee correctness, independently derived safety/progress/lifetime/effect obligations, finite trace membership, evidence identity and coverage, and three scoped verdicts. The [Conceptual Foundations synthesis](https://github.com/hansschenker/rxjs-cf/blob/main/docs/CF-SYNTHESIS.md) records all six responsibilities, the closure scope, limitations and CSE handoff. **All six milestones are implemented and verified; five of six conceptual acceptance gates are closed. CF-06 and the synthesis await final conceptual acceptance.** The verifier is a finite reference implementation, not a universal proof engine, automated requirement translator, or adopted CSE schema.

**Next:** final conceptual review of CF-06 and the declared scope, then continue the existing OP and RIL/CSE tracks. The CF contracts inform the bounded vertical slice and existing M01–M09 integration; acceptance does not itself implement or authorize deployment of the CSE. Canonical artifacts and gate status remain in [rxjs-cf](https://github.com/hansschenker/rxjs-cf).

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

This is the proposed target, not an audit of the existing implementation. Each package owns a public interface, implementation, specification and tests. Domain functions and adapters enter through typed boundaries. Reactive BDD and diagnostics belong to semantic-grammar; typed behavioral AST and Gherkin rendering to ril; resolved decisions and provenance to rim; Pipeline Plan contracts to construction-grammar. Traceability is a cross-cutting contract, not a separate package. Refine exact module boundaries during the first vertical slice.

## 5. Roadmap — M01 through M09

| Milestone | Deliverable | Objective |
| --- | --- | --- |
| M01 | Semantic Vocabulary | Define canonical semantic registry and derive vocabulary types |
| M02 | Semantic Grammar | Discover and interpret intentions using Reactive BDD and ambiguity diagnostics |
| M03 | RIL Embedded DSL | Formalize intentions as typed behavioral AST and render Reactive Gherkin |
| M04 | RIM | Normalize intentions and retain evidence-backed decisions and provenance |
| M05 | Construction Vocabulary | Define admissible typed realizations referencing semantic registry |
| M06 | Construction Grammar | Define composition rules and typed Pipeline Plan |
| M07 | Construction Engine | Construct traceable RxJS workflows from validated Pipeline Plan |
| M08 | Verification Engine | Derive scenario tests and check invariants and temporal obligations |
| M09 | RxJS Agent | Integrate discovery, explanation, construction and verification |

Milestone numbering expresses development focus, not a strict waterfall. Prototype RIL/RIM contracts together and begin verification at M01.

### M01 — Semantic Vocabulary

Define source, trigger, value, condition, transformation, state, coordination, concurrency, timing, cancellation, lifetime, recovery, sharing and effect concepts. Create the canonical semantic vocabulary registry using literal types and strategy-specific parameter schemas; derive family and strategy types from it where possible. Implement the 13 literal Intention Sentence Templates (ADR-008) with typed placeholders and runtime validation; preserve canonical identifiers and source version. Start with the four concurrency projection parameter contracts. Keep RxJS operator names out of the semantic registry.

Acceptance: typed vocabulary, consistent terminology, representative scenarios and tests for supported alternatives. Test invalid family/strategy and parameter combinations; demonstrate that construction vocabulary references existing identifiers rather than redefining them.

### M02 — Semantic Grammar

Define valid relationships between semantic elements. Use Reactive BDD to elicit business rules and concrete scenarios through policy-family questions. Compose the selected M01 intention sentences into contextual scenarios without adding Gherkin syntax. Define Reactive Gherkin clause semantics and diagnostics. Distinguish explicit requirements, ambiguities, inconsistent requirements, unsupported features and proposed defaults.

Acceptance: equivalent live-search expressions yield equivalent interpreted intentions. Given–When–Then scenarios identify context, stimulus and consequence. A requirement with unspecified concurrency returns alternatives and a business-facing question, not an operator choice. Preserve source references and scenario identifiers.

### M03 — RIL

Create the TypeScript Embedded DSL with typed domain symbols, behavioral clauses, scenarios, rules, composition and strategy parameterization. The typed behavioral AST is the canonical authored representation; keep authored behavior separate from resolved decisions and keep operator names outside the intention-facing language. Render Reactive Gherkin from that AST and use the standard Gherkin parser when importing the supported subset.

Acceptance: valid expressions type-check, invalid relationships fail type-level tests, and generated/untrusted input has a runtime validation boundary. Test context/stimulus/outcome clause classes and require at least one stimulus and consequence per scenario. Demonstrate readable Gherkin rendering without loss of supported behavioral meaning.

### M04 — RIM

Define an inspectable canonical representation of topology, operations, policies, parameters and domain references. Normalize equivalent RIL expressions. Resolve strategy decisions against supporting scenario evidence and retain stable rule/clause references, accepted assumptions and unresolved diagnostics. Use typed identifiers and an explicit binding mechanism rather than assuming closures are serializable.

Acceptance: equivalent supported intentions normalize equivalently in behavior while retaining distinct provenance. Test all four concurrency outcomes, insufficient and conflicting evidence, and unsupported features. No required unresolved decision may silently become a concrete construction. Each resolved decision has traceable supporting evidence or an explicitly accepted assumption.

### M05 — Construction Vocabulary

Define construction primitives, signatures and constraints in a construction registry referencing canonical semantic strategy identifiers. Start with concurrency strategies and extend to projection, selection, state, coordination, timing, recovery, sharing and lifetime. A strategy can admit multiple realizations depending on topology and parameterization.

Acceptance: supported mappings are explicit, type-compatible and behaviorally tested; unsupported strategies produce diagnostics. Invalid strategy/realization pairs are rejected, and semantic vocabulary does not depend on the construction registry.

### M06 — Construction Grammar

Specify how construction primitives compose, including type compatibility, graph structure, ordering, lifecycle, cancellation, sharing and scheduling. Introduce an inspectable typed Pipeline Plan containing stage identities, typed ports, dependencies, selected policies and admissible realizations linked to RIM decisions. A valid local operator is not necessarily a valid global construction.

Acceptance: accept supported valid workflows, reject known invalid compositions and preserve required policies. Validate graph dependencies, type compatibility and stage-level trace references; explicitly diagnose unsupported graph forms. A plan is inspectable before execution or construction of Observables.

### M07 — Construction Engine

Transform a validated RIM through the Construction Grammar into a validated Pipeline Plan, then realize the plan as a lazy RxJS workflow description. Resolve domain functions through an explicit binding boundary. Separate construction from connection and effects. Preserve stage-to-realization trace links.

Acceptance: deterministically construct the Live Search workflow without implicit subscription; diagnose unsupported models and invalid plans. Given the same normalized model, selected realizations and domain bindings, construction preserves the same supported policy semantics. Inspect a realization back to its plan stage and source decision.

### M08 — Verification Engine

Combine type checks, runtime validation, TestScheduler tests, property-based and model-based tests as appropriate. Integrate standard Cucumber with reusable reactive step definitions, virtual-time fixtures and traceable assertions. Derive representative test cases and obligations from typed behavioral scenarios, state-transition specifications and temporal requirements. Use domain-facing observations as independent behavioral expectations, not merely the selected operator as its own oracle.

Acceptance: check representative cancellation, ordering, completion, error and sharing requirements; identify checked and unchecked obligations. Trace tests and results to originating requirements, including negative cases. Tests are evidence, not a universal proof.

### M09 — RxJS Agent

Integrate Reactive BDD discovery, interpretation, formalization, evidence-based resolution, normalization, planning, construction and verification. Show business rules, rendered Reactive Gherkin, assumptions, evidence, RIM, Pipeline Plan, realization, trace links and diagnostics in the Explorer. Start the user experience with a simple selector of the 13 intention sentences and editable business placeholders. Keep execution an explicit boundary.

Acceptance: demonstrate the supported full path on multiple business scenarios, including an ambiguous intention that requires clarification before construction. Explain each selected realization back to the business rule and show verification evidence and limitations. Document scope, pass CI and release a coordinated version when ready.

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
| Reactive BDD | Clarify whether obsolete searches must be stopped or only their results suppressed; clarify timing, lifetime, recovery and sharing. |
| Semantic Grammar | Trigger + dependent computation + latest-only strategy + effect |
| RIL | Typed behavioral AST with rule, scenario, context, stimulus and consequence; Gherkin is its readable view |
| Evidence-based resolution | Explicit supersession and obsolete-result rejection justify latest-only subscription behavior; record supporting clauses. |
| RIM | Dynamic 1→1 topology; concurrency family; onlyLatest strategy; source, computation, effect and evidence references |
| Construction Grammar | Select compatible construction and preserve lifecycle semantics |
| Pipeline Plan | Typed search-term source → latest-only computation stage → display sink; record stage/decision references. |
| Construction Engine | Compose a switchMap workflow from the validated plan |
| Verification | On newer input, the earlier inner subscription ends and cannot forward subsequent values; relate test results to the scenario. |

### Business-readable scenario (rendered Reactive Gherkin)

```gherkin
Rule: A new search supersedes the previous search

  Scenario: Search criteria change during an active search
    Given a product search is in progress
    When the customer changes the search criteria
    Then a search using the new criteria starts
    And the previous search is no longer needed
    But results from the previous search are not accepted
```

For this slice, assume the business user explicitly confirms cancellation of the earlier subscription, rather than merely rejecting stale results. Aborting external work requires an adapter with the appropriate teardown.

Example trace (illustrative identifiers, not implemented APIs):

| Trace element | Identifier / decision |
| --- | --- |
| Rule | search.latest |
| Scenario and clauses | search.supersession / active, newCriteria, startNew, supersede, rejectOld |
| RIM decision | search.concurrency / onlyLatest |
| Plan stage | search.performLatest |
| Realization | switchMap with the typed search adapter |
| Verification obligation | search.noStaleEmission / earlier inner unsubscribed on new trigger; no subsequent obsolete emissions |

The same authored scenario can supply a virtual-time test of the observable result and subscription lifetime; passing it is evidence for that obligation, not proof of all possible event histories.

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

Use this slice early to validate RIL → evidence-based resolution → RIM → Construction Grammar → Pipeline Plan contracts. Add a complementary duplicate-checkout scenario to exercise ignore-while-busy, and an ambiguous order-processing requirement to verify that the Agent asks for clarification.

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
| [rxjs-behavioral-language](https://github.com/hansschenker/rxjs-behavioral-language) | Reactive BDD, Reactive Gherkin semantics, typed behavioral AST, evidence-based resolution, canonical vocabulary registry, Pipeline Plan, traceability | M01–M09 |

These are intended knowledge sources, not verified statements of implementation readiness or API compatibility.

## 9. Definition of Done

- [ ] Architectural responsibility and supported scope specified.
- [ ] Functional, class-free TypeScript implementation and explicit typed contracts.
- [ ] Unit, behavioral and applicable integration tests passing.
- [ ] Representative business scenarios and examples included; typed scenarios and rendered Gherkin agree where applicable.
- [ ] Semantic decisions reference evidence or explicitly accepted assumptions; unresolved required policies produce diagnostics.
- [ ] Canonical vocabulary and admissible realization references remain consistent where applicable.
- [ ] Pipeline Plan, realizations and verification obligations are traceable to business requirements where applicable.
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
| Vitest | Automated behavioral verification (M01 bootstrap may use Node's built-in test runner) |
| RxJS TestScheduler | Deterministic virtual-time verification |
| Gherkin parser | Standard syntax and AST for supported specification import |
| Cucumber | Scenario execution with reactive steps and TestScheduler integration |
| fast-check | Property-based and model-based verification |
| Vite | Interactive Agent Explorer |
| VitePress | Architecture and educational documentation |
| GitHub Actions | Continuous integration |
| GitHub Pages | Documentation and demonstrations |

These are planned implementation tools; rxjs-agent-plan remains documentation-only.

## 11. Next development session

1. Inspect the existing rxjs-agent implementation and relevant knowledge repositories.
2. Establish or adapt workspace and package boundaries without discarding existing work.
3. Review the initial M01 canonical registry and 13 Intention Sentence Templates, then specify the minimal typed RIL behavioral AST for Live Search; render the scenario as Gherkin.
4. Prototype evidence-based resolution, normalized RIM, a typed Pipeline Plan and a lazy construction; check latest-only behavior with virtual-time tests.
5. Exercise ambiguity preservation and a duplicate-checkout scenario; demonstrate rule-to-verification traceability.
6. Refine contracts and proceed through M01/M02 in small reviewed increments. Expand the supported strategies only after the minimal vertical slice is sound.

## 12. Guiding principle

We are moving from operator-centric programming to intention-centric programming, and from descriptive knowledge to constructive, machine-actionable knowledge.

**Discover → Interpret → Formalize → Justify → Represent → Plan → Realize → Verify → Execute.**

Every RxJS construction must be traceable to a business intention, justified by behavioral evidence and supported by verification within the stated scope.

**The LLM understands. TypeScript formalizes and constructs. RxJS executes. Verification establishes evidence against specified requirements.**

---

Project direction and concepts: Hans Schenker.  
Architecture, roadmap and documentation developed collaboratively with **ChatGPT (GPT-6.2, OpenAI)**.
