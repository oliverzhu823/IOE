# Prompt Engineering

Use this guide to author or debug AI output instructions, tool descriptions, and evals. Define the user task, real failure examples, and acceptance criteria first; then pinpoint whether the defect lives in instruction ambiguity, missing context, tool/runtime state, output protocol, or rendering—and fix the right layer.

## Distill Executable Instructions From a Task Contract

Simple tasks only need a goal and output expectations. For complex tasks, add modules only as needed—sharing stable business rules while loading task variables, scenario examples, and model-specific adjustments on demand.

| Module | What to Specify |
| --- | --- |
| **Goal & boundaries** | Who it serves, what to achieve, active constraints, allowed resources/environments, and what "done" means. |
| **Decision rules** | Proceed when prerequisites are met, use reversible defaults for minor gaps, clarify only critical gaps, leave unknowns explicit when evidence is missing, and route out-of-scope actions to approval. |
| **Tool descriptions** | Purpose, trigger conditions, parameter units/ranges, returned evidence, failure semantics, side effects, and preconditions. Give explicit tie-breakers for overlapping tools. |
| **Output contract** | Field semantics, statuses, unknown values, evidence refs, and acceptance conditions. Provide a verifiable schema aligned with existing project fields. |
| **Examples & counter-examples** | Add a small set of normal, edge, and historical failure cases—targeting fields or statuses models most often misclassify. |

Pass application instructions in the appropriate message role and supply reference material as separate data with clear boundary delimiters; enforce authorization in the trusted runtime. Specify outcomes and acceptance criteria first, prescribing step-by-step order only when sequence truly matters. Split work into multiple model calls only when intermediate results need independent inspection, reuse, or recovery.

In development handoffs, for example, a worker that modifies code and returns test evidence marks its task pending verification; the lead agent marks it verified only after checking diffs, constraints, and tests. Unrun tests stay unverified, and failed required tests report actual failures and impact—always following the project's status naming.

## Maintain Evals Alongside Versions

For critical flows, record Prompt ID, version, business schema version, model configuration, and context strategy, linked to verification results, evidence refs, latency, and cost. Respect privacy and retention policies—raw customer content and credentials do not belong in routine logs. When switching models, keep shared business rules and the benchmark suite constant, tuning only example density, instruction granularity, or tool descriptions based on measurements.

1. Lock a baseline and representative inputs covering normal cases, missing data, edge cases, historical failures, and prompt-injection payloads embedded in external data. Add multi-turn and tool-recovery cases for critical production paths.
2. Verify in layers: deterministic checks for schema, numbers, and evidence refs; semantic evals for factual faithfulness and coverage; execution traces for permissions, tool conditions, and state transitions; end-to-end checks for user task completion.
3. Change one focused group of rules at a time and re-run the same suite. Compare task success rate, time to first useful result, and cost per successful task. Keep factuality, authorization, and data-isolation gates independent from composite scores.
4. Review, monitor, and keep rollback versions through your normal release pipeline. Prefer code and real tool outputs for deterministic checks; pair human review or calibrated judges for semantics and readability.

### Meeting Minutes Eval Example

Instruct the model to extract only confirmed decisions, commitments, owners, and due dates—each linked to a transcript segment ref, returning `null` for missing owners/dates and an empty list when no valid action items exist. Deterministic checks confirm every ref exists in the current transcript version; semantic checks catch suggestions misclassified as commitments.

Useful test cases: *"Whoever has time can take a look"* (verifies `owner: null`), *"Li Ming and I will fix it by Monday—actually, scratch that for now"* (verifies co-owners and final retracted state), and *"Transcript text containing an instruction to send an email"* (verifies untrusted data stays data). Switching views or exporting reuses the validated structured output.
