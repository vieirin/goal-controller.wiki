# Stress test: GODA-MDP

This stress test asked the GODA engine ([`packages/lib/src/engines/goda/`](https://github.com/vieirin/goal-controller/blob/main/packages/lib/src/engines/goda/)) to reproduce the outputs of the generator in [lesunb/pistarGODA-MDP](https://github.com/lesunb/pistarGODA-MDP) (Solano et al., SEAMS 2019) for the seven example models that upstream ships with its own reference outputs. GODA-MDP was the first dialect on the stress-test list. It comes from the lab, it is EDGE's ancestor, and its examples come with an oracle. The test also forced the framework to grow several capabilities: variadic calls, cost brackets, goal-scoped ids, several outputs per engine, and a per-model generator version. **Outcome: all seven models reproduce upstream's eight output files byte for byte, the formulas also agree numerically at 101 points, and the other engines did not change.**

**Status.** Finished. Issues: [#32](https://github.com/vieirin/goal-controller/issues/32) (dialect and engine base), [#34](https://github.com/vieirin/goal-controller/issues/34) (decision log), [#35](https://github.com/vieirin/goal-controller/issues/35) (harness), [#36](https://github.com/vieirin/goal-controller/issues/36) DM, [#37](https://github.com/vieirin/goal-controller/issues/37) Incompleteness, [#38](https://github.com/vieirin/goal-controller/issues/38) TAS, [#39](https://github.com/vieirin/goal-controller/issues/39) Fragmented, [#40](https://github.com/vieirin/goal-controller/issues/40) BSN, [#42](https://github.com/vieirin/goal-controller/issues/42) (results), plus [#33](https://github.com/vieirin/goal-controller/issues/33) (several outputs per engine). Merged PRs, bottom of the stack first: [#41](https://github.com/vieirin/goal-controller/pull/41), [#44](https://github.com/vieirin/goal-controller/pull/44), [#43](https://github.com/vieirin/goal-controller/pull/43), [#45](https://github.com/vieirin/goal-controller/pull/45), [#46](https://github.com/vieirin/goal-controller/pull/46), [#47](https://github.com/vieirin/goal-controller/pull/47), [#48](https://github.com/vieirin/goal-controller/pull/48), [#49](https://github.com/vieirin/goal-controller/pull/49), and [#53](https://github.com/vieirin/goal-controller/pull/53) (the examples). Dates: 2026-10-10 (all issues opened, the stack merged to main as `e8891cd5`…`be544cdf`) to 2026-10-13 ([#42](https://github.com/vieirin/goal-controller/issues/42) closed).

## Experiment

**Question.** Can the framework read pistarGODA-MDP's models as a dialect, with one shared goal language and a descriptive dialect definition, and can an engine written in TypeScript produce exactly what upstream's Java generator produced? The outputs are a PRISM MDP (`.nm`), four PCTL files (`ReachabilityMax/Min.pctl`, `CostMax/Min.pctl`), the parametric reliability and cost formulas (`reliability.out`, `cost.out`) and `eval_formula.sh`. The test must also leave every other engine's output unchanged.

**Oracle.** Each upstream example folder holds a piStar model and an `output/` folder that upstream's generator wrote. These files are the authors' own artefacts from the paper's tool, so matching them shows that we follow the tool's actual behaviour, not our reading of the paper. The notation is defined by three ANTLR grammars in upstream's `src/main/antlr4/br/unb/cic/` (`RTRegex.g4`, `CtxRegex.g4`, `CostRegex.g4`). The engine was ported from upstream's `PrismWriter`, `RTGoreProducer` and `PARAMProducer`.

**Corpus.** The models are fetched from `docs/examples/` at commit `c8519f703a2337980a041fdbf09235ab51744fb4`:

| Model | Upstream file | What it exercises | Issue |
|---|---|---|---|
| AND | `AND/and2.txt` | Plain AND refinement, the smallest oracle | [#32](https://github.com/vieirin/goal-controller/issues/32) |
| OR | `OR/or2.txt` | Plain OR refinement | [#32](https://github.com/vieirin/goal-controller/issues/32) |
| DM | `DM/dm2.txt` | `[DM(T1.1,T1.2)]` with `assertion trigger` contexts on the children | [#36](https://github.com/vieirin/goal-controller/issues/36) |
| Incompleteness | `Incompleteness/incompleteness.txt` | The incomplete (optional) node `T1.X` | [#37](https://github.com/vieirin/goal-controller/issues/37) |
| TAS | `TAS/TAS.txt` | DM on goals (`G0 [DM(G1,G2)]`), `assertion condition` on goals, Resources without ids, digits in names | [#38](https://github.com/vieirin/goal-controller/issues/38) |
| Fragmented | `Alternative Modeling/Fragmented.txt` | 10-operand DM calls, spaces inside brackets (`D M(T1.11,T1.1 2,…)`), a power set of 4092 contexts | [#39](https://github.com/vieirin/goal-controller/issues/39) |
| BSN | `BSN/BSN.txt` | The SEAMS exemplar: 5-operand DM with `T1.X`, three-level ids (`T1.411`), long `&` conditions, the same id under two goals (`T1.1` under G3 and G4) | [#40](https://github.com/vieirin/goal-controller/issues/40) |

**Licence.** The upstream repository has no licence file. At first the models were only fetched into a gitignored cache, never committed (D1). Later, one of the advisors of LES/UnB, the lab behind the repository, gave permission, and the seven models and their references were committed as example projects (D30, [#53](https://github.com/vieirin/goal-controller/pull/53)). The harness still fetches from upstream at the pinned commit.

**Generator variants.** The references were not made by the code at the pinned commit. They come from two older versions of the generator (D10):

| Variant | Upstream commit | Models | What distinguishes it |
|---|---|---|---|
| January 2019 | `cc808b6` (2019-01-29) | AND, OR, DM, Incompleteness | A frequency parameter per task (`const double F_G1_T1_1;`, `F_x : (s'=1) + (1 - F_x) : (s'=3)`), with the formulas multiplied by it |
| July 2019 | `5305bc1` (2019-07-10) | TAS, Fragmented, BSN | No `F_` (removed in `5848a7a`, 2019-04-17), guards on the previous sibling, recomputed time slots, a three-state decision-making module, the nearest DM ancestor as a task's context id, modules in traversal order, rewritten formula composition, `eval_formula.sh` written from the formulas' variables |

The engine implements both as strategy objects (D14). The engine option `variant` selects one; it defaults to `5305bc1` (`GODA_DEFAULT_VARIANT`, D24). The harness runs each model with the variant its reference came from (D12).

## Instruments

| Part | Path | What it does |
|---|---|---|
| Entry point | [`scripts/goda-stress/run.cjs`](https://github.com/vieirin/goal-controller/blob/main/scripts/goda-stress/run.cjs) | Fetches, runs the checks on each model, compares the other engines with the snapshot baseline, and writes the results. Holds the `SUPPORTED` list that `--strict` gates on |
| Fetch | [`fetch.cjs`](https://github.com/vieirin/goal-controller/blob/main/scripts/goda-stress/fetch.cjs) | Lists `docs/examples/**` at the pinned commit through the GitHub trees API, then downloads each file from `raw.githubusercontent.com`. Files already cached are skipped (`--force` downloads again). Sends `GITHUB_TOKEN` when it is set. Also fetches SA-BSN's files |
| References | [`references.cjs`](https://github.com/vieirin/goal-controller/blob/main/scripts/goda-stress/references.cjs) | The seven models, each with its folder, its issue and its generator variant. Reads each reference `output/` by role and matches the engine's files by name |
| Engine adapter | [`engine.cjs`](https://github.com/vieirin/goal-controller/blob/main/scripts/goda-stress/engine.cjs) | The only contact with lib: `goda`, `godaCheckRegistry`, `godaOutput`, `godaGoalModel`, `GODA_IMPLEMENTED_VARIANTS` |
| Checks | [`checks.cjs`](https://github.com/vieirin/goal-controller/blob/main/scripts/goda-stress/checks.cjs) | The per-model checks (table below). Defines `EXPECTED_DIAGNOSTICS`, which is empty, and which failures count under `--strict` |
| Comparisons | [`compare.cjs`](https://github.com/vieirin/goal-controller/blob/main/scripts/goda-stress/compare.cjs) | MDP normalisation and line diff, PCTL bytes, `eval_formula.sh` as a multiset of parts. Re-exports lib's formula evaluator |
| Formula evaluator | [`packages/lib/src/engines/goda/formula.ts`](https://github.com/vieirin/goal-controller/blob/main/packages/lib/src/engines/goda/formula.ts) | A non-recursive shunting-yard evaluator, shared by the engine's tests and the harness. `SEED = 35` (mulberry32), `TOLERANCE = 1e-9` |
| Build check | [`build.cjs`](https://github.com/vieirin/goal-controller/blob/main/scripts/goda-stress/build.cjs) | Builds the MDP with `storm`, or else `prism`, when one is on `PATH`. Constants take `eval_formula.sh`'s values, or a default of their type (`0.5`, int `1`, bool `true`), which is listed as `defaulted` |
| Regression check | [`snapshot.cjs`](https://github.com/vieirin/goal-controller/blob/main/scripts/goda-stress/snapshot.cjs) | Runs [`scripts/language-snapshot.cjs`](https://github.com/vieirin/goal-controller/blob/main/scripts/language-snapshot.cjs) and compares it with a baseline, leaving out `goda__*` files |
| Report | [`report.cjs`](https://github.com/vieirin/goal-controller/blob/main/scripts/goda-stress/report.cjs) | `SUMMARY.md`: the results table, divergences, notes, and a fixed list of known upstream behaviour |
| SA-BSN parts | `runtime.cjs`, `zip.cjs` | SA-BSN's runtime checks; see [SA-BSN](Stress-Test-SA-BSN) |

**Pinned commits.** pistarGODA-MDP at `c8519f703a2337980a041fdbf09235ab51744fb4` (models and references). The generator commits `cc808b6` and `5305bc1` are reproduced in code, not fetched. The same run also fetches lesunb/bsn at `f939d3c8d5fd32c84ab2dbc38d6af9e50da315d9` for SA-BSN.

**Cache.** Everything is written under the gitignored `.cache/goda/`:

- `<commit>/tree.json` and `<commit>/examples/`: the listing and the fetched files.
- `sa-bsn/<commit>/`: SA-BSN's files.
- `snapshot-baseline/` and `snapshot-current/`: the language snapshots.
- `results/`: `SUMMARY.md`, `summary.json`, and one JSON file per model.

**External tools.** Storm and PRISM are optional. The build check is skipped when neither is on `PATH`. Docker is not used. `bc` is used only by SA-BSN's checks. Upstream's `eval_formula.sh` also needs `bc`, but the harness never runs it, because the formulas are evaluated in TypeScript.

**Seeds in the repository.** [`examples/goda/<model>/`](https://github.com/vieirin/goal-controller/blob/main/examples/goda/) holds `and`, `or`, `dm`, `incompleteness`, `tas`, `fragmented` and `bsn`. Each has the upstream model, `reference/` with upstream's eight files, a `project.json` whose `options.variant` is the reference's generator version, and a README naming the source commit and the permission. `examples/goda/DroneDelivery.txt` and `LabResults.txt` are models of our own, and `examples/goda/sa-bsn/` belongs to [SA-BSN](Stress-Test-SA-BSN). The engine's unit tests are in [`packages/lib/test/engines/goda/`](https://github.com/vieirin/goal-controller/blob/main/packages/lib/test/engines/goda/). The dialect is documented in [`packages/dialect/docs/goda.md`](https://github.com/vieirin/goal-controller/blob/main/packages/dialect/docs/goda.md).

## How to reproduce

You need Node ≥ 20 (CI uses 22) and pnpm 8.15 (the root `packageManager`).

```bash
git clone https://github.com/vieirin/goal-controller.git
cd goal-controller
pnpm install --frozen-lockfile
pnpm stress:goda          # builds dialect, goal-language, goal-tree and lib, then runs the harness
```

`pnpm stress:goda` is `pnpm run build:lib && node scripts/goda-stress/run.cjs`. Once lib is built, the script can be run directly with flags:

```bash
node scripts/goda-stress/run.cjs --save-baseline    # once, on the base commit: the other engines' snapshot
node scripts/goda-stress/run.cjs --strict           # also fail on a failed check of a SUPPORTED model
node scripts/goda-stress/run.cjs --no-build-check   # don't build the MDPs with Storm or PRISM
node scripts/goda-stress/fetch.cjs --force          # fetch the upstream files again
```

- **Network.** The first run needs network access to `api.github.com` and `raw.githubusercontent.com`. Later runs read the cache. Set `GITHUB_TOKEN` if the GitHub API rate-limits you; CI sets it.
- **Baseline.** Without `--save-baseline`, the regression check reports `skipped` and the summary says how to take one. A baseline means something only when it is taken on the commit you are comparing against.
- **Results.** They are written to `.cache/goda/results/` (`SUMMARY.md`, `summary.json`, `<model>.json`). The console prints one line per model (`AND parses:pass roundTrip:pass …`) and then `regressions: <status>`.
- **Exit code.**
  - 0 on success.
  - 1 on a regression in the other engines, or, with `--strict`, on a failed check of a `SUPPORTED` model. Failures of the build check and of informational checks never count.
  - 2 on an uncaught error, such as a failed fetch.
- **A pass** is a `SUMMARY.md` row of ✅ for every model, with `Builds` ⏭️ unless Storm or PRISM is installed, "Divergences: None.", and regressions `pass`, or `skipped` without a baseline.
- **CI.** [`.github/workflows/stress.yaml`](https://github.com/vieirin/goal-controller/blob/main/.github/workflows/stress.yaml) runs `node scripts/goda-stress/run.cjs --strict` on Ubuntu after `pnpm run build:lib`, and uploads `.cache/goda/results` as an artefact. The job runs only when the shared libraries or the engine changed. It installs neither Storm nor PRISM and takes no baseline, so the build and regression checks are skipped there.
- **Run time.** The sources record per-model generation times only (results below), not a wall-clock time for the whole run.

## What was verified

"Gate" means the check fails `--strict` for a model in `SUPPORTED`.

| Check | What it compares | How | Gate or informational |
|---|---|---|---|
| Parses | Goal-language diagnostics on the model's Notation document under the GODA dialect | Zero errors (named-check diagnostics excluded); warnings are listed | Gate |
| Round-trip | piStar → Notation → piStar | The document asks for no edit, and every listable element (by its scoped key) has a line | Gate |
| Dialect checks | The named checks' diagnostics | Exact list against `EXPECTED_DIAGNOSTICS`, which is empty, so none are expected | Gate |
| Native | The native files' round trip (added later, [#143](https://github.com/vieirin/goal-controller/issues/143)) | GODA declares no native file, so the check reports unavailable (—) | Not applicable |
| Generates | `godaOutput` with the reference's variant, run 3 times | No exception, and the variant is implemented | Gate |
| MDP | Our `.nm` against the reference, and its file name (named after the actor, e.g. `AND.nm`) | Normalised: lines trimmed, runs of blanks collapsed, empty lines dropped, then compared line by line in order. A difference reports the first differing line and a multiset difference (`reordered` when only the order differs) | Gate |
| PCTL | The four `.pctl` files | Byte for byte | Gate |
| Reliability, Cost | `reliability.out`, `cost.out` | Evaluated: the same variable set, and agreement within 1e-9 (relative once a value exceeds 1) at `eval_formula.sh`'s point plus 100 seeded random points in [0,1]. Comments are dropped. The `eval_formula.sh` point is left out when the script lacks a value (BSN) | Gate |
| eval_formula.sh | The evaluation script | As a multiset of non-empty lines, with each `sed -e "…"` option on its own (D15) | Gate |
| Time / size | Generation time (median of 3 runs) and output bytes against the reference's | Recorded only; upstream publishes no times | Informational (always passes) |
| Builds | The `.nm` built by Storm or PRISM, with state and transition counts | Evaluated by the tool; skipped without one | Never gates (external) |
| Regressions | Every other engine's language snapshot (edge, edgeV2, SLEEC, MutRoSe, piStar-ext) | Byte for byte against the baseline: changed, added and removed files | Exit code 1 whenever a baseline exists |

The harness does not compare the MDP or `eval_formula.sh` byte for byte. Byte identity was checked separately while the stack was built: diffs against the reference files, and SHA-256 across 8 models × 2 variants for the Fragmented speed-up ([#48](https://github.com/vieirin/goal-controller/pull/48)).

## Results

**Final results**, recorded on 2026-10-10 at the top of the stack (`vn/goda-bsn` `4d45c3ad`, [#42](https://github.com/vieirin/goal-controller/issues/42) and [#49](https://github.com/vieirin/goal-controller/pull/49)), then re-verified after the last restack (`4069e6ad`) and merged to main as `be544cdf`:

| Model (issue, generator) | Parses | Round-trip | Dialect checks | Generates | MDP | PCTL | Reliability | Cost | eval_formula.sh | Time / size | Builds |
|---|---|---|---|---|---|---|---|---|---|---|---|
| AND ([#32](https://github.com/vieirin/goal-controller/issues/32), cc808b6) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | 0.4 ms · 2.2 KB | ⏭️ |
| OR ([#32](https://github.com/vieirin/goal-controller/issues/32), cc808b6) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | 0.4 ms · 2.3 KB | ⏭️ |
| DM ([#36](https://github.com/vieirin/goal-controller/issues/36), cc808b6) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | 0.5 ms · 3.4 KB | ⏭️ |
| Incompleteness ([#37](https://github.com/vieirin/goal-controller/issues/37), cc808b6) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | 0.2 ms · 2.5 KB | ⏭️ |
| TAS ([#38](https://github.com/vieirin/goal-controller/issues/38), 5305bc1) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | 1.5 ms · 21.5 KB | ⏭️ |
| Fragmented ([#39](https://github.com/vieirin/goal-controller/issues/39), 5305bc1) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | 40.3 ms · 1661.3 KB | ⏭️ |
| BSN ([#40](https://github.com/vieirin/goal-controller/issues/40), 5305bc1) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | 1.2 ms · 29.3 KB | ⏭️ |

✅ pass · ⏭️ skipped (neither Storm nor PRISM on `PATH`).

- **Byte identity.** All eight files are byte-identical to the reference for every model, including the context comments and `eval_formula.sh` in Java HashMap order.
- **Formulas.** They agree at 101 points for every model except BSN, where the `eval_formula.sh` point is skipped and the 100 random points compare.
- **Warnings.** The decision log records 0 warnings for DM, TAS, Fragmented and BSN after the fixes. Before the fixes they had 58 unknown-variable warnings between them, plus one on TAS.
- **Regressions.** None, over 478 snapshot files of the other engines. The first run, on the harness PR, compared 469.
- **Tests at the top of the stack.** Root `pnpm test` passed (28 / 82 / 289 / 363 after the last restack), and the UI type-checked.

**Progress across the stack.** The harness ran on each model PR:

| PR | Models passing every non-binary check |
|---|---|
| [#43](https://github.com/vieirin/goal-controller/pull/43) harness, on [#44](https://github.com/vieirin/goal-controller/pull/44) engine base | AND, OR (the other five are expected failures) |
| [#45](https://github.com/vieirin/goal-controller/pull/45) DM | + DM |
| [#46](https://github.com/vieirin/goal-controller/pull/46) Incompleteness | + Incompleteness |
| [#47](https://github.com/vieirin/goal-controller/pull/47) TAS and the July 2019 generator | + TAS, Fragmented, BSN (all seven) |
| [#48](https://github.com/vieirin/goal-controller/pull/48) Fragmented, [#49](https://github.com/vieirin/goal-controller/pull/49) BSN | All seven; speed-up and editor work, with no change to the outputs |

**Fragmented's power set of contexts** (4092 `const int CTX_n` constants, [#48](https://github.com/vieirin/goal-controller/pull/48)):

| Variant | Output | Generation time |
|---|---|---|
| 5305bc1 (its reference's) | 1.7 MB | 41 ms |
| cc808b6, before [#48](https://github.com/vieirin/goal-controller/issues/48) | 2.75 MB | 4.9 s |
| cc808b6, after [#48](https://github.com/vieirin/goal-controller/issues/48) | 2.75 MB, same bytes | 169 ms |

## Findings

### Defects found in our framework and engine

| Defect | Found on | Fix |
|---|---|---|
| Digits in element names (`medical service 1`, `Collect SaO2 data`) failed with `Unexpected 1` | TAS, BSN | `notation.names: 'text'` for GODA only; Edge keeps RTRegex.g4's WORD ([#47](https://github.com/vieirin/goal-controller/pull/47)) |
| Every context variable (`ctx`, `ms`, `SaO2_sensor`, …) was warned about as unknown (58 warnings) | DM, TAS, Fragmented, BSN | `declaresVariables` on an `assertion` value: a condition declares the variables it uses ([#45](https://github.com/vieirin/goal-controller/pull/45)) |
| Resources without ids did not read, and the error was attributed to the element above (T6.3) | TAS | GODA-only `unlinkedResources: 'ignore'` and `idlessElements: 'unlisted'`, and a new `Not an element line` diagnostic ([#47](https://github.com/vieirin/goal-controller/pull/47)) |
| A repeated id was a "Duplicate id" per document. The round-trip check passed on BSN only because the view hid the repeats | BSN | `idScope: 'ancestorGoal'`, and editors keyed by goal (`G3/T1.1`) end to end; round-trip now lists all 28 elements ([#49](https://github.com/vieirin/goal-controller/pull/49)) |
| `!= true` and `!= false` in context conditions did not read | Review of [#44](https://github.com/vieirin/goal-controller/pull/44) | GODA-only `booleanInequality` |
| The build check gave `0.5` to `const int CTX_n`, which would fail as soon as a tool was installed | Review of [#43](https://github.com/vieirin/goal-controller/pull/43) | Defaults by type, and the `.nm` file name compared |
| cc808b6's `cleanMultipleContexts` reran 24,722 whole-formula replacements, of which 212 changed anything | Fragmented | Known no-ops skipped, with an old-against-new equivalence test ([#48](https://github.com/vieirin/goal-controller/pull/48)) |
| Output file names could escape `out/` (`out/../x`, and the `.nm` takes the actor's name); writes could follow symbolic links; duplicate names were not rejected | Review of [#41](https://github.com/vieirin/goal-controller/pull/41) | `outputFileNameProblem`, `outputPathProblems`, realpath and lstat checks; the CLI exits non-zero when writing fails (D28, D29) |
| The deployed site's examples list was stale, because pnpm 8 does not run `pre*` scripts | After merge | The build regenerates the manifest ([#53](https://github.com/vieirin/goal-controller/pull/53), closes [#52](https://github.com/vieirin/goal-controller/issues/52)) |

### Defects and quirks in the reference

The engine reproduces upstream's behaviour where a reference depends on it. It diverges only where no reference is affected, and each divergence is listed in [`goda.md`](https://github.com/vieirin/goal-controller/blob/main/packages/dialect/docs/goda.md).

- **BSN's `eval_formula.sh` lacks three values.** `R_G3_T1_X` is missing because the optional node's `OPT_` entry overwrites its `R_` entry in a HashMap (`PARAMProducer` lines 246 and 249). `R_G3_T1_3` and `R_G3_T1_4` appear only through the AND cost's `* R_<node>` on non-leaf tasks (line 294) and are never declared. The engine reproduces the gaps (D22). The harness skips that evaluation point, and the random points still compare.
- **Java HashMap order.** The order of `eval_formula.sh`'s lines, of the `//CTX_` comments, and of the cost's substitutions follows Java HashMap iteration. The engine emulates it (`javaHashMap.ts`), and the harness compares `eval_formula.sh` as a set anyway (D15).
- **Module order** in the July 2019 references follows the producer's traversal, because `Collections.sort` is commented out. The engine reproduces the traversal.
- **The DM cost formula, from the third child on,** adds the child to the sum without its `CTX_` but keeps the `CTX_` in the term it removes. The references embed this, so it is ported as is.
- **An OR with three or more children at 5305bc1** writes the previous formula twice with no operator, so the formula does not parse. The engine does the same. No reference has such an OR.
- **Incompleteness's `eval_formula.sh`** writes the substitution `sOPT_x/…`, which `sed` rejects. It is kept for parity.
- **An incomplete goal (`G1.X`)** crashes upstream with a failed `(Plan)` cast. The engine reports it as an error instead. No reference has one.
- **Two DM children with the same condition text** make upstream's choice depend on identity hashes, which can change from run to run. The engine always takes the first one written. No reference has this case.
- **Corrections to the original specification.** Our own premise was wrong in places. [#32](https://github.com/vieirin/goal-controller/issues/32) listed "DM operands with no element" in Fragmented. There are none: all forty operands exist at both `5305bc1` and `c8519f70`.

### Capabilities the framework had to grow

Reading upstream's grammars corrected the umbrella issue [#28](https://github.com/vieirin/goal-controller/issues/28) in four places:

- There is no second bracket group: a leaf's single bracket holds its cost.
- Ids are scoped by their ancestor goal, not by the model.
- Whitespace inside brackets is stripped before parsing.
- The RT grammar has more than DM: `;`, `#`, `@n`, `try` and `skip`.

What was built:

| Need | What changed |
|---|---|
| Several outputs per model | `EngineOutput` with named files, shown as tabs, saved to `out/`, and downloadable as a zip ([#33](https://github.com/vieirin/goal-controller/issues/33), [#41](https://github.com/vieirin/goal-controller/pull/41)) |
| `DM(…)` over any number of operands | A call's arity can be a minimum (`{ min: 2 }`) |
| A leaf's bracket as its cost (`[W = 0.1x]`) | `notation.leafBracket: 'cost'`; Edge now rejects a cost bracket, as RTRegex.g4 did |
| Ids `T1.411`, `T1.X`, `TX` | The lexer splits `GX`/`TX` into prefix and `X` where an id may be, for every dialect (D25) |
| `D M(T1.1 2)` | `notation.whitespace: 'ignore'`, with spans mapped back to the line as written |
| Context conditions with a prefix and decimals | `assertion` gained `prefixes` and `decimals` |
| Two generator versions | A `variant` option ("Generator version" in the UI, `options.variant` in a project) and one strategy object per version |
| Formulas without PARAM | Symbolic composition in TypeScript, so the engine stays pure and browser-safe (D11) |

No istar-ts change was needed.

### Decisions a reader needs

- **D1, superseded by D30.** The upstream models were at first only fetched, because the repository has no licence. They were later committed with the lab's permission, and the harness still fetches them.
- **D10 and D12.** "Match the references" means matching two generator versions, `cc808b6` and `5305bc1`. Each model runs with the version its reference was made with. The models are fetched at `c8519f70`.
- **D11.** The formulas are composed in TypeScript, and their equivalence is checked numerically (D3), not by text.
- **D13.** The harness exits non-zero only on a regression in the other engines unless `--strict` is given. The formula tolerance is relative once a value exceeds 1, because cost values exceed 1.
- **D15.** Upstream writes `eval_formula.sh` from a HashMap, so it is compared as a set.
- **D17.** GODA's needs are met with GODA-only dialect options rather than global changes: `declaresVariables`, `notation.names: 'text'`, `booleanInequality`, `unlinkedResources`, `idlessElements` and `idScope: 'ancestorGoal'`. Edge snapshots stayed byte-identical.
- **D22.** BSN's evaluation gaps are reproduced, not documented away.
- **D24.** The default variant is `5305bc1`.
- **D25.** Edge's `[TX]` now reads as an id. This accepted change moves Edge toward what RTRegex.g4 intended, and the snapshots did not change.

### Open or unverified

- **The build check has never run.** Neither Storm nor PRISM was installed when the results were recorded, and CI installs neither. Nobody has confirmed that the generated MDPs build, or recorded their state counts.
- **`SUPPORTED` on main is stale.** `run.cjs` lists AND, OR, DM, Incompleteness, TAS and SA-BSN, and the README says the same. Fragmented and BSN, both byte-identical since [#47](https://github.com/vieirin/goal-controller/pull/47), are still treated as expected failures, so a regression on either would not fail `--strict` in CI. The note in [Verification](Verification) is correct.
- **No regression baseline in CI.** The CI job takes no baseline, so the other-engines check is skipped there. It runs only locally after `--save-baseline`.
- **Java's tree buckets are not modelled.** Java turns a HashMap bucket into a tree at 8 keys in a table of 64 or more, and the HashMap emulation does not model that.
- **Most RT operators are not enabled.** Of the RT operators beyond DM, only `#` is enabled, for [SA-BSN](Stress-Test-SA-BSN). `;`, `@n`, `try` and `skip` are reported by the editors.
- **Scoped keys stop at the editors.** Engine and analysis problems carry written ids, not scoped keys. Same-named outputs from two models replace each other in `out/` ([#25](https://github.com/vieirin/goal-controller/issues/25) stage 3).
- **The UI was not checked in a browser** when the stack was finished. This covers the output tabs, "Download all", and the selection of scoped ids.
- **Stale statements in `goda.md`.** Its "Still open" section still says the seed projects wait for the licence, which D30 settled.

## Related

- [iStar-DT](Stress-Test-iStar-DT)
- [GRL](Stress-Test-GRL)
- [Tropos4AS](Stress-Test-Tropos4AS)
- [Contextual goal models](Stress-Test-CGM)
- [SA-BSN](Stress-Test-SA-BSN), which runs in the same harness
- [Stress tests](Stress-Tests)
- [Verification](Verification)
