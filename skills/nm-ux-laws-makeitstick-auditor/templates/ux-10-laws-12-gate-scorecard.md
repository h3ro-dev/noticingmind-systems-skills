# 10 UX Laws x Ryo Lu x Make It Stick — 12-Gate Ship Scorecard

Evaluate every screen/flow across **Desktop (`1440×900`)** and **Mobile (`390×844`)**.

- **Product / Route Audited:** `____________________________________`
- **Target 5-Second User Goal:** `____________________________________`

## A. Visual Calm & Hierarchy (Laws 2, 4, 5, 6 · Ryo Lu R1, R2, R4)
- [ ] **Gate 1 — Single Solid Primary CTA (`Von Restorff`):** Strictly `<= 1` solid accent-filled primary button per active viewport; active tabs use quiet `2px` underline and active toggles use `12–14%` tint wash.
- [ ] **Gate 2 — Box & Stripe Diet (`Proximity`):** `<= 3` visible bordered containers in primary panel; spacing follows `2.5x` scale (`4px` field / `14px` control / `24px` section); `<= 2` thick left accent stripes.
- [ ] **Gate 3 — "3 + Fold" Progressive Disclosure (`Hick` + `Tesler`):** `<= 4` primary actions on first paint (`<= 7` on hub landings); secondary controls, raw formulas, and reference tables live inside closed `<details>` drawers.
- [ ] **Gate 4 — Mobile Touch Floor & Zero Occlusion (`Fitts`):** All buttons, tabs, links, and sliders are `>= 44×44px` mobile / `>= 40px` desktop with `>= 6px` gap, `0px` horizontal overflow, and `0%` floating caption occlusion on mobile.

## B. Craft, Direct Manipulation & Speed (Laws 1, 3, 8, 9 · Ryo Lu R3, R5)
- [ ] **Gate 5 — Crisp Figure-Ground Contrast (`WCAG AA+`):** Clear key/surface separation (`>= 4.5:1` text contrast; dark/light surface legibility verified across resting, hover, and active states).
- [ ] **Gate 6 — Direct Manipulation & Interactive Polish (`Fitts` + `R3`):** Clickable visual artifacts respond to pointer hover (`cursor: pointer`), `:active`, and `:focus-visible` keyboard focus; destructive actions sit away from routine toggles with 2-step confirmation.
- [ ] **Gate 7 — Doherty `< 400ms` Perceived Speed (`Law 9`):** Zero multi-second blank voids; immediate `< 16ms` loader/shimmer on transitions; async heavy-asset loading; `prefers-reduced-motion` honored.
- [ ] **Gate 8 — Zero Dev / Internal Plumbing Leaks:** Zero raw internal filenames, debug JSON buttons, CSS family slugs, or cryptic IDs exposed in visitor-facing UI.

## C. Plain-Human Clarity & Active Retention (Laws 4, 7, 10 · *Make It Stick* M1–M6)
- [ ] **Gate 9 — 5-Second Plain-Human Hook (`Serial Position` + `Miller`):** Plain everyday headline/labels understood in `< 5s`; specialist terms wear inline plain-English glosses or sit in collapsed drawers.
- [ ] **Gate 10 — Active Engagement / Predict-Prove (`M1–M3`):** Onboarding/diagnostic/explainer screens invite active user prediction or manipulation rather than passive slide reading.
- [ ] **Gate 11 — Clean Demo/Flow Handoff (`M2`):** Guided walkthroughs end on a sticky next-action prompt rather than silently clearing state; user interaction interrupts cleanly.
- [ ] **Gate 12 — Peak-End Closure & Native History (`Jakob` + `Peak-End`):** Working browser Back/Forward (`pushState`), reachable completion closure card (`"Use This Tomorrow"` / concrete next CTA), and `<= 3` human-titled onward links.

**Verdict:** `___ / 12 PASS` — **Top 3 Systemic Fixes Before Ship:**
1. `______________________________________________________________________`
2. `______________________________________________________________________`
3. `______________________________________________________________________`
