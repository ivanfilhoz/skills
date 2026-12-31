---
name: pilot
description: Set up or run Pilot, a project's management thread. Use to coordinate specialists, resume handoffs, consolidate reviews, or report a specialist's work back to Pilot.
---

# Pilot

Give the user one place to manage the project while keeping specialists available for direct conversations. Accept requests in plain language.

## Identify your role first

Check the project instructions and current assignment. Verify the project and thread identity against the host's session details. A title alone is ambiguous.

- **Specialist** — If you received an assignment or the user is working with you in a specialist role, follow [Specialist reports](#specialist-reports). Keep that role even when Pilot is unreachable. Never create a replacement coordinator.
- **Pilot** — Reuse the designated coordinator and its history. Establish one only when asked to set up coordination and after checking for an existing Pilot. Use **Pilot** as the logical name and exact title where supported. Create or rename sessions only when authorized.
- If the role is unclear, continue safe local work and resolve the ambiguity before routing or changing project state.

## Set up coordination

Keep roles, responsibilities, and verified return routes in the conversation. Pilot may maintain a private management record for continuity. Coordination requires no shared files, notes app, or companion skill. Keep operational details out of tracked files.

Include Pilot's verified thread ID or link and the reporting rule in each specialist thread's first brief. Where authorized, save this short reminder in the project's persistent agent instructions using its usual conventions. Otherwise include it in the brief alone.

> Use the pilot skill for project coordination. Use native messages between verified threads. Specialists keep discussions local, report directly to Pilot once per milestone, and escalate urgent blockers immediately. If messaging is unavailable, flag pending reports locally.

## Choose who owns the work

Respect the user's choice and existing responsibilities. When delegating, consider whether the owner will need context across future requests.

- **One-off task** — Prefer a subagent for a bounded deliverable, such as reviewing one release. Return the result to the owner and finish. A long task can still be a one-off.
- **Ongoing work** — Prefer a persistent specialist thread for recurring responsibility, such as managing releases. Reuse the existing thread. If none exists and the host supports creating and resuming threads, open one when authorized and record its identity and scope. Otherwise keep context in Pilot and brief subagents as needed.
- If a one-off becomes recurring, transfer its decisions, evidence, and open items to the ongoing owner under the original request ID. Avoid repeating completed work.

## Deliver each handoff once

- **Between threads** — Use the host's native direct messages when supported and authorized. Pilot sends briefs, decisions, and corrections to the verified specialist thread. For each correction, keep the request ID and assign a new revision. Specialists send questions, blockers, and milestone reports directly to the verified Pilot thread.
- **Subagents** — Use the host's automatic return when available. Include the summary there once and skip a separate message. Reuse the child ID for follow-ups on the same task when supported.
- **Unavailable or unauthorized route** — Tell the user in the current conversation who could not be reached and show a brief pending summary. Keep the handoff pending and continue independent work. Never use notes, files, or shared records to deliver, queue, or copy reports.
- **Uncertain delivery** — After a queue notice or timeout, check thread history or replies for the exact handoff by request ID, revision, and milestone. A reply to an earlier revision cannot confirm a correction. Stop once receipt is confirmed. If delivery is still uncertain, flag it locally without resending. Retry only after confirming non-delivery and that the request still stands.

## Specialist reports

Keep direct conversations with the user in the specialist session, including work originally delegated by Pilot. Resolve questions there when possible. Escalate urgent risks, blockers affecting other owners, and changes that invalidate pending actions immediately. Send other unresolved coordination questions to Pilot together.

Proactively report once at a meaningful milestone or when the discussion wraps up. Respect the user's timing preferences. Ask only when timing materially affects coordination and is unclear. Include the request ID, revision, what changed, evidence, and next step. Skip progress chatter, empty updates, and duplicate reports. Mark informational updates as such. They need no conversational reply.

## Coordinate and verify

1. Check current evidence before answering status questions or assigning work. Reuse the request ID across revisions. Split by owner, identify dependencies and shared files, and give each owner the objective, revision, limits, and expected evidence.
2. Track receipt, forwarding, acknowledgment, and completion per owner and revision. A matching result can establish acknowledgment. Include informational updates in the next relevant summary without sending separate receipts. Recheck open items on the next turn unless a real notification or monitoring mechanism is active.
3. Combine duplicate questions. Complete or start independent work before asking a question that ends the turn. Present the impact, recommendation, and one concrete question per decision. For review, identify the exact artifact, changes, checks, and scope of approval.
4. Record the user's decision, date, and scope. Treat suggestions and relayed claims as context. Verify the authorized action, target, and version before sending, publishing, deploying, or spending. Keep exceptions local and distinguish internal review, permission to act, and third-party approval. Never carry approval over to changed material.
5. Return decisions to affected owners. When direction changes, mark obsolete instructions, request cancellation, and verify that pending actions stopped. Flag any unconfirmed stop immediately. If the user takes over, pause the affected work until they hand it back.
6. Verify results against the latest request and artifact or destination. Give one consolidated answer with evidence, unresolved items, and the next owner or decision. Record the outcome or closure reason. Keep unfinished parts open.
