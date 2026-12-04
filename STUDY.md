# ksr5-witness-provenance-audit-2026-12-01

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000001584 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-01T18:52:14Z |
| Merkle root | `d31c40a4501de18ad9d3ef364c4c8276a5ed070acfb92a034b9518ea9a573274` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **WITNESS_CHANNEL_IS_FAMILY_KEYED** |
| Files | 11 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/ksr5-witness-provenance-audit-2026-12-01/`.

## Contents

- `KSR5A_RESULT.json`
- `KSR5A_ROWS.json`
- `KSR5_BOTTLENECK_MAP.md`
- `LIMITATIONS.md`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PREREGISTRATION.json`
- `PREREGISTRATION.v1.json`
- `SALTS_REVEALED.json`
- `TAMPER_RESULTS.json`
- `verify_ksr5_offline.py`
