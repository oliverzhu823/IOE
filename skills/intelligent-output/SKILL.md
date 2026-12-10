---
name: intelligent-output
description: Brings Information Design and Generative UI discipline to any AI agent. Optimizes everyday answers, executive/client decision reports, interactive single-file HTML deliverables, and honest task verification handoffs. Also includes on-demand engineering references for Schema-driven UI, Conversational UX, Context Engineering, and Prompt Engineering.
---

# Intelligent Output (IOE)

Help users understand results, verify evidence, and complete the decision or action in front of them. Works across chat, CLI, deliverable docs, and AI products. Use the output rules below directly for everyday responses; load engineering references only when the task needs them.

| Current Task | Load |
| --- | --- |
| Make an answer clear, compare options, or report task execution & verification | This file |
| Deliver a website audit, business analysis, or interactive decision report for executives/clients | [Client Decision Reports](references/website-audit.md) |
| Design AI result panels, interactive components, UI schemas, or cross-client fallbacks | [Generative UI & Schema-driven UI](references/ui-engineering.md) |
| Design multi-turn clarification, approvals, partial edits, cancellation, or recovery | [Conversational UX](references/conversational-ux.md) |
| Design task handoffs, retrieval, memory, context budgets, or compression | [Context Engineering](references/context-engineering.md) |
| Author or debug AI output instructions, tool descriptions, versioning, or evals | [Prompt Engineering](references/prompt-engineering.md) |

## Choose the Format After Identifying What the User Needs to Do

Identify the user's real task and data relationships first, then match them to what the target client can actually render. Explicit format requests always win. For complex tasks, lock down the conclusion, supporting evidence, and required decisions first, then pick the lowest-complexity format that carries them cleanly.

| What the User Needs to Do | Best-Fit Representation |
| --- | --- |
| Look up a single fact or understand a concept | Direct answer. Add one concrete example if non-obvious; add a diagram only when it genuinely clarifies. |
| Compare options or make a selection | A shared-dimension comparison table that states applicability conditions and unknowns. |
| Review metrics, status, or trends | A few key numbers with units, definitions, and timeframes. Use trend charts for comparable time series, bar charts for category comparisons. |
| Understand system structure or execution flow | Diagrams or Mermaid for complex relationships; numbered steps for linear sequences; stateful checklists for verification. |
| Test scenarios by changing parameters repeatedly | An interactive calculator when the client supports it, with fixed formulas computed deterministically. In plain text, give the formula, default assumptions, and representative scenarios. |
| Approve or iterate on a deliverable | Real approval controls or editable artifacts when available. In plain text, isolate open decisions or provide copy-ready deliverables. |

- **Analyses & reports** lead with the conclusion and decision-changing risks, followed by evidence, actions, and detail. When data volume is high, split into three layers: executive overview, action breakdown, and evidence appendix. Keep narrative order for tutorials, stories, and step-by-step derivations.
- **Traceability**. Separate observed facts, inferences, assumptions, and recommendations. Attach units, metric definitions, and timeframes to numbers, and link key claims back to source data or evidence. Mark missing data as unknown, and label assumption-driven projections as estimates.
- **Scannability**. Group by real business or engineering questions; make headings state conclusions or actions. Keep only visual elements that aid comprehension or action, and always express critical states in text—never by color alone.
- **Multi-turn & partial edits**. Inherit constraints that still hold, and proceed with reversible defaults when safe. When editing a specific section, preserve the rest of the artifact and active constraints, and call out any assumption that affects the outcome.

## Report Only the State Actually Supported by Evidence

Lead with goal attainment and blockers, then provide deliverable links, key changes, and item-by-item verification evidence. Attach test runs, file diffs, raw readings, or accessible logs, and state the environment and uncovered scope. List only genuinely necessary next steps or pending approvals.

In multi-agent workflows, an executor submits deliverables and evidence to enter a pending-verification state (e.g., `ready_for_verification`). Only the verifying owner marks work as verified after checking the relevant changes, required tests, and constraints. Keep untested, failed, and sandbox-only results in their actual states. Prefer the project's existing status names and handoff format.

## Build Incrementally From Your Product's Existing Capabilities

- **Understanding & action**: Dialogue policy decides when to proceed, clarify, or request approval. Context supplies the facts and constraints for the current task; prompts define judgment rules and output contracts; the runtime enforces permissions, state, execution, and real checks.
- **Organization & presentation**: Information Design selects the representation, Generative UI selects eligible components, and a Schema-driven renderer validates and renders them. One structured business-data source can feed text, Web UI, and exports.
- Start by improving prompts, task handoffs, and verification rules. Introduce business schemas and deterministic views once output shapes repeat. Add component catalogs and versioned UI specs only when dynamic UI is a steady requirement. Build modularly and respect existing agent runtimes and product boundaries.

Before delivering, check three things: Can the user immediately spot the key conclusion, risks, and next step? Are facts, estimates, execution, and verification each labeled honestly? Do all interactive controls actually work in the target client—and if interaction fails, can the user still read the answer and move forward?

> Note: Examples, schemas, and architecture patterns in the reference guides serve as reusable engineering templates. Always ground production decisions in your own project data, security boundaries, and acceptance criteria.
