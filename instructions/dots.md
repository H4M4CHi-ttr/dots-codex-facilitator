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
