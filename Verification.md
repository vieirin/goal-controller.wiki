# Verification

Generated models are checked against independent references, not only compiled.

## EdgeV2 conformance against the EDGE reference encoding

`experiments/edgev2-conformance/` compares EdgeV2's output with the EDGE-XT fuzzer's 300 reference models. The fuzzer is vendored (`reference_fuzzer.py`); the models come from an EDGE-XT checkout next to the repository or `--reference-dir`.

For each reference model the harness rebuilds the fuzzer's goal tree, writes it in EdgeV2 notation, generates with EdgeV2, then compares the structure with the reference PRISM (every guard must agree on 400 random states) and, with `--check`, model-checks the reference PCTL properties with Storm or PRISM in Docker. Per-model results are collected in `SUMMARY.md`.

```bash
docker pull movesrwth/storm:stable
docker build -t prism49 -f experiments/edgev2-conformance/docker/Dockerfile.prism experiments/edgev2-conformance/docker
cd experiments/edgev2-conformance
python3 run.py --check --timeout 120
python3 run.py --reference-filter '*' --freeform 60 --out /tmp/edgev2-full
```

Results before and after the fixes the harness found (`FINDINGS.md`):

| Measure | Before | After |
|---|---|---|
| structurally identical to the reference | 0 / 42 | 324 / 324 |
| loads in PRISM | 0 / 6 | 6 / 6 |
| reference properties hold | | 5,957 / 5,957 |
| P(root) equal to the reference | | 204 / 204 |

The harness exposed eleven classes of encoding defects that "the model compiles" never showed, and four defects in the reference itself that EdgeV2 does not copy (a choice skip guard that can't hold, a hard-coded range, a missing newline in choice properties, a parenthesisation Storm rejects). The guard comparison is probabilistic (random states), not a proof.

## GODA parity with upstream

The full experiment, with results and findings, is [Stress test: GODA-MDP](Stress-Test-GODA-MDP). The other frameworks' rounds are listed under [Stress tests](Stress-Tests).

`pnpm stress:goda` fetches pistarGODA-MDP at a pinned commit, runs the seven example models through the GODA engine and compares: the MDP whitespace-normalised, the PCTL files byte for byte, `eval_formula.sh` as a set, the evaluated formulas, and a build with Storm or PRISM when one is on `PATH`. The other engines are compared against a snapshot baseline so a GODA change can't regress them. Results go to `.cache/goda/results/SUMMARY.md`. Note: the script's `SUPPORTED` list and README still mark Fragmented and BSN as expected failures from before their fixes landed, while the GODA design note records both as byte for byte; the script's list is the stale one.

## Definition-pool oracle

MutRoSe's four-file pool is tested against an oracle of deliberately broken copies of medicine-delivery, one per cross-file check: each must report the same problem at the same location. Edge's typed assertions and GODA's first-use variables have their own cases. The oracle is what let the pool's implementation be replaced twice (hand-written providers, then declarations) without a behaviour change.

## PRISM layout experiment

Semantically identical PRISM programs differ by orders of magnitude in PRISM's symbolic engine depending on module order and granularity: one ChangeManager module ran out of memory where per-task modules ordered children-first built in 0.29 s; Storm was fine with both. EdgeV2's default `taskModules` layout follows from this; `changeManager` is kept as an option. Results: `experiments/edgev2-conformance/results/layout-experiment/`.

## Edge v1 metrics

`make experiment` opens a container with Node, Storm and Python; `make run-experiment` generates the models in `examples/edge/experiments/`, checks their properties with Storm and writes `metrics.csv`. `python3 experiments/plot_metrics.py --save --output-dir result_plots` draws construction time, states, transitions and memory against model size (the committed plots are in `result_plots/`; the default output dir is `plots`).

## CI

- `test.yaml`: `pnpm test` on every push and pull request to `main` or `develop`.
- `prism-test.yaml`: builds a PRISM 4.9 image, generates the TAS model with the CLI, and runs `prism -nobuild` on the committed `output/goalModel_TAS_3.mp` (the committed file, not the freshly generated `.prism`; a known gap).
- `pages.yaml`: builds and deploys the workbench to GitHub Pages from `main`.
- Git hooks (`pnpm setup-hooks`): format and lint on commit; format check, lint and tests before push.
