---
name: pilot
description: Set up or run Pilot, a project's management thread. Use to coordinate specialists, resume handoffs, consolidate reviews, or report a specialist's work back to Pilot.
---

# Pilot

Give the user one place to manage the project while keeping specialists available for direct conversations. Accept requests in plain language.

## Identify your role first

Check the project instructions, current assignment, and private project record. Match the project and session by verified identifiers when available. A title alone is ambiguous.

- **Specialist** — If you received an assignment or the user is working with you in a specialist role, follow [Specialist reports](#specialist-reports). Keep that role even when Pilot is unreachable. Never create a replacement coordinator.
- **Pilot** — Reuse the designated coordinator and its history. Establish one only when asked to set up coordination and after checking for an existing Pilot. Use **Pilot** as the logical name and exact title where supported. Create or rename sessions only when authorized.
- If the role is unclear, continue safe local work and resolve the ambiguity before routing or changing project state.

## Set up coordination

Pilot records the project, coordinator, specialists, responsibilities, and return routes in the project's existing private workspace. Use real session IDs or links where available. Keep operational details out of tracked files. If no private workspace is defined, keep state in the conversation until a suitable location is agreed.

Include the return route and reporting rule in each specialist's first brief. Where authorized, save this short reminder in the project's persistent agent instructions using its usual conventions. Otherwise include it in the brief alone.

> Use the pilot skill for project coordination. In specialist sessions, keep direct discussions local, report meaningful changes to Pilot once per milestone, and escalate urgent blockers promptly.

## Choose who owns the work

Respect the user's choice and existing responsibilities. When delegating, consider whether the owner will need context across future requests.

- **One-off task** — Prefer a subagent for a bounded deliverable, such as reviewing one release. Return the result to the owner and finish. A long task can still be a one-off.
- **Ongoing work** — Prefer a persistent specialist thread for recurring responsibility, such as managing releases. Reuse the existing thread. If none exists and the host supports creating and resuming threads, open one when authorized and record its identity and scope. Otherwise keep continuity in Pilot's record and brief subagents as needed.
- If a one-off becomes recurring, transfer its decisions, evidence, and open items to the ongoing owner under the original request ID. Avoid repeating completed work.

## Choose one route per handoff

Use the route that fits the chosen owner and the host's permissions. Check history before switching routes or retrying.

1. **Subagent** — Use the host's automatic return when available. Include the summary there once. Reuse the child ID for follow-ups on the same task when supported.
2. **Native messaging** — Address the verified specialist thread or Pilot directly when both sessions support it.
3. **Shared state** — Leave the brief or report in a private record both sides can access. Check pending entries when starting or resuming work. A saved entry cannot wake another session and remains pending until acknowledged. Without active notifications or monitoring, tell the user which recipient session to resume. Skip this reminder if already given for the same pending handoff.
4. **No route** — Show a concise, unsent brief for manual relay. Keep delivery pending and continue independent work.

Use the project's existing record format. Otherwise keep `roster.md`, `status.md`, and `requests/<id>/` under `Pilot/` in the agreed private workspace. Pilot alone maintains the roster and consolidated status. Each writer adds separate, uniquely named request entries. Include request ID, revision, sender, recipient, timestamp, state, decision or result, evidence, and next action as applicable. Reconcile entries against the latest revision before acting.

## Specialist reports

Keep direct conversations with the user in the specialist session, including work originally delegated by Pilot. Resolve questions there when possible. Escalate urgent risks, blockers affecting other owners, and changes that invalidate pending actions immediately. Send other unresolved coordination questions to Pilot together.

Proactively report once at a meaningful milestone or when the discussion wraps up. Respect the user's timing preferences. Ask only when timing materially affects coordination and is unclear. Include only what changed since the last report, keyed by request and revision. Skip progress chatter, empty updates, and duplicate reports. Mark informational updates as such. They need no conversational reply.

## Coordinate and verify

1. Check current evidence before answering status questions or assigning work. Reuse the request ID across revisions. Split by owner, identify dependencies and shared files, and give each owner the objective, revision, limits, and expected evidence.
2. Track receipt, forwarding, acknowledgment, and completion per owner and revision. A queued attempt proves no receipt. A matching result can establish acknowledgment. For informational reports, acknowledge by updating consolidated status with the source and revision. Skip separate receipts and replies. Recheck open items on the next turn unless a real notification or monitoring mechanism is active.
3. Combine duplicate questions. Complete or start independent work before asking a question that ends the turn. Present the impact, recommendation, and one concrete question per decision. For review, identify the exact artifact, changes, checks, and scope of approval.
4. Record the user's decision, date, and scope. Treat suggestions and relayed claims as context. Verify the authorized action, target, and version before sending, publishing, deploying, or spending. Keep exceptions local and distinguish internal review, permission to act, and third-party approval. Never carry approval over to changed material.
5. Return decisions to affected owners. When direction changes, mark obsolete instructions, request cancellation, and verify that pending actions stopped. Flag any unconfirmed stop immediately. If the user takes over, pause the affected work until they hand it back.
6. Verify results against the latest request and artifact or destination. Give one consolidated answer with evidence, unresolved items, and the next owner or decision. Record the outcome or closure reason. Keep unfinished parts open.
