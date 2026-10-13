# Examples

All of these are in the repository and in the workbench's Explorer under **Examples**. A folder with a `project.json` is a project with resources and outputs; a loose `.txt` model opens as a one-model project.

## Projects

| Project | Engine | Files |
|---|---|---|
| `examples/projects/medicine-delivery` | MutRoSe | `gm/MedicineDelivery.txt`, world XML, HDDL domain, configuration JSON |
| `examples/projects/tas3-edgev2` | EdgeV2 | `goalModel_TAS_3_.txt`, `variables.json`, `props/goalModel_TAS_3.props` |

## GODA-MDP (`examples/goda/`)

Seven projects from lesunb/pistarGODA-MDP (included with the permission of LES/UnB), each with upstream's reference output (`.nm`, four `.pctl`, `eval_formula.sh`, `reliability.out`, `cost.out`).

| Project | What it exercises | Generator variant |
|---|---|---|
| `and` | AND refinement, the smallest case | cc808b6 |
| `or` | OR refinement, the smallest alternative | cc808b6 |
| `dm` | `DM(T1.1,T1.2)` with assertion-trigger contexts | cc808b6 |
| `incompleteness` | the incomplete node `T1.X` | cc808b6 |
| `tas` | DM on goals, assertion conditions, three DM task groups, resources without ids | 5305bc1 |
| `fragmented` | four 10-operand DMs, spaces inside brackets, 4,092 contexts | 5305bc1 |
| `bsn` | the SEAMS 2019 Body Sensor Network exemplar: a 5-operand DM, three-level ids, the same id under different goals | 5305bc1 |

Two loose models, `DroneDelivery.txt` and `LabResults.txt`, sit beside them.

## Edge and EdgeV2

- `examples/edge/`: `simpleAlternative`, `simpleChoice`, `simpleDegradation`, `simpleInterleaved`, `simpleMaintain`, `simpleSequential`, `anotherSimple`, `goalModel_TAS_3_`, `labSamplesWithSideEffect_`, with `props/`. `experiments/` holds ten minimal models and the TAS and lab-samples models with their properties, for the metrics run.
- `examples/edgeV2/`: `EDGEV2.txt`, `EDGE goal snippets.txt`, `simpleChoice`, `simpleChoiceRewards`, `goalModel_TAS_3_` (with an `.expected.txt`), `labSamplesWithSideEffect_`, `experiments/`. `generated/` is the conformance set: 9 reference and 30 free-form models with their summary.

## SLEEC, MutRoSe, piStar-ext

- `examples/sleec/goalModel-sleec.txt`
- `examples/mutrose/MedicineDelivery.txt` and `LabSampleLogistics.txt` (from mutrose-vscode, MIT, © 2025 Caio Peluti)
- `examples/pistar-ext/iStar4RationalAgents.txt`, `minimal.txt`, `stereotypes-and-tags.txt`

## Outside `examples/`

- `dissertationExamples/`: the edgev1 dissertation's models (dual-goal variants, task degradation, interleaved, TAS 1 and 2, lab samples, maintain) with their generated PRISM and properties.
- `old_examples/`: earlier models (BSN, cake baking, edgeModel, edgev2GoalModel), not indexed by the workbench.
- `output/`: committed generated PRISM files from the CLI.
