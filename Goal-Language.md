# Goal Language

Every dialect is written in one Langium grammar (`packages/goal-language/src/goal.langium`). A dialect enables a subset of it: which element kinds, which operators, which properties and value types. The same text is what the Notation tab shows and what the language server checks.

## The notation

An EdgeV2 model:

```
G1: Deliver the sample [G2;G3]
  root
G2: Reach the lab [T1@3->T2]
  type maintain
  maintain battery > 20
G3: Hand it over [T3?T4]
T1: Fly
T2: Drive
T3: Knock
T4: Call
R1: Battery {int 0..100 = 80}
```

- **Element line:** `<<stereotype>> {tag = value} G1: Name [notation] {declaration}`. Ids are `G`, `T`, `R` or `AT` followed by `1`, `1.2`, `1X`, `1a` or `X`. Only kinds the dialect marks as declaring (Edge's resources) take a `{type lo..hi = value}` declaration.
- **Property lines** are indented under their element: `root`, `type maintain`, `maintain battery > 20` (read only when the type is maintain), `GoalType Achieve` (MutRoSe).
- **Value types:** `assertion`, `int`, `number`, `bool`, `text`, `enum`, `refList`, `pairList`, `annotatedName`, `ocl`.
- **Assertions:** `x = true`, `battery > 20`, a bare variable, `!x`. Decimals (`level <= 0.5`) and `!=` on a boolean are enabled per value by the dialect; today only GODA's `creationProperty` enables them (issue #58 is about making them native everywhere).

## RT operators

Level 1 binds tightest; all binary operators are left-associative.

| Level | Operator | Meaning | Edge | EdgeV2 | MutRoSe | GODA |
|---|---|---|---|---|---|---|
| 1 | `@n` (postfix) | retry n times | ✅ | ✅ | | |
| 2 | `!` (prefix) | | | | | |
| 3 | `^` | | | | | |
| 4 | `\|` | alternative | ✅ | ✅ | | |
| 5 | `?` | choice | | ✅ | | |
| 6 | `+` | any order | | ✅ | | |
| 7 | `&` | | | | | |
| 8 | `#` | interleaved / parallel | ✅ | ✅ | ✅ | |
| 9 | `~` | | | | | |
| 10 | `;` | sequence | ✅ | ✅ | ✅ | |
| 11 | `->` | degradation | ✅ | ✅ | | |
| 12 | `,` | | | | | |
| | `[+]` `[*]` `[?]` `[#]` | standalone symbols | `[+]` choice | | | |
| | `FALLBACK(a,b)` | fallback | | | ✅ | |
| | `DM(a,b,…)` | decision making | | | | ✅ |

Operators no engine enables (`^ & ~ , !`, the standalone `*`, `?` and `#`, and `skip`) parse but are reported by every dialect.

## What the language server gives

One Langium server for every dialect, running in a Web Worker in the workbench (and usable from a VS Code client through `/lsp`). The client tells it the dialect and the model context; it returns diagnostics, completion, hover and go-to-definition for the Notation document. The documentation set in the repo (`packages/goal-language/docs/`) is executable: its `goal accept` / `goal reject` / `goal-check <dialect>` blocks run as tests.

- `goal-language.md`: overview and how a dialect enables operators
- `reference.md`: the grammar rule by rule
- `operators.md`: the operator catalog and what each engine maps it to
- `diagnostics.md`: every message, with severity and trigger
- `examples.md`: one drone model written in four dialects, and what each dialect reports in the others' text
- `extending-the-grammar.md`: how to grow the grammar for every dialect (add, don't change), with the `AT` prefix and `FALLBACK` as worked examples

## Divergences from the older ANTLR grammar

No notation without brackets; no `:Name` without an id; no glued ids; `[G2,G3]` argument lists are gone; Edge's bare `+` is written `[+]`; `x > 0` parses; `GX`/`TX` are ids; a cost bracket is rejected unless the dialect sets `leafBracket: 'cost'`. Spaces inside a bracket are an error unless the dialect ignores them (GODA does; Edge doesn't). Names on an id line can't contain digits, except in GODA.
