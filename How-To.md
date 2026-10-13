# How-To

## Generate PRISM from the command line

Edge v1 only:

```bash
pnpm run build:lib
make run FILE=examples/edge/simpleChoice.txt      # writes output/simpleChoice.prism
```

A regeneration keeps the System module's transitions from the earlier `output/<name>.prism`, so hand-edited system dynamics survive. The interactive CLI turns that off with `--clean`:

```bash
make cli                                          # menu: run a model, set variables, dump the tree
node packages/lib/out/cli.js --clean              # same, without preserving the System module
node packages/lib/out/cli.js --achievability-space=4   # or ACHIEVABILITY_SPACE=4 (make cli passes 4)
MODE=last node packages/lib/out/cli.js            # rerun the last model without prompting
```

The CLI reads the model's variables from `input/<model>/variables.json`.

## Generate with any engine

Open the model in the workbench, pick the mode in **Model settings**, and read the **Output** tab. **Generate now** is ⌘↵; **Live** regenerates on every edit. **Download** saves one file, **Download all** a zip, and **Save the output in the project** writes it under the project's `out/` folder (on disk for a folder project, in browser storage otherwise).

## Open a project

- **Examples**: the Explorer lists every example in the repository at the deployed commit.
- **Open folder…** (Chrome, Edge): a folder with a `project.json`, or a folder of models. Edits are saved back to disk.
- **Safari, Firefox**: the workbench keeps the project in browser storage; use zip import and export to move it.
- **A single model file** is an implicit project; it becomes a `project.json` project when you add a second file (a resource, an output).

`project.json` (this is `examples/projects/medicine-delivery`'s; `options` and `outputs` entries are optional, and saved outputs live under `out/`):

```json
{
  "version": 1,
  "dialect": "mutrose",
  "models": [{ "path": "gm/MedicineDelivery.txt" }],
  "projectResources": {
    "world": "knowledge/world_db.xml",
    "hddl": "hddl/domain.hddl",
    "configuration": "configuration/configuration.json"
  },
  "outputs": []
}
```

## Convert a model to another engine

**Convert to** in the top bar. The dialog checks the model against the target definition and lists what doesn't fit (unknown properties, operators the engine doesn't have, a notation that disagrees with the diagram). You can convert anyway and fix the items in the model afterwards; the button is disabled only when the conversion itself fails. The mode is recorded in the file, which stays a piStar file.

## Use the language services

| Action | Key |
|---|---|
| go to definition | F12, or Mod-click |
| find references | Shift-F12 |
| rename | F2 |
| completion | type; names are offered by kind |
| hover | pointer |

In the Notation tab, the goal language server gives diagnostics, completion, hover and go-to-definition for every engine. The cross-file services (references, rename, the keys above in the JSON, XML and HDDL tabs) come from the [definition pool](Definition-Pool), which the workbench currently wires for **MutRoSe projects only**; the Edge and GODA pools exist in the library and are not yet registered in the UI. Problems are listed in the bottom panel with their file and position; clicking one opens the tab.

## Write a model in the notation

See [Goal Language](Goal-Language). The Notation tab and the diagram are two views of the same model: an edit in one shows in the other, and a bracket that disagrees with the diagram's refinement is reported, not silently applied.

## Run the conformance harness or the GODA stress test

See [Verification](Verification).

```bash
pnpm stress:goda
cd experiments/edgev2-conformance && python3 run.py --check --timeout 120
```

## Snapshot every example's notation and outputs before a change

```bash
pnpm run build:lib && pnpm snapshot:language /tmp/before
# make the change, rebuild
pnpm snapshot:language /tmp/after && diff -r /tmp/before /tmp/after
```

## Regenerate the grammars

```bash
pnpm --filter @goal-controller/goal-language generate      # the goal language
pnpm --filter @goal-controller/lib generate:mutrose         # MutRoSe's property language
pnpm --filter @goal-controller/lib generate:hddl            # HDDL
```

## Add an engine

Step by step with code: [Tutorial: a toy engine](Tutorial-A-Toy-Engine). The repo's guide is `packages/dialect/docs/adding-an-engine.md`. In outline:

1. **Definition** (`engines/<engine>/definition.ts`): element kinds, operators and constructs, properties with value types, checks by name, project resources. This drives the palette, inspector and Notation view.
2. **Mapper**: `createEngineMapper({ dialect, allowedGoalKeys, allowedTaskKeys, mapGoalProps, mapTaskProps, afterCreationMapper })` turns custom properties into typed fields.
3. **Checks** on the tree, and **pool declarations** (`files/*.ts`) if the engine reads other files.
4. **Template**: query the typed tree, write the output.
5. **Register** in `packages/lib/src/index.ts` and `packages/ui/lib/workbench/engineDialects.ts`, and add an example under `examples/<engine>/` (the Explorer indexes it at the next build; an unpushed example 404s in the deployed workbench).

Patterns to copy: SLEEC (properties only), EdgeV2 (notation), piStar-ext (a dialect without generation).

## Deploy the workbench

```bash
pnpm run build:lib && pnpm --filter @goal-controller/ui run build     # static export in packages/ui/out
```

`NEXT_PUBLIC_BASE_PATH` sets the base path (GitHub Pages uses `/goal-controller`); `NEXT_PUBLIC_EXAMPLES_REF` pins the commit examples are fetched from (GitHub Pages sets it to the deployed commit; otherwise `main`). Pushing to `main` deploys to GitHub Pages; Vercel builds the same.
