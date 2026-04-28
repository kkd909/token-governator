# Token Governance — Meridian Advisory Design System

Interactive token governance dashboard with JSON import/export. Validates design tokens against a 5-rule governance schema before they enter the design-to-code pipeline.

## Live Demo

[audit-dashboard.html](https://kkd909.github.io/token-governance/audit-dashboard.html)

## What This Demonstrates

**Governance at scale** — how to prevent design system chaos as teams grow:

| Without Governance | With Governance |
|---|---|
| Designer hardcodes `#0369a1` | Schema flags: use `color.accent.hover` |
| 13px spacing breaks the grid | Rule catches off-grid values before handoff |
| Token named `color.darkBackground` | Naming rule enforces semantic intent |
| Violations discovered in code review | Caught at design time via JSON upload |

## The Token Architecture

```
Primitive → Semantic → Component
color.blue.500 → color.accent.default → button.bg.default
```

Three tiers enforce composition — components never reference primitives directly. This makes theme switching (light/dark, client variants) a single-layer change.

## Governance Rules

| Rule | Severity | Description |
|---|---|---|
| No Hardcoded Colors | ERROR | All colors must reference semantic tokens |
| Spacing on 8px Grid | ERROR | All spacing must be multiples of 4 or 8px |
| Semantic Naming | ERROR | Token names must describe intent, not appearance |
| Component Token Scope | WARNING | Components must resolve through semantic tier |
| Dark Mode Pairing | WARNING | Every semantic token needs a dark mode value |

## JSON Import/Export Workflow

```
Designer updates tokens in Figma
    ↓ Export Variables as JSON
Upload to governance dashboard
    ↓ Validates against schema
Violations flagged with fix guidance
    ↓ Designer corrects
Download validated JSON
    ↓ Engineers import to codebase
```

This is the design ↔ code bridge — the most painful handoff in design systems, automated.

## How This Connects to Other Portfolio Work

- **Checkpoint** — The same governance rules power the Figma plugin's audit engine. Token violations caught here map directly to Checkpoint's `tc-fill-hardcoded` and `tc-typography-raw` rules.
- **Meridian Design System** — The MatterTable component's budget thresholds (70% amber, 90% red) are token values from this schema, not hardcoded conditionals.
- **BillingSignalState** — Motion tokens (`--duration-calm: 0ms`, `--duration-signal: 300ms`) follow the same semantic naming convention enforced here.

## Stack

Vanilla HTML/CSS/JS — no build step, no dependencies. Intentional: governance tooling should be accessible to anyone on the team, not gated behind a Node environment.

## Context

Part of the Meridian Advisory case study — [kkd909.github.io/portfolio](https://kkd909.github.io/portfolio)
