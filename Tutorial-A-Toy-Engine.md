# Tutorial: a toy engine, step by step

This walks through adding an engine called **mission** that reads two goal properties and two task properties and writes a YAML mission plan. It is the same running example as the repo's guide (`packages/dialect/docs/adding-an-engine.md`) but checked against `main` at e622913f; where the guide and the code disagree, this page follows the code. Budget: an afternoon.

What you write: a **definition** (data), a **mapper** (custom properties to typed fields), **checks**, a **template**, and about fifteen one-line edits in the UI. What you get: palette, inspector, Notation tab, diagnostics, the Output tab and the Explorer entry.

## 0. Pick the pattern

| Your engine needs | Pattern | Copy from |
|---|---|---|
| properties on goals and tasks, text output | properties-only | `packages/lib/src/engines/sleec/` |
| plus ordering or choice among children (`[G1;G2]`) | notation | `packages/lib/src/engines/edgeV2/` |
| new element kinds or stereotypes, no output | dialect | `packages/lib/src/dialects/pistarExt/` |

`mission` is properties-only. Section 6 shows what a notation adds.

## 1. The definition (`packages/lib/src/engines/mission/definition.ts`)

```ts
import { defineDialect, type PropertyDefinition } from '@goal-controller/dialect';
import type { MissionCheckName } from './checks';

/** a property whose `check` must be one of this engine's checks (a typo doesn't compile) */
type MissionProperty = PropertyDefinition<MissionCheckName>;

const DEFAULT_FILL = '#CDFECD'; // istar-ts default green

const goalProperties = [
  {
    key: 'priority',
    value: {
      type: 'enum',
      options: [
        { value: '', label: 'normal (default)' },
        { value: 'high', label: 'high' },
        { value: 'low', label: 'low' },
      ],
    },
    required: 'always',
    help: 'how urgent the goal is',
  },
  {
    key: 'deadline',
    value: { type: 'int', min: 1 },
    applies: { when: { key: 'priority', equals: 'high' } },
    notApplying: 'Only read for high-priority goals (priority is {priority})',
    help: 'seconds until the goal must be achieved',
    check: 'mission.goal.deadline',
  },
] as const satisfies readonly MissionProperty[];

const taskProperties = [
  { key: 'robot', value: { type: 'text' }, input: { placeholder: 'robot id, e.g. r2' }, required: 'always', help: 'who executes it' },
  { key: 'duration', value: { type: 'int', min: 0 }, help: 'expected seconds' },
] as const satisfies readonly MissionProperty[];

export const mission = defineDialect({
  id: 'mission',
  name: 'Mission',                                   // shown in the UI
  elements: {
    goal: { prefix: 'G', fill: DEFAULT_FILL },        // lines read `G1: Name`
    task: { prefix: 'T', fill: DEFAULT_FILL },
  },
  defaultFill: DEFAULT_FILL,
  properties: { goal: goalProperties, task: taskProperties, resource: [], quality: [] }, // every kind, even empty
  propertyLineOrder: ['priority', 'deadline', 'robot', 'duration'],
  indent: '  ',
  problems: {
    notAChild: { severity: 'error', message: 'Not a child of this goal' },
    missingFromNotation: { severity: 'warning', message: 'Missing from the notation' },
    relationMismatch: { severity: 'error', message: '{construct} needs {needs} links, but this goal has {relation} links' },
    notInDiagram: { severity: 'error', message: 'Add this element in the diagram' },
  },
});
```

`defineDialect` freezes the object and throws at load time for what the types can't catch: an operator naming an unknown construct, a `when` on an unknown key, a `propertyLineOrder` that misses a key. Value types available: `enum`, `int`, `number`, `text`, `bool`, `assertion`, `refList`, `pairList`, `annotatedName`, `ocl`. A property can depend on another (`applies`, `required`, or a `ConditionalValue`).

Not in the definition: engine options (they live in the UI, section 4) and the checks' code (next step; the definition only names them).

## 2. Checks (`checks.ts`)

```ts
import { checks, type Check } from '../checks';

const deadline: Check = (raw) =>
  raw.priority === 'high' && !raw.deadline?.trim() ? 'High-priority goals need a deadline' : null;

/** the one place the names are written; `check:` in the definition is typed by them */
export const missionCheckRegistry = checks({ 'mission.goal.deadline': deadline });
export type MissionCheckName = keyof typeof missionCheckRegistry;
```

A `Check` gets the element's raw properties (the value under check already in place, so cross-property rules work) and a context (`self`, `kindOf(id)`, and `elements` when the caller has the whole model). It returns the message or `null`. The goal language runs it when it validates a property line, and the inspector runs it on the field.

