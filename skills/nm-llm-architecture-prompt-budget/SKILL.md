---
name: nm-llm-architecture-prompt-budget
description: Architect LLM prompts, RAG pipelines, and AI agent model tiers using transformer mechanics (high-dimensional vector geometry and semantic collision, multi-head self-attention routing and context dilution, Dense vs. Sparse Mixture-of-Experts tiering, and test-time Recurrent Depth reasoning loops). Use when debugging hallucinating or drifted prompts, sizing models to cut SMB AI token spend, designing agent context windows, or deciding when to use fast single-pass models versus test-time reasoning loops.
---

# LLM Geometry, Attention-Budget & Agent Architecture Planner

> **Core Premise:** Large language models do not store dictionary definitions in neat folders — they turn meaning into high-dimensional geometry, dynamically shift token vectors via self-attention beams, route specialized knowledge through sparse expert clusters, and trade test-time compute loops for deeper reasoning. Designing prompts and AI agents around those four real mechanics eliminates half of all prompt failures and token waste.

## When to Use

- An SMB's AI workflow, RAG retrieval pipeline, or autonomous agent is hallucinating, conflating ambiguous terms, or losing instructions buried inside bloated context windows (**Attention Dilution**).
- You need to choose the right **model tier** (`Small/Fast Dense` vs. `Mid Dense` vs. `Frontier Sparse MoE` vs. `Test-Time Reasoning Loop`) for a production workflow to slash API bills without degrading quality.
- Designing domain-specific prompts, tool descriptions, or embeddings where colliding vocabulary (e.g., *"bank"* in river vs. finance, or overloaded internal acronyms) causes wrong routing.
- Explaining why an AI system succeeded on fluent copywriting yet failed on multi-step logic, math, or strict constraints — and fixing the architecture rather than adding more ALL-CAPS instructions.

**When NOT to Use:**
- When the workflow itself has not been simplified yet (run `nm-musk-five-step-delete` first — do not put an LLM on top of a zombie process).
- When auditing specification gaming or autonomous agent safety alignment (pair with an AI alignment/corrigibility protocol).

## Problem Solved

Builders treat LLMs as either magic oracles or fragile keyword engines, triggering four avoidable production failures:
1. **Vector-Space Ambiguity & Semantic Collision:** Throwing vague, unanchored terms or overlapping tool descriptions into a prompt lets nearby vector neighborhoods bleed together.
2. **Attention-Budget Starvation:** Dumping 60,000 tokens of raw transcripts, stale docs, and conflicting instructions dilutes self-attention softmax weights across irrelevant tokens so critical rules get missed.
3. **Dense-Model Overpaying / Under-Tiering:** Calling an expensive frontier reasoning model for deterministic classification (`100M–7B` job) OR calling a small single-pass model for multi-step constraint proofs (needs frontier MoE + recurrent reasoning depth).
4. **Zero-Depth One-Shot Guessing:** Asking a model to jump straight from a hard multi-constraint problem to a final answer in 1 forward pass instead of giving it structured test-time deliberation (`Prelude -> Iterative Reasoning Loop -> Coda`).

## Grounding & Source Attribution

Strictly grounded in **NoticingMind Realm 00008 (`Inside the LLM Mind`)** and foundational transformer literature (Vaswani et al., 2017; Bengio; Hinton; Sparse Mixture-of-Experts; Test-Time / Latent Recurrent Depth architectures):
- **Stage 1 — Token to High-Dimensional Vector Space (`d_model`):** Low-dimensional spaces (`3D`, `64D`) suffer heavy semantic collision; high-dimensional spaces (`768D` → `4,096D` → `12,288D` → `24,576D`) create exponentially more near-orthogonal semantic axes enabling relational geometry (`King - Man + Woman -> Queen`).
- **Stage 2 — Multi-Head Self-Attention:** Specialized attention heads (semantic vs. syntactic) dynamically re-weight and shift a token's vector based on surrounding context (e.g., shifting `"bank"` cleanly toward `"river/overflowed"` vs. `"finance/loan"`). Because softmax distributes finite weight across the entire window, noisy context mathematically dilutes signal heads.
- **Stage 3 — Scaling & Sparse Mixture-of-Experts (MoE):** Contrasts dense models (`100M`, `7B`, `70B` where 100% of weights fire per token) against sparse MoE frontiers (`1T`–`10T` total parameters where a central Router wakes only ~2–4 specialist expert constellations — ~4%–12% active parameters — per token, combining vast domain knowledge with fast inference).
- **Stage 4 — Test-Time Recurrent Depth (`Prelude -> Core Loop R=1..N -> Coda`):** Hard multi-step logic, formal proofs, and edge-case constraint satisfaction require iterative internal or explicit deliberation steps to prune surface guesses and contradictions before emitting a final token.
- *Epistemic Boundary:* Vector geometry and attention weights are mathematical abstractions of how transformers route information — not human consciousness or guaranteed truth verification. Always anchor critical facts with external retrieval and deterministic code checks.

