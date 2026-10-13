# Supported and Limitations

## Matrix

| | Edge | EdgeV2 | SLEEC | MutRoSe | GODA | piStar-ext |
|---|---|---|---|---|---|---|
| Diagram editing, typed inspector | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Notation tab (RT brackets, property lines) | ✅ | ✅ | properties only | ✅ | ✅ | ✅ |
| Generation | PRISM dtmc | PRISM dtmc + rewards | `.sleec` | `.rannot` | PRISM MDP + PCTL + formulas | none |
| CLI | ✅ (v1) | ❌ | ❌ | ❌ | ❌ | ❌ |
| Project resources | `variables.json`, props | `variables.json`, props | ❌ | world XML, HDDL, configuration | ❌ | ❌ |
| Typed assertions (variable types from a file or first use) | library only | library only | | OCL typed by the world | library only | |
| Cross-file pool services in the workbench | not wired | not wired | | ✅ | not wired | |
| Verified against a reference | partly (dissertation models) | ✅ 324/324, 5,957 properties | | 17 MutRoSe-Docs models pass the model checks | ✅ byte for byte, 7 models | |

"Library only" and "not wired": the Edge and GODA definition pools (typed assertions, first-use variables, references, rename) are implemented and tested in `@goal-controller/lib`, but the workbench registers a pool for MutRoSe only. Tracked in #86.

## Known limitations

**Language**
- Spaces inside a bracket are an error unless the dialect ignores them (GODA does; Edge doesn't).
- Names on an id line can't contain digits, except in GODA.
- See the ANTLR divergences in [Goal Language](Goal-Language).

**Edge / EdgeV2**
- The CLI covers Edge v1 only; `--clean` works in the interactive CLI (`node packages/lib/out/cli.js --clean`), not in the plain `index.js` entry point.
- The System module's dynamics are hand-written in the generated PRISM and preserved across regenerations; they are not derived from the model.
- The conformance harness compares guards on random states (400 per guard), which is strong evidence, not a proof.

**MutRoSe**
- Only the `-v` runtime annotation is produced; the decomposition itself is not run.
- `forAll` goals are not expanded; the mapper lacks the model; check messages cover the whole field; the decomposer's quirks are ported as they are.

**GODA**
- Only `DM` is enabled; the other RT operators are reported in GODA models.
- Resources and qualities are read and left out.
- Java HashMap treeification is not modelled; `eval_formula.sh` needs `bc`.

**Definition pool**
- Only the open model is indexed, as one document.
- Goal-model structure (a parent's scoped ids, notation children) is being added (issue #87). Ids scoped by their goal already work in the editors.
- Imports and shadowing precedence are not modelled.

**Projects**
- Two models whose outputs share a file name replace each other.
- Multi-model projects are partly done; workspace-wide language services and experiments-as-projects are not.

**Workbench**
- Folder access needs Chrome or Edge; other browsers use in-browser storage with zip import/export.
- No model checking in the browser; PRISM and Storm run in Docker.

## Where the open items are tracked

Issues on the repository: #86 (definition-pool follow-ups), #87 (goal-model structure), #58 (native numbers and `!=` in assertions for every dialect), #28 (stress-test dialects and what the framework is missing for each).