## 3. The library: types, mapper, template, exports

`types.ts`:

```ts
export type MissionGoalProps = { priority: 'normal' | 'high' | 'low'; deadline: number | null };
export type MissionTaskProps = { robot: string; duration: number };
```

`mapper.ts`: the keys come from the definition (`propertyKeys`), so they can't drift.

```ts
import { propertyKeys } from '@goal-controller/dialect';
import { createEngineMapper, type GoalTreeType } from '@goal-controller/goal-tree';
import { mission } from './definition';
import type { MissionGoalProps, MissionTaskProps } from './types';

export const MISSION_GOAL_KEYS = propertyKeys(mission, 'goal');   // ['priority', 'deadline']
export const MISSION_TASK_KEYS = propertyKeys(mission, 'task');

export const missionEngineMapper = createEngineMapper<MissionGoalProps, MissionTaskProps, never>()({
  dialect: mission,                 // goal texts are read in this dialect; no parser to write
  allowedGoalKeys: MISSION_GOAL_KEYS,
  allowedTaskKeys: MISSION_TASK_KEYS,
  skipResource: true,               // or allowedResourceKeys + mapResourceProps
  mapGoalProps: ({ raw }) => ({
    priority: (raw.priority || 'normal') as MissionGoalProps['priority'],
    deadline: raw.deadline ? parseInt(raw.deadline, 10) : null,
  }),
  mapTaskProps: ({ raw, name, id }) => {
    if (!raw.robot?.trim()) throw new Error(`Task "${name}" (${id}) needs a robot`);
    return { robot: raw.robot, duration: raw.duration ? parseInt(raw.duration, 10) : 0 };
  },
  // afterCreationMapper: resolve references between nodes once all exist (Edge's dependsOn)
  // allowLeafGoals: true, if a goal may have no children (MutRoSe's Query goals)
});

export type MissionGoalTree = GoalTreeType<MissionGoalProps, MissionTaskProps, never>;
```

`template/index.ts`: query the typed tree, return an `EngineOutput`. One primary file is the common case; GODA shows the multi-file shape.

```ts
import { GoalTree } from '@goal-controller/goal-tree';
import { singleFileOutput, type EngineOutput } from '../../output';
import type { MissionGoalTree } from '../mapper';

export const missionTemplateEngine = (tree: MissionGoalTree): string => {
  const goals = GoalTree.allByType(tree, 'goal');
  const tasks = GoalTree.allByType(tree, 'task');
  return [
    'mission:',
    ...goals.map((g) => `  - goal: ${g.id} # ${g.name}\n    priority: ${g.properties.engine.priority}`),
    'tasks:',
    ...tasks.map((t) => `  - ${t.id}: {robot: ${t.properties.engine.robot}, duration: ${t.properties.engine.duration}}`),
  ].join('\n');
};

export const missionOutput = (tree: MissionGoalTree, { modelName }: { modelName: string }): EngineOutput =>
  singleFileOutput({ id: 'mission', modelName, extension: 'yaml', language: 'text', text: missionTemplateEngine(tree) });
```

`index.ts` re-exports `./checks`, `./definition`, `./mapper`, `./template`, `./types`. Then add a block to `packages/lib/src/index.ts` (GODA's block at lines 139-171 is the model):

```ts
export { mission, missionCheckRegistry, missionEngineMapper, missionOutput, MISSION_GOAL_KEYS, MISSION_TASK_KEYS,
  type MissionCheckName, type MissionGoalProps, type MissionGoalTree, type MissionTaskProps } from './engines/mission';
