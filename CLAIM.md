# Claim

> A real language model can propose mechanisms inside a governed loop, and the loop's verdicts depend on independent verification rather than on the model's confidence.

**Why it matters.** Most 'AI improves itself' demos are a model grading itself. This dossier isolates the opposite design: the model is an untrusted proposer; the verifier is a separate process or a deterministic checker.

## What would falsify it

A promotion accepted on the model's own claim without independent recomputation, or a sealed result that changes when the model is swapped but the verifier is held fixed.

## Supporting sealed bundles

- model-rsi-1 / model-rsi-1b: real-LLM discovery loops with verification outside the model.
- KSR-16 / KSR-17: freeform and meta AST proposals, admitted only by recomputation.
- KSR-21 / KSR-22 / KSR-23: meta-improver, open-ended AST discovery and the live-model trinity run.
- KSR-24 / KSR-25: unbounded synthesis and latent subgoals.

## Contradicting or limiting sealed bundles

These are kept in the same repository on purpose. A claim that hides its counter-evidence is marketing, not evidence.

- `ksr26-model-invented-miners-2026-12-02` is **DENIED** in the seal index (IP guard) and is deliberately not in this repo; its result is not cited.
- `model-rsi-1-real-llm-discovery-2026-12-01` and its replicate state exactly which model, budget and cache were used; the model is not the verifier.
- KSR-27/28/32/33 are partly constructed or preregistered without a sealed confirmatory bundle; absence is stated.

## What this does not prove

Live-model calls are not reproducible byte-for-byte; caches and model versions matter. The tasks are constructed. No external reviewer.

## How to check one bundle

```bash
python3 verify_all.py <bundle-name>     # full verifier for one bundle
```

Every bundle's `*_RUN_REPORT.json` (or equivalent) carries its own verdict and limits. The verdict shown in `INDEX.md` is copied as-is; it is never upgraded.
