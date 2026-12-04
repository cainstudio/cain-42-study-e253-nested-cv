# e253-nested-cv-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000203 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T11:33:52Z |
| Merkle root | `37838d9f41d064bcf1e4a6f498a8e73773fa884cbdc30de77a23c1b4c500a76d` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **NOT_SUPPORTED** |
| Files | 34 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e253-nested-cv-2026-11-25/`.

## Contents

- `E253_ACCEPTANCE_REGISTRY.json`
- `E253_DEVIATIONS.json`
- `E253_EXTERNAL_REVIEW_STATUS.json`
- `E253_FINAL_REPORT.md`
- `E253_LIMITATIONS.md`
- `E253_MANIFEST.json`
- `E253_NEXT_RESEARCH_PLAN.md`
- `E253_OMEGA_SEAL.json`
- `E253_PREREGISTRATION.json`
- `E253_PREREGISTRATION_FREEZE.json`
- `E253_PUBLIC_SUMMARY.md`
- `E253_RUN_REPORT.json`
- `E253_SALT_REVEALED.json`
- `E253_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `checkpoints/gen0/best.json`
- `checkpoints/gen0/candidates.json`
- `checkpoints/gen0/chain.json`
- `checkpoints/gen0/scores.json`
- `checkpoints/gen1/best.json`
- `checkpoints/gen1/candidates.json`
- `checkpoints/gen1/chain.json`
- `checkpoints/gen1/scores.json`
- `checkpoints/gen2/best.json`
- `checkpoints/gen2/candidates.json`
- `checkpoints/gen2/chain.json`
- `checkpoints/gen2/scores.json`
- `checkpoints/gen3/best.json`
- `checkpoints/gen3/candidates.json`
- `checkpoints/gen3/chain.json`
- `checkpoints/gen3/scores.json`
- `verify_e253_offline.py`