```

(`packages/lib/src/engines/index.ts` is stale and re-exports only edge and sleec; don't rely on it.)

Build and smoke-test from a script before touching the UI:

```ts
import { GoalTree, Model } from '@goal-controller/goal-tree';
import { mission, missionEngineMapper, missionOutput } from '@goal-controller/lib';
const model = Model.load('examples/mission/first.txt', mission);
const tree = GoalTree.fromModel(model, missionEngineMapper).nodes;   // the node array; the class wraps it
console.log(missionOutput(tree, { modelName: 'first.txt' }).files[0].text);
```

## 4. The UI (`packages/ui`)

Start with step 1; the type-checker then flags steps 2, 3, 4, 12 and the piStar palette switch in step 10. **Steps 6, 7, 13 and 14 do not fail to compile**: their `else` branches fall through to another engine (MutRoSe for transform, Edge for analyze, SLEEC for options). Steps 5, 8, 9 and 11 are new code or optional keys that nothing flags either. Do them all from this list.

| # | File | Edit |
|---|---|---|
| 1 | `lib/types.ts` | add `'mission'` to `TransformEngine` and `TRANSFORM_ENGINES` |
| 2 | `lib/workbench/engineDialects.ts` | `ENGINE_DIALECTS.mission = mission`; `ENGINE_CHECKS.mission = missionCheckRegistry` (typed by the definition's check names); `ENGINE_MAPPERS.mission = missionEngineMapper`; `ENGINE_PROJECT_RESOURCES.mission = {}`; `ENGINE_LABEL.mission = mission.name`; an `ENGINES` entry `{ id: 'mission', label: ENGINE_LABEL.mission, output: 'YAML mission plan', extension: 'yaml', language: 'text', help: '…', hasOptions: false }` |
| 3 | `lib/workbench/edgeProperties.ts` | `PROPERTY_SPECS.mission = specsOf('mission')` (not in the repo guide's table) |
| 4 | `lib/models/knownProperties.ts` | `mission: definedKeys(ENGINE_DIALECTS.mission)` |
| 5 | `services/goalModel.ts` | `parseForMission(json, options = {}) { return this.parseWith(json, missionEngineMapper, options); }` |
| 6 | `services/transform.ts` | a branch before the final `else`: `parseForMission`, then `({ files } = missionOutput(tree, { modelName }))` |
| 7 | `services/analyze.ts` | its branch in the `parsed` ternary |
| 8 | `components/workbench/engines/mission/MissionInspector.tsx` | the whole file: `export default function MissionInspector() { return <DefinitionInspector engine='mission' />; }` |
| 9 | `components/workbench/engines/mission/MissionDiagram.tsx` | copy `goda/GodaDiagram.tsx`: a palette extension that hides the kinds you don't read and gives new elements an id (`nextRtId(model, 'istar.Goal', mission.elements.goal.prefix)`); export `MISSION_PALETTE`; render `<WorkbenchCanvas extensions={MISSION_PALETTE} />` |
| 10 | `engines/ModelDiagram.tsx`, `engines/ModelInspector.tsx`, `engines/pistar/PistarDiagram.tsx` | a `case 'mission':` in each switch (the last returns `MISSION_PALETTE`, for piStar mode's toggle) |
| 11 | `lib/workbench/pistar.ts` | `ENGINE_READS.mission`: the iStar element and link kinds a model converted to it may keep |
| 12 | `components/workbench/engines/shared/inspector.tsx` | `ENGINE_KEYS.mission`: where its keys are declared and mapped (file paths and list names, shown in the inspector's help) |
| 13 | `lib/workbench/projectSettings.ts` | `optionsFor`: a branch returning `{}` (the fallback is SLEEC's options) |
| 14 | `components/workbench/TopBar.tsx` | the options summary and the options cards: a branch, or nothing, for `mission` (the fallback is SLEEC's fluents text) |
| 15 | `services/examples.ts` | `EXAMPLE_ENGINES.mission = 'mission'`, so `examples/mission/` opens in that mode |

The Notation tab appears by itself for a dialect engine (`isDialectEngine`). Engine options, if you need any, go on `TransformOptions` (`lib/workbench/types.ts`) and through steps 13 and 14.

Type-check: `npx tsc --noEmit -p packages/ui/tsconfig.json`.

## 5. An example, a test, and the checks

`examples/mission/first.txt` is a piStar JSON file. The quickest way to make one: open the workbench in `pistar` mode, draw `G1` with two tasks, **Convert to → Mission**, fill the properties in the inspector, save. Commit it; the Explorer indexes `examples/` at the next build, and the deployed workbench fetches examples from GitHub, so an unpushed example 404s there.

In the Notation tab the model reads:

```
G1: Patrol the floor
  priority high
  deadline 600
T1: Scan room A
  robot r2
  duration 120
T2: Scan room B
  robot r2
```

`packages/lib/test/engines/mission/mission.test.ts` (mocha, picked up by `pnpm --filter @goal-controller/lib test`):

```ts
import * as assert from 'assert';
import { describe, it } from 'mocha';
import { join } from 'path';
import { GoalTree, Model } from '@goal-controller/goal-tree';
import { engineOutputProblems, mission, missionEngineMapper, missionOutput } from '../../../src';

const FIRST = join(__dirname, '../../../../../examples/mission/first.txt');

