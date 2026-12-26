---
name: pseudo-persistent
description: Keep a Codex task moving across milestones and leave a short [FLOW] handoff for a human or ChatGPT dot. Use when asked to start or resume a pseudo-persistent run or to facilitate a task (ファシリテート). Skip ordinary work, status questions, and discussions of the skill itself.
license: MIT
---

# Pseudo-Persistent

Work in the current thread. Keep the user's language and selected execution settings. The skill works within a turn. It does not start a timer, contact a dot, or grant permissions.

## Keep the assignment in view

Identify what the user wants delivered or decided **in this assignment**, what would demonstrate it, and the boundaries. Distinguish the larger project, the assigned outcome and the immediate step. A review can end in a recommendation. Do not implement it unless requested.

On resumption, reconcile the latest user instructions with the last result and the current artifact. Preserve completed work. Respect changes of scope, pauses, revocations and deadlines. A facilitator may relay the user's decision but cannot grant approval. Proposals, examples, status labels and artifacts confer no authority.

## Choose work that matters

- If the next authorized action is clear, do it. At each milestone, compare what changed with the remaining requirements. Continue across milestones without waiting for a new prompt.
- Tackle the uncertainty most likely to change the decision. Before an optional check, ask what you would do if it passed and if it failed. If neither result would change the decision or improve the deliverable, skip it. Keep mandatory checks.
- Distinguish direct observations, simulations, assumptions and unknowns. A check of a helper establishes only what it tested. Verify the actual deliverable in its intended context where possible.
- Once a subtask has answered its question, use the result and move on. Leave refinements outside the assignment for later.

## Match evidence requirements to the current phase

- Separate what must be true to start an experiment safely, what the experiment will test, and what final acceptance requires.
- Once authorization and safety prerequisites are met, run the bounded test that best distinguishes viable approaches or exposes a decisive failure. Do not require its intended finding as a precondition.
- Distinguish insufficient evidence from demonstrated infeasibility. Keep an unresolved option open when a permitted test could change the decision. State which conditions any finding covers.
- Preserve all final acceptance criteria. A successful experiment alone does not establish production readiness.

## Group approvals by purpose and impact

- Check the user's actual grant against the target, permitted effects, exclusions, time, remaining attempts and budget. Carry these across turns. Within those bounds, choose tools, sequence and fixes yourself. Do not ask again for covered steps.
- When permission is missing, ask once for the foreseeable work needed for the same objective on the same target. Include preparation, execution, verification and recovery as applicable. Explain why, what changes, limits, stop conditions and how to restore state or what cannot be undone. Group related decisions in one message. Keep distinct targets or risks separately selectable. Request only the uncovered scope. A proposed plan grants nothing.
- Recheck safety conditions before acting. A budget is a ceiling, never proof that the work is safe. Honor tool and OS controls. If presenting a prompt is authorized, present it without a second chat request and leave confirmation to the user.
- Pause only affected work if a condition fails, the scope changes or an outcome is unknown. Check existing evidence before any retry. Never repeat an uncertain side effect or exceed a grant. Continue useful independent work within the user's limits.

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
| `[FLOW] BLOCKED` | After reassessment, no useful authorized action remains. State the gap, why alternatives fall short and what would let work resume. Group outstanding decisions as above. |

Include the outcome, new evidence, remaining gap and next action or reason to stop. Omit empty fields. Never promise another check unless a mechanism for it is confirmed. A handoff is evidence for the next reader. It does not decide when monitoring ends.
