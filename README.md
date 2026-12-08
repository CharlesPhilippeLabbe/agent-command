# ops

Claude Code plugin: a chain of command for agent work.

> [!WARNING]
> AI-generated. This is my first vibe-coded project: the skills, templates and the opsview viewer were written with Claude Code. Read it before you rely on it.

The **General** plans with you (the commander) and cuts orders; the **Scout** and the **Critic** give a second look on request. **Major**, **Captain** and **Soldier** execute orders: each first shows the assumptions it expects to take, you correct or say go. Execution is a joint effort: an officer's question pauses the work, not the order, and your answer becomes a plan decision. The officer you hand an order to is how much the AI decides alone.

Goals: predictable decisions under uncertainty, traceability across sessions, low token cost.

## Install

This repo is its own marketplace, `opossum` (see [.claude-plugin/marketplace.json](.claude-plugin/marketplace.json)). Add it once, then install the plugin:

```sh
claude plugin marketplace add CharlesPhilippeLabbe/agent-command
claude plugin install ops@opossum
```

Or inside a session: `/plugin marketplace add CharlesPhilippeLabbe/agent-command`, then `/plugin install ops@opossum`. Restart Claude Code; the skills show up as `/ops:general`, `/ops:scout`, `/ops:critic`, `/ops:major`, `/ops:captain`, `/ops:soldier`.

`--scope project` on `install` records the plugin in the repo's `.claude/settings.json` instead of your user settings.

## Update

```sh
claude plugin marketplace update opossum   # fetch the latest marketplace
claude plugin update ops@opossum           # install the new version
```

Restart Claude Code to load it. In a session, `/plugin` lists installed plugins and updates.

A new version is picked up only when `version` in [.claude-plugin/plugin.json](.claude-plugin/plugin.json) changes, so bump it with every release. `claude plugin tag` creates the matching `ops--v<version>` git tag.

## Try without installing

```sh
claude --plugin-dir /path/to/agent-command
```

## Ranks

| Skill | Implements | Preflight shows | Gray zones during the run |
|---|---|---|---|
| `/ops:general` | never | n/a | questions everything, proposes alternatives, you decide |
| `/ops:scout` | never | n/a | facts with file:line evidence, decides nothing |
| `/ops:critic` | never | n/a | one opsview note per finding |
| `/ops:major` | yes | every assumption it will take | decides, logs; asks only when it cannot go on alone |
| `/ops:captain` | yes | minor assumptions, questions on major ones | minor: decides, logs. Major: asks you |
| `/ops:soldier` | yes | questions only | asks you |

Any officer takes any order: you pick at handoff. Your answers, at preflight or along the way, go straight into the plan's DECISIONS, each with its why. A changed decision is edited in place, its old choice kept on a Was line.

Officers never refuse on bookkeeping. Dependency not done, order unchanged since the last attempt, dropped without a new rev, a draft, a stale `in-progress` claim: each shows as a warning at preflight, and your go overrides it.

## Workflow

No fixed rounds. `/ops:general <feature>` to start, `/ops:general <op>` to pick up where it stands.

1. The General asks what and why, reads the code, writes `plan.md`: goal, open questions with options, decisions. You answer in chat or edit the plan.
2. Second look on request: `/ops:scout <op>`, `/ops:critic <op>`. Your own notes from [opsview](viewer/).
3. The General cuts orders as drafts, you review them in opsview, one go issues them.
4. Hand each order to any officer, in any session: `/ops:captain .saved/ops/vacuum-robot/orders/02-schedule.md`. Preflight: warnings, objective, expected assumptions, questions. You correct, it records, you say go. It executes, asks when it must, verifies, reports.
5. `/ops:general vacuum-robot`: debrief. Assumptions get ratified or overruled, open questions answered, orders revised or dropped, notes resolved.

## Files (in the target repo)

```
.saved/ops/<operation>/
  plan.md                   # goal, questions, decisions (officers add your answers), orders table
  orders/NN-<slug>.md       # edited only by commander or General; status: draft until issued, rev bumped per edit after
  reports/NN-<slug>.K.md    # attempt K, one per run; only an in-progress attempt is overwritten, by its final report
  notes/<target>.<hex>.md   # commander notes from opsview, critic notes (by: critic); open until General resolves
```

`<operation>` is a two-word kebab-case codename only remotely related to the feature, e.g. `vacuum-robot` for an auto-clean feature.

Report statuses: `in-progress` (written at go, replaced by the final report; claims the order), `done`, `partial`, `blocked`, `refused` (you said stop at preflight), `dropped` (written by General at debrief, commander's decision, carries the reason; officers warn until it gets a new rev).

Formats in [skills/shared/](skills/shared/): [plan](skills/shared/plan.md), [order](skills/shared/order.md), [report](skills/shared/report.md), [note](skills/shared/note.md), [style](skills/shared/style.md), shared [officer procedure](skills/shared/officer.md).

## Viewer

[viewer/](viewer/) holds `opsview`, a local dashboard of every operation that writes only notes: boards by dependency, order and report panels, docs browser. See [viewer/README.md](viewer/README.md).