## Diagnostic Intake Questions

1. **What exact SMB task or agent workflow are we designing or debugging?** (Classification, RAG Q&A, tool-calling automation, coding, strategic analysis, or customer support.)
2. **What is currently going wrong?** (Wrong tool calls, ignoring constraints, hallucinations, slow latency, or high monthly API cost.)
3. **What goes into the context window today?** (Approximate token size, system prompt length, number of tools, and amount of retrieved/raw noise.)
4. **Does the task require single-pass fluency/extraction OR multi-step constraint verification?**

## Step-by-Step Operational Protocol

### Step 1: Semantic Geometry & Disambiguation Audit (Fix Vector Collisions)
Inspect prompts, RAG chunks, and tool schemas for overlapping semantic neighborhoods:
1. **Kill Polysemy & Internal Jargon Collisions:** Any ambiguous word (`"account"`, `"ticket"`, `"lead"`, `"bank"`, `"order"`) must be paired immediately with unmistakable domain anchor terms so semantic attention heads pull the vector unambiguously into the right neighborhood.
2. **Orthogonalize Tool & Category Descriptions:** If two agent tools or classification buckets share >50% overlapping keywords, rewrite their descriptions around sharp mutually exclusive boundary criteria + 1 negative example (`"Do NOT use when..."`).

### Step 2: Attention-Budget Pruning (Protect Softmax Signal)
Treat the context window as a finite softmax budget, not a free dumping ground:
1. **Prune Distractor Context:** Strip boilerplate HTML, duplicate history, irrelevant RAG chunks, and outdated instructions that compete for attention weight.
2. **Front-Load & Anchor Critical Invariants:** Place hard constraints and output schemas at high-salience boundaries (opening contract + final verification block) and remove contradictory instructions.
3. **Set Context Cap:** Define an explicit target token budget per stage (e.g., `<4k` tokens for deterministic extraction; curated `<16k` for deep analysis) rather than dumping entire folders blindly.

### Step 3: Dense vs. Sparse MoE Model Tiering (Right-Size Cost & Capability)
Map each sub-step of the workflow to the leanest architecture tier that clears the accuracy bar (see [references/llm-tier-and-attention-guide.md](references/llm-tier-and-attention-guide.md)):
- **Tier 1 (Small Fast Dense / Edge Class):** Structured formatting, simple routing, extraction, grammar normalization.
- **Tier 2 (Mid-Scale Dense / Fast Sparse MoE):** Everyday coding, clean summarization, multi-document RAG synthesis, standard tool use.
- **Tier 3 (Frontier Sparse MoE):** Cross-domain architectural synthesis, subtle nuance/irony detection, complex codebase refactors, high-stakes client drafts.
- **Deterministic Code Handoff:** Never use an LLM for exact arithmetic, date math, CSV counting, or schema validation — offload those steps to deterministic code/tools.

### Step 4: Deliberation & Recurrent Depth Gate (`Prelude -> Loop -> Coda`)
Decide explicitly whether each step needs **Single-Pass (`R=1`)** or **Iterative Reasoning Depth (`R>1`)**:
- **Use Single-Pass (`R=1`)** when the mapping from input to output is direct (extraction, translation, drafting from complete outline).
- **Mandate Reasoning Depth / Multi-Step Verification (`R>1`)** when the task involves multi-variable constraints, logic puzzles, root-cause diagnostics, financial checks, or code edge cases — either via reasoning-mode test-time compute OR an explicit `Plan -> Draft -> Critique/Verify -> Finalize` pipeline.

