---
name: grilling
description: Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
---

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask the whole frontier in one round: number each question and give your recommended answer. Then wait for the user's answers before the next round.

Choose how to present the round by the question tool you have:

- **`ask_user` form (Copilot)**: put the whole round in one form, one field per question. Number the question in the field `title`; put its full body and `➡️ Recommended answer: <recommendation>` in the field `description`. Use a choice field (`enum` or `oneOf`) or a boolean for yes/no, with the recommendation as `default`. Use a blank string field for an open-ended question. Keep the form `message` to a brief introduction.
- **`AskUserQuestion` (Claude)**: use it when every question in the round has 2 to 4 distinct choices. Number each `question` and put its full body there, because the user may see only the dialog. Put the recommended choice first, with "(Recommended)" at the end of its label; the tool adds "Other" itself. A call holds up to 4 questions: split a larger round over consecutive calls and collect every answer before recomputing the frontier. If any question is open-ended, present the whole round as text.
- **No suitable tool**: present the round as text, in the format below.

Text format:

```
❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>

---

❓ **Q2** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>
```

Word each question so "yes" accepts your recommended answer.

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent with a fresh context window to find it; don't ask the user for anything you could look up yourself. Don't block on it: a running exploration is an unsettled prerequisite, so only the questions downstream of it wait for the sub-agent to report; ask the rest of the frontier now. The _decisions_ are the user's: put each to them and wait.

The session is done when the frontier is empty: every branch of the design tree visited, nothing left silently assumed. Do not act on it until the user confirms you have reached a shared understanding.

Confirmation ends the interview: summarize the agreed design and stop. Continue into implementation only if the user explicitly asked you to implement after the interview. Discussing a feature or confirming its design is not that request.
