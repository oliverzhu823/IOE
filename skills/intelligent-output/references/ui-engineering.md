# Generative UI & Schema-driven UI

Use this guide for dynamic AI result areas, interactive reports, and agent workspaces. Keep application shells—navigation, auth, billing, and permissions—deterministic.

## Pick the Simplest Mechanism That Fits

- **Fixed business schema + deterministic views**: Use when a task produces a stable structure. For example, in a meeting transcription app, extract decisions, owners, due dates, and transcript segment IDs once; reuse that single dataset to render summaries, action lists, and document exports with clickable timestamp back-links. Switching views, filtering, and exporting all reuse the same data.
- **Tool-result-to-component mapping**: When you only need a few dynamic widgets, map trusted tool receipts onto existing calculators, approval panels, or workflow components—each with explicit parameters, states, and execution boundaries.
- **Controlled UI Spec**: Only when component selection and layout must vary dynamically by task, provide a whitelisted component catalog and let the model compose types, layout, and data references while reusing your existing framework, design system, and transport layer.

## Keep Business Data and UI Specs Strictly Separate

**Data** stores facts, units, metric definitions, sources, and verification status. **Schema** defines valid business records and component props in application code. **Spec** describes component types, stable IDs, layout, and data references. Trusted components read business numbers via `dataRef` from the current scope—never let the UI Spec duplicate or recompute those values.

1. **Structural validation**: Validate types, required fields, and unknown keys with your schema validator (e.g., discriminated unions tagged by `type`).
2. **Semantic & resource validation**: Verify ID uniqueness, tree size/depth limits, node references, allowed data paths, tenant/resource permissions, and whether data shapes and units match the target component. For flat node trees, block cycles and dangling references.
3. **Trusted rendering**: Render exclusively through a component registry. Restrict conditional visibility to declarative operators; never execute model-generated scripts or inject unsanitized HTML. Model-generated buttons and menus express action intent only.
4. **Client fallback**: Match rendering to client capabilities (components, actions, streaming). If a component is missing, a reference breaks, or validation fails, fall back cleanly to readable text or tables derived from trusted data—preserving conclusions, evidence, and states.

When supporting multiple clients or historical snapshots, version the protocol, business schema, and component catalog independently, and assign each UI instance a `revision`. Keep semantic data, presentation, actions, state sync, and transport decoupled so old records open via compatibility readers, migrations, or text fallback.

## Actions, Streaming, and State Isolation

| Action Type | Handling |
| --- | --- |
| View switch, filter, expand, slider modeling | Handle client-side with deterministic formulas and explicit assumptions—no extra model call needed. |
| Save, export, controlled write, or execution | Bind to registered actions; the server independently validates identity, tenant, resource, parameters, and required approval, then records the result. |
| Re-explain, revise a plan, or re-run semantic extraction | Invoke the agent with the current goal, user action, and relevant data references. |

Separate business state, agent state, user state, and UI state. Allow writes only to their designated state paths, preserving user edits and local selections. Apply incremental patches with stable IDs, `baseRevision`, and allowed paths on a copy first, then validate completely and commit atomically; prompt for sync or conflict resolution on stale versions. During streaming, render only validated blocks driven by real events, reserve space for charts to avoid layout jump, and degrade failed blocks locally.

Approvals and cancellation are enforced by the runtime (see [Conversational UX](conversational-ux.md)). Verify keyboard accessibility, mobile layout, textual state labels, and real interaction behavior. Protocol tests should cover valid and missing refs, unknown components, unauthorized actions, stale patches, preserving user input across refreshes, and text fallback from valid data.
