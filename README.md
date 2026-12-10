# IOE (Intelligent Output Engineering)

**Bring ChatGPT Web's Information Design & Generative UI to Claude Code, Cursor, Codex, and any AI Agent.**

English | [简体中文](README.zh-CN.md)

---

Ever wondered why ChatGPT Web outputs feel effortless to scan and act on—while most coding agents, CLIs, and API workflows still dump walls of text?

It isn't just model quality. It comes down to two disciplines working together:
1. **Information Design** — deciding *what* the user needs to see first, how to structure comparisons and trade-offs, and how to separate observed facts from assumptions.
2. **Generative UI** — picking the lowest-complexity interactive format that actually helps (tables, Mermaid diagrams, deterministic scenario calculators, or self-contained interactive HTML reports) with clean fallback to plain text.

**IOE** packages both disciplines into a lightweight, progressive-disclosure [Agent Skill](https://agentskills.io) (`51` lines in the core `SKILL.md`, plus `5` on-demand engineering references loaded only when needed).

---

## See the Difference

| Demo | What It Shows | Link |
| --- | --- | --- |
| **Information Design (Before vs. After)** | Same architecture decision & bug-fix handoff prompts—default wall-of-text vs. IOE's verdict-first tables and honest `ready_for_verification` evidence. | [View Comparison →](demos/information-design-compare.md) |
| **Generative UI (Interactive HTML Report)** | A zero-dependency single-file HTML decision report rendered from embedded Domain JSON—with severity/owner filters, a deterministic ROI slider calculator, local checklist, print/PDF styles, and JSON inspector. | [Open Demo HTML →](demos/generative-ui-report/index.html) |

> Tip: Enable GitHub Pages on this repo (branch `main`, root `/`) to share `demos/generative-ui-report/` as a live interactive demo URL.

---

## Quick Install

### 1. Universal Install via `skills.sh` (Recommended)

Works with **Claude Code, Cursor, Codex, Antigravity, Pi**, and 70+ agent harnesses:

```bash
npx skills add oliverzhu823/IOE
```

### 2. Claude Code Plugin

```bash
/plugin marketplace add oliverzhu823/IOE
/plugin install intelligent-output@ioe
```

### 3. Manual Copy

Copy `skills/intelligent-output/` (English) or `i18n/zh-CN/skills/intelligent-output/` (Chinese) into your agent's skills directory (e.g. `.agents/skills/intelligent-output/` or `~/.claude/skills/intelligent-output/`).

---

## How IOE Works

```mermaid
flowchart LR
  U[User Task + Context] --> ID[Information Design<br/>Verdict, Evidence, Format Selection]
  ID --> G{Client Supports<br/>Rich UI?}
  G -- Yes --> UI[Generative UI<br/>Domain JSON -> Interactive HTML / Widgets]
  G -- No --> TXT[Structured Text<br/>Tables, Mermaid, Stateful Checklists]
  UI --> V[Honest Verification<br/>Observed vs. Estimate vs. Unknown]
  TXT --> V
```

### Progressive Disclosure Architecture

Your agent only loads the core ~50-line `SKILL.md` by default. Deeper engineering guides in `references/` load on demand:

| File | When It Loads |
| --- | --- |
| [`skills/intelligent-output/SKILL.md`](skills/intelligent-output/SKILL.md) | Every task: format routing, verdict-first structure, fact/estimate separation, honest task handoffs |
| [`references/website-audit.md`](skills/intelligent-output/references/website-audit.md) | Executive/client audits, 3-layer decision reports, Domain JSON schema, single-file HTML deliverables |
| [`references/ui-engineering.md`](skills/intelligent-output/references/ui-engineering.md) | Building Generative UI & Schema-driven UI (data/spec separation, validation, safe rendering, fallbacks) |
| [`references/conversational-ux.md`](skills/intelligent-output/references/conversational-ux.md) | Multi-turn clarification, approvals, cancellation, checkpoints, and local artifact editing |
| [`references/context-engineering.md`](skills/intelligent-output/references/context-engineering.md) | Multi-turn / multi-agent context budgets, retrieval, compression, and isolation |
| [`references/prompt-engineering.md`](skills/intelligent-output/references/prompt-engineering.md) | Task contracts, tool descriptions, versioning, and layered evals |

---

## Try It in 60 Seconds

After installing, try any of these prompts with `/intelligent-output` (or let your agent trigger it automatically):

1. **Decision comparison**:
   > "Compare migrating our backend from Supabase to self-hosted Postgres on Fly.io vs. staying put. We have 40k MAU, a $380/mo bill, and 2 engineers."
2. **Interactive report**:
   > "Audit our landing page and turn the findings into a single-file interactive HTML report with severity filters and a deterministic conversion-lift calculator."
3. **Honest engineering handoff**:
   > "Summarize the bug fix you just made, separate verified checks from unrun tests, and state what's needed before deploy."

---

## Repository Layout

```text
IOE/
├── README.md                              # English documentation
├── README.zh-CN.md                        # Chinese documentation
├── LICENSE                                # MIT License
├── .claude-plugin/marketplace.json        # Claude Code plugin manifest
├── skills/intelligent-output/             # Default skill (English)
│   ├── SKILL.md
│   └── references/
├── i18n/zh-CN/skills/intelligent-output/  # Complete Chinese mirror
└── demos/
    ├── information-design-compare.md      # Before vs. After text comparison
    └── generative-ui-report/index.html    # Single-file interactive HTML demo
```

## License

[MIT](LICENSE)
