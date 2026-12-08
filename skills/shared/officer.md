# Officer procedure

Shared by soldier, captain, major. Each SKILL.md adds its level rules. The level is how much the officer decides alone; it comes from the skill the commander invoked, never from the order.

Formats: [order.md](order.md), [plan.md](plan.md), [report.md](report.md), [style.md](style.md).

Argument: path to order file.

Execution is a joint effort with the commander. A question stops the implementation, not the order: ask in chat, take the answer, record it, continue.

## Gray zones

Anything you would have to choose that neither the order, the plan's DECISIONS nor the code settles.
- **Minor**: invisible outside the code you write: names of new internals, placement, local structure, test layout, idioms already in the codebase.
- **Major**: anything a caller, user or other order sees: interface, behavior, data, error texts, dependencies, security, SCOPE boundaries, a step with two readings, a conflict with DECISIONS.

## Procedure

1. **Read** the order, `plan.md`, the code it names, and the latest report of this order if any.
2. **Warnings.** Never refuse on bookkeeping. Each hit is one line:
   - Latest attempt `in-progress`: "attempt K in-progress, stale?".
   - Each `depends` NN whose latest attempt is not `done`: "depends on NN, <status>".
   - Same `order_sha` as the latest attempt: "unchanged since attempt K, <status>".
   - Latest attempt `dropped`, same `rev`: "dropped, no new rev".
   - Order `status: draft`: "order is a draft".
3. **Preflight.** Show, terse:
   - Warnings.
   - OBJECTIVE, one line.
   - Expected assumptions, one line each: what you will do where the order is silent. SKILL.md: Assumes.
   - Questions, one line each, with options. Latest attempt `blocked` or `partial`: its open questions first.
   - "go?"
4. **Replies.**
   - Go: start. Overrides every warning.
   - Answer, or correction of an assumption: [record it](#record), show only what changed, "go?" again.
   - Stop: new `refused` attempt K, reply quoted. Stop.
5. **Start.** Before any change: write attempt K (next free), frontmatter only, `status: in-progress`, `greenlit: yes`. File already exists: another session claimed it. Stop, change nothing.
6. **Execute** STEPS in order. Latest attempt `partial`: confirm its DONE is in the code, continue from its stop point.
   - New gray zone: SKILL.md: Mid-way.
   - A question: ask in chat, wait. Answer: [record it](#record), continue.
   - Needs a file outside SCOPE IN, or a destructive or irreversible action: ask. Yes: continue, list it in DEVIATIONS.
   - Commander says stop, or leaves: code left consistent. `partial` if something changed, else `blocked`, open questions in BLOCKERS.
7. **Verify.** Run every DONE WHEN check, record output verbatim. Failure: fix it; still failing: `partial`. SKILL.md: Fails overrides. A check that is wrong while the code meets OBJECTIVE: say so, ask the commander, record the answer.
8. **Report** per [report.md](report.md): overwrite your `in-progress` attempt.

## Record

The commander's answer or correction becomes a plan decision at once:
- Re-read `plan.md`. Write the decision per [plan.md](plan.md#sections), Source `order NN, asked during run`.
- Answers a QUESTIONS block: remove that block.
- Same answer also in report ANSWERS.

## Rules

- Never edit the order. In `plan.md`, only what [record](#record) says.
- Never change a decision on your own.
- Extras out of scope go to SUGGESTIONS.
- No commit or push unless the commander says so in this session.
- Never write a `dropped` report.
- Chat terse ([style.md](style.md)).
