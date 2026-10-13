# Getting Started

## Requirements

- Node 22 (the repo pins 22.6.0 through nvm) and pnpm 8 (`packageManager: pnpm@8.15.0`).
- Docker only if you want to run PRISM or Storm on the generated models.
- Chrome or Edge for folder access in the workbench (File System Access API); Safari and Firefox fall back to an in-browser store with zip import/export.

## Install and build

```bash
git clone https://github.com/vieirin/goal-controller
cd goal-controller
pnpm install
pnpm run build:lib        # dialect → goal-language → goal-tree → lib, in that order
```

## Run the workbench locally

```bash
pnpm run dev:ui           # http://localhost:3000
```

`pnpm run dev` additionally watches the library packages so edits to the grammar or an engine rebuild under the UI.

## Generate a PRISM model from the command line (Edge v1)

```bash
make run FILE=examples/edge/simpleChoice.txt
# equivalent:
node packages/lib/out/index.js examples/edge/simpleChoice.txt
```

The output goes to `output/<model>.prism`. The interactive CLI (`make cli`, or `node packages/lib/out/cli.js --clean --achievability-space=4`) adds a model picker, a variables prompt and a tree dump. Only Edge v1 has a CLI; the other engines run in the workbench.

## Run the tests

```bash
pnpm test                 # builds lib, then tests dialect, goal-language, goal-tree, lib, ui
pnpm lint
```

Optional git hooks (`pnpm setup-hooks`) format and lint on commit, and run the tests before a push.

## Next

- [How-To](How-To) for specific tasks.
- [Examples](Examples) for models to open.
- [Engines](Engines) for what each engine expects in the model.
