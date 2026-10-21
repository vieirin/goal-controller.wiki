# Stress tests

A stress test takes one goal-modelling framework from the literature, reads its published models with goal-controller, and reproduces the framework's own results: the reference tool's output, or the paper's figures and tables when no tool survives. Each one answers two questions: can the framework (dialect, goal language, goal tree, engines) express this framework without special cases, and does the engine compute what the reference computes? What the framework had to grow, and what it still can't do, is part of the result.

Each page below is written as an experiment: what was asked, the instruments, how to reproduce it from a fresh clone, what was verified, the results, and the findings.

| Stress test | Framework and reference | Engine | Command | Issues |
|---|---|---|---|---|
| [GODA-MDP](Stress-Test-GODA-MDP) | pistarGODA-MDP (SEAMS 2019): upstream's seven example models and their generated files | `goda` | `pnpm stress:goda` | [#35](https://github.com/vieirin/goal-controller/issues/35), [#34](https://github.com/vieirin/goal-controller/issues/34), [#42](https://github.com/vieirin/goal-controller/issues/42) |
| [SA-BSN](Stress-Test-SA-BSN) | lesunb/bsn's runtime-consumed GODA model, its reliability and cost formulas, and `param.zip` | `goda` | `pnpm stress:goda` | [#94](https://github.com/vieirin/goal-controller/issues/94), [#93](https://github.com/vieirin/goal-controller/issues/93), [#97](https://github.com/vieirin/goal-controller/issues/97) |
| [GRL / jUCMNav](Stress-Test-GRL) | GRL (ITU-T Z.151), evaluated by jUCMNav under strategies | `grl` | `pnpm stress:grl` | [#106](https://github.com/vieirin/goal-controller/issues/106), [#105](https://github.com/vieirin/goal-controller/issues/105), [#111](https://github.com/vieirin/goal-controller/issues/111) |
| [iStar-DT](Stress-Test-iStar-DT) | iStar-DT / DT-Golog (ER 2024, DKE 2026): dtx2dtg's golden pairs and validator | `istardt` | `pnpm stress:istardt` | [#119](https://github.com/vieirin/goal-controller/issues/119), [#117](https://github.com/vieirin/goal-controller/issues/117), [#131](https://github.com/vieirin/goal-controller/issues/131) |
| [Tropos4AS](Stress-Test-Tropos4AS) | Tropos4AS (AAMAS 2009): the goal lifecycle and the paper's trace | `tropos4as` | `pnpm stress:tropos4as` | [#136](https://github.com/vieirin/goal-controller/issues/136), [#134](https://github.com/vieirin/goal-controller/issues/134), [#139](https://github.com/vieirin/goal-controller/issues/139) |
| [Contextual goal models](Stress-Test-CGM) | Contextual goal models (REJ 2010, IST 2013): the papers' results, RE-Context's DLV encoding | `cgm` | `pnpm stress:cgm` | [#153](https://github.com/vieirin/goal-controller/issues/153), [#151](https://github.com/vieirin/goal-controller/issues/151), [#157](https://github.com/vieirin/goal-controller/issues/157) |

The implementation issues carry the [`stress-done`](https://github.com/vieirin/goal-controller/issues?q=label%3Astress-done) label. Each round also has a plan-and-decision-log issue and a results issue, closed once its page was written and kept as the record. The umbrella issue is [#28](https://github.com/vieirin/goal-controller/issues/28).

## How a round is run

1. **Plan.** A decision-log issue names the framework, the reference, the corpus and the oracle's order of authority: the published definition, then the reference tool's output, then pinned tests, then existing code.
2. **Seeds.** Models are committed under `examples/<framework>/` when their licence allows it. Otherwise the harness fetches them at a pinned commit. A seed that reproduces a paper's figure is judged element for element against that figure, and its README records any difference.
3. **Harness.** `scripts/<framework>-stress/` runs the seeds through the built `@goal-controller/lib` (`out/`), compares with the reference, and writes a summary. `--strict` turns expected-pass rows into a failing exit code. `--oracle`, where a harness has it, runs the reference tool itself in Docker.
4. **Results.** The results issue records the final rows at a named commit. Findings that need work become their own issues.

## Not on main

The Secure Tropos / STS-ml round ([#160](https://github.com/vieirin/goal-controller/issues/160)–[#163](https://github.com/vieirin/goal-controller/issues/163), results in [#166](https://github.com/vieirin/goal-controller/issues/166)) was implemented on branches, but its pull requests ([#164](https://github.com/vieirin/goal-controller/pull/164), [#165](https://github.com/vieirin/goal-controller/pull/165), [#167](https://github.com/vieirin/goal-controller/pull/167)) were closed without merging, so it can't be reproduced from `main` and has no page here. The KAOS rounds are still in progress ([#189](https://github.com/vieirin/goal-controller/issues/189)).

See also [Verification](Verification) for the EdgeV2 conformance harness and the definition-pool oracle.
