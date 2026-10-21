# Stress test: iStar-DT

iStar-DT (Liaskos et al.; called iStar-RL in ER 2024, iStar-DT in DKE 2026) extends iStar 2.0 with effects that have probabilities, domain predicates and variables, condition boxes, precedence links and qualities given by numeric formulas, one of which is the reward. Its upstream translator, `dtx2dtg` ([cmg-york/istardt](https://github.com/cmg-york/istardt)), turns an iStarDT-X file (`.istardt`, `.istardtx`) into a DT-Golog Prolog program that DT-Golog's `bp/6` solves and dtg2sim's `GMEnv` runs as a reinforcement-learning environment. This stress test added an iStarDT-X importer, an iStar-DT dialect and a DT-Golog writer to goal-controller (`packages/lib/src/engines/istardt/`), and checked the writer against upstream's nine golden pairs. All nine are byte-exact after the four header comment lines. DT-Golog in Docker gives the same expected utility, probability and policy for our program as for the golden one on eight of them; on the ninth, DT-Golog fails on the golden file in the same way. A later change made iStarDT-X a native file with its own writer, and dtx2dtg's XSD and Schematron validator accepts every file that writer produces.

**Status:** plan and decision log [#117](https://github.com/vieirin/goal-controller/issues/117) (open); engine, importer, seeds and oracle [#119](https://github.com/vieirin/goal-controller/issues/119) (closed 2026-10-15); results [#131](https://github.com/vieirin/goal-controller/issues/131) (open). Merged PRs: [#130](https://github.com/vieirin/goal-controller/issues/130) (`vn/istardt-engine`, the engine, 2026-10-15), [#133](https://github.com/vieirin/goal-controller/issues/133) (properties on extension kinds, 2026-10-15) and [#155](https://github.com/vieirin/goal-controller/issues/155) (`vn/native-istardt`, iStarDT-X as a native file, 2026-10-15). Umbrella: [#28](https://github.com/vieirin/goal-controller/issues/28).

## Experiment

**Question.** Can goal-controller's dialect and engine framework hold a decision-theoretic goal language with no diagram in its source file, and can it write that language's solver input exactly as the reference translator does? The language needs probabilistic effects, Boolean and numeric formulas with `previous(x)`, ordered actor-level sets and a root goal and a root quality. The second part, writing the same output, is how the first is tested.

**Oracle.** There are three references, each authoritative for a different reason:

| Reference | Pinned at | Why it is authoritative |
| --- | --- | --- |
| dtx2dtg's golden pairs, `src/test/resources/dtx2dtg/*.istardtx` ↔ `*-Auth.pl` | cmg-york/istardt `649c9be` | Upstream's own end-to-end test (`End2EndTest.java`) compares the translator's output with these files line by line, so they are what the translator is meant to produce. |
| DT-Golog itself (`bp/6`) | SWI-Prolog 9.2.9, dtg2sim `ed424ff` | It is the solver the programs are written for. The same utility, probability and policy for our program and the golden one show that the two programs mean the same thing, not only that they look the same. |
| dtx2dtg's validator (`dtx2dtg -v`: the XSD, then the Schematron) | cmg-york/istardt `649c9be` | It is upstream's own definition of a well-formed iStarDT-X file, so it judges what our native-file writer produces. |

dtg2sim's `*_Trials.py` optimal expected rewards are also shown, but only for information: they were computed on hand-written RLGen models, not on the generated fixtures.

**Corpus.**

| Seed | Kind | What it covers |
| --- | --- | --- |
| `1.Order`, `2.1.Build_1R_Discrete`, `2.2.Build_3R_Discrete`, `2.3.Build_3R_Discrete_2`, `2.4.Build_1R_Mixed`, `2.5.Build_5R_Mixed`, `3.1.Heating_1R_Mixed`, `3.2.Heating_10R_Mixed`, `4.1.OrganizeTravel` | fetched golden pairs | dtx2dtg's nine fixtures, in its own numbering |
| `istardt-order` | committed ([examples/istardt/istardt-order](https://github.com/vieirin/goal-controller/tree/main/examples/istardt/istardt-order)) | the `1.Order` fixture (LGPL-2.1), ER 2024's running example |
| `istardt-heating` | committed ([examples/istardt/istardt-heating](https://github.com/vieirin/goal-controller/tree/main/examples/istardt/istardt-heating)) | the `3.2.Heating_10R_Mixed` fixture: a condition box with `previous`, continuous exports, ten runs |
| `istardt-own` | committed ([examples/istardt/istardt-own](https://github.com/vieirin/goal-controller/tree/main/examples/istardt/istardt-own)) | our "Garden" model of what no fixture has: `npr`, an inline `pre`, `turnsFalse`, `set`, a variable, a comparison, a division, a negation |

The seven example models under `src/main/resources/xml/` (Order, Order-3RunDiscrete, Order-5RunContinuous, Build, Build-5RunContinuous, Heating, OrganizeTravel) are fetched for reference but have no golden output, so they are not seeds. The committed Order and Heating seeds use the fixtures rather than these examples, because the examples are earlier versions.

**Byte for byte.** Every golden `*-Auth.pl` starts with a four-line comment header whose `Model: Spec` and `Date Translated: TEST` come from upstream's test harness, not from the model. Our writer puts the model's name in that header. The comparison therefore drops the first four lines of both files and requires everything after them to be identical, character for character (`HEADER_LINES = 4` in `seed.cjs`). The first differing line is reported on failure.

## Instruments

| Part | File | What it does |
| --- | --- | --- |
| Entry point | [scripts/istardt-stress/run.cjs](https://github.com/vieirin/goal-controller/blob/main/scripts/istardt-stress/run.cjs) | fetches, runs every seed's checks, runs the Docker oracles with `--oracle`, writes the results |
| Fetch and cache | [fetch.cjs](https://github.com/vieirin/goal-controller/blob/main/scripts/istardt-stress/fetch.cjs) | downloads single raw files at pinned commits into `.cache/istardt/<commit>/`; skips cached files (`--force` re-downloads); uses `GITHUB_TOKEN` if set |
| Seeds | [projects.cjs](https://github.com/vieirin/goal-controller/blob/main/scripts/istardt-stress/projects.cjs) | the three committed projects and the nine fetched pairs; `--write` regenerates the committed sources, golden files and models, `--utilities` the `reference/utility.txt` files |
| Checks | [seed.cjs](https://github.com/vieirin/goal-controller/blob/main/scripts/istardt-stress/seed.cjs) | import, model, native, checks, DT-Golog comparison and oracle verdict for one seed |
| DT-Golog oracle | [oracle.cjs](https://github.com/vieirin/goal-controller/blob/main/scripts/istardt-stress/oracle.cjs), [docker/dtgolog/](https://github.com/vieirin/goal-controller/tree/main/docker/dtgolog) | runs ours and the golden program with each program's own `dtgRun` in Docker |
| Validator oracle | [validator.cjs](https://github.com/vieirin/goal-controller/blob/main/scripts/istardt-stress/validator.cjs), [docker/dtx2dtg/](https://github.com/vieirin/goal-controller/tree/main/docker/dtx2dtg) | runs `dtx2dtg -v` on each iStarDT-X file our writer produced |
| Report | [report.cjs](https://github.com/vieirin/goal-controller/blob/main/scripts/istardt-stress/report.cjs) | writes `SUMMARY.md` |
| Native column | [scripts/native-column.cjs](https://github.com/vieirin/goal-controller/blob/main/scripts/native-column.cjs) | the round-trip check shared by the stress scripts ([#143](https://github.com/vieirin/goal-controller/issues/143)) |

**Importer.** `importIstardt(text, { modelName })` in [packages/lib/src/importers/istardt/](https://github.com/vieirin/goal-controller/tree/main/packages/lib/src/importers/istardt) reads iStarDT-X with lib's XML reader and returns `{ model, dialectRecord, diagnostics }`, like the jUCM importer. The file has no positions, so the shared import layout (`importers/layout.ts`, [#118](https://github.com/vieirin/goal-controller/issues/118)/[#123](https://github.com/vieirin/goal-controller/issues/123)) places every element.

**Dialect.** [definition.ts](https://github.com/vieirin/goal-controller/blob/main/packages/lib/src/engines/istardt/definition.ts) declares an `istardt` extension: the kinds `Effect`, `EffectGroup`, `Condition`, `Predicate` and `Variable`, the link kinds (effect, effect group, turns-true/false, precedence, negative precedence, utility, reads, reads-previous), their properties, the options `continuous` and `infeasibleActionPenalty`, and whole-model checks in `istardtProblems` (one root goal and one root quality, probabilities summing to 1 within 1e-9, formulas naming elements of allowed kinds, a continuous export's range, and others). The dialect is documented in [packages/dialect/docs/istardt.md](https://github.com/vieirin/goal-controller/blob/main/packages/dialect/docs/istardt.md).

**Writer.** `istardtTemplate` / `istardtOutput` in [engines/istardt/template/](https://github.com/vieirin/goal-controller/tree/main/packages/lib/src/engines/istardt/template) ports `com2dtg.translate` section by section: header, options, cross-run and exported sets, initializations, action lists, `nondetActions`, `prob`, `proc` (`#` for OR, one procedure per order of an AND's children), `dtgRun`, successor-state axioms, `poss`, `_Sat`/`_Att`, condition boxes, `goalAchieved`, one clause per quality, `rewardInst`. It reads the model through goal-tree's `KindModel` IR ([#125](https://github.com/vieirin/goal-controller/issues/125)/[#128](https://github.com/vieirin/goal-controller/issues/128)).

**Pinned upstream.** cmg-york/istardt (dtx2dtg v0.2.0) at `649c9be2a0a45ee42d2056d9fed68016ac4f3689`: the nine pairs, the seven examples, the BNF, the XSD, the translator's and xmlparser's Java sources and the licence. cmg-york/mx2dtx at `97b8a18e93c95bcc0330e5ee158d2f8c861129ed`: eight `.drawio` diagrams (all fixtures but OrganizeTravel), fetched as pending fixtures for a future draw.io importer. dtg2sim at `ed424ff` (in the DT-Golog image) and nina2dv/xml-validation at `60b6060` (in the validator image). Both cmg-york repositories are LGPL-2.1. They are fetched, not committed, except the two fixtures the seeds copy with attribution.

**DT-Golog image** (`docker/dtgolog/`). SWI-Prolog 9.2.9 with Soutchanski's `DT-Golog.pl` (1999), downloaded from the author's page at build time and patched as RLGen's README says. The image also holds dtg2sim's `DT-Golog-Iface.pl` and `DT-Golog-Ext.pl`, and goal-controller's `shim.pl`. `DT-Golog.pl`'s licence forbids redistribution, so it is never committed and the image is never pushed.

**Validator image** (`docker/dtx2dtg/`). Maven with Temurin 17. It builds nina2dv/xml-validation from source (it is published only to GitHub Packages, which needs a token) and then cmg-york/istardt at the pinned commit. `validate.sh` runs `dtx2dtg -v -f` on each file and writes `VALID`, or `INVALID` followed by what dtx2dtg said.

**When the Docker parts run.** Only with `--oracle`. Without it, the oracle check is reported as skipped and the validator is not run. CI ([.github/workflows/stress.yaml](https://github.com/vieirin/goal-controller/blob/main/.github/workflows/stress.yaml)) runs `run.cjs --strict` without `--oracle` for iStar-DT.

**Native file round trip.** iStarDT-X is the dialect's native file (`nativeFiles.istardtx`, [#143](https://github.com/vieirin/goal-controller/issues/143), [#144](https://github.com/vieirin/goal-controller/issues/144) item 2, PR [#155](https://github.com/vieirin/goal-controller/issues/155)), written by `writeIstardtx` in [istardtx.ts](https://github.com/vieirin/goal-controller/blob/main/packages/lib/src/engines/istardt/istardtx.ts). The Native column writes each imported model and reads it back; the result must equal the model except for positions. The native files a project ships (`Order.istardtx`, `Heating.istardtx`) must be exactly what the writer writes now.

## How to reproduce

Prerequisites: Node.js ≥ 20 (CI uses 22) and pnpm 8.15.0. Network access is needed the first time, to fetch the upstream files into `.cache/istardt/`. Docker is needed only for `--oracle`, and building its images also needs network access (the author's page for `DT-Golog.pl`, GitHub for the rest).

```sh
git clone https://github.com/vieirin/goal-controller.git
cd goal-controller
pnpm install --frozen-lockfile

# default: builds dialect, goal-language, goal-tree and lib, then runs every check but the oracles
pnpm stress:istardt

# with the oracles: DT-Golog on ours and the golden programs, dtx2dtg's validator on our iStarDT-X (Docker)
node scripts/istardt-stress/run.cjs --oracle

# as CI runs it: non-zero exit if a committed seed fails
node scripts/istardt-stress/run.cjs --strict
```

The two `node` commands use lib's built `out/`, so run `pnpm stress:istardt` (or `pnpm run build:lib`) first. The flags can be combined (`--oracle --strict` is how [#131](https://github.com/vieirin/goal-controller/issues/131) was produced).

**Where results land.** `.cache/istardt/results/` holds `SUMMARY.md` and one JSON file per seed. With `--oracle`, the DT-Golog inputs and outputs are in `.cache/istardt/oracle/{specs,out}/` and the validator's in `.cache/istardt/validator/{written,results}/`. `.cache/` is gitignored.

**What a pass looks like.** The console prints one line per seed with each check's status; without `--oracle` the oracle check is reported as skipped. In `SUMMARY.md`, the nine fetched pairs show ✅ with a line count in the DT-Golog column. `istardt-own` shows ⏭️ there, because it has no golden file. With `--oracle`, every row except `4.1.OrganizeTravel` shows ✅ with `U` and `P` in the oracle column, and the Native column ends in `dtx2dtg: VALID`. The exit code is non-zero only with `--strict` when a committed seed fails. A fetched seed's failures are reported but never fatal.

## What was verified

| Check | Compares | How | Gate or informational |
| --- | --- | --- | --- |
| import | the iStarDT-X file and the importer | `importIstardt` returns a model and no `error` diagnostic | gate |
| model | a committed project's `*.txt` and the import | exact text of the indented piStar JSON | gate (committed seeds) |
| native | the model, and the model written to iStarDT-X and read back | `modelRoundTrip`, equal except for positions; shipped native files byte-identical to the writer's output | gate |
| native: validator | our written iStarDT-X and dtx2dtg's XSD + Schematron | `dtx2dtg -v` in Docker; an `INVALID` fails the native check | gate, with `--oracle` only |
| checks | the model and the dialect's rules | `istardtProblems` finds no `error` (warnings and infos counted) | gate |
| dtgolog | our `.pl` and dtx2dtg's `*-Auth.pl` | byte for byte after the four header lines | gate |
| oracle | DT-Golog on ours and on the golden program (or `reference/utility.txt`) | same expected utility, probability of success and policy | gate, with `--oracle` only; ⏭️ when DT-Golog fails on the golden file the same way |
| trials | our utility and dtg2sim's `*_Trials.py` | numeric equality, shown as "same" or "differs" | informational |
| core stays agnostic | `packages/dialect`, `goal-language`, `goal-tree`, lib's pool and the layout | `grep -ri 'istardt\|istar-dt\|golog\|drawio\|mxgraph'` finds no code | gate of [#117](https://github.com/vieirin/goal-controller/issues/117) |

lib's unit tests ([packages/lib/test/engines/istardt/](https://github.com/vieirin/goal-controller/tree/main/packages/lib/test/engines/istardt): importer, definition, writer, native, mapper characterization) also compare the committed Order and Heating outputs with their golden files.

## Results

The run reported on [#131](https://github.com/vieirin/goal-controller/issues/131): `node scripts/istardt-stress/run.cjs --oracle --strict` on `vn/istardt-engine` (PR [#130](https://github.com/vieirin/goal-controller/issues/130)), cmg-york/istardt at `649c9be`, DT-Golog in `docker/dtgolog/` (SWI-Prolog 9.2.9, dtg2sim `ed424ff`), 2026-10-15. The Native column did not exist yet. Committed seeds are in **bold**.

| Seed | Imported | Checks | DT-Golog (byte-exact after the header) | Oracle: utility and policy | dtg2sim trials (informational) |
| --- | --- | --- | --- | --- | --- |
| **istardt-order** | ✅ | ✅ | ✅ 242 lines | ✅ U = 0.9235, P = 1 | ℹ️ 0.9235, same |
| **istardt-heating** | ✅ | ✅ (1 warning) | ✅ 243 lines | ✅ U = −4.8475, P = 1 | |
| **istardt-own** | ✅ | ✅ (1 info) | ⏭️ no golden file | ✅ U = −0.5384, P = 0.6 | |
| 1.Order | ✅ | ✅ | ✅ 242 lines | ✅ U = 0.9235, P = 1 | ℹ️ 0.9235, same |
| 2.1.Build_1R_Discrete | ✅ | ✅ | ✅ 299 lines | ✅ U = 2.167, P = 0.85 | ℹ️ 0.476, differs |
| 2.2.Build_3R_Discrete | ✅ | ✅ | ✅ 299 lines | ✅ U = 2.167, P = 0.85 | |
| 2.3.Build_3R_Discrete_2 | ✅ | ✅ | ✅ 299 lines | ✅ U = 2.167, P = 0.85 | |
| 2.4.Build_1R_Mixed | ✅ | ✅ | ✅ 299 lines | ✅ U = −9.518, P = 0.85 | ℹ️ 0.476, differs |
| 2.5.Build_5R_Mixed | ✅ | ✅ | ✅ 299 lines | ✅ U = −0.833, P = 0.85 | |
| 3.1.Heating_1R_Mixed | ✅ | ✅ (1 warning) | ✅ 243 lines | ✅ U = −4.8475, P = 1 | |
| 3.2.Heating_10R_Mixed | ✅ | ✅ (1 warning) | ✅ 243 lines | ✅ U = −4.8475, P = 1 | |
| 4.1.OrganizeTravel | ✅ | ✅ | ✅ 352 lines | ⏭️ DT-Golog overflows the stack on the golden file too | |

The committed seeds' model check passed (✅ for all three). The 2.4 and 2.5 utilities are printed in full on [#131](https://github.com/vieirin/goal-controller/issues/131) as `-9.517999999999999` and `-0.8330000000000002`.

**Summary.** 9/9 fixtures are byte-exact. DT-Golog agrees on 8/9, and the ninth is the upstream model's own failure. The Heating warning is the exported condition `hvacOn`, which DT-Golog's sets cannot hold. The `istardt-own` info is an `npr` between OR siblings, which the checks report as already implied.

**State on main after [#131](https://github.com/vieirin/goal-controller/issues/131).**

| Item | Result | Source |
| --- | --- | --- |
| Native round trip, three committed sources, three seed models and nine fixtures | ✅ `read(write(m))` equals `m` except for what iStarDT-X cannot carry; `write(read(f))` equals `f` canonically for all twelve files | `istardt.md`, `native.test.ts` |
| dtx2dtg's validator on our iStarDT-X, every seed and all nine fixtures | ✅ VALID | `istardt.md` (no dated run table) |
| `istardt-own`'s committed reference | ℹ️ U = −1.3736, P = 0.6 | `examples/istardt/istardt-own/reference/utility.txt` |
| `istardt-order` and `istardt-heating` committed references | ✅ U = 0.9235 and −4.8475, P = 1.0, unchanged | `reference/utility.txt` |

The `istardt-own` model was extended after [#131](https://github.com/vieirin/goal-controller/issues/131) (its README now lists 12 effects, reads links and a three-goal AND root), and its committed reference changed from −0.5384 to −1.3736. The oracle compares against the committed file, so the [#131](https://github.com/vieirin/goal-controller/issues/131) number is no longer the one checked.

## Findings

**Translator behaviours reproduced.** These come from reading `com2dtg.java` and the xmlparser at `649c9be`. The writer does all of them, and they explain why byte-exactness was not trivial:

- Numbers are Java `float`s printed with `Float.toString`: `23` becomes `23.0` and `-10` becomes `-10.0`.
- `add`, `multiply`, `and` and `or` are left-nested binary operations, with every operand parenthesised.
- Jackson groups an operator's children by tag name, in the order each tag first appears: `<add><qualID/><multiply/><qualID/>` is read as `qualID, qualID, multiply`. The importer writes trees in that order.
- A goal's child goals come before its child tasks.
- `gt` and `lt` are both written with `<`, and a comparison with a constant fails.
- `previous(x)` is `x_fl(s0)` in a condition and `x(R_x,s0)` (or `val(R_x_fl,x_fl(s0))`) in a quality. A quality that reads its own previous value does not add its initial value.
- A condition (or quality) in the exported set is dropped from both sets.
- `dtgRun` hard-codes `bp(root,10,…)`, and `getObsType(continuous)` is written whatever the `continuous` option says.
- A `pre` reaches the effects of every descendant of the element that holds it. A task's own `pre` is ignored, and `npr`, `turnsFalse` and `set` are TODOs in `com2dtg`.

**Mapping decisions (final state, from the decision log on [#117](https://github.com/vieirin/goal-controller/issues/117) and `istardt.md`).**

| Decision | Final state |
| --- | --- |
| D1 ids and names | Elements are numbered by kind in file order. The name is the file's `description` (or its file name if that is empty), and `identifier` keeps the file name where it is not the camelCase of the name. DT-Golog names are `identifier ?? camelCase(name)`. piStar ids are the file's names (`orderMaterial`). |
| D2 `pre`/`npr` | A formula naming one goal, task or condition becomes a `PrecedenceLink` (or `NegativePrecedenceLink`) from it. Any other formula becomes an importer-named condition `<holder>Pre` / `<holder>Npr`, with an info. |
| D3 utility | A quality that is a weighted sum of qualities, or of predicates each turned true by exactly one effect, is drawn as `UtilityLink`s (mx2dtx's `contributionLink`) with no `formula`. Order's three qualities and Heating's Overall Quality are drawn this way. Every other quality keeps its formula. Effect groups are `EffectGroup` hubs with an `EffectGroupLink` carrying each probability, and `TurnsTrueLink`/`TurnsFalseLink` connect effects to predicates. |
| D4 sets | The cross-run, exported and initialized sets are ordered actor properties, because the fixtures need the file's order. Export bounds are `exportMin`/`exportMax` on the element. |
| D5 order | The writer follows the model's order: ids by number, effects and children by link order. |
| D6 formulas | A quality's formula is an `expression` with `previous/1`, and a condition's is an `assertion` with `previous/1`, written fully parenthesised because `!` takes everything after it. Formulas name DT-Golog identifiers. A negative constant stays a constant. |
| D7 framework gaps | Properties of extension kinds were first kept as custom properties. [#132](https://github.com/vieirin/goal-controller/issues/132)/[#133](https://github.com/vieirin/goal-controller/issues/133) later let the extension's kinds declare properties. |

D3 was revised during the work. The first decision drew no utility links and kept every quality as a formula. After the maintainer compared the result with mx2dtx's `1.Order.drawio`, which draws the weighted sums as 12 contribution links, D3 was changed to the utility-link form above (PR [#130](https://github.com/vieirin/goal-controller/issues/130), `c936d18d`). The writer stayed byte-exact. The same change replaced "one effect group per task, no group element" and the `turnsTrue`/`turnsFalse` properties with hub and link kinds. Later work also added `ReadsLink` and `ReadsPreviousLink` for what each formula reads, as the paper's figures draw them.

**What the framework had to grow, or worked around.**

- Assertion call operands ([#126](https://github.com/vieirin/goal-controller/issues/126)): `previous(x)` as a Boolean operand of a condition, which Heating's `hvacOn` needs.
- The `expression` value type with dialect-declared functions ([#120](https://github.com/vieirin/goal-controller/issues/120)/[#122](https://github.com/vieirin/goal-controller/issues/122)), the import layout and typed engine options ([#118](https://github.com/vieirin/goal-controller/issues/118)/[#123](https://github.com/vieirin/goal-controller/issues/123)), and links and actor data in the IR ([#125](https://github.com/vieirin/goal-controller/issues/125)/[#128](https://github.com/vieirin/goal-controller/issues/128)).
- Properties on an extension's kinds were a gap when [#131](https://github.com/vieirin/goal-controller/issues/131) was written. Effects, conditions, predicates and variables then kept their properties in `customProperties`, and the engine checked them. [#132](https://github.com/vieirin/goal-controller/issues/132)/[#133](https://github.com/vieirin/goal-controller/issues/133) grew this; those kinds now declare properties and have Notation lines (`E1:`, `C1:`, `P1:`, `V1:`).
- A quality is iStar's kind and takes only the catalog's prefixes, so `Q1` is still part of its text with no Notation line. [#133](https://github.com/vieirin/goal-controller/issues/133)'s check context also omitted iStar kinds the dialect gives properties to without listing them, so `link Q1 {weight = 0.5}` reported "No element Q1". That is fixed in `contextFromView`.
- `assertion` and `refList` cannot resolve an extension's kinds, so formulas keep DT-Golog identifiers (the maintainer's choice) and `istardtProblems` resolves them.
- The core packages gained no engine names.

**Defects found.**

- Upstream: `4.1.OrganizeTravel` does not terminate under a bare `bp`. Its cross-run qualities have no initialization (`init([])`), so `avoidMoneyLoss(_, s0)` calls itself. dtg2sim's environment asserts initial values first.
- Upstream: no published file defines `getInitValue/2`, `initiallyTrue/1` or `val/2`, which the generated programs call, nor the ECLiPSe `printf/2,3` and `date/1` that `bp/6` uses. `shim.pl` supplies them.
- Upstream: `gt` is written as `<`, and the `continuous` option is ignored in `getObsType` (see above).
- goal-controller: a piStar id equal to the text's id (`G1`) was read by the workbench as "no id". This was fixed by using the file's names as piStar ids.
- goal-controller: invalid `previous()` in conditions was accepted. [#130](https://github.com/vieirin/goal-controller/issues/130) now rejects it.

**Open or unverified.** These are written as ER 2024 §3.2 and the BNF describe them, and checked only by DT-Golog running `istardt-own`:

- `npr`, a task's or effect's own `pre`, and `turnsFalse`;
- `set` and variables;
- comparisons in a condition;
- division, and `negate` of anything other than a constant (`-(x)`, which dtx2dtg cannot translate);
- `continuous = false`;
- an effect inside a quality's formula.

Also still open:

- a `.drawio` importer (the mx2dtx fixtures are fetched);
- `terminal` is read but not written;
- the DKE 2026 additions beyond the BNF at `649c9be`;
- running dtg2sim's `GMEnv` (the image has no Python);
- a goal-controller-native RL environment, which belongs to P12;
- the DT-Golog oracle and the validator do not run in CI.

## Related

- [GODA-MDP](Stress-Test-GODA-MDP)
- [SA-BSN](Stress-Test-SA-BSN)
- [GRL](Stress-Test-GRL)
- [Tropos4AS](Stress-Test-Tropos4AS)
- [Contextual goal models](Stress-Test-CGM)
- [Stress tests](Stress-Tests)
- [Verification](Verification)
