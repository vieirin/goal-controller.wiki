# Stress test: Tropos4AS

Tropos4AS (Morandini, Penserini, Perini; FBK Trento, 2008–2017) extends Tropos goal models so that an agent can run them. It adds goal types (achieve, maintain, perform), conditions that each type evaluates over a belief base, an environment of artifacts that those conditions read, inhibition and sequence links between goals, and a failure model. This stress test builds Tropos4AS as a dialect, and builds the goal lifecycle of AAMAS 2009 (*Operational Semantics of Goal Models in Adaptive Agents*) as an analysis engine that runs a model over a scenario and reports each goal's state step by step. The only reference run that exists is the hand-executed trace in AAMAS 2009 §5 and Fig. 3, so that trace is the oracle. No Tropos4AS tool or model file survives: TAOM4E's update site, its Tropos4AS plug-ins and the t2x Jadex generator are gone. The seeds are therefore transcribed from the papers' figures, and a TAOM4E `.tropos` (EMF XMI) importer is written against the one surviving base metamodel. Outcome: both seeds import, check and run; the engine reproduces Fig. 3's seven state changes of `RoomClean` exactly; the two derived scenarios match their hand-derived references exactly; and the TAOM4E twins, including a GODA-shaped twin run through the GODA engine, match. Every importer result is labelled "unverified against TAOM4E".

