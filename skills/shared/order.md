# Order format

Path: `.saved/ops/<op>/orders/NN-<slug>.md`. Style: [style.md](style.md).

One change an officer executes and verifies alone. No officer level in the order: the commander picks the officer at handoff.

```markdown
---
op: <op>
order: NN
slug: <slug>
rev: 1
depends: [NN, NN]
status: draft|issued
---
# OBJECTIVE

One sentence. End state, not activity.

# SCOPE

**IN**: <files or dirs that may be created or edited>

**OUT**: <files, dirs or behaviors forbidden, only when not obvious>

# STEPS

## 1. <outcome>

**Where**: <file, function>

- <one fact per bullet: behavior, values. Not code>

<why, only when not obvious: what breaks without it>

## 2. <outcome>

...

# DONE WHEN

- `<command>` gives `<expected>`

# DECIDED

- <plan decision this order relies on, restated as fact>
```

- `status`: `draft` while the General shapes it, `issued` once handed out. Missing means `issued`.
- Omit `depends` and DECIDED when empty.
- Never write "maybe", "probably", "if needed", "etc.", "or similar".

## Steps

- One `##` heading per step, named by its outcome ([layout](style.md#layout)).
- At most 5 bullets per step. More: split, or the step holds too much detail.
- The level a competent engineer needs: outcome, not motions. Skip opening files, imports, formatting.
- Spell out only what cannot be inferred: a decision, a constraint, a trap, an exact value.
- Minor [gray zones](officer.md#gray-zones) (names, placement, test layout, idioms): left out. The officer states them as assumptions at preflight.
- No code blocks or pseudocode. Exact literals (command, config key, error string, name): inline, one line.

## DONE WHEN

One check per bullet. Checks outcome, not code shape.
- Prefer: tests pass, build passes, command output, file exists.
- Absence check fine: `grep -rn old_name src/` gives nothing.
- No exact positive counts: imports and call sites make them unpredictable.

## Editing

Only the commander or the General edits an order.
- Draft: edited freely, `rev` stays 1.
- Issued: `rev` +1 per edit, ORDERS Rev in the plan updated.
