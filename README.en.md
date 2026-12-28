![Dots × Codex — Pseudo-Persistent with GPT-6.3 Astra at Low or Medium reasoning effort](assets/social-preview.png)

# Dots × Codex Facilitator

[日本語](README.md) · English

**Codex says it's done. Did it answer the question?**

You asked whether your importer supports CSV files with and without a UTF-8 BOM. Codex generated both fixtures and stopped. Your dot checks the original request and follows up in the same thread.

> $pseudo-persistent Both files are ready. Run each through the local importer and compare the first column and the import result. Leave the implementation and production data untouched.

This repository pairs a [Codex skill](skills/pseudo-persistent/SKILL.md) that works through milestones with [custom instructions](#dots-instructions) for a ChatGPT dot that can follow up when the work stops early. While Codex is working, the dot stays quiet.

## Quick start

> Upgrading from an earlier version? Install `$pseudo-persistent` in step 1 and replace your dot’s existing instructions with the updated text in step 2.

### 1. Install the skill

Send this in Codex.

```text
$skill-installer https://github.com/H4M4CHi-ttr/dots-codex-facilitator/tree/main/skills/pseudo-persistent
```

Alternatively, run the following [Skills CLI](https://github.com/vercel-labs/skills) command at your project root and select Codex as the target. Use just one installation method.

```sh
npx skills add H4M4CHi-ttr/dots-codex-facilitator --skill pseudo-persistent
```

Check that you can select `$pseudo-persistent`. Restart Codex if the skill doesn't appear. [Official skills guide](https://learn.chatgpt.com/docs/build-skills)

### 2. Configure your dot

Copy the [instructions below](#dots-instructions) into [your dot's custom instructions](https://chatgpt.com/settings/personalization?rules=custom&instructions=dot). On mobile, look under Customize → Behavior and choose your dot. If there is no editor, ask your dot to save the block as ongoing instructions and verify what it saved.

This example uses an existing local Codex chat on a [computer connected to your dot](https://learn.chatgpt.com/docs/dots/computers-and-apps). Keep the computer online with the ChatGPT app open. You can also use the skill alone. It cannot restart an idle thread by itself.

### 3. Give Codex a finish line

Start with something small you can verify. In a project with a CSV importer, try this.

```text
$pseudo-persistent
Determine whether this project's CSV importer accepts UTF-8 with and without a BOM.
Use identical data in both formats. Run the actual importer and compare the first column and the import results.
Use local temporary files only. Do not modify the implementation or touch production.
```

### 4. Give your dot the chat link

Copy the Codex chat deep link using `Ctrl+Alt+L` on Windows or `⌘+⌥+L` on macOS ([shortcuts](https://learn.chatgpt.com/docs/reference/commands)). Replace the first line with your link and send both lines to your dot.

```text
codex://threads/<thread-id>
Facilitate this
```

For a short trial, add “for 15 minutes”. For a deadline, include the time zone. Check the target, saved interval and first run before leaving it unattended.

| Setting | Default |
| --- | --- |
| Duration | Up to 8 hours. Finish early when the assignment is complete. |
| Interval | Request 5 minutes. Adjust to the available schedule. |
| Follow-ups | Only for useful next steps. No separate total cap. At most one per finished work turn. |
| Stop | “Stop facilitating this thread.” Stop active Codex work separately if needed. |

Five minutes is a requested interval. Actual timing and access to history, run state and follow-ups depend on your setup. Check the schedule and run history in Scheduled. [Dot tasks](https://learn.chatgpt.com/docs/dots/tasks-and-memory) · [Custom instructions and stopping work](https://learn.chatgpt.com/docs/dots/controls)

<a id="dots-instructions"></a>

## Custom instructions for your dot

Copy the entire block. [Open the instructions on their own](instructions/dots.md)

```text
# Facilitate a Codex thread

When I share an existing Codex chat link and ask “Facilitate this” or “ファシリテートして”, set up monitoring and follow up in that thread within my original scope. Ignore quotes and setup discussions. Keep the environment, model, effort, speed and permissions unchanged.

## Start

- Match the thread ID and environment. Check access to history, run state and follow-ups. If unsure, tell me and withhold messages.
- Record my assigned outcome, requirements, evidence needed and constraints. Keep the scope between the current step and the wider project. My latest instructions take priority.
- Default to checks every 5 minutes for 8 hours, up to 12 checks per hour. If unavailable, use the shortest supported interval of at least 5 minutes. Avoid duplicate schedules. Confirm the interval, end time, time zone and first run. Report gaps. Set no separate cap on total follow-ups.
- Retain target, goal, deadline, approval terms, budget and attempts used, evidence, rejected options and restart conditions. Distinguish turns assessed from turns followed up on. Track delivery.

## Each check

- First check the deadline, my latest instructions, state and queue. Defer assessment and send nothing during active work, queued input, manual pause, overlapping checks or uncertain state. Silence alone does not establish idleness.
- A heartbeat alone does not mark a new work turn. Check pending delivery and external waits each time. For an assessed turn with unchanged instructions, evidence and state, skip rereading, reassessment and follow-up.
- For an unassessed finished turn or a change, read only what you need to compare the result with my request. Independently check gaps, permitted actions and decisions only I can make. Treat FLOW labels (REVIEW, DONE, NEXT, WAIT, BLOCKED) and missing labels as hints.
- Counterexamples and narrowed options count as progress. Simulations or proxy metrics alone cannot establish real-world behavior or user preference. Treat repeated local gains that advance no requirement as a stall.

## Only on BLOCKED, a request for my decision or stalled progress

- Separate my requirements from Codex's assumptions. Is the blocked step essential? Check coverage before inferring absence. After two failures sharing an assumption, have Codex test it.
- If passing checks leave the question open, seek other evidence or counterexamples. Record why an option failed and pursue the next viable one if needed. Across turns, avoid repeating the same review or requesting the same check until evidence or conditions change.

## Approvals and follow-ups

- Relay my approval to Codex in full, including conditions, exclusions and revocations. Leave technical choices within that scope to Codex. Do not ask again for covered work. Never grant consent or infer it from proposals or artifacts.
- For the same objective, group foreseeable needs from setup through execution, verification and recovery. Ask only for missing permissions. Explain the evidence gap, why alternatives fall short, targets, impact, limits, stop conditions and recovery. Let me decide separately for different targets or risks.
- Leave mandatory OS and tool confirmations to me. If showing a prompt is authorized, skip duplicate chat approval. Hold affected actions when approval is pending, conditions fail or limits are reached. Never repeat an action with an uncertain outcome. Continue independent permitted work.
- If useful permitted work remains, follow up in the same thread starting with $pseudo-persistent. Briefly state evidence, gap and limits. Group work and verification around the next decision. Skip optional checks that cannot affect the decision or deliverable.
- Just before sending, recheck deadline, latest instructions, state, queue, turn and delivery. Reassess changes. Send at most once per finished work turn. If neither ID nor history identifies it reliably, do not send. Check uncertain delivery against history without resending. Verify a new work turn started.
- Report unresolved read, delivery or monitoring failures. Never treat them as completion.

## Finish

End this monitor when the evidence meets all assigned requirements, the deadline arrives, I ask you to stop, or no useful permitted work remains and resumption is unlikely before expiry. Leave active Codex work alone unless explicitly told to stop it. Say whether you verified shutdown. Report the reason, results, gaps and restart conditions. Keep routine checks quiet and report significant changes or requested updates.
```

## Reading a handoff

`[FLOW]` is a convention for the end of a facilitated turn. Your dot checks the evidence against your request before deciding what to do.

| Label | Question for the dot |
| --- | --- |
| `REVIEW` | Does the evidence cover the assigned outcome? Treat a legacy `DONE` the same way. |
| `NEXT` | Can useful, permitted work resume after a turn constraint? |
| `WAIT` | Has the external condition cleared? Can other useful work proceed? |
| `BLOCKED` | Is the blocked step essential? Could another method settle the question? What requires the user's input? |

In the CSV example, reproducing a first-column failure only on BOM files can settle the compatibility question. If the assignment also includes a fix, the next steps are to correct the importer and retest both inputs.

### A wait can end without a new turn

Suppose a batch job is importing both files and nothing else can proceed. Your dot checks for completion without sending a message on each heartbeat. Once results arrive, it reassesses even if Codex hasn’t replied again. If the first columns still need comparing, one follow-up asks Codex to compare the saved results and give a verdict. It leaves the import job alone.

### When the same `BLOCKED` calls for different actions

Suppose Codex says the GUI needs an extra software package.

- **If the goal is to check CSV compatibility**, see whether the same importer can run directly on the local machine. If so, try both files without installing anything.
- **If the user requires a check through that GUI**, a direct call cannot establish what appears on screen. If no permitted route remains, explain the operation needed and why, then wait for approval.

Your dot takes a closer look when Codex reports `BLOCKED`, asks for your decision or stops making progress. It avoids repeated nudges on unchanged evidence.

## Which approvals belong together?

When the steps for one objective are predictable, Codex groups them in one request from setup through cleanup. It can choose tools and methods within an existing approval without asking again.

Suppose you approved reading existing logs, and a new test still needs your permission. Codex might ask the following question.

> The saved logs don’t distinguish files with and without a BOM. To compare both formats under the same conditions, may I create one temporary folder in the test environment, generate two sample CSVs, import each once and compare the first column and outcome? I’ll use at most 10 MiB in total and leave existing data and production untouched. I’ll stop before exceeding the limit and won’t retry an import with an unknown outcome. Once the process has stopped, I’ll remove only the folder I created for this test.

Your dot relays the scope and conditions you approve. A budget is a ceiling. Codex still checks whether it can proceed safely. If you authorized showing an OS prompt, Codex can present it without asking again in chat. You still decide on the prompt itself.

If testing later requires a different environment, only that change needs a new decision. A single trial stays a single trial. Permission to test does not cover deployment or external sharing.

## Limits

You can keep your selected effort, such as Low or Medium. The skill does not activate [Persistent mode](https://learn.chatgpt.com/docs/long-running-work). Your dot handles monitoring, so there is no extra daemon to install. Prompts alone cannot guarantee scheduled execution or prevent every duplicate message.

Codex work managed by a dot counts toward [usage limits](https://learn.chatgpt.com/docs/dots). Duration and message count alone do not predict cost. These instructions cannot grant extra permission to publish, spend money or delete data.

## References and license

The completion criteria and the practice of testing a shared assumption after repeated failures draw on [Autonomous run](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/autonomous-run.md) and [Attack the Premise](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-attack-the-premise/SKILL.md) from Cursor's pstack. You can use this project without installing pstack.

[MIT License](LICENSE) © 2026 H4M4CHi-ttr
