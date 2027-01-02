##### Clafer Skills Version 0.7.1, Unreleased

* For Clafer 0.7.1.

* The solver is called by its project name, [Choco-solver](https://choco-solver.org/), instead of "Choco".
* `clafer-modeling`: explicit grouping of boolean equivalences and the conditional meaning of constraints nested under optional clafers ([gsdlab/clafer-java#187](https://github.com/gsdlab/clafer-java/issues/187), [gsdlab/clafer-java#188](https://github.com/gsdlab/clafer-java/issues/188)).
* Links point to the Java tools' renamed repository, [gsdlab/clafer-java](https://github.com/gsdlab/clafer-java) (formerly gsdlab/chocosolver).

##### Clafer Skills Version 0.7.0, Dec 31, 2026

* For Clafer 0.7.0.
* `clafer-modeling`: proving the assertions of temporal models for traces of any length with k-induction on Z3 (`clafersg --backend z3 -v --z3-k-induction`, gsdlab/chocosolver#179): what each result means, integer ranges for liveness, vacuous results, proofs for a model without an established trace (gsdlab/chocosolver#213) and time limits.
* `clafer-modeling`: `clafersg -v --exit-code`, whose exit code tells whether the assertions hold (gsdlab/chocosolver#211).
* `clafer-modeling`: a value rule that also works on Z3, which rejects quantifiers over `integer`: capture the value with `let`.

##### Clafer Skills Version 0.6.1, Dec 22, 2026

* For Clafer 0.6.1.
* `clafer-modeling`: Java-first compilation, direct `.cfr` solving, core/provenance inspection and assertion checks. Keep legacy JavaScript export and static Alloy solving explicit; compare backend results against the language semantics without reproducing known legacy bugs.
* `clafer-modeling`: the Z3 backend of `clafersg` (`--backend z3`): static and temporal models, `real`, `double`, unbounded integers, Pareto optimization of traces (`--z3-temporal-objectives`), its REPL and unsat cores, and when `--backend auto` chooses it. Decimals on Choco and Z3; assertions with `clafersg -v`.
* `clafer-modeling`: `let` binds the value of its expression (gsdlab/clafer#132), so it can capture a value for a later state; the bound expression must be defined.

##### Clafer Skills Version 0.6.0, Nov 29, 2026

* For Clafer 0.6.0.
* `clafer-modeling`: the clocks of the initial value, `:= each` and `:= together`, which do not depend on the multiplicity, and the clock that a top-level abstract clafer with a multiplicity needs.
* `clafer-modeling`: `clafersg`, the new name of `chocosolver` (deprecated, no longer installed), which solves temporal models with Alloy, with claferIG's REPL and `check`.

##### Clafer Skills Version 0.5.8, Nov 15, 2026

* For Clafer 0.5.8.
* `clafer-modeling`: the initializers `=` and `:=` (the initial value), and their inheritance: a subclafer can only strengthen an inherited initializer. A super can be a path to a nested abstract clafer, e.g., `h : Person.Head`.
* `clafer-modeling`: the explicit form first (`clafer -m clafer`), with a table of the syntactic sugar it stands for: the default group cardinalities and multiplicities, paths, `dref`, initializers and transitions. Reading the explicit form explains most defaults, e.g., which `speed` a name resolves to.
* `clafer-modeling`: encapsulation of abstractions, as in object-oriented design: state and invariants inside, a small interface of attributes and references, dependencies as references instead of global names, identity (`final`) apart from mutable state, and specialization by strengthening; the counter as an example.
* `clafer-modeling`: practical consequences of the temporal semantics: where a constraint lives decides how long it lasts; an instance has a value only while it exists, so a value rule keeps its clafer alive; every new instance is initialized again; the value of `:=` keeps the parent's temporal context; rules for values need a quantifier with parentheses, and `let` cannot capture a value; behaviours share the loop of a trace; `final` is shallow. Also the clock of an inherited initializer, set reference keys per clafer, and the temporal keywords that cannot be names.

##### Clafer Skills Version 0.5.7, Nov 8, 2026

* The first release: the skill `clafer-modeling`, for Clafer 0.5.7, and a Claude Code plugin marketplace with the plugin `clafer`.
