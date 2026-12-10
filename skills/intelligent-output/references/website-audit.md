# Client Decision Reports & Website Audits

Use this guide for website audits, growth diagnostics, business analyses, or any formal deliverable prepared for executives or clients.

## 1. Three-Layer Decision Report Architecture

### L1 · Executive Overview

1. **One-line verdict**: Call out the primary bottleneck and qualitative conclusion immediately.
2. **Key metrics & boundaries**: Select measured metrics that actually inform decisions, with timeframe, units, and definition. Provide a composite score only when the business already has a scoring methodology and evidence is complete.
3. **Priority actions**: Surface confirmed P0 blockers first, then order remaining work by business impact, cost, and dependencies.
4. **Scenario modeling**: Include only when there is a clear decision need and explainable inputs. Keep measured baselines separate from assumptions, compute fixed formulas deterministically in code, and state validity boundaries.

### L2 · Findings Grouped by Business Problem

Group findings according to actual audit scope. Write headings as evidence-backed findings (e.g., *"No primary CTA above the fold on the mobile pricing page"*). When conversion data is unavailable, label business impact as an unverified inference. Common domains:

1. **Traffic & SEO indexing**: Crawlability, title/meta tags, structured data, internal linking, core keyword coverage.
2. **Landing page & conversion UX**: Above-the-fold value proposition, CTA clarity, form friction, mobile usability.
3. **Performance & engineering quality**: Core Web Vitals, load times, broken links, responsive rendering.
4. **Commercial loop & trust/security**: Pricing clarity, checkout/webhooks, privacy compliance, HTTPS, trust signals.

When prioritizing across teams with comparable impact and effort estimates, use an Impact × Effort matrix:
- High impact + Low effort → Quick win (fix first)
- High impact + High effort → Major project
- Low impact + Low effort → Fill-in
- Low impact + High effort → Defer

For every issue, specify priority (`P0` blocker, `P1` major, `P2` optimization), business impact, evidence or verification gap, fix plan, acceptance criteria, and owner role. Keep critical limitations in L1 and long logs or screenshots in L3.

### L3 · Evidence & Execution Handoff Pack

- **Actionable checklist** grouped by owner role so engineering and operations can turn it straight into tickets.
- **Raw evidence appendix**: Affected URLs, measured performance/status readings, and comparison notes.
- **Audit scope & open items**: Explicitly disclose sampling scope, unavailable data sources (e.g., no GA4 or backend order access), and definitions awaiting client confirmation.

## 2. Domain Data Before Rendering

Extract and structure verified facts into JSON first, then render Markdown or interactive HTML from that dataset so formatting never alters numbers:

```json
{
  "schemaVersion": "1.0",
  "auditMeta": { "clientName": "", "domain": "", "auditedAt": "", "scope": [], "limitations": [] },
  "executiveSummary": { "verdict": "", "priorityActions": [] },
  "roiAssumptions": null,
  "issues": [
    {
      "id": "issue-01",
      "domain": "seo | conversion-ux | performance | business-security",
      "severity": "P0 | P1 | P2",
      "quadrant": "quick-win | major-project | fill-in | defer",
      "ownerRole": "frontend | backend | content | design | ops",
      "title": "",
      "businessImpact": "",
      "evidence": { "status": "unverified", "refs": [], "observedFacts": [] },
      "recommendation": "",
      "acceptanceCriteria": ""
    }
  ]
}
```

Derive issue counts directly from the in-scope list. An empty array simply means zero items in that list. Explicitly mark unknown or uninspected facts both in the relevant field and in `auditMeta.limitations`.

## 3. Single-File Interactive HTML Reports

When the user asks for interactivity—or when filtering and scenario modeling genuinely save effort—deliver a self-contained single-file HTML report. Metrics, conclusions, and evidence must remain readable even if interactive scripts fail.

- Use collapsible details when evidence is lengthy; add severity, domain, or owner filters when item counts grow. Include local checklists only when the user wants to track remediation, and keep local checkboxes visually distinct from authoritative execution status.
- State exact definitions and exclusions for scenario calculators (e.g., `monthly visitors × conversion delta (percentage points) × average order value` for incremental revenue). When discussing profit or ROI, list cost assumptions explicitly and distinguish incremental revenue, net gain, and ROI.
- Include print styles that expand core evidence and preserve units, definitions, and limitations for PDF export. Verify mobile reading, keyboard navigation, real filtering, and print output.
- Allow only safe URL schemes for external links. Render client content and scraped text strictly as text (never raw HTML). Respect user authorization for any export or sharing channel.