**Status.** Plan and decision log [#134](https://github.com/vieirin/goal-controller/issues/134) (open); engine, seeds, oracle and importer [#136](https://github.com/vieirin/goal-controller/issues/136) (closed 2026-10-15); assertion members, XMI reader and step series [#137](https://github.com/vieirin/goal-controller/issues/137) (PR, merged 2026-10-15, closes [#135](https://github.com/vieirin/goal-controller/issues/135)); property lines without ids [#138](https://github.com/vieirin/goal-controller/issues/138) (closed 2026-10-15); results [#139](https://github.com/vieirin/goal-controller/issues/139) (open). Merged pull requests, all on 2026-10-15: [#141](https://github.com/vieirin/goal-controller/pull/141) (property lines), [#137](https://github.com/vieirin/goal-controller/pull/137) (members, XMI reader, step series), [#140](https://github.com/vieirin/goal-controller/pull/140) (the engine), [#145](https://github.com/vieirin/goal-controller/pull/145) (the engine adopts [#137](https://github.com/vieirin/goal-controller/issues/137) and gains the importer), [#148](https://github.com/vieirin/goal-controller/pull/148) and [#149](https://github.com/vieirin/goal-controller/pull/149) (`.tropos` as a native file, and the seeds shipping theirs). Umbrella: [#28](https://github.com/vieirin/goal-controller/issues/28).

## Experiment

**Question.** Can the engine framework express a "runtime goal model": goal types with conditions evaluated while an agent runs, an environment the conditions read, a failure model with recovery, and a lifecycle executed over a scenario whose per-step result is shown on the model? And what does the framework have to grow to do it without putting engine names in the core packages?

**Oracle.** The decision log fixes three tiers ([#134](https://github.com/vieirin/goal-controller/issues/134) D1):

1. **AAMAS 2009 §5 and Fig. 3, exact (the gate).** The Cleaner Agent's `RoomClean = A(s, f)` with `s = room.clean` and `f = false`. Fig. 3 draws seven states, each with the rule that produced it: (1) adopted, `Suspended`; (2) `[activateE]` to `AD`; (3) `[deliberateE]` to `AU`, Γ = {DC, WC}; (4) DryCleaning succeeds, `[OR:subg-succeed]` to `AS`, Γ = {WC}; (5) `¬s`, `[retryC]` to `AU`; (6) WetCleaning fails but `room.clean` holds, `[cond-succeedE]` to `AS`; (7) `[drop-successE]`, with `success(RoomClean)` in the beliefs. The reference is transcribed from §5 and Fig. 3 in [`examples/tropos4as/cleaner-agent/reference/trace-paper.txt`](https://github.com/vieirin/goal-controller/blob/main/examples/tropos4as/cleaner-agent/reference/trace-paper.txt). It is authoritative because it is the authors' own execution of their own rules on their own example, and it is the only executed Tropos4AS run that survives.
2. **Derived scenarios, labelled "derived, not from the paper".** The Cleaner Agent's all-fail scenario and the patient monitoring "a day" scenario have references derived by hand from the AAMAS 2009 rules. Heating's `M(m, t, d)` hysteresis (§4.3.3), creation, inhibition, sequence, errors and failure behaviour b) are derived the same way and covered by unit tests. These check consistency with the rules as read, not agreement with the authors.
3. **The importer, informational.** There is no `.tropos` file written by TAOM4E, so the fixtures are hand-written against `TAOM4E-MM.ecore`. Each seed's twin must import to what the base metamodel carries of the seed. A GODA-shaped twin of `examples/goda/dm` must generate, through the GODA engine, the same files as `examples/goda/dm/dm2.txt`, byte for byte. This is as strong as the GODA engine's own oracle, but says nothing about real TAOM4E files.

There is no Jadex or t2x run to compare against.

**Corpus.** Two committed seeds, each a project with scenarios and references, transcribed element for element from a figure with its layout scaled from the figure:

| Seed | Source figure | Scenarios |
| --- | --- | --- |
| [`cleaner-agent/`](https://github.com/vieirin/goal-controller/blob/main/examples/tropos4as/cleaner-agent/README.md) | AAMAS 2009 Fig. 1, with §3.1 and §5 | `paper` (§5, the oracle), `all-fail` (derived) |
| [`patient-monitoring/`](https://github.com/vieirin/goal-controller/blob/main/examples/tropos4as/patient-monitoring/README.md) | iStar 2011, *Empirical Evaluation of Tropos4AS Modelling*, Fig. 1 (cut off at the page bottom) | `a-day` (ours, derived) |

**Papers.** Read: AAMAS 2009 ([PDF](https://www.ifaamas.org/Proceedings/aamas09/pdf/01_Full%20Papers/02_11_FP_0633.pdf)), the language and the lifecycle; and iStar 2011 *Empirical Evaluation of Tropos4AS Modelling* ([CEUR 766](https://ceur-ws.org/Vol-766/paper03.pdf)), whose Fig. 1 is the only readable figure of the failure model, conditions and artifacts. Not read: SEAMS 2008 (*Towards goal-oriented development of self-adaptive systems*) and REJ 2017 (*Engineering requirements for adaptive systems*), both paywalled, and Morandini's 2011 thesis, unreachable on 2026-10-15. The base Tropos metamodel was read from `TAOM4E-MM.ecore` in `markhibberd/tefkat`'s test data.

## Instruments

| Instrument | Where | What it does |
| --- | --- | --- |
| Harness | [`scripts/tropos4as-stress/run.cjs`](https://github.com/vieirin/goal-controller/blob/main/scripts/tropos4as-stress/run.cjs), [`README.md`](https://github.com/vieirin/goal-controller/blob/main/scripts/tropos4as-stress/README.md); root `package.json` script `stress:tropos4as` | Runs every seed through lib's built `out/`: import, checks, Notation read-back, analysis, trace per scenario, importer twin, native file; writes the results; `--strict` exits non-zero on a failure |
| Dialect | [`packages/lib/src/engines/tropos4as/definition.ts`](https://github.com/vieirin/goal-controller/blob/main/packages/lib/src/engines/tropos4as/definition.ts), `checks.ts`, `problems.ts` | iStar 2.0 kinds for Tropos's; `type`, the condition properties, `precondition`, `onFailure`; the `tropos4as` extension's kinds and links; no id prefixes |
| Lifecycle engine | [`packages/lib/src/engines/tropos4as/lifecycle/`](https://github.com/vieirin/goal-controller/blob/main/packages/lib/src/engines/tropos4as/lifecycle) | `architecture.ts`: the five states and every §4.2 rule as data with its premises; `instantiations.ts`: P, A(s, f) a) and b), M(m, d), M(m, t, d) as condition–action sets, quoted; `run.ts`: a scenario run; `trace.ts`: the trace text |
| Step series output | the `tropos4asLifecycle` analysis; `traceText` | One analysis case per scenario with `AnalysisCase.steps` in order ([#137](https://github.com/vieirin/goal-controller/issues/137)); the trace is `step \| goal \| rule \| state \| Γ`, one row per rule; `stateChanges` gives a goal's state-changing rows |
| TAOM4E importer | [`packages/lib/src/engines/tropos4as/taom4e/`](https://github.com/vieirin/goal-controller/blob/main/packages/lib/src/engines/tropos4as/taom4e) | `readTaom4e` on the shared XMI reader; `taom4eCarried` and `carriedDifference` for the twin comparison; GODA-shaped detection |
| Committed metamodel | [`taom4e/reference/TAOM4E-MM.ecore`](https://github.com/vieirin/goal-controller/blob/main/packages/lib/src/engines/tropos4as/taom4e/reference/README.md) | Copied unchanged from `markhibberd/tefkat` (commit `5e4a1b44`, 2008-05-11), SHA-256 `999b9e5e…727a`, 46,716 bytes; no licence file upstream; has no Tropos4AS concepts |
| Importer fixtures | `packages/lib/test/engines/tropos4as/taom4e/` | `cleaner-agent.tropos`, `patient-monitoring.tropos`, `dm-goda.tropos`, hand-written against the ecore |
| Native file | `nativeFiles.tropos`; `taom4e/write.ts`, `native.ts`; `examples/tropos4as/<seed>/<seed>.tropos` | `.tropos` read and written; what TAOM4E has no class for goes in an `<xmi:Extension extender="goal-controller">`; each seed ships the writer's output |
| Seed READMEs | the two links in the corpus table | A row per figure element mapping it to its piStar id, with what is ours and what the figure lacks |
| Unit tests | [`packages/lib/test/engines/tropos4as/`](https://github.com/vieirin/goal-controller/blob/main/packages/lib/test/engines/tropos4as) | Each §4.2 rule against its premises, the §4.3 instantiations, heating's hysteresis, the checks, the importer, the native round trips |
| Engine docs | [`packages/dialect/docs/tropos4as.md`](https://github.com/vieirin/goal-controller/blob/main/packages/dialect/docs/tropos4as.md); the `.tropos` section of [`importers.md`](https://github.com/vieirin/goal-controller/blob/main/packages/dialect/docs/importers.md) | What the dialect reads and from which figure, the rules as implemented, what fit, what grew, what is open |

## How to reproduce

From a fresh clone, with the Node and pnpm versions the root `package.json` declares:

```sh
git clone https://github.com/vieirin/goal-controller.git
cd goal-controller
pnpm install
pnpm stress:tropos4as --strict
```

`stress:tropos4as` runs `pnpm run build:lib` (which builds dialect, goal-language, goal-tree and lib) and then `node scripts/tropos4as-stress/run.cjs`; pnpm passes `--strict` on to the script. With lib already built, `node scripts/tropos4as-stress/run.cjs --strict` runs the harness alone. Nothing is fetched and nothing runs in Docker.

The unit tests run with lib's suite (`pnpm --filter @goal-controller/lib run test`), or alone, after building dialect, goal-language and goal-tree: `pnpm --filter @goal-controller/lib run test:only 'test/engines/tropos4as/**/*.test.ts'`.

**Where results land.** `.cache/tropos4as/results/` (not committed, recreated on every run): `SUMMARY.md` with a row per seed and scenario plus the GODA twin's row, `cleaner-agent.json`, `patient-monitoring.json` and `goda-twin.json`.

**What a pass looks like.** The console prints one line per seed, with `import:pass checks:pass notation:pass analysis:pass importer:pass native:pass` followed by each scenario's trace status (`all-fail:pass paper:pass` for the Cleaner Agent, `a-day:pass` for patient monitoring), then a line `taom4e/dm-goda importer:pass native:pass`. No `failing:` line is printed, and the exit code is 0. Warnings from the checks do not fail a seed.

## What was verified

| Check | Compares | How | Gate or informational |
| --- | --- | --- | --- |
| import | each seed's piStar file | read with its metamodel block, as the lifecycle reads it (`tropos4asAnalysisModel`, `readTropos4asModel`) | gate |
| checks | the model against the dialect's rules | `tropos4asProblems`: no error; warnings listed | gate |
| notation | the seed's Notation view document against the model | `notationEdits` gives no edit and `documentDiagnostics` nothing | gate |
| analysis | the lifecycle analysis over every scenario | `runAnalysis`: runs without error, one case per scenario | gate |
| trace, §5 scenario | `RoomClean`'s state-changing rows against Fig. 3's seven | `# compare: the state changes of RC` in the reference; row for row, exact | gate, the oracle |
| trace, derived scenarios | the full trace against a hand-derived reference | row for row, exact | gate, derived |
| importer twin | each seed's `.tropos` twin against the seed | `readTaom4e`, then `taom4eCarried` on both, `carriedDifference` empty | gate in the script; informational as evidence (unverified against TAOM4E) |
| GODA twin | `dm-goda.tropos` against `examples/goda/dm/dm2.txt` | read as GODA's, then the GODA engine's files compared byte for byte | gate in the script; informational as evidence |
| native | the seed written to `.tropos` and read back; the shipped `.tropos` | `read(write(m))` equals `m` except for `lossy`; the shipped file equals what the writer writes now | gate in the script; unverified against TAOM4E |
| unit tests | each §4.2 rule, the §4.3 instantiations, heating's hysteresis, creation, inhibition, sequence, errors, behaviour b) | lib's test suite | gate (root `pnpm test`) |
| framework gates | the core packages and the other engines | no engine names in the core (grep gate); `snapshot:language` byte-identical; `stress:goda`, `stress:grl --strict`, `stress:istardt` pass; UI `tsc --noEmit` | gate, recorded on [#139](https://github.com/vieirin/goal-controller/issues/139), not run by this harness |

## Results

Final table from [#139](https://github.com/vieirin/goal-controller/issues/139), from `pnpm stress:tropos4as --strict` on `436935de` (the head of PR [#145](https://github.com/vieirin/goal-controller/issues/145), merged as `3e2d0a8e` on 2026-10-15):

| Seed | Scenario | Imported | Checks | Analysis | Trace | Importer |
| --- | --- | --- | --- | --- | --- | --- |
| cleaner-agent (AAMAS 2009 Fig. 1) | paper (§5) | ✅ 10 elements, 11 links | ✅ | ✅ 2 cases (one per scenario, with steps) | ✅ exact: RC's 7 state changes = Fig. 3 | ✅ unverified twin: 10 elements, 11 links carried |
| cleaner-agent | all-fail (derived) | ✅ | ✅ | ✅ | ✅ exact, 11 rows; ends in `[reactivateE]` | ✅ |
| patient-monitoring (iStar 2011 Fig. 1) | a-day (ours, derived) | ✅ 16 elements, 22 links | ✅ 1 warning, faithful to the figure: `creation-c` on a subgoal (fn. 1) | ✅ 1 case, 3 steps | ✅ exact, 20 rows | ✅ unverified twin: 9 elements, 9 links carried |
| taom4e/dm-goda.tropos (GODA-shaped) | | | | | | ✅ GODA engine: 8 files equal `examples/goda/dm/dm2.txt`'s, byte for byte |

Gates on `436935de`, as recorded: the grep gate has no code hits (docs only); `snapshot:language` is byte-identical with main `8a2ce7c2` (538 files); `stress:goda` passes 8/8; `stress:grl --strict` and `stress:istardt` pass; root `pnpm test` is green; UI `tsc --noEmit` is clean; CI is green on [#145](https://github.com/vieirin/goal-controller/issues/145).

The harness on main also has a Notation column and a Native column, added after [#139](https://github.com/vieirin/goal-controller/issues/139)'s table (the native file came with [#148](https://github.com/vieirin/goal-controller/issues/148) and [#149](https://github.com/vieirin/goal-controller/issues/149)). [#139](https://github.com/vieirin/goal-controller/issues/139) records no numbers for them, so none are given here.

## Findings

**How the rules were read (D5).** Four readings of AAMAS 2009 §4 are fixed in the decision log and in the engine docs:

- **E versus C in the Γ = ∅ premises.** `[AND:subg-succeed]`, `[OR:subg-fail]` and `[cond-succeedE]` are printed with `∈ C`, but are read as `∈ E`, because §4.1 says a condition in E is evaluated when Γ is empty. §5's trace is identical under both readings; under the printed reading, the heating goal would sit in `AS` below its target and never heat to 22 °C.
- **Precedence.** First the premises (failure over success, and a true Fail or Succeed before adopting a subgoal); then a decomposition's rule before a condition rule; then, among condition rules, the definition order of their ⟨c, a⟩ pairs (§4.2.5). A rule that changes nothing does not fire.
- **Fig. 3 draws state changes only.** Between states (5) and (6), WetCleaning's failure fires `[OR:subg-achieve]`, a self-loop on `AU` that Fig. 3 does not draw. The engine's full trace lists it; the oracle compares only `RoomClean`'s state-changing rows.
- **When the world changes.** A scenario step's beliefs and outcomes are the B′ of the pending adoption (⟨B, adopt(G, γ)⟩ → B′). If the beliefs were applied before the adoption, step (6) would be `[cond-succeedC]` instead of the paper's `[cond-succeedE]`.

**D6 corrects the derived all-fail scenario.** The plan first expected the all-fail run to end `[OR:subg-fail]` → `AF` → `[drop-failureE]`. That is wrong for `A(s, f)` behaviour a), the §5 instance: with f = false, only ⟨¬s, Reactivate⟩ holds in `AF`, so the goal goes `[reactivateE]` → `AD` → `[deliberateE]` → `AU` and tries DryCleaning again. A goal property `onFailure: restart | drop` selects behaviour a) or b), defaulting to `restart`. The all-fail reference ends in `[reactivateE]`; behaviour b)'s `[drop-failureE]` is covered by unit tests.

**D7, the failure model at run time, is ours.** An error is a root goal whose `condition` is its creation condition; it is adopted when that condition holds and runs as a perform-goal whose subgoals are its recovery tasks (means-end). A failure is marked when a linked goal is dropped with `failed(g)` and is informational. A symptom has no lifecycle effect.

**D8 and D9, the seeds and their equivalence with the figures.** The seeds reproduce the figures element for element, with the figures' texts. The dialect therefore has no id prefixes; scenarios and traces name elements by piStar id (`RC`, `DC`, `WC`, as §5 abbreviates them). Conditions stay goal properties rather than nodes; iStar 2011's dashed lines from a condition note to an artifact become `tropos4as.ReadsLink`. The Cleaner Agent seed was reviewed as equivalent to AAMAS 2009 Fig. 1. Patient monitoring was reviewed as equivalent to iStar 2011 Fig. 1 as far as the cut allows, with two recorded differences:

1. The figure draws the link from "ERROR: medicine not taken autonomously" to "medicine not taken" dashed, while the other error links are solid; the model has an error link like the others.
2. The source of the «seq» link is below the cut. "eat meals" is a reading; one of its cut-off OR subgoals is equally possible.

**OR alternatives are tried most-contributing first (ours).** §3.1 says the agent pursues the subgoal that maximises contribution to `efficiency`, but the paper does not formalise it. `deliberate(g, B)` orders an OR goal's alternatives by what they and their means contribute to qualities (make 2, help 1, hurt −1, break −2), then by link order. The seed lists WetCleaning first, as drawn left to right; DryCleaning (sweep, help) is tried first because of this rule.

**Members of an artifact the figure does not draw (option 1).** With members, `room.clean` would need a `room` artifact, which AAMAS 2009 Fig. 1 does not draw. The decision log chose option 1: the Cleaner Agent keeps the variable `roomClean`, and its README notes that §5's belief predicate is `room.clean`. Adding a `room` artifact (option 2) would break the figure equivalence by one element; letting a member's reference be an undeclared name (option 3) would silence the validator for every dialect to serve one seed. Patient monitoring reads the sensors the figure draws: `mealSensor.meals`, `medicineSensor.taken`; `hour` stays a variable.

**What the framework had to grow.** Three agnostic capabilities, none naming an engine in the core:

| Capability | Issue | What it adds |
| --- | --- | --- |
| Assertion members | [#137](https://github.com/vieirin/goal-controller/issues/137) | `ref.member` in assertions and expressions, typed by the referenced kind's `attributes` pairList (`bool`, `int`/`number`, `a\|b`); validator messages, completion and hover; `assertionMembers` |
| One EMF XMI reader | [#137](https://github.com/vieirin/goal-controller/issues/137) | `readXmi` with id lists, path fragments and same-document `href`s; jUCM moved onto it with unchanged output; now in `@goal-controller/goal-language/formats` ([#143](https://github.com/vieirin/goal-controller/issues/143)) |
| A step series in analysis results | [#137](https://github.com/vieirin/goal-controller/issues/137) | `AnalysisCase.steps`; a step control in the workbench; value-first messages; `analysisText`; GRL's messages unchanged |
| Property lines without ids | [#138](https://github.com/vieirin/goal-controller/issues/138) (PR [#141](https://github.com/vieirin/goal-controller/issues/141)) | In an id-less document, a line starting with a declared key is a property line; a name starting with a key is quoted. The key alone decides: a value its type rejects is a diagnostic on that line, never a reclassification |

Two helpers that engines now share live in lib, not the core: element text and `name:value` lists (`engines/elementText.ts`), and an extension's `"metamodel"` block (`engines/metamodelBlock.ts`).

**Superseded decisions.** The plan's `heating/` and `tropos4as-own/` seeds were dropped in favour of figure-faithful seeds plus unit tests (D8). [#136](https://github.com/vieirin/goal-controller/issues/136)'s `ErrorLink` direction "failure → error" was reversed to error → failure, as iStar 2011 Fig. 1 draws it (D2). [#136](https://github.com/vieirin/goal-controller/issues/136) placed the importer under `packages/lib/src/importers/tropos/`; on main it lives in `engines/tropos4as/taom4e/`. The branch was first planned on top of [#137](https://github.com/vieirin/goal-controller/issues/137)'s branch; it was cut from main instead and adopted [#137](https://github.com/vieirin/goal-controller/issues/137) after the merge ([#145](https://github.com/vieirin/goal-controller/issues/145)).

**Corrections to [#28](https://github.com/vieirin/goal-controller/issues/28).** CRGMToPRISM has no Tropos XML importer: it is an Eclipse plug-in that walks TAOM4E's EMF model in memory and reads GODA's context condition from `FHardGoal.creationProperty`. The keyword-prefixed context-condition language (item 4) is GODA's need, not Tropos4AS's. Tropos4AS needs no properties on links (item 6): its failure model is kinds and plain links. Kinds with semantics (item 8) and analysis engines (item 12) fit as the framework already was.

**The `!` precedence change.** The same day, [#151](https://github.com/vieirin/goal-controller/issues/151) (PR [#154](https://github.com/vieirin/goal-controller/pull/154)) made `!` negate only the operand it precedes (`!a & b` is `(!a) & b`). It is recorded in main's history, not in the Tropos4AS issues. The Tropos4AS seeds' negations (`!ateAutonomously`, `!medicineTakenAutonomously`) negate a single name, so their meaning is the same under either reading.

**What remains open.**

- The importer and the native writer against a real TAOM4E file: none survives, and no tool can re-read what the writer writes.
- Proactive maintain-goals: AAMAS 2009 formalises reactive ones only.
- Softgoal-driven choice among OR alternatives: the paper cites TAAS 2007 and leaves it out; the contribution order above is ours.
- Symptoms' semantics and preconditions: drawn and stored, not run (no AAMAS 2009 rule reads `precondition`).
- t2x's Jadex output: no reference artefact exists.
- The Tropos4AS metamodel attributes TAOM4E's plug-ins wrote: in REJ 2017's figures only.
- SEAMS 2008, REJ 2017 and the 2011 thesis are unread; the failure model's kinds stand as D2 lists them until they are read.

## Related

- [GODA-MDP](Stress-Test-GODA-MDP)
- [SA-BSN](Stress-Test-SA-BSN)
- [GRL](Stress-Test-GRL)
- [iStar-DT](Stress-Test-iStar-DT)
- [Contextual goal models](Stress-Test-CGM)
- [Stress tests](Stress-Tests)
- [Verification](Verification)
