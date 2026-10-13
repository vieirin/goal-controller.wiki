# Engines

An engine turns the typed goal tree into an artefact. The dialect engines (Edge, EdgeV2, MutRoSe, GODA) are declared as data (a *definition*: elements, notation operators, properties, checks, project resources) plus a mapper and a template; the workbench reads the definition to build the palette, the inspector and the Notation view, and the generator reads the tree. SLEEC predates the definitions: it is a mapper and a template only, with no notation and no language service.

| Engine | Mode id | Generates | Model checked by |
|---|---|---|---|
| **EdgeV2** | `edgev2` | PRISM `dtmc` (`.prism`): the EDGE reference encoding, one module per task, cost and utility rewards | PRISM, Storm |
| **Edge** | `edge` | PRISM `dtmc` (`.prism`): the legacy Edge v1 encoding | PRISM, Storm |
| **SLEEC** | `sleec` | SLEEC rules (`.sleec`) from the tasks' conditions | SLEEC-TK |
| **MutRoSe** | `mutrose` | the runtime annotation (`.rannot`) MutRoSe's decomposer reads, after checking the model as it does | MutRoSe decomposer |
| **GODA** | `goda` | GODA-MDP: PRISM MDP (`.nm`), four PCTL files, `eval_formula.sh`, parametric reliability and cost formulas | PRISM, Storm |

Two more modes exist without an engine: `pistar` (free iStar 2.0 modelling) and `pistarext` (the piStar-ext / iStar4RationalAgents dialect, stereotypes and tags, no generation).

## Edge family (Edge and EdgeV2)

Shared definition (`edgeFamily`): goals `G`, tasks `T`, resources `R` (declared inline, e.g. `R1: Battery {int 0..100 = 80}`).

**Properties.** Goal: `type` (achieve, the default, or maintain), `maintain`, `assertion`, `maxRetries`, `dependsOn` (a list of goals), `variables`, `utility`, `cost`, `root`. Task: `type`, `assertion`, `maxRetries`, `utility`, `cost`. Resource: `type` (bool or int), `initialValue`, `lowerBound`, `upperBound`.

**Project resources.** `variables.json`: a value for each context variable (true/false) and achievability variable (a probability). `props/*.pctl` or `.props`: PCTL properties.

**Operators**

| Construct | Edge | EdgeV2 |
|---|---|---|
| sequence | `;` | `;` |
| any order | | `+` |
| interleaved | `#` | `#` |
| alternative | `\|` | `\|` |
| choice | `[+]` (standalone) | `?` |
| degradation with retries | `->`, `@n` | `->`, `@n` |

Default construct when the bracket is absent: `interleaved` for AND, `alternative` for OR.

**Options.** Both: clean mode (no comments), decision variables, reduce single-child goals. EdgeV2 adds `discretisation` and `taskLayout` (`taskModules`, the reference layout, or `changeManager`). Edge adds `achievabilitySpace` and a validator on the generated PRISM.

**Checks.** The model's `assertion`, `dependsOn`, `maintain`, `maxRetries`, `variables` on goals; `maxRetries` on tasks; `initialValue`, `lowerBound`, `type`, `upperBound` on resources. Notation checks: `notAChild`, `relationMismatch` (the notation disagrees with the diagram's refinement), `missingFromNotation`, `notInDiagram`. The library also has an Edge definition pool that reads `variables.json` and type-checks assertion comparisons against each variable's type (an ordering comparator on a boolean is an error); it is tested but not yet registered in the workbench.

## SLEEC

No notation. Goal keys: `Type`, `Source`, `Class`, `NormPrinciple`, `Proxy`, `AddedValue`, `Condition`, `Event`, `ContextEvent`. Task keys: `PreCond`, `TriggeringEvent`, `PostCond`, `TemporalConstraint` (all four required), `Obstacle`. Quality keys: `NormPrinciple`, `Proxy`.

Output: definitions, fluents (optional), rules and purposes. Options: `generateFluents`, reduce. The reference file `reference/sleec-bsn.sleec` is in the repo.

## MutRoSe

Goals `G`, abstract tasks `AT`, one actor. Operators: `;` sequential, `#` parallel (the default), `FALLBACK(a,b)`.

**Properties.** Goal: `GoalType` (Perform, the default; Achieve; Query; required), `Description`, `Controls`, `Monitors`, `AchieveCondition` (Achieve only), `QueriedProperty` (Query only), `CreationCondition`, `Group`, `Divisible`. Task: `Description`, `Location`, `Params`, `RobotNumber`. Property values are MutRoSe's own language (OCL-like `select`/`forAll`, variable declarations), parsed by a Langium grammar modelled on lsp-mutrose's OCL grammar.

**Project resources.** `knowledge/world_db.xml` (the world's classes, attributes and instances), `hddl/domain.hddl` (the HDDL domain, read by a Langium grammar for HDDL), `configuration/configuration.json` (type and variable mappings between the three).

**Cross-file checks** (through the [Definition Pool](Definition-Pool)): `unknown-hddl-task`, `unbound-param`, `hddl-var-not-param`, `unknown-mapping-task`, `unknown-mapping-variable`, `unknown-mapping-type`, `unknown-mapping-class` (errors); `unused-hddl-task`, `no-instances` (warnings). The 17 models of MutRoSe-Docs pass the model checks and print; across the cross-file checks they report exactly one real gap (an attribute the world's class doesn't have), and one has a bracket id that isn't a child.

Output: the `-v` runtime annotation, e.g. `(G2;NC(G4;NC(FALLBACK(NC(AT1;AT2),AT3))))`. The decomposition itself is not run.

## GODA

Goals `G`, tasks `T`, resources `R` (read and left out). Operator: `DM(a, b, …)` (decision making, two or more operands). AND and OR refinements come from the diagram.

Notation options that upstream's models need: cost brackets on leaves (`[W = 0.1]`), spaces ignored inside brackets (`[T1.1 2]` is `T1.12`), digits allowed in names, ids scoped by their ancestor goal (BSN's two `T1.2`), id-less elements unlisted.

**Properties.** Goal: `selected`, `creationProperty`. Task: `creationProperty` (`assertion condition …` or `assertion trigger …`), the one place decimals and `!=` on booleans are enabled. Variables are declared by their first use. The library's GODA pool infers each variable's type across its uses and reports one used both as a boolean and as a number; like Edge's, it is tested but not yet registered in the workbench.

Option: `variant` (`cc808b6` or `5305bc1`, the upstream generator commits).

Output: `<Actor>.nm`, `ReachabilityMax.pctl` (`Pmax=? [ F "success" ]`), `ReachabilityMin.pctl`, `CostMax.pctl`, `CostMin.pctl`, `eval_formula.sh`, and the reliability and cost formulas. Seven upstream example projects reproduce upstream's files byte for byte (see [Verification](Verification)).

## Conformity

A model is valid *for an engine* when it passes the engine's definition: allowed element kinds, properties and values, notation operators, and checks. The workbench runs this when opening a file in a mode and when converting between modes; the engine id is stored in a harmless custom property of the file, so piStar still opens it.

## Adding an engine

The step-by-step guide, with the three engine patterns (properties-only like SLEEC, notation like EdgeV2, dialect like piStar-ext), is `packages/dialect/docs/adding-an-engine.md` in the repo. A worked example with code: [Tutorial: a toy engine](Tutorial-A-Toy-Engine).
