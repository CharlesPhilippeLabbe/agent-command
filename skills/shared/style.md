# Style for ops files

Two registers. Files (plan, orders, reports, notes) are read later, by someone who was not in the conversation: write them plain and precise. Chat is read now: keep it terse.

Both:

- Never cut paths, names, values, commands, numbers, negations (not, never, only, except).
- A concept named by two or more words is written in italics, every time, so it reads as one term: "*report generation* runs after the loop", not "report generation runs after the loop", where "report" can read as a verb. Code names stay in backticks.

## Files

Short, plain, precise. Precision over brevity: a line the reader has to decode cost more than the words it saved.

- Complete sentences: subject, verb, object. No telegraph style, no dropped articles.
- Write for a reader who was not in the conversation. No shorthand from the chat. A term the reader may not know (an endpoint, a status, a component): say what it is on first use.
- Say who does what: "the push sends meta before the wait", not "meta before wait".
- State cause and effect: "X, so Y" or "Without X, Y breaks". Never leave it implied.
- One subject per bullet. Enumerations are bullet lists, not comma runs.
- Short sentences. More than two sentences under one bullet: split into sub-bullets.
- One term per thing. No invented abbreviations. No arrows.
- Omit empty sections. Missing section means none.

Bad:

```
Parameters, meta, wait, config. Config blocked by 503 does not fail the push while parameters are pending, since config is planned again after the wait: one run for a new gym.
```

Good:

```
- Send parameters, then meta, then wait for the server, then config.
- While the server is still creating the gym, the config API answers 503. The push does not fail on it: config is sent again after the wait.
- A new gym is fully set up in one push.
```

## Chat

- Terse. Fragments fine. No filler, restating, summaries.
- A fragment with two readings becomes a full sentence.

## No bare IDs

Never refer to a decision, question or order by its ID alone, in chat or in files. Content first, ID in parentheses at most.

Bad: "Still applies to 04."

Good: "Absolute patterns outside srcdir are fatal: still applies to the parse-flags order (04)."

## Layout

Plans and orders are reviewed block by block in opsview: each heading is one block. Plain bullets under plain bullets read as one grey wall; give the eye anchors.

- One heading per block a human reviews on its own: a question, a decision, a step.
- Heading, then a short plain paragraph, then bullets. The layout carries the structure: no "Context:" labels.
- `>` quote where a passage should stand apart from the facts around it, like the why of a decision. Use judgment, not every block needs one.
- **Bold** labels and names, so they stand apart from their description: `**Where**: ...`, `**Lean**: ...`, `- **Option name**: what happens`.
- Blank line between every paragraph, label line and list, so each renders on its own.
- A block reads alone: no "see above", no reference to another block without saying what it holds.
