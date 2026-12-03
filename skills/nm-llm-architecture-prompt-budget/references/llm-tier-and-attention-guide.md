# LLM Architecture Tiering & Attention-Budget Reference

Quick-reference engineering table translating transformer mechanics from **NoticingMind Realm 00008 (`Inside the LLM Mind`)** into practical SMB system design choices.

## 1. Model Scale & Routing Spectrum

| Architectural Class | Representative Profile | Typical Strength | Avoid Using For |
|---|---|---|---|
| **Deterministic Code** | Python / SQL / Regex / JSON Schema | 100% exact math, sorting, counting, schema validation, access gates | Open-ended ambiguity, unstructured natural language |
| **Compact Dense (`~100M–8B`)** | 100% active weights per token; low latency, minimal cost | Classification, entity extraction, formatting, local autocomplete, simple rewrites | Deep multi-hop reasoning, subtle edge-case coding, broad world synthesis |
| **Mid-Scale Dense / Fast Sparse MoE (`~30B–70B` equiv.)** | Higher `d_model` (`4k–8k+`), rich syntax & code competence | Everyday RAG Q&A, clean single-module code, structured drafting, reliable tool calling | Frontier novel architecture, subtle multi-constraint proofs |
| **Frontier Sparse MoE (`~1T–10T` total, ~4–12% active)** | Router wakes 2–4 specialist expert constellations per token | Cross-domain synthesis, complex debugging, nuanced strategy & writing, long-horizon engineering | High-volume commodity classification where cost dominates |
| **Test-Time Reasoning / Recurrent Depth (`Prelude -> Loop -> Coda`)** | Iterative internal/explicit verification cycles before emitting answer | Multi-step logic, audits, math proofs, hard architecture trade-offs, bug root-cause isolation | Latency-critical UI autocomplete or trivial reformatting |

## 2. Four Attention-Budget Failure Signatures & Fixes

| Symptom Observed | Underlying Transformer Mechanic | Architectural Fix |
|---|---|---|
| Model picks wrong meaning of a domain term or calls wrong tool | **Vector Collision** (overlapping semantic neighborhoods) | Add unmistakable context anchors + `"Do NOT use when..."` exclusion lines |
| Model forgets Rule #4 buried in middle of huge prompt | **Attention Dilution** (softmax weight spread across noisy tokens) | Prune redundant context by 50–80%; place invariants at start + verification close |
| Model gives a slick, confident wrong answer on a tricky constraint | **Zero-Depth Surface Guess (`R=1`)** | Enable reasoning depth or split into `Analyze -> Verify Constraints -> Emit` stages |
| Model drifts on totals, dates, or strict ID matching | **Probabilistic Token Prediction vs. Exact Arithmetic** | Move counting, totals, and ID joins into deterministic code tools |
