# Claim dossier — when a real model proposes and CAIN verifies

**CAIN-42 is an AGI–RSI research organism on a Byzantine trust fabric.**

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Claim under test:** A real language model can propose mechanisms inside a governed loop, and the loop's verdicts depend on independent verification rather than on the model's confidence.

Most 'AI improves itself' demos are a model grading itself. This dossier isolates the opposite design: the model is an untrusted proposer; the verifier is a separate process or a deterministic checker.

This is a **claim dossier**, not a theme folder: the bundles that support the claim and the bundles that limit or contradict it are published together, each with its signed `MANIFEST`, `MERKLE_ROOT.txt` and standalone verifier.

- **Falsifier:** A promotion accepted on the model's own claim without independent recomputation, or a sealed result that changes when the model is swapped but the verifier is held fixed.
- **What it does not prove:** Live-model calls are not reproducible byte-for-byte; caches and model versions matter. The tasks are constructed. No external reviewer.

Read [CLAIM.md](CLAIM.md) for the support/contradiction split, then [INDEX.md](INDEX.md) for all 14 sealed bundles and [SEAL_INDEX.json](SEAL_INDEX.json) for the seals.

## Audit it yourself

```bash
git clone --depth 1 https://github.com/cainstudio/cain-42-claim-model-proposed-rsi && cd cain-42-claim-model-proposed-rsi
pip install cryptography
python3 verify_all.py          # hashes + Merkle roots + fast verifiers + a random sample
python3 verify_all.py --full   # every bundle verifier
```

The verifier imports no CAIN code and never modifies the repository. External reviewer attestations: **0**.

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**
