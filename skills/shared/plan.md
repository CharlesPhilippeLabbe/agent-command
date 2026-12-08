# Plan format

Path: `.saved/ops/<op>/plan.md`. Style: [style.md](style.md).

What the commander wants and what is decided. Intent, interface, data, behavior. Implementation detail belongs in orders.

Writers:
- General: everything.
- Officers: only the commander's answers given during their run: into DECISIONS, the answered QUESTIONS block removed ([officer.md](officer.md#record)).
- Scout: only **Scout** lines under QUESTIONS, and new QUESTIONS.
- Commander: anything, by hand. Their edit is truth.

```markdown
---
op: <op>
status: design|issued|active|closed
created: YYYY-MM-DD
---
# GOAL

**Problem**: <one sentence>

**End state**: <one sentence>

**Success**: <one sentence>

# CONSTRAINTS

- <hard limit from commander>

# OUT OF SCOPE

- <what this op does not do>

# QUESTIONS

### <the question, as a question, ending with "?">

<what makes this a question: 1-2 short sentences, only what the choice needs.>

- **<Option name>**
  - <one fact: what happens>
  - <one fact: what follows from it>
  - **Cost**: <what it costs or risks>
- **<Option name>**
  - <one fact>
  - **Cost**: <what it costs or risks>

**Lean**: <option name>. <why, one sentence>.

**Scout**: <what the code says>. <file:line>

# DECISIONS

### <the decision, stated as fact>

> <why, from the commander's words when they gave one>

**Source**: <commander | order NN, asked during run | order NN.K assumption, ratified>, YYYY-MM-DD

**Was**: <earlier choice>. Changed YYYY-MM-DD: <why>.

# ORDERS

| NN | Slug | Rev | Depends | Status |
|---|---|---|---|---|
| 01 | ... | 1 | - | draft |
```

## Status

- `design`: being worked out. General writes freely.
- `issued`: orders issued.
- `active`: a report exists.
- `closed`: every order `done` or `dropped`, commander's go.

## Sections

- One `###` heading per question and per decision ([layout](style.md#layout)).
- QUESTIONS: what the commander still has to pick. Answered: moved to DECISIONS, removed here.
  - An option is its bold name on its own line, then at most 3 sub-bullets of one short sentence each. Never a paragraph.
  - Say once what options share; each option then lists only how it differs.
- DECISIONS: current truth only.
  - Title carries the decision: "Absolute pattern outside srcdir is fatal", not "Error handling".
  - Changed: edited in place, one **Was** line per earlier choice, newest last, so the route stays visible. Never two blocks saying different things.
- ORDERS Status: `draft` while the order is a draft, else `pending` without report, else latest report's status.

Omit CONSTRAINTS, OUT OF SCOPE, QUESTIONS when empty.
