# Evaluation data and gates

How we measure every stage of every AI workload: [evaluation gates](../docs/testing/evaluation-gates.md).

| Path | What |
|------|------|
| `gates.yaml` | Thresholds per workload, stage, metric and slice. Changing one needs a PR with a reason. |
| `data/<set>/v1.jsonl` | Gold set, dev + test splits. One JSON case per line. |
| `data/<set>/v1.holdout.jsonl` | Holdout split. Used only for the final report, never for tuning. |

Sets: `matching` (W1 screening), `legal` (W2 legal RAG), `adversarial` (security), `routing` (W2 planner).
Every file is validated in CI (`tests/unit/eval/test_gold_set_files.py`).

## Matching set

Built by `pipelines/eval/matching_gold_set.py` from our gold tables:

- Repeat alerts of the same product (shared GTIN or brand + model), leave-one-out, in five
  variants: with identifiers, without identifiers, German text, photo only, evasion.
- Safe look-alikes from the ABO catalogue (expected result "clear").
- Splits per product: 60 % dev, 30 % test, 10 % holdout.

### Version 1 (built 23 Nov 2026 from `main` at #68)

| Split | Cases |
|-------|------:|
| dev | 798 |
| test | 378 |
| holdout (`v1.holdout.jsonl`) | 129 |
| **total** | **1,305** (1,205 match from 300 products, 100 clear) |

Slices: exact_key 300, no_identifier 600, cross_language 300, evasion 300, image_only 5,
look_alike 100. Motor vehicles (6,465 alerts) are left out. Only 5 photo-only cases: photos
exist only for 2026 alerts so far, so the image-only gate reports "not run" (`min_n: 20`).

### Product Owner review

Two alerts are "the same product" by rule (`same_product` in
`packages/eval/src/rr_eval/matching_builder.py`). The Product Owner checked 30 random cases
per round: source alert and expected alert side by side, same product yes or no.

| Round | Correct | What changed after it |
|-------|--------:|-----------------------|
| 1 | 20 / 30 | Brand, size and name must agree; no chains; shared certificate and group codes ignored |
| 2 | 25 / 30 | Product type and main model must agree; marketing words do not count as a name |
| 3 | **29 / 30** | Accepted (bar: 27 / 30) |

The round 3 answers are in `v1.spot_check.csv`; rounds 1 and 2 are test data in
`tests/unit/eval/data/po_same_product_pairs.json`.

**Known issue (fix in v2):** fireworks can share a certificate number (`1008-P1-…`) that the
rule reads as the main model, so two different fireworks of one brand can be linked
(M-0182: Funke China-Böller D vs Super-Böller 2).

## Sources and licences

- Safety Gate alerts: European Commission, reuse allowed with acknowledgement of the source
  (Commission Decision 2011/833/EU). `source` field: `safety_gate:<case number>`.
- Amazon Berkeley Objects: CC BY 4.0, Amazon.com. `source` field: `abo:<item_id>`.
