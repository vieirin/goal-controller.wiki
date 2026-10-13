# Definition Pool

A project is several files in several formats that name each other: the goal model, an HDDL domain, a world XML, a configuration JSON, a `variables.json`. The definition pool reads them as **one language**: every name has one definition site and its references, and every tab gets the same services.

## What you get in every tab

| Service | Key |
|---|---|
| diagnostics: unresolved, ambiguous, duplicate, unused (opt-in), schema and syntax errors, the engine's cross-file checks | as you type |
| go-to-definition | F12 or Mod-click |
| find references | Shift-F12 |
| rename, across files, with conflict detection | F2 |
| hover: kind, type, owner, definition site | |
| completion of names by kind | |

Examples: from `hddl_var` in the configuration to the parameter in the `.hddl` file; from a type in the goal model to the world class; renaming a world class rewrites the model, the configuration and the world.

## MutRoSe's four files, and the checks that span them

```mermaid
flowchart LR
  GM["goal model<br/>tasks, variables, OCL conditions"]
  H["HDDL domain<br/>tasks, parameters, types"]
  W["world XML<br/>classes, attributes, instances"]
  C["configuration JSON<br/>type and variable mappings"]
  GM -- "task name → HDDL task<br/>unknown-hddl-task, unused-hddl-task" --> H
  GM -- "types, OCL paths → classes, attributes<br/>no-instances" --> W
  C -- "task_id, gm_var<br/>unknown-mapping-task,<br/>unknown-mapping-variable, unbound-param" --> GM
  C -- "hddl_type, hddl_var<br/>unknown-mapping-type, hddl-var-not-param" --> H
  C -- "ocl_type, location_types<br/>unknown-mapping-class" --> W
  C -. "hddl_var is resolved via the task_id's HDDL task" .-> H
```

An arrow is "names something defined in"; its label lists the fields that refer and the checks that report on that edge. Two labels read in the other direction: `unused-hddl-task` reports an HDDL task no goal-model task names, and `unbound-param` reports a goal-model task's `Params` variable that the configuration's `var_mapping` doesn't bind. The dotted edge is the dependency between edges: `hddl_var` is looked up among the parameters of the HDDL task that the mapping's `task_id` leads to.

## How an engine declares its files

An engine never parses a file, emits facts or resolves a name. Per file it declares a parser from a fixed set (JSON, XML, YAML, the goal model, or a Langium grammar), a Zod schema describing the file, and annotations on the schema saying what the file defines and what it refers to:

```ts
export const configuration = defineFile({
  kind: 'configuration',
  parser: json,
  schema: z.looseObject({
    var_mapping: z.array(z.looseObject({
      task_id:  z.string().check(refersTo('gm.task', 'global')),
      map: z.array(z.looseObject({
        gm_var:   z.string().check(refersTo('gm.variable', 'global')),
        hddl_var: z.string().check(refersTo('hddl.param', scope.leadsTo('hddlTask', '../task_id'))),
      })),
    })),
  }),
});
```

- `defines(kind)` marks a value as a definition; `refersTo(kind, scope)` as a reference.
- Scopes are a closed set: `'global'`; `scope.owner(path)`, among the members of what a sibling resolves to; `scope.leadsTo(name, path)`, among the members of what a sibling's definition *leads to* by a named relation that another file declared.
- A relation is declared where its evidence is written: a goal-model task's name refers to the HDDL task its first word names, and `leadsTo('hddlTask')` records that the task leads to it.
- For Langium files, the grammar's cross-references are the `refersTo` and its named rules the `defines`; the engine adds a kind catalogue and the scopes the grammar can't say.
- Checks that the generic diagnostics can't express are TypeScript functions over the typed, resolved pool.

The full protocol, with the path rules and the decisions, is `packages/lib/src/pool/README.md`. A toy dialect (one JSON file and one Langium model) gets every service from a 55-line declaration and is the test that the core knows no engine.

## Design notes

- Resolution runs in the editor's worker, memoised per document; stale results are dropped.
- The protocol is a small fragment of the scope-graph model of name binding (two edge labels: owner and a declared relation; nearest owner first, then global). Imports and shadowing precedence are not modelled; the modelling projects here don't need them.
- "Link" is avoided for the relation because an *iStar link* (refinement, contribution, qualification, dependency, needed-by) is a model element; a pool relation is a derived edge between two definitions and is never drawn.
