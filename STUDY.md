# e433n-cost-frontier-2026-11-27

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** The cheapest exact retrieval policy, cell by cell.

| | |
|---|---|
| OMEGA seal | OMEGA-000000610 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-27T18:30:56Z |
| Merkle root | `fb09052ed40debfbcda4500b07d6f81db2a90db8e6a4cba87b316faa0a40a2b8` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **RETRIEVAL_COST_FRONTIER_SUPPORTED** |
| Files | 19 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e433n-cost-frontier-2026-11-27/`.

## Contents

- `E433N_ACCEPTANCE_REGISTRY.json`
- `E433N_DEVIATIONS.json`
- `E433N_EXTERNAL_REVIEW_STATUS.json`
- `E433N_FINAL_REPORT.md`
- `E433N_LIMITATIONS.md`
- `E433N_MANIFEST.json`
- `E433N_NEXT_PLAN.md`
- `E433N_OMEGA_SEAL.json`
- `E433N_PREREGISTRATION.json`
- `E433N_PREREGISTRATION_FREEZE.json`
- `E433N_PUBKEY.pem`
- `E433N_PUBLIC_SUMMARY.md`
- `E433N_RUN_REPORT.json`
- `E433N_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SALTS.json`
- `verify_e433n_offline.py`