### Step 5: Ship a Measurable Eval & Cost Forecast
Define 5–10 concrete golden test cases (including 2 adversarial ambiguity traps) and calculate estimated monthly cost before and after tiering/pruning.

## Structured Output Template

````markdown
# LLM Architecture & Attention-Budget Blueprint: <Workflow Name>

## 1. Failure Mode Diagnosis
- **Primary Bottleneck(s):** `[ ] Vector/Tool Collision` · `[ ] Attention Dilution` · `[ ] Wrong Model Tier` · `[ ] Missing Reasoning Depth` · `[ ] LLM Doing Deterministic Math`
- **Root Mechanism Found:** `<plain explanation of why current prompt/pipeline fails>`

## 2. Semantic Disambiguation & Tool Separation
| Ambiguous Term / Colliding Tool | Old Confusing Anchor | Sharp Orthogonal Anchor + Exclusion Rule |
|---|---|---|
| `<term / tool>` | `<vague overlap>` | `<unambiguous context cue + "Do NOT use when...">` |

## 3. Attention-Budget Diet
- **Current Context Payload:** `~<X>k tokens` -> **Target Clean Payload:** `~<Y>k tokens` (`-<Z>%` noise cut)
- **Removed Attention Distractors:** `<boilerplate, stale turns, redundant chunks>`
- **Hard Invariant Placement:** `<exact structural placement of non-negotiable rules>`

## 4. Pipeline Tiering & Reasoning-Depth Map
| Stage | Job | Engine Choice | Reasoning Depth (`R=1` vs `R>1`) | Why This Tier |
|---|---|---|---|---|
| 1 | `<intake / parse>` | `Deterministic Code` / `Small Fast` | `N/A` / `R=1` | `<zero-hallucination / low cost>` |
| 2 | `<core synthesis>` | `Mid MoE` / `Frontier MoE` | `R>1 (Verify Loop)` | `<constraint / cross-domain demand>` |
| 3 | `<validation>` | `Deterministic Validator` | `N/A` | `<exact schema & math proof>` |

## 5. Golden Test Suite & Cost Impact
- **5–10 Eval Cases (Include 2 Ambiguity/Distractor Traps):** `<list>`
- **Projected Monthly Cost & Latency:** `$<before> -> $<after>` | `<before>s -> <after>s`
````

## SMB Problem-Solving Applications

- **Slashing AI Support / Document Pipeline Spend 70%:** Splitting a monolithic frontier-model prompt into a deterministic parser + fast Tier-1 classifier + Tier-3 frontier model only for escalated edge cases cuts monthly API cost while *increasing* accuracy by removing attention dilution.
- **Fixing Broken Multi-Tool Agents:** When an agent keeps calling the wrong CRM or billing tool, orthogonalizing tool descriptions around exclusive boundaries and cutting 18 unused tools down to 5 active tools raises routing reliability immediately.
- **Stopping RAG Hallucinations:** Replacing a top-20 raw chunk dump with top-4 semantically disambiguated chunks plus an explicit `"cite exact chunk or abstain"` gate protects self-attention focus and stops fabricated answers.

## Quality Rubric & Anti-Patterns

**Pass Criteria:**
- [ ] Every colliding term or overlapping tool schema has explicit disambiguation and negative exclusion boundaries.
- [ ] Context window noise is measurably trimmed rather than adding more instructions on top of clutter.
- [ ] Exact math, counts, and schema checks are offloaded to deterministic code instead of LLM guessing.
- [ ] Model tier and test-time reasoning depth (`R=1` vs. `R>1`) are matched per stage, not one-size-fits-all.

**Anti-Patterns to Reject:**
- **Prompt Shouting ("CRITICAL!! NEVER EVER DO X!!"):** Piling louder warnings onto a 50k-token noisy context instead of pruning attention distractors.
- **One-Model-Fits-All Overpaying:** Running maximum test-time reasoning on simple JSON formatting or routing.
- **Treating Vector Similarity as Truth:** Assuming top-K embedding recall guarantees factual accuracy without explicit verification.
