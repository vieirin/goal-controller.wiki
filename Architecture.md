# Architecture

## Packages

A pnpm monorepo. Dependencies go one way:

`dialect` → `goal-language` → `goal-tree` → `lib` → `ui`

| Package | What it is |
|---|---|
| `@goal-controller/dialect` | A dialect as data: element kinds, enabled operators, constructs, value types, checks by name. No code per dialect. |
| `@goal-controller/goal-language` | The one Langium grammar every dialect is written in, its parser, the operator catalog, the dialect-aware validator and the language server (`/lsp`, `/worker`, `/light` without the parser). |
| `@goal-controller/goal-tree` | The typed goal tree: `Model.load`, `GoalTree.fromModel(model, mapper)`, queries, the engine mapper, the view the editors share. Built on `@istar-ts/core` (the iStar metamodel and piStar files). |
| `@goal-controller/lib` | The engines (definition, mapper, checks, template, project resources), the definition pool, the CLI. |
| `@goal-controller/ui` | The Next.js workbench: istar-ts canvas and palette, inspectors, Notation and resource tabs on CodeMirror, output tabs, projects. Exported statically. |

## Data flow

```mermaid
flowchart LR
  F["model file<br/>(piStar JSON)"] --> P["istar-ts parse"]
  P --> M["engine mapper<br/>(typed properties)"]
  N["notation text<br/>[G2;G3]"] --> L["goal-language parser"] --> M
  M --> T["GoalTree"]
  T --> G["engine template"]
  G --> O["generated output<br/>(PRISM, SLEEC, .rannot, GODA)"]
  O -. "model checking, outside the browser" .-> C["PRISM / Storm in Docker"]
  R["project resources<br/>(variables.json, world.xml, domain.hddl, …)"] --> Pool["definition pool"]
  T --> Pool
  Pool --> D["language services in every tab:<br/>diagnostics, go-to-definition, rename"]
  T --> K["engine checks"] --> D
```

Two phases per engine: the **mapper** reads the model's custom properties, and the notation the goal-language parser read, into typed fields at tree-construction time, so a template never parses text; the **template** queries the typed tree and writes the output. Checks run on the tree (the engine's) and on the pool (cross-file) and surface as problems anchored in the diagram, the Notation tab or a resource tab.

## The workbench

- **Modes** (`edgev2`, `edge`, `sleec`, `mutrose`, `goda`, `pistarext`, `pistar`) select the engine or dialect. The mode is stored in the file's custom properties. `?mode=` in the URL preselects an engine mode (`edge`, `edgev2`, `sleec`, `mutrose`, `goda`; the legacy `prism` means `edge`).
- **Projects**: a manifest (`project.json`: dialect, options, models, project resources, outputs). A single model file is an implicit one-model project. Stores: a single file, a folder (File System Access API), OPFS with zip import/export (Safari, Firefox), and a read-only GitHub store for the examples.
- **Language services** are multiplexed per document: the goal language server (a Web Worker) for the Notation tab, the engine's checks for the diagram, and the definition pool for every tab of a project whose engine registers one (MutRoSe today; the Edge and GODA pools exist in the library and are not registered yet).
- **Deployment**: `next build` with `output: 'export'`. GitHub Pages deploys `packages/ui/out` on every push to `main` with `NEXT_PUBLIC_BASE_PATH=/goal-controller` and the examples pinned to the deployed commit; Vercel serves the same build at goal-controller.vercel.app, fetching examples from `main`.

## Engine layout in the repo

```
packages/lib/src/engines/<engine>/
  definition.ts        elements, operators, properties, checks, project resources (data)
  mapper / template    the two phases
  checks.ts            model checks
  files/*.ts           pool declarations (parser + schema + annotations)
  pool/                kinds, cross-file checks, messages
  language/, hddl/     Langium grammars the engine ships (MutRoSe)
```

The core (`packages/lib/src/pool`, `goal-language`, `goal-tree`) contains no engine name; a new dialect plugs in without a core change.
