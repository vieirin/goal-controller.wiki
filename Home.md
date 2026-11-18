# goal-controller

**One goal model, many generated artefacts.** A goal model (iStar 2.0 with typed annotations) is the single source of truth for a self-adaptive or robotic system. goal-controller parses it into a typed goal tree and lets *engines* turn that tree into something a tool can run: PRISM controllers (Edge, EdgeV2), GODA-MDP models, SLEEC rules, or MutRoSe's runtime annotation. A browser workbench edits the model, checks it as you type, and shows the generated output next to it.

- **Live workbench:** https://goal-controller.vercel.app (also published on GitHub Pages from `main`)
- **Repository:** https://github.com/vieirin/goal-controller
- **Research background:** EDGE goal controllers (FormaliSE 2023), the edgev1 dissertation, and the MutRoSe and GODA-MDP tools from LES/UnB.

## Where to start

| You want to… | Read |
|---|---|
| see what it does in two minutes | [Demos](Demos) |
| install and run it locally | [Getting Started](Getting-Started) |
| know what each engine reads and writes | [Engines](Engines) |
| write a model in the notation | [Goal Language](Goal-Language) |
| do a specific task (generate, convert, open a project) | [How-To](How-To) |
| add an engine, step by step with code | [Tutorial: a toy engine](Tutorial-A-Toy-Engine) |
| study MDA and metamodelling on the way to defining a KAOS-based SLEEC model (students, in Portuguese) | [Guia de estudo: da MDA ao seu próprio modelo](Guia-de-estudo-MDA-e-sleec-kaos) |
| open an existing example | [Examples](Examples) |
| understand cross-file checks, go-to-definition, rename | [Definition Pool](Definition-Pool) |
| know what is and isn't supported | [Supported and Limitations](Supported-and-Limitations) |
| understand the packages and data flow | [Architecture](Architecture) |
| see how the generators are verified | [Verification](Verification) |

## Capabilities at a glance

| Capability | Status |
|---|---|
| iStar 2.0 editing in the browser (istar-ts canvas, palette, typed inspector), piStar-compatible files | ✅ |
| Five engines: Edge, EdgeV2 (PRISM DTMC with rewards), SLEEC, MutRoSe (runtime annotation), GODA (PRISM MDP + PCTL + formulas) | ✅ |
| One Langium grammar for every dialect's notation, with per-engine operator sets and diagnostics | ✅ |
| Notation language server for every engine: diagnostics, completion, hover, go-to-definition | ✅ |
| Cross-file definition pool with references and rename in every tab (goal model ↔ HDDL ↔ world XML ↔ configuration JSON) | ✅ MutRoSe in the workbench; Edge and GODA pools in the library, not yet wired |
| Projects: a manifest, resources, outputs; folder access (File System Access API) or OPFS with zip import/export | ✅ |
| Output tabs with module outline, diff against an earlier output, trace from PRISM line to model node | ✅ |
| Conformance harness against the EDGE reference encoding (324/324 structurally identical, 5,957/5,957 properties) | ✅ |
| GODA byte-for-byte parity with upstream on its seven example models | ✅ |
| CLI generation | Edge v1 only |
| Model checking in the browser | ❌ (PRISM/Storm run in Docker) |

## Status

Active, October 2026. The default branch is `main`; CI runs the full test suite and a PRISM compile check on every push. See [Supported and Limitations](Supported-and-Limitations) for the open items per engine.
