# Stress test: GRL / jUCMNav

GRL, the Goal-oriented Requirement Language, is the goal half of URN (ITU-T Z.151), and [jUCMNav](https://github.com/JUCMNAV/jUCMNavPlus) is its editor. This stress test was the first one taken from the field. It added four things to goal-controller: an importer for jUCMNav's `.jucm` files, a GRL dialect, and jUCMNav's quantitative and qualitative strategy evaluations. The evaluations are goal-controller's first *analysis* engine, whose output is a value on every element and actor rather than a generated file. The reference is jUCMNav itself: jUCMNavPlus, built at a pinned commit and run in Docker, evaluates the same `.jucm` files. Over the seeds that have strategies, lib's values and labels equal jUCMNav's on every row: 145 element and actor values per run, three runs per strategy, so 435 comparisons in all. All 54 seeds import without a failing check. Along the way the framework grew properties on links, properties on actors and analysis engines, and lib's XML reader was fixed to keep namespace prefixes.

**Status:** done. Plan and decision log [#105](https://github.com/vieirin/goal-controller/issues/105) (created 2026-10-14); framework work [#107](https://github.com/vieirin/goal-controller/issues/107) (closed 2026-10-15), merged as [PR #110](https://github.com/vieirin/goal-controller/pull/110) on 2026-10-14; GRL engine [#106](https://github.com/vieirin/goal-controller/issues/106) (closed 2026-10-15), merged as [PR #112](https://github.com/vieirin/goal-controller/pull/112) on 2026-10-14; results [#111](https://github.com/vieirin/goal-controller/issues/111). The native `.jucm` writer and its round trip came later ([#144](https://github.com/vieirin/goal-controller/issues/144), [PR #146](https://github.com/vieirin/goal-controller/pull/146), merged 2026-10-15).

## Experiment

**Question.** Can the dialect framework take in a field notation with its own file format, link-level and actor-level attributes, and an analysis whose result lives on the model? And can goal-controller reproduce that notation's reference evaluation exactly? [#28](https://github.com/vieirin/goal-controller/issues/28) predicted that GRL would force four capabilities at once: properties on links (item 6), properties on actors (item 7), engine-read element kinds (item 8) and analysis engines (item 12). It would also need the first importer (item 15).

**Oracle.** A `.jucm` strategy stores only its *initial* evaluations. jUCMNav computes the propagated values every time and never saves them, so no file holds the expected numbers. The reference is therefore jUCMNav's own code (decision D1 in the decision log). The [`docker/jucmnav/`](https://github.com/vieirin/goal-controller/blob/main/docker/jucmnav/README.md) image builds JUCMNAV/jUCMNavPlus at commit `ffe86d60`, the maintained continuation of jUCMNav. It then runs one added JUnit test, [`OracleTest.java`](https://github.com/vieirin/goal-controller/blob/main/docker/jucmnav/OracleTest.java), which calls `BatchEvaluationUtil.calculateAllEvaluations`. That is the same entry point jUCMNav uses to evaluate every element and actor under every strategy. The oracle is authoritative because it is the tool's own code at a fixed commit with fixed preferences, rather than a reading of the algorithm. The decision log's fallback was a hand-computed, informational reference, but it was not needed, because the Docker oracle ran.

**Corpus.** There are 54 seeds:

| Seed | Source | Licence | How it is held |
| --- | --- | --- | --- |
| `grl-smart-home` | `SmartHome2.jucm`, gmussbacher/seg.jUCMNav `modelExamples/` at `aaaabe83` (2014): 17 `grl:Feature` and 3 goals, 1 strategy | EPL-1.0 | committed with attribution under [`examples/grl/grl-smart-home/`](https://github.com/vieirin/goal-controller/blob/main/examples/grl/grl-smart-home/README.md) |
| `grl-own` | the repository's own "Home heating" model, written to cover every construct the dialect reads: two actors, an indicator with a decimal KPI, a belief, Make/Help/SomePositive/Unknown/Hurt/Break contributions, an Xor, a dependency through a dependum, and two strategies, one including the other | the repository's | committed under [`examples/grl/grl-own/`](https://github.com/vieirin/goal-controller/blob/main/examples/grl/grl-own/README.md) |
| GoalCat (4 models) | dcalegar/GoalCat `data/goals/{rtfm_goal_model, rtfm_mini_goal_model, sepsis_goal_model, bpic2019_goal_model}.jucm` at `636e4828` | none stated | fetched at test time |
| TURNtoURN (48 files) | JUCMNAV/TURNtoURN `Expected Outputs/` at `4fac7d36`: one tiny `.jucm` per construct, each with its `-autolayout` twin | none stated | fetched at test time |

GoalCat and TURNtoURN state no licence, so their files are fetched as single raw files at pinned commits into a gitignored cache, not committed (decision D7, following [#34](https://github.com/vieirin/goal-controller/issues/34)'s D1). TURNtoURN's files have no strategies, so they serve as the import conformance set only.

**Algorithms.** jUCMNav has eight evaluation algorithms. Two are ported to [`packages/lib/src/engines/grl/evaluation/`](https://github.com/vieirin/goal-controller/blob/main/packages/lib/src/engines/grl/evaluation/index.ts), keeping Java's integer arithmetic:

- **Quantitative** (`QuantitativeGRLStrategyAlgorithm`). AND takes the minimum of the children, and OR and XOR the maximum. Contributions add `weight × source / 100` as Java ints, and the sum saturates at 100 and at the bottom of the range (−100, or 0 under the 0..100 range). A value within `tolerance` of either end is held short of it unless a Make/Break contribution reaches that end. A dependency caps an element at the minimum of its dependees. An actor is the importance-weighted mean of its elements.
- **Qualitative** (`QualitativeGRLStrategyAlgorithm`). jUCMNav's label tables are transcribed: each contribution type maps a source's label, combined contributions are counted by sign and strength (two full ones of opposite sign give a Conflict), a decomposition takes the best or worst label, a dependency the lower one, and an actor weights its elements' labels by importance.

Each strategy is evaluated three ways: quantitative at tolerance 0, quantitative at tolerance 10 (jUCMNav's default), and qualitative.

## Instruments

| Part | Where | What it does |
| --- | --- | --- |
| Harness | [`scripts/grl-stress/`](https://github.com/vieirin/goal-controller/blob/main/scripts/grl-stress/README.md), root `stress:grl` | `run.cjs` drives the steps; `fetch.cjs` downloads the upstream seeds; `references.cjs` lists the committed seeds and runs the oracle; `seed.cjs` runs the checks on one seed; `compare.cjs` reads the oracle's CSV and compares exactly; `native.cjs` runs the native round trip; `report.cjs` writes `SUMMARY.md` |
| Importer | [`packages/lib/src/importers/jucm/`](https://github.com/vieirin/goal-controller/blob/main/packages/lib/src/importers/jucm/index.ts), documented in [`importers.md`](https://github.com/vieirin/goal-controller/blob/main/packages/dialect/docs/importers.md) | `importJucm(text) → { model, dialectRecord, diagnostics }`. It reads EMF XMI 2.0 with the shared XMI reader and types every element's attributes with zod schemas whose defaults are the metamodel's. It keeps the file's ids so the oracle's rows join, reads only the link side of element–link pairs, and skips the Use Case Maps, feature diagrams and metadata with an `info` diagnostic |
| Dialect | [`packages/lib/src/engines/grl/definition.ts`](https://github.com/vieirin/goal-controller/blob/main/packages/lib/src/engines/grl/definition.ts), [`extension.ts`](https://github.com/vieirin/goal-controller/blob/main/packages/lib/src/engines/grl/extension.ts), [`checks.ts`](https://github.com/vieirin/goal-controller/blob/main/packages/lib/src/engines/grl/checks.ts) | iStar's four kinds plus the `grl` extension (`grl.Indicator`, `grl.Belief`, `grl.BeliefLink`). Contribution links carry `contribution` (seven labels), `quantitativeContribution` (−100..100) and `correlation`; actors carry `importance` and `importanceQuantitative`. Strategies are a `strategies/` project resource (JSON, one file per group). Two checks: a weight out of range, and a contribution to a belief |
| Analysis engine | [`packages/lib/src/engines/grl/evaluation/`](https://github.com/vieirin/goal-controller/blob/main/packages/lib/src/engines/grl/evaluation/index.ts), on [`engines/analysis.ts`](https://github.com/vieirin/goal-controller/blob/main/packages/lib/src/engines/analysis.ts) | `grlQuantitative` and `grlQualitative`: one case per strategy, with a value and a label per element and actor, drawn on the canvas through the workbench's Analyse control |
| Oracle image | [`docker/jucmnav/`](https://github.com/vieirin/goal-controller/blob/main/docker/jucmnav/Dockerfile) | Maven with Temurin 21, jUCMNavPlus `ffe86d60` built with Tycho, and `OracleTest` run alone under `xvfb-run`. `run.sh <seeds> <out>` writes one CSV per seed: `algorithm,tolerance,strategy,strategyName,kind,id,value,label`. A seed it cannot load produces a single `ERROR,<message>` line |
| Fetch and cache | `fetch.cjs` | Single raw files at pinned commits into `.cache/grl/<commit>/`, with no clones (GoalCat's repository is 1.7 GB). TURNtoURN's file list comes from the GitHub tree API once and is then cached. `--force` downloads again |
| Native writer | [`packages/lib/src/engines/grl/jucm.ts`](https://github.com/vieirin/goal-controller/blob/main/packages/lib/src/engines/grl/jucm.ts) ([#144](https://github.com/vieirin/goal-controller/issues/144)) | `writeJucm` writes the model and its strategies back as a `.jucm` file. The harness checks `read(write(read(f)))` against `read(f)` and checks that rewriting gives stable bytes. With `--oracle`, jUCMNav also evaluates the written files |

**What the oracle adapts so it can load real files.** All three adaptations are in `OracleTest.load`, and none changes what is evaluated (decision D9):

1. In SmartHome2, jUCMNav's 2014 `grl:Feature` / `grl:FeatureModel` become jUCMNavPlus's `fm:Feature` / `fm:FeatureDiagram`, and the 2014 element type `Feature` becomes `Task`. No algorithm reads the element type.
2. GoalCat's links refer to ids on `LinkRef`s, which jUCMNavPlus's `LinkRef` cannot resolve. These `refs` are removed; they are drawings only.
3. GoalCat names a link's ends on the link only. The elements' `linksSrc`/`linksDest`, which jUCMNav uses to resolve links, are written from the links.

Attributes that jUCMNavPlus does not know are recorded rather than raised as errors (`OPTION_RECORD_UNKNOWN_FEATURE`).

## How to reproduce

From a fresh clone, with Node and pnpm:

```sh
git clone https://github.com/vieirin/goal-controller.git
cd goal-controller
pnpm install

# Without the oracle: builds dialect, goal-language, goal-tree and lib, then runs the harness.
pnpm stress:grl

# With the oracle (Docker): jUCMNav evaluates the fetched seeds and the written native files.
pnpm stress:grl --oracle --strict
```

Parts can also be run on their own:

```sh
node scripts/grl-stress/fetch.cjs                     # fetch the upstream seeds (--force to download again)
docker/jucmnav/run.sh <seeds directory> <out directory> # jUCMNav on every .jucm in a directory
pnpm --filter @goal-controller/lib run test:only 'test/engines/grl/**/*.test.ts'  # hand-computed unit cases
```

- **Network.** The first run needs GitHub access: the tree API for TURNtoURN's file list, and raw file downloads. `GITHUB_TOKEN` is used if it is set. Later runs use the cache. The oracle's first `docker build` downloads the Maven image, the jUCMNavPlus tarball and an Eclipse through Tycho. This takes a few minutes, and the image is cached after that. Nothing of jUCMNav is installed on the host.
- **Without `--oracle`.** The committed seeds are compared against their committed `reference/evaluations.csv`. The fetched seeds' evaluations show ⏭️ "no reference (run --oracle)" unless an earlier `--oracle` run left their CSVs in the cache. The native oracle column shows ⏭️ "not evaluated (run --oracle)".
- **Where results land.** `.cache/grl/results/SUMMARY.md` has one row per seed and strategy, with columns Imported, Conformance, Checks, Native, Quantitative (tolerance 0), Quantitative (tolerance 10) and Qualitative, plus the first differences. The same folder has one JSON file per seed. Oracle CSVs go to `.cache/grl/reference/`, written files to `.cache/grl/native/`, and jUCMNav's evaluations of the written files to `.cache/grl/native-reference/`.
- **What a pass looks like.** The command exits 0. With `--strict`, it exits 1 only when a committed seed fails, and 2 on a crash. The console prints no "committed seeds failing" line, and every evaluation cell in `SUMMARY.md` is a pass. Failures of a fetched seed are reported but never fatal.

## What was verified

| Check | Compares | How | Gate or informational |
| --- | --- | --- | --- |
| Import | `importJucm` on each seed | a model is returned and there is no `error` diagnostic | gate for committed seeds under `--strict`; reported for fetched ones |
| Conformance | the file's `intElements` + belief nodes and its `links` + BeliefLinks, against the imported nodes, orphans, dependums and links | counts, distinct by id | as Import |
| Checks | every contribution link's properties | `grlCheckRegistry`, with `readLink` giving the ends' kinds | as Import |
| Quantitative, tolerance 0 and 10 | lib's value and label per element and actor, against jUCMNav's CSV | exact integer and exact label, every reference row | gate for committed seeds (a missing or unloadable reference is fatal); reported for fetched ones |
| Qualitative | lib's label algebra against jUCMNav's | exact, every row | as above |
| Strategies imported | the strategies the reference evaluates, against those the import produced | set inclusion | failure if a referenced strategy is lost |
| Native round trip | `read(write(read(f)))` against `read(f)`, and the strategies read back | deep equality except the format's lossy paths; rewriting gives identical bytes | as Import |
| Native oracle | jUCMNav on the written file, against jUCMNav on the seed | every row equal (`--oracle` only) | as Import |
| Unit tests | hand-computed cases from the Java source: saturation, tolerance, dependency cap, 0..100 range | lib's mocha suite (`test/engines/grl/`) | gate in `pnpm test` |
| PR gates in the decision log | no engine names in the core packages (grep), every other engine's snapshot byte-identical, `stress:goda` 8/8, root `pnpm test` green, UI `tsc --noEmit` | checked when PRs [#110](https://github.com/vieirin/goal-controller/issues/110) and [#112](https://github.com/vieirin/goal-controller/issues/112) were opened | recorded once; not rerun by the harness |

## Results

The results in [#111](https://github.com/vieirin/goal-controller/issues/111) come from `pnpm stress:grl --oracle --strict` at commit `711959b0` on `vn/grl-jucm` (now an ancestor of `main`). The references come from jUCMNavPlus `ffe86d60`. A cell like "20/20" counts jUCMNav rows (elements and actors) that lib matched.

| Seed | Strategy | Imported | Checks | Quant. tol 0 | Quant. tol 10 | Qualitative |
| --- | --- | --- | --- | --- | --- | --- |
| grl-smart-home (committed) | EvaluationStrategy6 | ✅ 20 elements, 25 links (9 in no diagram, placed in a grid) | ✅ 17 contributions | ✅ 20/20 | ✅ 20/20 | ✅ 20/20 |
| grl-own (committed) | Heat pump | ✅ 11 elements, 15 links | ✅ 8 contributions | ✅ 12/12 | ✅ 12/12 | ✅ 12/12 |
| grl-own | Gas boiler (includes Heat pump; decimal KPI) | ✅ | ✅ | ✅ 12/12 | ✅ 12/12 | ✅ 12/12 |
| GoalCat `rtfm_goal_model` | Conversion baseline, v1.2 | ✅ 26 elements, 37 links | ✅ 19 | ✅ 27/27 | ✅ 27/27 | ✅ 27/27 |
| GoalCat `rtfm_mini_goal_model` | Conversion baseline, v1.2 | ✅ 26 / 37 | ✅ 19 | ✅ 27/27 | ✅ 27/27 | ✅ 27/27 |
| GoalCat `sepsis_goal_model` | Reused from Ghasemi (2021), v1.1 | ✅ 25 / 27 | ✅ 8 | ✅ 26/26 | ✅ 26/26 | ✅ 26/26 |
| GoalCat `bpic2019_goal_model` | Conversion baseline | ✅ 20 / 30 | ✅ 14 | ✅ 21/21 | ✅ 21/21 | ✅ 21/21 |
| TURNtoURN, 48 files | — | ✅ all; counts equal the file's | ✅ | ⏭️ no strategies | ⏭️ | ⏭️ |

| Total | Value |
| --- | --- |
| Seeds | 54 (2 committed, 4 GoalCat, 48 TURNtoURN), 0 failing checks |
| Element and actor values per run | 145 |
| Comparisons (145 × 3 runs) | 435, all equal ✅ |
| Native round trip and native oracle, 2026-10-15 ([`grl.md`](https://github.com/vieirin/goal-controller/blob/main/packages/dialect/docs/grl.md#native-file-144)) | all 54 seeds pass both; 435/435 rows ✅ |

The `grl-own` model reaches Make/Break saturation at both ends. It also exercises the tolerance band (Comfort is 100 at tolerance 0 and 90 at tolerance 10), a dependency cap ("Keep the home warm" is held at its dependum's 60), an Xor, a contribution with no weight (EMF's default 25), a correlation, an included strategy, a decimal KPI and two actors' weighted means.

## Findings

**Defects found and fixed.**
- **lib's XML reader dropped tag prefixes.** `@xml-tools/ast` splits `urn:URNspec` into a namespace and a name, and the reader kept only the name. Every `.jucm` was therefore rejected as `</urn:URNspec> closes <URNspec>`. The reader now keeps a prefixed name as written, still without namespace resolution, and MutRoSe's world files read the same. On `main` the reader lives in `packages/goal-language/src/formats/`.
- **The workbench could not load an imported GRL model.** It applied a model's own `"metamodel"` block only in a modelling dialect's mode, so indicators and beliefs were unknown. An engine whose models declare their own kinds is now listed with its extension (`ENGINE_FILE_KINDS`). Edge still rejects such models.

**Capabilities the framework grew** ([#107](https://github.com/vieirin/goal-controller/issues/107) unless noted):
- **Link properties.** A dialect can declare `links` keyed by link kind. Values are stored in the link's `customProperties`, edited in inspector rows and read by checks with `readLink`, which reports both ends' kinds, including extension kinds such as `grl.Belief`. The written form is a property line under the source, `link G1 {k = v}`, which required no grammar change (D2). GRL keeps iStar's contribution value as the link's label and its seven types as a property beside it, so no second contribution link kind was needed.
- **Actor properties.** `actors` with a `kinds` filter, edited in the inspector and read with `readActor`.
- **Analysis engines.** `Analysis`, `analysisModel`, `defineAnalyses` and `runAnalysis`, with `run(AnalysisModel, resource files)` (D5). The workbench gained an Analyse control and a case picker. Values are drawn as istar-ts `info` diagnostics, so no istar-ts evaluation layer was needed (D4). Results are not saved in the model file.

**Mapping decisions a reader needs.**
- **Xor becomes OR plus `decompositionType`** (D6). Xor decompositions are written as OR refinements, and the parent keeps `decompositionType: Xor`. Both ported algorithms treat Xor exactly as Or, so evaluation is unaffected; only the canvas loses the distinction. A separate `grl.XorRefinementLink` was rejected because every AND/OR reader would have had to learn it.
- **Dependencies go through a dependum** (D8). An element between a depender and a dependee, outside every actor, becomes piStar's dependum. A direct GRL dependency becomes a direct `istar.DependencyLink` with an importer warning. The evaluation reads both alike.
- **A Feature is read as its type.** SmartHome2's `grl:Feature` elements (type `Feature`) are read as tasks with an info diagnostic. Feature-model semantics live only in `FeatureModelStrategyAlgorithm`, which is not ported.
- **No Ecore runtime** (decision on crossecore/ecore-typescript). The importer is a zod-typed reader over lib's XML/XMI reader, so it can run in the browser and in the language server. crossecore was rejected because it is a dormant prototype, its open issues break on every `.jucm`'s XML declaration, and it would require generated classes for the whole URN metamodel. jUCMNav's `.ecore` files are committed under `engines/grl/schema/` as a reference for the native writer, not as a runtime.
- **Strategies are a project resource**, one JSON file per strategies group ([`strategies.ts`](https://github.com/vieirin/goal-controller/blob/main/packages/lib/src/engines/grl/strategies.ts)). An indicator's KPI value set, included strategies, and the group's `range` and `tolerance` live there.

**Superseded decisions, now findings.** The decision log's D3 (no actor line) and the logged gap "no written form for link properties in a dialect without ids" were both closed later. `main` writes `actor "Home owner" {importance = High} {importanceQuantitative = 80}` ([#109](https://github.com/vieirin/goal-controller/issues/109)) and `link "Low running cost" {contribution = Make} {quantitativeContribution = 100}`, which names the target by its quoted text. [#106](https://github.com/vieirin/goal-controller/issues/106) scoped the round trip back to `.jucm` out, and so did the [#28](https://github.com/vieirin/goal-controller/issues/28) corrections; [#144](https://github.com/vieirin/goal-controller/issues/144) later added it. An indicator's importance became declarable in [#132](https://github.com/vieirin/goal-controller/issues/132).

**Framework gaps logged, not built.**
- **Element properties on iStar kinds in a dialect without ids.** GRL's `importance`, `importanceQuantitative` and `decompositionType` are read from the model but not declared, so the inspector cannot edit them. The proposal is an inspector-only property (`line: false`).
- **No check sees both the model and a resource.** A strategy that evaluates an unknown element is reported in its analysis case's name instead.
- **iStar 2.0's link rules are stricter than GRL's.** GRL allows contributions to any element, links across actors and dependencies without a dependum, and a dialect cannot relax iStar's rules. The workbench reports these as link issues on imported models. [#28](https://github.com/vieirin/goal-controller/issues/28) had not predicted this.

**Open or unverified.**
- **Z.151 (`.z151`) has no importer.** jUCMNavPlus's `expected/actor.z151` is the pending fixture.
- **Six algorithms are not ported:** mixed, formula-based, conditional, constraint solver (`Hao2011Algorithm`), feature model and timed GRL.
- **Parts of the two ported algorithms are not ported either:** contribution contexts, KPI qualitative mappings, the `ST_Legal` stereotype (the importer warns) and aggregate contributions. No seed uses them.
- **Two GRL constructs have no equivalent here.** Xor is drawn as Or, and no check enforces "at most one child satisfied". Actors inside actors, which jUCMNav weighs, have no piStar equivalent.
- **The Analyse control has no recorded browser check.** PR [#110](https://github.com/vieirin/goal-controller/issues/110) noted that it had not been exercised in a browser, and no later source records one. The decision log left an istar-ts evaluation layer as a follow-up in case `info` badges prove illegible for GRL; jUCMNav colours elements by value.

## Related

- [GODA-MDP](Stress-Test-GODA-MDP)
- [SA-BSN](Stress-Test-SA-BSN)
- [iStar-DT](Stress-Test-iStar-DT)
- [Tropos4AS](Stress-Test-Tropos4AS)
- [Contextual goal models](Stress-Test-CGM)
- [Stress tests](Stress-Tests)
- [Verification](Verification)
