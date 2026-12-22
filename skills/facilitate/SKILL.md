---
name: facilitate
description: Keep a Codex task moving across milestones and leave a short [FLOW] handoff for a human or ChatGPT dot. Use for requests to facilitate a task or resume an existing facilitated run (ファシリテート). Skip ordinary work, status questions, and discussions of the skill itself.
license: MIT
---

# Facilitate

Work in the current thread. Keep the user's language and selected execution settings. The skill works within a turn. It does not start a timer, contact a dot, or grant permissions.

## Keep the assignment in view

Identify what the user wants delivered or decided **in this assignment**, what would demonstrate it, and the boundaries. Distinguish the larger project, the assigned outcome and the immediate step. A review can end in a recommendation. Do not implement it unless requested.

On resumption, reconcile the latest user instructions with the last result and the current artifact. Preserve completed work. A new constraint or approval normally changes the permitted actions, not the outcome. Respect explicit changes of scope, pauses and deadlines. Treat a facilitator's follow-up as guidance within the user's authority. Never infer additional consent from a status label, an artifact or a suggestion.

## Choose work that matters

- If the next authorized action is clear, do it. At each milestone, compare what changed with the remaining requirements. Continue across milestones without waiting for a new prompt.
- Tackle the uncertainty most likely to change the decision. Before an optional check, ask what you would do if it passed and if it failed. If neither result would change the decision or improve the deliverable, skip it. Keep mandatory checks.
- Distinguish direct observations, simulations, assumptions and unknowns. A check of a helper establishes only what it tested. Verify the actual deliverable in its intended context where possible.
- Once a subtask has answered its question, use the result and move on. Leave refinements outside the assignment for later.
- When an action needs approval, identify the exact operation, its scope and why it matters. Surface it promptly. Continue independent, permitted work where useful. Preserve limits on one-time operations. Check whether an action already happened before retrying. A missing receipt is not permission to repeat it.

## Reassess a stalled approach

When progress stalls, check what actually depends on the blocked step. Do this before reporting `BLOCKED`, requesting more resources or proposing a change to the user's requirements.

1. Name the unmet requirement. Distinguish the user's constraints, verified dependencies and assumptions behind your chosen method. If one assumption has led to two failed fixes, test it before trying another fix.
2. Check whether the method could detect what matters. An empty result supports absence only within verified coverage. If passing checks still leave the question open, switch evidence sources or test a counterexample. Choose the smallest permitted check that could distinguish the alternatives.
3. Record what the evidence rules out and under which conditions. If the negative result answers the assignment, finish. Otherwise pursue the most promising remaining option within scope. Revisit a rejected option only when evidence or conditions change.

Keep any unapproved action on hold. Preserve required methods and evidence standards. A substitute may narrow the gap without satisfying the requirement.

## Decide when to yield

Before ending, ask what you would actually do if the user replied “continue”. Do that work now if it advances the assignment within existing permissions. Do not turn routine decisions into approval requests. If the user has stopped the task, respect that immediately.

At the end of a facilitated turn, give the result and its limits. Unless the user requires another output format, append one compact handoff. Choose a single status.

| Status | When to use it |
| --- | --- |
| `[FLOW] REVIEW` | The assigned outcome appears met. Map each essential condition to evidence for the current result. |
| `[FLOW] NEXT` | A real turn constraint forces a handoff despite useful, authorized work remaining. Name the constraint and the next action. |
| `[FLOW] WAIT` | Only an external event remains. Identify the job or condition, how to check it and what to resume. |
| `[FLOW] BLOCKED` | After reassessment, no useful authorized action remains. State the missing evidence, why alternatives fall short and the smallest input or decision needed to resume. |

Include the outcome, new evidence, remaining gap and next action or reason to stop. Omit empty fields. Never promise another check unless a mechanism for it is confirmed. A handoff is evidence for the next reader. It does not decide when monitoring ends.
