# Demos

Everything below runs in the browser at https://goal-controller.vercel.app with no install. Each demo names the example to open from the Explorer's **Examples** list and what to look at.

## 1. From a goal model to a PRISM controller (EdgeV2)

1. Open **Examples → edgeV2 → goalModel_TAS_3_**. The diagram is the TAS (Tele-Assistance System) goal model with its RT notation: `[G1#G2]` interleaved, `[G8;G9]` a sequence, `[G14?G15]` a choice, `[G4@2->G3]` a degradation with two retries.
2. The **Output** tab already shows the generated PRISM `dtmc`, one module per task (the EDGE reference layout), with cost and utility rewards.
3. Edit a bracket in the **Notation** tab, for instance change `;` to `#`. With **Live** on, the output regenerates; the **Problems** panel reports a mismatch if the notation no longer matches the diagram's refinement.
4. **Compare**: pick an earlier output in the Output tab's diff view to see what the edit changed.
5. Click a PRISM line: the trace highlights the model node it came from.

## 2. GODA-MDP, byte for byte

1. Open **Examples → goda → bsn** (the SEAMS 2019 Body Sensor Network exemplar).
2. The engine is GODA; the output is `<Actor>.nm`, four PCTL files, `eval_formula.sh`, and the parametric reliability and cost formulas.
3. In the Explorer, **Other files** holds upstream's `reference/` folder (`.nm`, `.pctl`, `eval_formula.sh`, `reliability.out`, `cost.out`). Open the reference `.nm` next to the Output tab: they match. (The Output tab's diff compares earlier runs of the same engine, not reference files; the byte-for-byte comparison is `pnpm stress:goda`, see [Verification](Verification).)
4. Notice the ids: `T1.2` exists under `G3` and under `G4`. GODA scopes ids by their goal, and the workbench keeps both apart.

## 3. MutRoSe: four files, one language

1. Open **Examples → projects → medicine-delivery**. The project has a goal model, an HDDL domain, a world XML and a configuration JSON, each in its own tab.
2. In **configuration.json**, put the cursor on an `hddl_var` value and press **F12**: it jumps to the parameter in the `.hddl` tab. **Shift-F12** lists every reference across the files. **F2** renames a world class in every file that names it.
3. Break something: change a `task_id` to a task that doesn't exist. The configuration tab shows `unknown-mapping-task` at the value, and Problems lists it with its file.
4. The Output tab shows the runtime annotation MutRoSe's decomposer reads, e.g. `(G2;NC(G4;NC(FALLBACK(NC(AT1;AT2),AT3))))`.

## 4. SLEEC rules from goal conditions

1. Open **Examples → sleec → goalModel-sleec**.
2. The Output tab shows `def_start … def_end`, `rule_start … rule_end` and `purpose_start … purpose_end` blocks generated from the tasks' `PreCond`, `TriggeringEvent`, `PostCond` and `TemporalConstraint` properties.
3. Remove one of the four required task properties in the inspector: generation stops with an error naming the task and the missing property. SLEEC has no notation and no language service; its checks are the mapper's.

## 5. Converting a plain piStar model to an engine

1. Open any example, then **Convert to** → **EdgeV2** from the top bar.
2. The convert dialog checks the model against the engine's definition ([engine conformity](Engines#conformity)) and lists what doesn't fit. You can convert anyway and fix the items in the model; the engine is recorded in the file, which piStar still opens.

## 6. piStar-ext as a modelling dialect

1. Open **Examples → pistar-ext → iStar4RationalAgents**.
2. The `pistarext` mode has stereotypes and tags (`<<stereotype>> {tag = value}`) in the Notation tab and a Planning/Plan vocabulary in the palette. It generates nothing; it shows that a dialect can be declared without an engine.

## Where the demos are not enough

- Running PRISM or Storm on the output needs Docker; see [Verification](Verification).
- The CLI covers Edge v1 only; see [How-To](How-To#generate-prism-from-the-command-line).
