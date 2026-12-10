# Conversational UX

Design around the complete user task: entry, execution, delivery, revision, and recovery. Conversation fits open-ended goals; selectors fit bounded choices; local controls fit parameter tuning; persistent artifacts fit long-form editing. Add controls only when they measurably reduce action or decision cost.

## Decide When the User Should Intervene

Classify every turn first: new task, scope change to an active task, status check, partial artifact edit, approval, or cancellation. Inherit active project constraints. Choose reversible defaults when safe and disclose them if they affect outcomes. Ask targeted questions only for missing prerequisites or real trade-offs, stating how each option changes the result. Advance independent work within granted permissions—never push internal tool selection or coordination onto the user.

Configure execution capability separately from action permissions. Even if the model or executor changes, the task stays bound to the trusted runtime's permissions, environment, and resource scope. For long-running tasks, confirm a concise goal upfront, report milestones, blockers, and pending approvals from real runtime events, and close delivery against the goal, artifacts, evidence, and remaining limitations.

## Let Users Pause, Approve, Cancel, and Resume

At the product layer, separate chat messages, task state, execution events/approvals, and versioned artifacts. A task record holds the goal, active constraints, current revision, checkpoints, and linked artifacts. Model states as needed—planned, running, awaiting clarification/approval, verifying, blocked, completed, failed, cancelled—driven strictly by actual runtime events.

1. **Awaiting approval**: Before a controlled action runs, show the exact action, target resource, environment, parameters, impact, and approve/reject controls. Save a checkpoint, block unapproved calls in the runtime, and release worker processes if needed.
2. **Resuming execution**: On the server, verify caller identity and permissions, and match the approval against action, resource, environment, parameter digest, task version, and expiry. Re-authorize if scope changed, enforce idempotency on retries, and verify actual downstream execution state.
3. **Cancellation & interruption**: Propagate cancellation to the execution layer. Distinguish *cancel requested*, *stopped*, and *side effects already applied* in the UI. Reconnect streams from an event cursor, and recover tasks from persisted checkpoints—checking external state before retrying side-effecting steps while preserving completed work.

## Iterate Locally Around Artifacts

Give artifacts stable IDs and versions. Tie edit requests to the artifact version, selection, or section ID; apply diffs while protecting untouched sections and user edits, and re-read or prompt on concurrent version conflicts. Surface artifact-scoped actions directly—such as jumping from a meeting decision to the source transcript timestamp, adding a decision, revising one section, or exporting the current version.

## Test End-to-End Task Flows

Cover constraint inheritance, autonomous progress on minor gaps, real ambiguity clarification, partial updates, expired approvals, cancellation feedback, stream reconnection, avoiding duplicate side effects on recovery, cross-project isolation, and honest verification. Track task completion rate, time to first useful result, repeat-clarification rate, correction cost, recovery rate, and cost per successful task. Audit approval-to-execution consistency independently.
