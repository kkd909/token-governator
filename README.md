# Token Governator

**Design-system governance tooling** — validate design tokens against a three-tier schema before they enter the design↔code pipeline.

This is **not** Checkpoint. Checkpoint is the Figma plugin (detect → confirm fix → export in-file). Token Governator is the **schema + audit dashboard** that sits on the JSON handoff: import tokens, flag violations with fix guidance, export clean JSON for engineering.

[Live demo](https://kkd909.github.io/token-governator/audit-dashboard.html) · [Portfolio](https://kkd909.github.io/portfolio/) · [Meridian case study](https://kkd909.github.io/portfolio/case-study-meridian.html)

---

## What hiring managers should see

Built for **design technologist / UX engineer** evaluation: a small, runnable tool that encodes standards as product behavior—not a slide deck about tokens.

| Target pattern | How this repo shows it |
|---|---|
| Design systems tooling (Figma ↔ APIs ↔ eng) | JSON import/export + five enforceable rules |
| Prototypes in real code | Single-file dashboard, no build step—open and click |
| AI-assisted design org tools | Ready surface for “explain this violation” later; governance stays fail-closed (human applies fixes) |
| Prompt → UI component mapping | Semantic/component tiers are the contract LLM output should bind to |
| Enterprise dense UI systems | Same token model used across Meridian / BillingSignalState motion tokens |

**Not a lead artifact for:** cloud FinOps / cost-optimization roles—use Billing Intelligence there.

---

## Live demo

**Correct URL:** https://kkd909.github.io/token-governator/audit-dashboard.html

Open the dashboard → review compliance score and rules → export tokens. Sample payloads live in [`samples/`](./samples/).

---

## Token architecture

```
Primitive → Semantic → Component
color.blue.500 → color.accent.default → button.bg.default
```

Components never reference primitives directly. Theme and client variants stay a single-layer change.

## Governance rules

| Rule | Severity | Description |
|---|---|---|
| No Hardcoded Colors | ERROR | Colors must reference semantic tokens |
| Spacing on 8px Grid | ERROR | Spacing must be on-grid (4/8px multiples) |
| Semantic Naming | ERROR | Names describe intent, not appearance |
| Component Token Scope | WARNING | Components resolve through semantic tier |
| Dark Mode Pairing | WARNING | Semantic colors need a dark pair |

Schema source of truth: [`token-governance-schema.json`](./token-governance-schema.json)

## Workflow

```
Figma Variables export (JSON)
        ↓
Upload / paste into Token Governator
        ↓
Validate against schema · violations + fix guidance
        ↓
Designer corrects (human in the loop)
        ↓
Export clean JSON → engineering / Storybook / CSS variables
```

## Related portfolio work

| Artifact | Relationship |
|---|---|
| **[Checkpoint](https://kkd909.github.io/portfolio/case-study-plugin.html)** | In-Figma audit + confirm-fix + token export. Companion product; separate codebase. |
| **[Meridian Design System](https://github.com/kkd909/meridian-design-system)** | Storybook / MatterTable consume governed tokens (e.g. budget thresholds as tokens, not magic numbers). |
| **BillingSignalState** | Motion tokens (`--duration-calm`, `--duration-signal`) follow the same semantic naming rules. |

---

## Stack

Vanilla HTML/CSS/JS — intentional. Governance tooling should run for designers without a Node toolchain.

## Repo layout

```
audit-dashboard.html          # Interactive auditor (GitHub Pages entry)
token-governance-schema.json  # Rules + token architecture
samples/                      # Before/after JSON for demos
README.md
```

## Next brush-up (role-aligned)

1. Wire sample import so one click loads a failing payload, then a clean pass.
2. Surface rule “why it exists” copy next to each violation (standards storytelling for leadership reviews).
3. Optional: Claude/Cursor-assisted *explanation* of violations—never auto-write tokens without confirm (matches approve-first AI stance).
4. Optional TS module extracting validators from the schema for unit tests / CI—stronger for Staff UXE / SSOG code-review bar.
