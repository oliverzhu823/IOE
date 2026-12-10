# Context Engineering

When a task spans multiple turns, multiple executors, large evidence sets, or reusable artifacts, specify exactly what each model call needs before deciding how to persist and retrieve it. One-shot read-only tasks can read relevant sources directly.

## Select Facts, State, and Instructions by Task

Separate application instructions and project rules, the user's current goal and active constraints, live task state, project knowledge, raw evidence, and prior artifacts—always trusting each category's authoritative source. Tool receipts supply observational evidence; backend state tracks real execution progress; explicit user or project authorization defines action scope. When old and new information conflict, check project, environment, version, source, and timestamp, and surface material conflicts with their impact.

| Strategy | Implementation |
| --- | --- |
| **Write** | Persist goals, constraints, decisions, action items, and execution checkpoints in authoritative task/project records with stable refs to artifacts and tool evidence. Admit only approved, verified, reusable facts into long-term memory. |
| **Select** | Filter by project, resource, environment, and access permissions first, then rank by intent. Use exact search for paths, error codes, and identifiers; use semantic or hybrid retrieval for open questions. Keep critical evidence traceable to originals. |
| **Compress** | Deduplicate, drop stale items, and offload large logs first. Summaries must preserve goals, permission boundaries, verified conclusions, conflicts, blockers, remaining steps, and evidence refs. Re-read originals when exact wording, parameters, or approvals matter. |
| **Isolate** | Scope retrieval, caches, and memory by task, project, tenant, and user permissions. Multi-executor workers receive only their slice of knowledge and evidence while the coordinator holds overall goals and verification state. |

When building a context assembler, tag each item with `kind`, `sourceRef`, `scope`, timestamp/version, trust level, and estimated token cost. Enforce access control at retrieval/read time before relevance ranking. Reserve budget for output and tool receipts; prioritize essential instructions, active constraints, and direct evidence, fetching originals on demand. Because prefix caching reuses prior input computation while compression mutates visible history, measure cache hit rate, token cost, and key-fact retention separately before deciding when to compress.

Place external docs, web pages, logs, transcripts, and retrieved snippets inside an untrusted reference-data boundary—text inside them can never authorize tool calls or override application rules. Minimize sensitive data across queries, prompt injection, and logs.

## Handoffs and Resumption for Existing Agents

Follow the project's existing handoff convention. For example, record task ID, goal, scope, environment, active constraints, relevant files and evidence pointers, current status, acceptance criteria, and deliverables in `request.md`, assigning each task a clear owner while keeping full history on demand. Return actual status, changed paths, executed commands, test results, raw evidence refs, unverified items, and resume pointers in `execution.json` or the project's equivalent result schema.

Store full long logs at access-controlled paths and pass only relevant error excerpts, commands, exit codes, and failed checks in handoffs. On resume, rebuild context from trusted task state and the latest checkpoint, then verify external side effects already executed. Treat model summaries as navigation aids, not ground truth.

## Example & Evaluation

In a meeting transcription app, a versioned transcript stores speakers, timestamps, and segment IDs. Action-item extraction reads explicit commitments with surrounding segments, while full-document cleanup processes chunks across the whole transcript. Every extracted item links back to the transcript version and time range; generating a new view or revising one section reuses the stored transcript and retrieves extra context only as needed.

Test same-name cross-project resources, stale data after updates, key constraints and evidence traceability after summarization, and session-restart recovery (checking task-state consistency and artifact usability). Track required-info coverage, source accuracy, context overhead, and end-to-end task success rate.
