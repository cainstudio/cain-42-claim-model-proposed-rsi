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
python3 -m venv v && v/bin/pip install -r requirements-audit.txt
v/bin/python verify_all.py --full        # run every bundle's verifier (can take several minutes)
v/bin/python verify_all.py               # quick: integrity checks; a skipped verifier shows as PARTIAL, not PASS
```

For each bundle, `verify_all.py` checks the OMEGA seal's Ed25519 signature, recomputes the Merkle root inside that seal, hashes every file, compares all names and bytes with a signed content ledger, and runs the bundle's own verifier on a clean copy. Exit code 0 means every bundle passed; 1 means a check failed; 2 means something was not checked.

**Our own full run: 12 of 14 PASS, 0 FAIL, 0 PARTIAL, 0 UNSUPPORTED, 2 BLOCKED** (`REFERENCE_RESULTS.json`).

| Not a PASS | State | Why |
|---|---|---|
| `ksr25l-long-horizon-memory-rsi-2026-12-02` | BLOCKED | python_package_missing:scipy |
| `ksr25m-memory-retention-rsi-2026-12-02` | BLOCKED | python_package_missing:scipy |

PASS means the published records are intact and internally consistent. It does not re-run the experiments and is not a third-party review: the seals, ledger, verifiers and this script all come from CAIN-42.

**Correction, 2026-12-07:** kit 1 counted skipped verifiers as passes, did not check seal signatures and did not fail on a root mismatch. Kit 2 fixes this. The earlier results are superseded.

