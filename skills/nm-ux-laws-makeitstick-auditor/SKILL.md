---
name: nm-ux-laws-makeitstick-auditor
description: Audit and elevate any web app, SaaS dashboard, landing page, onboarding flow, or interactive product using the 10 Classical UX Laws (Jakob's, Hick's, Fitts's, Miller's, Proximity, Von Restorff, Serial Position, Tesler's, Doherty Threshold, Peak-End) fused with 6 Ryo Lu Software-Craft Pillars, 6 Make It Stick learning pillars, and 12 binary ship gates. Use when reviewing UI clutter or "AI slop", fixing mobile touch/occlusion issues, sharpening visual hierarchy and primary CTAs, eliminating jargon walls, or running a pre-launch UX quality audit.
---

# 10 UX Laws, Ryo Lu Calm Craft & Make-It-Stick Interface Auditor

> **Core Premise:** Most product friction and "AI slop" interfaces collapse into the exact same structural mistakes: too many competing solid buttons, nested box-on-box static, jargon walls on first paint, tiny touch targets, slow blank transitions, and passive screens that never verify user understanding. Auditing all 10 UX Laws through one unified 12-Gate Craft & Learning Constitution fixes 80% of interface friction in a single pass.

## When to Use

- Auditing a SaaS dashboard, marketing landing page, onboarding wizard, documentation hub, or interactive tool that feels cluttered, overwhelming, or hard to grasp in 5 seconds.
- Stripping generic "AI slop" UI (5 competing accent buttons, 12 nested bordered cards, wall-of-jargon tooltips, tiny mobile tap targets, unconfirmed destructive reset buttons).
- Designing interactive onboarding, demos, or educational tools that need genuine user retention (**Make It Stick**: Predict-Before-Reveal, active retrieval, real-world transfer) instead of passive click-next illusions.
- Running a deterministic Desktop (`1440×900`) + Mobile (`390×844`) pre-launch UX ship gate.

**When NOT to Use:**
- Do not polish UI chrome before validating that the underlying feature or workflow should exist at all (run `nm-musk-five-step-delete` or problem-formulation discovery first).

## Problem Solved

Teams run fragmented, taste-driven UI critiques ("make it pop more", "add another badge") that actually *degrade* usability. Fusing the **10 Empirical UX Laws** with **Ryo Lu's calm workbench craft** and ***Make It Stick* active learning mechanics** gives builders an objective, binary, measurable audit that resolves cross-law tensions upfront (e.g., balancing simple first screens against pro power via `"3 + Fold"` progressive disclosure).

## Grounding & Source Attribution

Strictly grounded in **NoticingMind's Consolidated 10 UX Laws + Ryo Lu Craft + Make It Stick Standard**:
- **The 10 Classical UX Laws:**
  1. **Jakob's Law** (cross-screen convention parity, real browser Back `pushState`, predictable navigation).
  2. **Hick's Law** (choice architecture, `"3 + Fold"` choice budget: `<= 4` primary first-screen actions; progressive `<details>` disclosure).
  3. **Fitts's Law** (`>= 44×44px` mobile / `>= 40px` desktop touch targets, thumb-zone mobile docking, safe separation around destructive buttons, direct canvas manipulation `D=0`).
  4. **Miller's Law** (`7±2` chunking, plain-human primary copy with technical subscripts / inline glossary chips).
  5. **Law of Proximity** (`2.5x` Gestalt spacing ladder: `4px` field / `14px` control / `24px` section; `<= 3` visible bordered cards; hairline dividers instead of box-on-box nesting).
  6. **Von Restorff Effect** (strict **3-Tier Accent Ladder**: MAX **1** solid primary-fill CTA per active view; quiet hairline/12% wash for tabs & toggles; strip competing thick accent stripes).
  7. **Serial Position Effect** (unmistakable 5-second primacy hook on arrival + memorable recency action takeaway at the bottom, never burying citations *after* the takeaway).
  8. **Tesler's Law** (conservation of complexity: absorb system complexity into smart defaults, pre-populated states, and progressive drawers instead of dumping raw config on users).
  9. **Doherty Threshold** (`< 400ms` perceived feedback, instant `< 16ms` skeleton/shimmer loaders, async asset hydration, zero multi-second blank voids, crisp `:hover`/`:active`/`:focus-visible` states).
  10. **Peak-End Rule** (unforgettable interactive peak + genuine completion closure card with next-step CTA and human-readable exit links, never a dead-stop reset).
- **The 6 Ryo Lu Craft Pillars:** `R1 Concepts Over Buttons`, `R2 Earned Simplicity`, `R3 Direct Manipulation`, `R4 Calm Legible Workbench`, `R5 Tactile Warm Materiality`, `R6 Progressive Disclosure & Agency`.
- **The 6 *Make It Stick* Learning Pillars:** `M1 Generation (Predict Before Reveal)`, `M2 Break Fluency Illusion`, `M3 Active Retrieval`, `M4 Concrete Everyday Elaboration`, `M5 Desirable Difficulty` (cut extraneous UI friction so 100% of effort goes into the real task), `M6 Real-World Transfer`.

## Diagnostic Intake Questions

1. **What exact interface, page, flow, or component are we auditing?** (Provide URL, screenshots, JSX/HTML/CSS code, or wireframe description.)
2. **Who is the primary first-time user, and what single action should they understand within 5 seconds of landing?**
3. **What viewports matter?** (Default: BOTH Desktop `1440×900` and Mobile `390×844`.)
4. **Is this a pure utility/checkout flow, a SaaS dashboard, or an interactive onboarding/learning product?** (Determines how heavily the *Make It Stick* Predict-Prove gates apply.)

## Step-by-Step Operational Protocol

### Step 1: Run the 5-Second First-Paint & Visual Calm Triage (Laws 2, 4, 5, 6, 7)
Inspect the arrival screen cold (Desktop + Mobile) and measure literally:
1. **5-Second Plain-English Hook (`Serial Position` + `Miller`):** Can a busy non-expert explain what this page does and what to click first in `< 5 seconds` without decoding acronyms? Flag every raw acronym/jargon wall (`LTV/CAC`, internal tags, dev slugs) for **Plain-Human Primary / Technical Subscript** rewrites.
2. **Solid CTA Count (`Von Restorff`):** Count every solid-accent filled button visible simultaneously. **Hard Rule: MAX `1` solid primary CTA per active view.** Demote active tabs to a `2px` underline and active toggles (`Filters: On`, `Labels: On`) to a quiet `12–14%` tint wash.
3. **Box & Stripe Diet (`Proximity` + `R1`):** Count nested bordered boxes in the primary workspace. Target **`<= 3` bordered containers**, replacing nested boxes with hairline dividers and a `2.5x` spacing hierarchy (`4px` label-to-input / `14px` sibling controls / `24px` section breaks).
4. **"3 + Fold" Choice Budget (`Hick` + `Tesler`):** Count primary first-screen controls. Cap default visible choices at **`<= 4` primary actions** (`<= 7` on hub/directory landings); move secondary tuning dials, advanced filters, raw formulas, and reference tables into closed-by-default progressive `<details>` drawers.

### Step 2: Run Ergonomics, Navigation & Safety Mechanics (Laws 1, 3, 8)
1. **Touch Floor & Mobile Occlusion (`Fitts`):** Verify every interactive button, tab, link, and slider hits **`>= 44×44px` on mobile** (`>= 40px` desktop) with `>= 6px` gap and `0px` horizontal overflow. Confirm captions/toasts never occlude the main stage/content on mobile (dock below instead of floating over 30–40% of viewport!).
2. **Destructive-Action Hazard Check (`Fitts` + `Tesler`):** Confirm reset, delete, or billing-charge buttons NEVER sit adjacent to routine toggles and ALWAYS require a 2-step confirmation.
3. **Convention & History Parity (`Jakob`):** Verify browser Back/Forward works cleanly (`pushState`, never broken hash/replace traps), `Escape` closes modals/drawers cleanly without ejecting the user off-page, and navigation labels stay consistent across sibling pages.

### Step 3: Run Speed, Direct Manipulation & Peak-End Check (Laws 9, 10 + *Make It Stick*)
1. **Doherty `< 400ms` Gate (`Law 9`):** Flag any transition, route change, or asset load causing a blank void `> 400ms`. Mandate immediate (`< 16ms`) skeleton/shimmer feedback, async heavy-asset hydration, and clear `:hover` / `:active` / `:focus-visible` states (plus `prefers-reduced-motion` support).
2. **Direct Manipulation (`R3`):** Where users inspect visual artifacts, charts, or cards, let them click/drag directly on the object (`D=0`) with pointer feedback rather than hunting distant sidebar forms.
3. **Active Peak & Memorable Closure (`Law 10` + `M1–M6`):**
   - Replace passive walkthroughs that silently wipe state with a **sticky climax prompt** handing control to the user (`"Your turn: try X"`).
   - For onboarding/explainers/diagnostics, embed at least one **Predict-Before-Reveal** step (`M1`) so users test a hunch before seeing the answer.
   - Lock closing order: collapsed `"Details & Sources"` → highlighted concrete `"Next Step / Use This Tomorrow"` closure card → max **3** human-titled onward links (never cryptic IDs).

### Step 4: Score All 12 Binary Ship Gates & Output Ranked `P0 -> P2` Fixes
Grade the interface cleanly on all 12 binary Pass/Fail gates using [templates/ux-10-laws-12-gate-scorecard.md](templates/ux-10-laws-12-gate-scorecard.md) and group fixes by highest systemic leverage first (shared CSS/component tokens before one-off page patches).

## Structured Output Template

````markdown
# 10 UX Laws & Calm-Craft Audit: <Product / Page / Flow>

## 1. Executive Scorecard (12 Binary Ship Gates)
- **Overall Result:** `<X / 12 PASS>` — `SHIP` | `FIX P0/P1 FIRST`
- **Highest-Leverage Systemic Root Causes (Fixing 1 Lever Solves Multiple Laws):**
  1. `<root cause>` *(Laws violated: `#X, #Y, #Z`)* -> **Single Fix:** `<shared token/component change>`
  2. `<root cause>` -> **Single Fix:** `<change>`

## 2. Prioritized Findings Table (Strict `P0 -> P2` Order)
| Sev | Laws Violated | Exact Location / Viewport | Measured Issue | Concrete Fix (Before -> After) |
|---|---|---|---|---|
| **P0** | L3 Fitts, L8 Tesler | `<component / 390px>` | `<exact metric, e.g., 28px tap target or unconfirmed Reset>` | `<exact CSS/DOM fix>` |
| **P1** | L6 Von Restorff, L5 Proximity | `<view>` | `<e.g., 5 solid accent buttons + 11 nested boxes>` | `<1 primary CTA + hairline sections>` |
| **P1** | L4 Miller, L7 Serial Pos | `<hero / table>` | `<jargon wall on first paint>` | `<plain-human primary + disclosure drawer>` |
| **P2** | L9 Doherty, L10 Peak-End | `<transition / completion>` | `<e.g., 1.8s blank load + dead-end finish>` | `<shimmer loader + closure CTA card>` |

## 3. 12-Gate Binary Checklist Summary
- **Visual Calm (R1, R2, R4):** `[ ] 1. Single Solid CTA` · `[ ] 2. <=3 Boxes & Striped Diet` · `[ ] 3. <=4 Primary Controls + Fold` · `[ ] 4. 0% Mobile Occlusion & >=44px Touch`
- **Craft & Speed (R3, R5):** `[ ] 5. Strong Figure-Ground Contrast` · `[ ] 6. Direct Manipulation & Hover/Focus` · `[ ] 7. <400ms Doherty Feedback` · `[ ] 8. Zero Dev/Debug Leaks`
- **Clarity & Retention (M1–M6):** `[ ] 9. 5-Second Plain-Human Hook` · `[ ] 10. Active Predict/Test Interaction` · `[ ] 11. Sticky Handoff (No Passive Reset)` · `[ ] 12. Reachable Closure & Clean Back History`
````

## SMB Problem-Solving Applications

- **Doubling SaaS Trial Activation & Landing-Page Conversion:** Stripping 6 competing primary-colored buttons down to 1 unmistakable CTA (`Von Restorff`), cutting hero jargon to a 5-second plain-English hook (`Miller`), and folding 14 advanced settings behind `"Advanced Options"` (`Hick + Tesler`) immediately lifts self-serve conversion.
- **Fixing Mobile Field-App Abandonment:** Auditing a trades/SMB mobile web app against the `>= 44px` Fitts touch floor, thumb-zone action docking, and `< 400ms` instant feedback eliminates frustrated field-tech drop-offs.
- **Turning Passive Customer Onboarding Into Retained Mastery:** Replacing a 10-slide click-next tour with a single interactive Predict-Prove micro-task + concrete closure card slashes support tickets.

## Quality Rubric & Anti-Patterns

**Pass Criteria:**
- [ ] Every finding cites concrete measurable evidence (button count, px height, latency ms, box count, verbatim jargon term) — zero vague taste opinions.
- [ ] Audits BOTH Desktop (`1440×900`) and Mobile (`390×844`) ergonomics explicitly.
- [ ] Consolidates root causes into high-leverage shared tokens/components rather than scattered one-off tweaks.
- [ ] All 12 binary ship gates are explicitly evaluated Pass/Fail.

**Anti-Patterns to Reject:**
- **"Make It Pop" Accent Inflation:** Making secondary toggles, tabs, and badges solid primary color until nothing stands out (`Von Restorff` inversion).
- **Box-on-Box Card Fatigue:** Wrapping every metric, note, and button group in its own heavy bordered card instead of calm whitespace and hairline dividers.
- **Dumbing Down vs. Earned Simplicity:** Deleting needed pro power instead of tucking it cleanly into progressive `<details>` drawers (`R2 + R6`).
- **Desktop-Only Auditing:** Passing a clean `1440px` layout while `390px` mobile suffers `35%` overlay occlusion and `28px` touch targets.
