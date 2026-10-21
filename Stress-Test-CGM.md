# Stress test: Contextual goal models

Contextual goal models (Ali, Dalpiaz, Giorgini; *A goal-based framework for contextual requirements modeling and analysis*, REJ 15, 2010, 439–458, and *Reasoning with contextual requirements: detecting inconsistency and conflicts*, IST 55, 2013, 35–57) put contexts, formulas over observable facts, on the variation points of a Tropos goal model, and derive variants from them. This stress test built a `cgm` dialect and analysis engine from the papers alone, because no tool or model file survives. It committed three seeds transcribed from the papers' figures, implemented the four analyses (§4 ranking, §5.1 unadoptable variants, §5.2 core variants, §5.3 minimum-cost tasks) on a new shared variant enumerator and propositional solver, and used RE-Context's DLV encoding, run by DLV 2.1.2 and z3 in Docker, as an independent oracle. Outcome: every reference result from REJ 2010 and IST 2013 is reproduced exactly, two printed results are shown to be errata, DLV's answer sets equal the enumerator's variants on all three seeds (160, 13 and 168), and z3 agrees with all 3439 solver verdicts.

**Status:** plan and decision log [#151](https://github.com/vieirin/goal-controller/issues/151) (open); framework [#152](https://github.com/vieirin/goal-controller/issues/152) (closed 2026-10-15, PR [#156](https://github.com/vieirin/goal-controller/pull/156)); engine [#153](https://github.com/vieirin/goal-controller/issues/153) (closed 2026-10-15, PR [#158](https://github.com/vieirin/goal-controller/pull/158)); language change PR [#154](https://github.com/vieirin/goal-controller/pull/154); results [#157](https://github.com/vieirin/goal-controller/issues/157) (open). All four PRs merged on 2026-10-15. Follow-ups on main: PR [#159](https://github.com/vieirin/goal-controller/pull/159) (the seeds' piStar ids) and PR [#302](https://github.com/vieirin/goal-controller/pull/302) (unreadable guards, [#238](https://github.com/vieirin/goal-controller/issues/238)). Seventh stress test of [#28](https://github.com/vieirin/goal-controller/issues/28).

## Experiment

**Question.** Can the dialect framework (one goal language, descriptive dialects, analysis engines, project resources) express contexts on all six of REJ 2010's variation points, and can a generic variant enumerator and propositional solver reproduce the papers' analyses exactly?

**Oracle.** Two independent references, both from [#151](https://github.com/vieirin/goal-controller/issues/151) D1:

1. **The papers' reference results, reproduced exactly.** [#151](https://github.com/vieirin/goal-controller/issues/151) lists four results from REJ 2010, each recomputed by hand before any code was written: Fig. 13's minimum-cost task set (§5.3), Code 3's best variant (§4), Fig. 3's variant context, and Examples 2–3's unadoptable variants (§5.1). IST 2013's Example 1 (an inconsistent activation context) was added in the stress script. Where the paper's printed value disagrees with its own formula, the expected value is the formula's, and the paper's is reported beside it as an erratum.
2. **RE-Context's DLV encoding, run against the TypeScript with `--oracle`.** A writer emits each seed as the paper's Codes 2–4. DLV 2.1.2 enumerates the answer sets of Code 2, which must equal the TypeScript enumerator's variants, and sums Code 4's costs. z3 re-checks every satisfiability, implication and equivalence verdict the analyses take.

The oracle is authoritative because the papers are the only surviving definition of the language and its analyses. RE-Context, the authors' prototype, read a hand-written DLV program (REJ 2010 §6) and was never published, so DLV running the paper's own encoding is the closest available stand-in for the original tool. z3 is an independent solver for the same verdicts.

**Corpus.** Three committed seeds. Nothing is fetched: no tool, editor, file format or model corpus survives, so every seed is a transcription of a figure.

| Seed | Reproduces | Resources |
|---|---|---|
| [`examples/cgm/museum-guide/`](https://github.com/vieirin/goal-controller/blob/main/examples/cgm/museum-guide/README.md) | REJ 2010 Fig. 2 (two actors, contexts C0–C15 from §3.3), Fig. 3, Fig. 4 (context analysis of C1), Examples 1–4, Fig. 9 | `situations/example-1.json`, `relations/rej-2010.json` |
| [`examples/cgm/museum-guide-costs/`](https://github.com/vieirin/goal-controller/blob/main/examples/cgm/museum-guide-costs/README.md) | REJ 2010 Fig. 13 (G1–G11, T1–T11, costs, `Include`/`Intersect`) and Code 3 | `situations/code-3.json`, `relations/fig-13.json` |
| [`examples/cgm/smart-home/`](https://github.com/vieirin/goal-controller/blob/main/examples/cgm/smart-home/README.md) | IST 2013 Fig. 1, contexts ϕ0–ϕ16 (Table 2), Fig. 2 (analysis of ϕ1), §4.1's contradictions | `situations/anxious-at-night.json`, `relations/ist-2013.json` |

Each README maps the figure element by element and lists every reading the transcription needed.

## Instruments

| Instrument | Where | Role |
|---|---|---|
| Harness | [`scripts/cgm-stress/run.cjs`](https://github.com/vieirin/goal-controller/blob/main/scripts/cgm-stress/run.cjs), [README](https://github.com/vieirin/goal-controller/blob/main/scripts/cgm-stress/README.md), root `stress:cgm` | Runs every seed through lib's built `out/`, the reference rows and, with `--oracle`, the Docker oracle |
| Dialect | [`packages/lib/src/engines/cgm/definition.ts`](https://github.com/vieirin/goal-controller/blob/main/packages/lib/src/engines/cgm/definition.ts), [`docs/cgm.md`](https://github.com/vieirin/goal-controller/blob/main/packages/dialect/docs/cgm.md) | iStar 2.0 kinds plus the `cgm` extension: `cgm.Context` (`formula`, `description`), `cgm.Statement` (`supportedBy`), `cgm.Fact` (`technology`), `cgm.IncludesLink`, `cgm.IntersectsLink` (`amount`); `activation` on roots, `context` on links, `opposite` on contributions, `cost` on tasks |
| Analyses | [`packages/lib/src/engines/cgm/analyses.ts`](https://github.com/vieirin/goal-controller/blob/main/packages/lib/src/engines/cgm/analyses.ts) | `cgmVariants` (§4), `cgmUnadoptable` (§5.1), `cgmCore` (§5.2), `cgmMinimumCost` (§5.3); each case is a selection of elements with a one-line summary |
| Variant enumerator | [`packages/lib/src/engines/variants.ts`](https://github.com/vieirin/goal-controller/blob/main/packages/lib/src/engines/variants.ts) | `variantsOf` / `eachVariant` over the `AnalysisModel`, with engine-supplied `guard`, `relation` and `follow`; lazy, deterministic, with `limit` and a `total` computed without enumerating |
| Propositional solver | [`packages/lib/src/engines/propositional.ts`](https://github.com/vieirin/goal-controller/blob/main/packages/lib/src/engines/propositional.ts) | `satisfiable`, `implies`, `equivalent` over assertion trees: Tseitin CNF and DPLL with unit propagation, pure TypeScript, no dependency; an unsatisfiable result names a minimal conflicting subset of the assumptions |
| DLV writer | [`packages/lib/src/engines/cgm/dlv.ts`](https://github.com/vieirin/goal-controller/blob/main/packages/lib/src/engines/cgm/dlv.ts) | `reContextDlv(model, { situation?, costs? })` writes Code 2 (tree and contexts), Code 3 (situation, contributions) and Code 4 (costs). It is a lib function, not an engine output (D12); committed as `examples/cgm/<seed>/reference/*.dlv` |
| Docker oracle | [`docker/dlv/Dockerfile`](https://github.com/vieirin/goal-controller/blob/main/docker/dlv/Dockerfile), [`run.sh`](https://github.com/vieirin/goal-controller/blob/main/docker/dlv/run.sh), [`oracle.py`](https://github.com/vieirin/goal-controller/blob/main/docker/dlv/oracle.py) | `python:3.12-slim` (linux/amd64), DLV 2.1.2's static binary downloaded at build, `z3-solver==4.13.4.0`; image `goal-controller/dlv-oracle`, built locally, never pushed |
| CI | [`.github/workflows/stress.yaml`](https://github.com/vieirin/goal-controller/blob/main/.github/workflows/stress.yaml) | Runs `cgm` with `--strict --oracle` when the change affects it |

**Resource formats** ([#151](https://github.com/vieirin/goal-controller/issues/151) D15), declared by the definition as project resources and never stored in the model file:

- `situations/<name>.json`: `{ "label", "contexts": { "C14": true }, "facts": { "F3": true }, "priorities": { "SG1": 3, "SG2": 1 } }`, with either `contexts` or `facts`. Closed-world: an unlisted context is false. With `facts`, each context is evaluated from its formula, statements through `supportedBy`.
- `relations/<name>.json`: `{ "label", "absolute": ["!C13 | C12"], "environments": { "<name>": ["!F3"] } }`. Each entry is an assertion in the goal language, read with `readAssertion`; implication `a → b` is written `!a | b`.

## How to reproduce

From a fresh clone of `main` (pnpm 8.15.0 and Node 22, as CI uses):

```sh
pnpm install --frozen-lockfile
pnpm stress:cgm                                     # builds dialect, goal-language, goal-tree and lib, then runs the checks and reference rows
node scripts/cgm-stress/run.cjs --strict            # the same, exiting non-zero on any failure (lib already built)
node scripts/cgm-stress/run.cjs --strict --oracle   # adds DLV 2.1.2 and z3 in Docker
```

- **Docker** is needed only for `--oracle`. `docker/dlv/run.sh` builds `goal-controller/dlv-oracle` once (cached) for `linux/amd64` and downloads DLV from the DLV system's release page during the build, so the first oracle run needs network access. Nothing is installed on the host.
- **Results** go to `.cache/cgm/results/`: `SUMMARY.md` (also printed to stdout), one JSON per seed, and `references.json` (reference and oracle rows). The oracle's inputs and outputs go to `.cache/cgm/jobs/` and `.cache/cgm/oracle/`.
- **A pass** is a `SUMMARY.md` with ✅ in every cell of the seed table, every reference row and every oracle row, and exit code 0 under `--strict`. Without `--strict` the script always exits 0. Without `--oracle` the oracle section reads "Not run: pass `--oracle` (Docker)."

## What was verified

| Check | Compares | How | Gate or informational |
|---|---|---|---|
| import | each seed's piStar file | `parsePistar` with its metamodel block, then `cgmAnalysisModel` | Gate (`--strict`) |
| checks | the model against the dialect's rules | `cgmProblems` returns nothing (monitorable contexts, `activation` on roots only, `opposite` needs `context`, readable formulas) | Gate |
| notation | the Notation view's text against the model | `notationEdits` gives no edit and `documentDiagnostics` no diagnostic | Gate |
| resources | situations and relations | the project-resource parsers report no diagnostic | Gate |
| dlv | `reContextDlv` output against `reference/*.dlv` | byte-for-byte, Code 2 per seed and Code 3 per situation | Gate |
| analyses | the four analyses on each seed | run without error; variant and case counts are printed, not compared | Gate (runs); counts informational |
| R1, R2, R3, R4a, R4b, IST-Ex1 | engine output against the papers' results | exact equality of task sets, costs, scores, context text and conflicts | Gate |
| E-Fig13-noncore, E-Ex1 | engine output against the formula, paper's value beside it | exact equality with the formula's value | Gate (on the formula's value) |
| dlv-&lt;seed&gt; | DLV's answer sets of Code 2 against `cgmVariants` | each variant as its element and context atoms, compared as sets | Gate (with `--oracle`) |
| dlv-costs-all, dlv-costs-answer | DLV's Code 4 totals against D11's pairwise rule | `total(340)` and `total(215)` | Gate (with `--oracle`) |
| z3 | every satisfiable, equivalent and implies verdict against z3 | SMT-LIB 2 over boolean atoms, same assumptions | Gate (with `--oracle`) |
| Core gate | core packages free of engine names | grep in [#151](https://github.com/vieirin/goal-controller/issues/151)'s gate | Reported on [#157](https://github.com/vieirin/goal-controller/issues/157), not in the script |

## Results

From [#157](https://github.com/vieirin/goal-controller/issues/157), produced by `node scripts/cgm-stress/run.cjs --strict --oracle` at commit `4c36c251` on `vn/contextual-goal-models` (2026-10-15), before the merge into `main`. Two later changes touch the seeds and analyses, PR [#159](https://github.com/vieirin/goal-controller/pull/159) and PR [#302](https://github.com/vieirin/goal-controller/pull/302), and no results table was recorded after them. CI runs `--strict --oracle` on every change that affects the engine, so the gated rows below are re-checked there; the variant and case counts are printed, not asserted.

**Per seed.**

| Seed | Import | Checks | Notation | Resources | DLV writer | Variants | Analysis cases |
|---|---|---|---|---|---|---|---|
| museum-guide | ✅ 88 elements, 46 links | ✅ none | ✅ | ✅ 1 situation, 1 relations file | ✅ 2 programs | 160 | 3 ranked, 62 unadoptable, 80 core/non-core, 1 minimum-cost |
| museum-guide-costs | ✅ 35 elements, 33 links | ✅ none | ✅ | ✅ 1, 1 | ✅ 2 programs | 13 | 3 ranked, 0 unadoptable, 10 core/non-core, 1 minimum-cost |
| smart-home | ✅ 71 elements, 38 links | ✅ none | ✅ | ✅ 1, 1 | ✅ 2 programs | 168 | 2 ranked, 72 unadoptable, 88 core/non-core, 1 minimum-cost |

**Reference results.**

| Row | Result | Paper | Ours |
|---|---|---|---|
| R1 | Fig. 13, minimum-cost tasks (§5.3) | tasks {T1,T4,T5,T7,T8,T9}, cost 215, implements {V2,V5,V6}; all tasks 340 | ✅ exact; core groups {V1–V4}, {V5}, {V6} |
| E-Fig13-noncore | Fig. 13's non-core variants | NV1 {T6,T10}, NV2 {T6,T11}, "replaced by V2" | ✅ the formula gives 7 non-core variants, each replaced by V5 {T5,T8,T9} or V6 {T7,T8,T9} |
| R2 | Code 3, best variant (§4) | G10's variant 4, G11's −2 | ✅ exact: {T5,T8,T9} 4; {T5,T10} and {T5,T11} −2 |
| E-Ex1 | Example 1 (§4): C14 false, comfort 4, well informed 3 | v′ (in person) 1, v″ (by call) −1, v′ chosen | ✅ the formula gives in person −1, by call +1, so by call is chosen |
| R3 | Fig. 3, a variant's context | C0 ∧ ¬C2 ∧ ¬C3 ∧ C1 ∧ C6 ∧ C10 ∧ C11; C14 decides quality | ✅ exact |
| R4a | Example 2 | under wp8.1 → ¬wp7.1, C7 → ¬C8 | ✅ the implication holds; all 32 variants with C7 ∧ C8 unadoptable |
| R4b | Example 3, Fig. 9 | the variant is unsatisfiable through C7 against C1 | ✅ C0 ∧ C2 ∧ C7 ∧ ¬C8 ∧ C3 ∧ C1 ∧ C4 ∧ C9 unsatisfiable; conflict `!F7.1 \| !F1.1` |
| IST-Ex1 | IST 2013 Example 1, Fig. 6 | ϕ1 ∧ ϕ7 is inconsistent | ✅ all 72 variants with ϕ1 ∧ ϕ7 inconsistent |

**Oracle (`--oracle`).**

| Check | Result |
|---|---|
| DLV answer sets of museum-guide's Code 2 = enumerator's variants | ✅ 160, equal |
| … museum-guide-costs | ✅ 13, equal |
| … smart-home | ✅ 168, equal |
| DLV Code 4 total, all of Fig. 13's tasks | ✅ total(340) |
| DLV Code 4 total, Fig. 13's answer | ✅ total(215) |
| z3 re-checks every verdict the analyses take | ✅ 3439 agree: 341 satisfiable, 29 equivalent, 3069 implies |

**Gates reported on [#157](https://github.com/vieirin/goal-controller/issues/157)** (at `4c36c251`): the core-name grep finds only `docs/cgm.md` and `grl.md`'s jUCMNav Smart Home; the language snapshot is byte-identical to main's `e7c5a93c`; `stress:goda` 8/8, `stress:grl --strict`, `stress:istardt` and `stress:tropos4as` pass; root `pnpm test` green with 739 lib tests; UI `tsc --noEmit` clean.

## Findings

**Mapping decisions** (final state of the decision log on [#151](https://github.com/vieirin/goal-controller/issues/151)):

| Decision | Final state |
|---|---|
| D2, D3 | Contexts, statements and facts are model elements; variation-point formulas are the goal language's `assertion`, implication written `!a \| b` with no new operator |
| D7, D8 | The solver is pure TypeScript (Tseitin + DPLL, about 200 lines); `logic-solver` was rejected. `variantsOf` reads the `AnalysisModel`; comparisons and calls are opaque atoms, so "unsatisfiable" stays sound |
| D9 | The papers' labels are ids: `G1`, `T1`, `C1` (IST's ϕ1 is `C1`), `ST1`, `F1`; per-context world predicates keep their number (`F7.1`, Fig. 4's `wp1`/`wp2` as `F1.1`/`ST1.2`); a dependency is `G3` → `G3.1` (dependum) → `G3.2` (dependee's goal); softgoals are `SG1` in their text only. D9's amendment (no dotted ids) was withdrawn once [#154](https://github.com/vieirin/goal-controller/issues/154) merged |
| D10 | iStar 2.0 and istar-ts allow one contribution link per pair, so Table 1's "negatively iff Cj" is a property on the same link: `context` (label applies) and `opposite` (opposite label applies), e.g. `{context = C14} {opposite = !C14}` |
| D11 | Fig. 13's `Include` and `Intersect` are extension links task → task (`cgm.IncludesLink`, `cgm.IntersectsLink` with `amount`); a set's cost is Σ cost minus every pair's overlap |
| D12 | The DLV writer is a lib function, not an engine output, because an engine either writes files or analyses |
| D13 | `activation` is the root's guard; a link's `context` is its guard; a dependency's `context` sits on the depender → dependum link and the walk follows into the dependee's goal; contribution contexts are never guards, only §4 reads them |
| D14 | §4's percentages count contributions from the variant's goals and tasks that apply in the situation. §5.2 follows Def. 8; Fig. 10's lines 9–14 read the reverse, so `temp` is read as the implying group, which makes the figure agree with the definition. §5.3 follows Fig. 12 with D11's cost; ties go to the first minimum |
| D15 | `situations/*.json` and `relations/*.json` as above |
| D16 | A dependency is an alternative (`or`), so its context is a required context. With iStar's default `and`, Fig. 13 would have 14 variants instead of 13 |

**Seed equivalence.** All three seeds were judged **equivalent** to their figures against crops of REJ 2010 Figs. 2, 4 and 13 and IST 2013 Fig. 1, Table 2 and Fig. 2. The accepted readings are listed in each README: a contribution's sign is its mark, not its line style; Code 3's situation adds C6, C10, C12 and C15 to make the G10/G11 fragment applicable; Fig. 13's unlabelled task is `T12`; `[v]` is written `(v)`; smart-home's `F7`/`F7.1` and `F10`/`F10.1` are unrelated facts.

**Errata in the papers** (the engine follows the formula):

- REJ Example 1 scores in person −1 and by call +1, not 1 and −1 as printed.
- Fig. 13 lists 2 non-core variants "replaced by V2"; there are 7, each replaced by V5 or V6.
- Fig. 13's text says `Intersect(T4, T8, C)`, the figure `Intersect(T4, T9, 30)`; the result is the same.
- Fig. 13's overlaps are not a resource decomposition: T4 shares 90 of its cost of 80, so Code 4 needs a negative own resource for 340 to come out.
- Fig. 4's α and IST Fig. 2's ϕ1 each lack a parenthesis; tests check the restored formulas against the trees.
- IST §4.1's "wp7.1 → ¬wp10.1" should be wp7.2.

**Framework changes forced.**

- **`!` negates its operand** (PR [#154](https://github.com/vieirin/goal-controller/issues/154)). Before it, `!` negated everything after it, so `!C13 | C12` read as `!(C13 | C12)`. Now `!a & b` is `(!a) & b`, as PRISM reads it.
- **Dotted ids of any prefix are names in conditions** (PR [#154](https://github.com/vieirin/goal-controller/issues/154)). Before it, `F7.1` and `ST1.2` did not read in an assertion; this is why D9 was briefly amended.
- **Variants, the solver and selection cases** ([#152](https://github.com/vieirin/goal-controller/issues/152)): `variantsOf`, `satisfiable`/`implies`/`equivalent`, and `AnalysisResult` cases with `selection` and `summary`, with a searchable case picker.
- **Link-line gaps found by the seeds** ([#152](https://github.com/vieirin/goal-controller/issues/152) item 4): a contribution's link line to a quality was written by `notationDocument` but rejected by `documentDiagnostics` ("No element SG2"), and a dependency's link line could not be written at all because `goalView` omits dependums. Both were fixed in [#152](https://github.com/vieirin/goal-controller/issues/152), and all three seeds now round-trip with no diagnostic.

**Against [#28](https://github.com/vieirin/goal-controller/issues/28)'s predictions.** [#28](https://github.com/vieirin/goal-controller/issues/28) listed contextual goal models under item 4 (a context-condition language with a keyword prefix); the plain `assertion` sufficed. Item 15 (an importer) does not apply, since there is nothing to import.

**Still open.**

- IST 2013's conflict analysis (task effects, §4.2) and SoSyM 2013's deployment analyses (D6).
- No importer: RE-Context's sources and models never surfaced.
- REJ §6.2's weighted and temporal support; a statement is replaced by its supporting formula.
- Scale: REJ's museum case has 324,000 variants; enumeration is capped at 20,000 per root (`VARIANT_LIMIT`) and Fig. 12's product at 10⁶ combinations.
- The DLV writer is not an engine output (D12).
- GODA is not run on these models (D5); `docs/cgm.md` gives the mapping instead.

## Related

- [GODA-MDP](Stress-Test-GODA-MDP)
- [SA-BSN](Stress-Test-SA-BSN)
- [GRL](Stress-Test-GRL)
- [iStar-DT](Stress-Test-iStar-DT)
- [Tropos4AS](Stress-Test-Tropos4AS)
- [Stress tests](Stress-Tests)
- [Verification](Verification)
