---
name: coderabbit-oss
description: Manage CodeRabbit pull request reviews on open-source and Free plans. Use to wait out review rate limits, iterate on bot feedback, or verify CodeRabbit reviewed the latest PR commit.
---

# CodeRabbit OSS

For a status request, inspect and report only. For an authorized review loop, continue until CodeRabbit has reviewed the current head and all actionable feedback is settled. Use existing authorization for comments, pushes, thread resolution and merges. Request only missing permissions needed for the task.

## Prepare one push per round

Read the project's PR rules. Confirm the target repository, PR, base, head SHA and CodeRabbit integration. Flag a missing or disabled integration. A missing configuration file alone is inconclusive.

Verify the installed bot's mention handle from its PR comments or integration settings. Substitute that handle for `@coderabbitai` throughout, including quota queries, review requests and replies.

For an existing PR, inspect the current round before pushing. For new work, finish the complete patch, tests, required checks and any independent pre-commit review locally. Consolidate validated changes into one push. Open new PRs ready for review unless instructed otherwise. Opening a PR or pushing to it can start a review automatically.

When several PRs share the author's allowance, prioritize the release or dependency that unblocks the others. Confirm acceptance and check remaining capacity before triggering the next review.

## Read the current round

Refresh the PR state and full head SHA. Read the CodeRabbit check title and details, the bot's raw walkthrough comment (including edits), submitted review bodies, inline comments and review threads with replies. Paginate all results. Match events to the commit and attempt, using timestamps and run IDs where available.

- **Queued or running** — Wait for completion. Avoid duplicate commands and pushes that could interrupt the run.
- **No run for this head** — Allow time for automatic review to start. Check for pending requests, exclusions and remaining capacity before requesting review manually.
- **Rate limited** — Follow the cooldown procedure below. A green or neutral `Review rate limited` check can coexist with an earlier approval.
- **Skipped, paused or cancelled** — Inspect the reason. Correct the cause within scope or report the blocker. Respect intentional exclusions and pauses.
- **Failed** — Read the error and address any underlying cause within scope. For a transient failure on an unchanged head, follow the capacity and duplicate checks below, then retry once with `@coderabbitai full review`. An incremental request can skip a commit recorded as reviewed during the failed attempt. If the failure persists, report the error and run link.
- **Completed** — Verify the reviewed SHA. When the bot exposes `final_review_risk_coverage`, check for `kind: reviewed` and compare `coveredCommitId` with the full head SHA. Otherwise use an explicit completed bot review tied to that commit. A check color, summary, request acknowledgement or older review alone cannot establish coverage. Investigate conflicting evidence before proceeding.

## Wait for included capacity

1. Use the latest applicable reset time. For a relative estimate, add the delay to the timestamp of the bot response that supplied it. Record the UTC deadline, PR, SHA, last request and any failed run ID and retry status privately. If the window is unclear, check the walkthrough or ask once with `@coderabbitai reviews remaining?` when authorized. Avoid assuming a fixed hourly quota.
2. Respect any shared review queue. If another PR owns the next slot, defer to the agreed handoff. If you own the follow-up, schedule a read-only queue check at the deadline. Avoid competing pushes or requests.
3. Prefer an authorized one-time reminder that resumes this conversation at the bot's deadline with the saved context and next action. Reuse or reschedule the existing reminder for this wait. Cancel obsolete reminders when the task ends or the wait is superseded. Verify the active schedule, time and destination before reporting automatic resumption. Then end the active wait.
4. If automatic resumption is unavailable or unverified, say so. A notification alone requires someone to resume the task. Use an authorized notification for a manual handoff, or a foreground wait if continuous monitoring is required and supported. Otherwise report the deadline and next action. Avoid polling during the cooldown.
5. On return, refresh the PR state, head SHA, queue, capacity, latest commands and bot activity. Stop if closed. Reassess changed heads. If a review is running or already covered this head, follow that round. Honor newer deadlines and check for unanswered requests before posting again.
6. When capacity returns and a review is still needed, post `@coderabbitai review` alone in a top-level PR comment for incremental changes. Use `@coderabbitai full review` only when a fresh review of the whole PR is needed. Stay within the included allowance. Verify the posted comment and the bot's response. If limited again, wait for the revised deadline. If delivery is uncertain, reconcile the timeline before retrying.

## Work through the feedback

Read findings even when there are zero open threads. Check the review body for outside-diff findings and collapsed sections. Evaluate each claim against the current code, tests and intended behavior. For findings without a thread, link the original review in one PR comment and identify each affected file or finding.

- **Valid** — Batch corrections and regression tests. Repeat the project's local checks and required pre-commit review, push once, then reply with the commit and evidence. Verify each fix before resolving its thread.
- **Disputed** — Mention `@coderabbitai` in the original conversation. Explain the reasoning with concrete evidence. Keep the thread open until the bot replies. Read its answer, address objections and revise the fix if warranted. Silence or an outdated diff does not settle a disagreement.

After each push, return to the current round. Track outstanding conversations across rounds. For an unanswered mention, verify delivery and wait for a reply. If the bot reports it cannot respond, the agreed monitoring window ends, or spaced follow-ups show no activity and no pending run, report the unresolved point and link. Leave the discussion open. Avoid repeated pings and bulk resolution.

## Finish

Re-read the head, coverage, feedback and required CI together. If the SHA moved, repeat the loop. Report the reviewed SHA, fixes, outstanding items and CI outcome separately. Merge only when authorized, the final head is covered, discussions are settled and all project requirements pass. Use normal branch protection with a head SHA guard and verify the result.

For changing service behavior, consult CodeRabbit's [rate limits](https://docs.coderabbit.ai/management/rate-limits), [review commands](https://docs.coderabbit.ai/reference/review-commands) and [status checks](https://docs.coderabbit.ai/pr-reviews/status-check).
