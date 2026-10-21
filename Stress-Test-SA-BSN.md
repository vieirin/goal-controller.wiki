# Stress test: SA-BSN

This stress test takes the goal model of the self-adaptive Body Sensor Network ([lesunb/bsn](https://github.com/lesunb/bsn), MIT) through goal-controller's GODA engine. Because the model is consumed at runtime, it also checks the two one-line formulas that the BSN runtime actually loads. The reference is upstream's own files at lesunb/bsn `f939d3c8`: `goalModel.txt`, `reliability.formula`, `cost.formula` and the eight files inside `param.zip`. The engine now reads the model with no diagnostics. With the `runtimeFormulas` option it writes `reliability.formula` and `cost.formula` byte for byte as upstream's. Their term set matches the runtime's component set, and their values agree with the runtime's semantics and with `bc`. `param.zip` turned out to be generator `cc808b6` run on an earlier revision of the model: on that revision all eight files match byte for byte.

**Status:** complete. Issues: [#93](https://github.com/vieirin/goal-controller/issues/93) (plan and decision log), [#94](https://github.com/vieirin/goal-controller/issues/94) (seed, reading, runtime outputs; closed 2026-10-13), [#95](https://github.com/vieirin/goal-controller/issues/95) (harness checks; closed 2026-10-13), [#97](https://github.com/vieirin/goal-controller/issues/97) (results). PRs: [#98](https://github.com/vieirin/goal-controller/pull/98), merged 2026-10-13 as `55794ab6`, and [#96](https://github.com/vieirin/goal-controller/pull/96), merged 2026-10-13 as `964c6d90`. Umbrella: [#28](https://github.com/vieirin/goal-controller/issues/28), item 13.

## Experiment

**Question.** Can goal-controller read SA-BSN's goal model and produce the artefacts the running BSN system consumes, byte for byte and with the same meaning? And which generator version made upstream's `param.zip`?

**What the runtime consumes** (checked on lesunb/bsn `f939d3c8`). The running system never parses `goalModel.txt`. `libbsn/goalmodel` exists with its own unit tests, but no `sa-bsn` node uses it. The system reads two one-line files in `src/sa-bsn/knowledge_repository/resource/models/`:

- `reliability.formula`, a product of `CTX_<id>*F_<id>*R_<id>` terms;
- `cost.formula`, a sum of `CTX_<id>*W_<id>` terms.

`DataAccess::fetch_formula` serves each file's first line. `ReliabilityEngine` and `CostEngine` compile it with Lepton and evaluate it live, and `simulation/analyzer/Analyzer.py` reads the same files. The engines find the components by scanning the formula's terms by prefix, so the term set is the contract between model and runtime. The component ids are GODA's scoped ids with dots as underscores: `G3_T1_1` … `G3_T1_6` and `G4_T1`.

**The model.** It has 11 nodes, 11 AND-refinement links and 7 leaves, with no DM and no cost brackets. It uses `#` on a goal (`G2 [G3#G4]`) and a six-operand `#` chain on a task (`T1:Monitor vital signs [T1.1#…#T1.6]`, with no space after the colon). Two `T1` tasks sit under different goals. The leaf `T1.5` names `Unknown_sensor`, an upstream slip that is kept as it is.

**Reference (oracle).**

| Reference | What it is | Used for |
|---|---|---|
| `reliability.formula`, `cost.formula` @ `f939d3c8` | the pair the runtime loads | runtime pair, term contract, evaluation parity |
| `param.zip` @ `f939d3c8` (dated 2020-07-01) | one GODA-MDP output set: `BSN.nm`, four `.pctl`, `reliability.out`, `cost.out`, `eval_formula.sh` | per-file comparison (informational) |

**Generator variants.** The engine implements two pistarGODA-MDP generator versions: `cc808b6` ("January 2019", one frequency parameter per task) and `5305bc1` ("July 2019", the engine's default). The harness runs SA-BSN with both and reports one result per variant. Under decision D2, `cc808b6` is SA-BSN's variant and only its row gates `--strict`. The `5305bc1` row is informational throughout.

## Instruments

| Instrument | Path | Role |
|---|---|---|
| Seed project | [`examples/goda/sa-bsn/`](https://github.com/vieirin/goal-controller/blob/main/examples/goda/sa-bsn/README.md) | `goalModel.txt` copied unchanged; `project.json` sets `options.variant: "cc808b6"` and `options.runtimeFormulas: true`; `reference/` holds upstream's two `.formula` files and the eight `param.zip` files, unzipped |
| Runtime formula option | [`packages/lib/src/engines/goda/options.ts`](https://github.com/vieirin/goal-controller/blob/main/packages/lib/src/engines/goda/options.ts) | `runtimeFormulas` (bool, default `false`). When it is on, `godaOutput` adds `reliability.formula` and `cost.formula` |
| Composition | [`packages/lib/src/engines/goda/template/runtime.ts`](https://github.com/vieirin/goal-controller/blob/main/packages/lib/src/engines/goda/template/runtime.ts) | the runtime pair, built over the same containers and ids as `reliability.out` and `cost.out` |
| `#` operator | [`packages/lib/src/engines/goda/definition.ts`](https://github.com/vieirin/goal-controller/blob/main/packages/lib/src/engines/goda/definition.ts) | `operators: { DM: 'decisionMaking', '#': 'parallel' }` |
| Lib tests | [`packages/lib/test/engines/goda/runtime.test.ts`](https://github.com/vieirin/goal-controller/blob/main/packages/lib/test/engines/goda/runtime.test.ts) | runtime pair bytes, the 7 leaves, option off by default, 5305bc1 rejection, composition rules, `param.zip` provenance (offline, against the seed) |
| Harness | [`scripts/goda-stress/`](https://github.com/vieirin/goal-controller/blob/main/scripts/goda-stress/README.md) | `run.cjs` (entry point, `SUPPORTED` list), `fetch.cjs`, `zip.cjs`, `references.cjs` (`SA_BSN_MODEL`: variants, components, informational rules), `checks.cjs`, `runtime.cjs`, `compare.cjs`, `report.cjs` |
| Harness unit tests | [`packages/lib/test/engines/godaStress.test.ts`](https://github.com/vieirin/goal-controller/blob/main/packages/lib/test/engines/godaStress.test.ts) | runtime checks on hand-written fixtures, no network |
| Docs | [`packages/dialect/docs/goda.md`](https://github.com/vieirin/goal-controller/blob/main/packages/dialect/docs/goda.md), section "SA-BSN (runtime, [#94](https://github.com/vieirin/goal-controller/issues/94))" | what the runtime reads, what fit, what had to grow, `param.zip` |

**Pinned commits.**

- lesunb/bsn at `f939d3c8d5fd32c84ab2dbc38d6af9e50da315d9`, the SA-BSN model files.
- lesunb/pistarGODA-MDP at `c8519f703a2337980a041fdbf09235ab51744fb4`, the seven GODA examples that the same run covers (see [GODA-MDP](Stress-Test-GODA-MDP)).

**Fetch and cache.** `fetch.cjs` downloads `goalModel.txt`, `reliability.formula`, `cost.formula` and `param.zip` from `raw.githubusercontent.com` into `.cache/goda/sa-bsn/<commit>/` (gitignored). It skips files already present. `zip.cjs` unzips `param.zip` into `param/` with Node's zlib, so no `unzip` is needed on PATH. The harness fetches rather than using the seed, which keeps it independent of [#94](https://github.com/vieirin/goal-controller/issues/94)'s files. The final run on [#97](https://github.com/vieirin/goal-controller/issues/97) found that the seed's copies are byte-identical to the fetched files.

**`bc`.** If `bc` is on PATH, evaluation parity also evaluates each formula's text with `bc` (`scale=20`), after substituting the values for the identifiers. Without `bc`, it compares lib's evaluator with the plain-arithmetic semantics only.

**Storm or PRISM.** The optional `build` check builds the MDP when one of them is on PATH, and is skipped otherwise. In every recorded run it was skipped.

## How to reproduce

From a fresh clone of `main`:

```sh
git clone https://github.com/vieirin/goal-controller.git
cd goal-controller
pnpm install

# offline: the engine against the committed seed
pnpm run build:dialect && pnpm run build:goal-language && pnpm run build:goal-tree
pnpm --filter @goal-controller/lib run test:only 'test/engines/goda/runtime.test.ts'
pnpm --filter @goal-controller/lib run test:only 'test/engines/godaStress.test.ts'

# the harness: builds lib, fetches upstream once, runs all GODA models and SA-BSN
pnpm stress:goda
node scripts/goda-stress/run.cjs --strict           # also fail on a SUPPORTED model's gating failure
node scripts/goda-stress/run.cjs --no-build-check   # skip the Storm/PRISM build
```

- **Network.** Only the first harness run needs network, to fetch from GitHub (the pistarGODA-MDP examples and the four lesunb/bsn files). Later runs use `.cache/goda/`. The lib tests are offline.
- **Regression step.** The harness compares the other engines' language snapshot against a baseline. To take the baseline, run `node scripts/goda-stress/run.cjs --save-baseline` once on the base commit; that command saves the baseline and exits without running checks. Without a baseline, the regression check is reported as skipped.
- **Where results land.** `.cache/goda/results/` holds `SUMMARY.md`, `summary.json` and one JSON per model. SA-BSN has one file per variant: `SA-BSN-cc808b6.json` and `SA-BSN-5305bc1.json`. `SUMMARY.md` has an "Against param.zip, per file (informational)" table.
- **What a pass looks like.**
  - The `SA-BSN-cc808b6` line shows `parses`, `roundTrip`, `dialectChecks`, `generates`, `runtimePair`, `termContract` and `evaluationParity` passing.
  - The `5305bc1` row and the `param.zip` mismatches show as informational (ℹ️).
  - `regressions: pass`.
  - `--strict` exits 0.

## What was verified

| Check | Compares | How | Gate or informational |
|---|---|---|---|
| parses | `goalModel.txt` | the goal language reads its Notation view document with no language errors | gate (cc808b6) |
| roundTrip | piStar → notation → piStar | the document asks for no edit and lists every element | gate (cc808b6) |
| dialectChecks | the model's check diagnostics | equal to `EXPECTED_DIAGNOSTICS` in `checks.cjs` (none for SA-BSN) | gate (cc808b6) |
| generates | engine output | `godaOutput` with the variant and `runtimeFormulas: true` | gate (cc808b6); informational (5305bc1) |
| runtimePair | our `reliability.formula`/`cost.formula` vs upstream's | byte comparison, no trailing newline | gate (cc808b6) |
| termContract | the identifiers in each formula | exactly `{CTX_, F_, R_}` × 7 components (reliability) and `{CTX_, W_}` × 7 (cost), with no extra and no missing | gate (cc808b6) |
| evaluationParity | lib's evaluator vs the runtime's semantics (Π CTX·F·R, Σ CTX·W) and `bc` | three value sets, within 1e-12 | gate (cc808b6) |
| mdp, pctl, reliability, cost, evalScript | our GODA output vs `param.zip`'s eight files | MDP after whitespace normalisation; PCTL as bytes; `.out` with lib's evaluator; `eval_formula.sh` as a set | informational (both variants) |
| performance | generation time and output size | median of the runs | informational |
| build | `BSN.nm` | Storm or PRISM builds it, when one is on PATH | skipped when neither is present |
| regressions | the other engines' language snapshot | against the baseline | gate (exit code, always) |

Evaluation parity uses three value sets:

1. `eval_formula.sh`'s values, from `param.zip`.
2. The engines' initial strategy: `CTX_` = 0, and `R_`, `F_`, `W_` = 1.
3. `eval_formula.sh`'s values with `G3_T1_5` deactivated (`CTX_G3_T1_5` = 0). This is the `Unknown_sensor` leaf.

## Results

**Final row.** This is `main` after [#98](https://github.com/vieirin/goal-controller/pull/98) merged (`55794ab6`), with [#96](https://github.com/vieirin/goal-controller/pull/96) rebased on top (`44fc36b1`) and SA-BSN in `SUPPORTED`, posted on [#97](https://github.com/vieirin/goal-controller/issues/97) on 2026-10-13. It matches the pre-merge row taken on [#98](https://github.com/vieirin/goal-controller/pull/98)'s branch at `ceba8bf5`.

| Variant | Parses | Round-trip | Dialect checks | Generates | Runtime pair | Term contract | Evaluation parity | Time / size | Builds |
|---|---|---|---|---|---|---|---|---|---|
| **cc808b6** (gates `--strict`) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | 1.3 ms · 30.0 KB | ⏭️ |
| 5305bc1 (informational, D2) | ✅ | ✅ | ✅ | ℹ️ throws, as upstream does | — | — | — | — | — |

⏭️ skipped (neither Storm nor PRISM on PATH) · — unavailable (an earlier step failed)

- **Runtime pair:** `reliability.formula` (221 bytes) and `cost.formula` (153 bytes) are byte-identical to upstream's, with no trailing newline.
- **Term contract:** 21 terms = `{CTX_, F_, R_}` × 7 and 14 terms = `{CTX_, W_}` × 7, with no extra and no missing terms.
- **Same run:** `pnpm stress:goda` covers 8 models, the seven GODA ones (all pass) and SA-BSN. Regressions pass (469 snapshot files, 0 changed), and `--strict` exits 0. The lib tests reported 438 + 378 passing.

**Evaluation parity.** Lib, the plain-arithmetic semantics and `bc` agree within 1e-12. Upstream's own pair gives the same values.

| Value set | reliability | cost |
|---|---|---|
| `eval_formula.sh` (CTX 1, W 1, R 0.99, F 0.99) | 0.8687458127689781 (`bc` differs only in the last digits, …783) | 7 |
| engines' initial strategy (CTX 0; R, F, W 1) | 0 | 0 |
| `CTX_G3_T1_5 = 0` (the `Unknown_sensor` leaf) | 0 | 6 |

**Against `param.zip`, per file (informational).**

| File | cc808b6, committed model | cc808b6, earlier revision¹ | 5305bc1 |
|---|---|---|---|
| BSN.nm | ℹ️ differs | ✅ | — |
| ReachabilityMax.pctl | ✅ | ✅ | — |
| ReachabilityMin.pctl | ✅ | ✅ | — |
| CostMax.pctl | ✅ | ✅ | — |
| CostMin.pctl | ✅ | ✅ | — |
| reliability.out | ℹ️ differs (101/101 points) | ✅ | — |
| cost.out | ℹ️ differs (101/101 points) | ✅ | — |
| eval_formula.sh | ✅ | ✅ | — |

¹ The earlier revision has `T1 [DM(T1.1,…,T1.6)]`, T1 OR-refined, and no annotation on G2. It is reconstructed in `runtime.test.ts` and is not a harness row. `5305bc1` generates nothing on the committed model.

On the committed model, `BSN.nm` differs from line 2. `param.zip`'s MDP numbers the decision's contexts (`CTX_1`…`CTX_63`, the power set), while ours writes `CTX_G3_T1_1` etc. There are 31 lines only in ours and 226 only in `param.zip`'s.

## Findings

**What the framework had to grow.** No core package changed.

- **`#` in GODA's dialect.** GODA's definition gained `'#': 'parallel'`, a construct with no relation. Before, every `#` was reported as "`#` is not an operator of GODA". The grammar already had `#` with any number of operands, and the no-space `T1:Monitor` line, the scoped ids and the contexts all fit as they were.
- **The runtime formula option.** `runtimeFormulas` is off by default, so the seven GODA projects' output sets do not change. A leaf is `[CTX_x*]F_x*R_x` and costs `[CTX_x*]W_x`. An AND, annotated `#` or not, is the product and the sum. A single child passes through. An OR, a DM, an optional leaf or a leaf with a cost throws `GodaUnsupported`. This option was chosen over a thin `sa-bsn` engine. The composition is not `reliability.out`'s text, because `reliability.out` reads any annotation as an OR (upstream's `getNodeForm`). No upstream generator version writes the runtime's files; `bc31eaa`'s parallel AND has no `F_`.
- **An informational status in the harness.** The harness now has per-variant results, informational checks that are reported but never fail `--strict`, and a dependency-free zip reader. It also gained the first three checks for a runtime-consumed model: runtime pair, term contract and evaluation parity.

**Reference quirks.**

- **`param.zip` comes from an earlier revision of the model, not from a third generator.** `cc808b6` reproduces all eight files from the DM revision. The upstream commit closest to 2020-07-01 is `bc31eaa` (2020-02-10), and it is not the source. No third variant was added.
- **Upstream's reliability formula is 0 when a component is deactivated.** `CTX_` multiplies the product, so `CTX_G3_T1_5 = 0` drives system reliability to 0. The C++ `ReliabilityEngine` works around this in code by skipping a component whose `CTX_` or `F_` is 0. A byte-identical generated formula inherits the behaviour. This is a modelling question for [#28](https://github.com/vieirin/goal-controller/issues/28) item 13, not an engine bug.
- **`5305bc1` throws on this model, as upstream `5305bc1` does.** It reads `[G3#G4]` as a decision between G3 and G4, and neither has a context.

**Decisions.**

- **D1** ([#93](https://github.com/vieirin/goal-controller/issues/93)): the eight `param.zip` comparisons are informational for every variant and never fail `--strict`, because their generator version was unknown when the harness was written.
- **D2** ([#93](https://github.com/vieirin/goal-controller/issues/93)): SA-BSN's variant is `cc808b6`. Under `--strict`, only its row gates: parsing, round-trip, dialect checks, generation, and the three runtime checks. Evaluation parity was added to D2's list in the final summary. Every `5305bc1` check is informational.

**Correction to [#28](https://github.com/vieirin/goal-controller/issues/28) item 13.** The item had said SA-BSN reads the goal model at runtime through `libbsn/goalmodel`. It does not. The need becomes an output that *is* the formula pair, with terms equal to the runtime's component set. Feeding measured values back means filling those terms; there is no channel back into a goal model.

**Open or unverified.**

- Which lesunb/bsn commit held the DM revision of the model was not checked.
- Whether a deactivated leaf should be neutral in the generated formula (a factor of 1 instead of 0) is open on [#28](https://github.com/vieirin/goal-controller/issues/28) item 13.
- The MDP was never built with Storm or PRISM in the recorded runs (⏭️).

## Related

- [GODA-MDP](Stress-Test-GODA-MDP)
- [GRL](Stress-Test-GRL)
- [iStar-DT](Stress-Test-iStar-DT)
- [Tropos4AS](Stress-Test-Tropos4AS)
- [Contextual goal models](Stress-Test-CGM)
- [Stress tests](Stress-Tests)
- [Verification](Verification)