describe('mission: the first example', () => {
  const tree = GoalTree.fromModel(Model.load(FIRST, mission), missionEngineMapper).nodes;
  const output = missionOutput(tree, { modelName: 'first.txt' });

  it('writes one primary yaml file with every task', () => {
    assert.deepStrictEqual(engineOutputProblems(output), []);
    assert.strictEqual(output.files[0].fileName, 'first.yaml');
    assert.match(output.files[0].text, /T1: \{robot: r2, duration: 120\}/);
  });
});
```

Then `pnpm test` from the root (it rebuilds lib first). If you want the engine in the language snapshot (`pnpm snapshot:language <dir>`), add an entry to `scripts/language-snapshot.cjs`; the script lists engines by hand.

## 6. If your engine needs a notation

Add a `notation` block to the definition. Operators come from the goal language's catalog; you only say which ones your engine enables and what construct each means. The grammar is not touched.

```ts
notation: {
  operand: { kinds: ['goal', 'task'], skip: true },
  operators: { '@': 'retry', ';': 'sequence', '|': 'fallback' },   // symbol → construct (or modifier)
  standalone: { '*': 'any' },                                      // `[*]`
  modifiers: {
    retry: { argument: { name: 'retries', value: { type: 'int', min: 1 }, default: '3' },
             label: 'Retry', help: 'retries the first child', appliesTo: ['fallback'],
             action: 'Retry the first child up to {retries} times' },
  },
  constructs: {
    sequence: { label: 'Sequence', help: 'children in order', relation: 'and' },
    fallback: { label: 'Fallback', help: 'first child that succeeds', relation: 'or' },
    any:      { label: 'Any', help: 'whichever' },
  },
  defaultConstruct: { and: 'sequence', or: 'fallback' },
},
```

The mapper then receives `executionDetail` (the parsed bracket, typed by your construct names) in `mapGoalProps`, and the template reads it from the node. `relationMismatch` fires when a bracket's construct disagrees with the diagram's refinement links.

## 7. If your engine reads other files (cross-file services)

Declare the files on the [definition pool](Definition-Pool) and the workbench gives diagnostics, go-to-definition, references and rename across them. The whole declaration for a toy with a JSON file and a Langium model is 55 lines (`packages/lib/test/pool/toy/engine.ts`):

```ts
const shelves = defineFile({
  kind: 'shelves',
  parser: json,
  schema: z.strictObject({
    shelves: z.array(z.strictObject({
      name: z.string().check(defines('toy.shelf')),
      holds: z.array(z.strictObject({
        thing: z.string().check(refersTo('toy.thing', 'global')),
        part: z.optional(z.string().check(refersTo('toy.part', scope.owner('thing')))),
      })),
    })),
  }),
});

const things = defineFile({
  kind: 'things',
  extensions: ['.toy'],
  parser: langium(toyLanguage, {
    kinds: { Thing: 'toy.thing', Part: 'toy.part', Shelf: 'toy.shelf' },
    annotate: { Put: { part: [refersTo('toy.part', scope.owner('thing'))] } },
  }),
});

export const toy = defineEngine({
  files: [shelves, things],
  kinds: {
    'toy.shelf': { label: 'shelf' },
    'toy.thing': { label: 'thing' },
    'toy.part': { label: 'part', scope: 'owner', reportUnused: true },
  },
});
```

With `createPool(poolOf(toy)).update(documents)` (the test adds one check of its own first), it gets, with no parsing or resolution code: "kite is no thing the project defines", "attic is no shelf the project defines", "blue is a part nothing refers to". A check of the engine's own is a function over the typed pool (`pool.definitions('toy.shelf').filter(…).map(shelf => shelf.problem(…))`).

To expose it in the workbench: `export const missionPool = poolOf(missionEngine)` and `ENGINE_POOLS.mission = missionPool` in `engineDialects.ts`. The project resources the files come from are declared on the definition (`projectResources: { plan: { label: 'Plan', format: 'json', path: 'plan/plan.json' } }`) and their parsers registered in `ENGINE_PROJECT_RESOURCES`.

## 8. Pitfalls (from the repo's guide, all still true)

- `properties` must list every kind (`goal`, `task`, `resource`, `quality`), even as `[]`.
- Type the properties with the registry's names; without it a misspelt `check:` is caught only at runtime.
- Derive mapper keys with `propertyKeys()`; hand-typed lists drift.
- Names on lines with ids can't contain digits (`G1: Step 2` is an error) unless the dialect sets `names: 'text'`.
- A notation needs its brackets: `G1: Name [+]`, not `G1: Name +`.
- Don't change `goal.langium` unless you mean to; after a grammar change run `pnpm --filter @goal-controller/goal-language generate` (a test checks the generated files are fresh).
- The UI's `transform.ts`, `analyze.ts`, `projectSettings.ts` and `TopBar.tsx` fall back to another engine silently; add your branches.
