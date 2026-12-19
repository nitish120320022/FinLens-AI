# FinLens AI — Three-Model Evaluation Results

## Evaluation setup

FinLens AI v1 and v2 were compared with the original Qwen/Qwen3.5-4B base model on the same 80-case synthetic benchmark, with 10 examples in each of the eight FinLens risk categories. The expected answers were kept out of model prompts. All models used deterministic decoding (`do_sample=false`) and a maximum of 320 new tokens.

This is an independently authored, small synthetic benchmark. It is useful for a controlled project comparison, but it is not an external or expert-adjudicated evaluation.

## Aggregate results

| Metric | Qwen3.5-4B base | FinLens AI v1 | FinLens AI v2 |
|---|---:|---:|---:|
| Risk-category accuracy | 77.50% (62/80) | 81.25% (65/80) | 83.75% (67/80) |
| Risk-category Macro-F1 | 72.27% | 79.10% | 82.07% |
| Severity accuracy | 80.00% | 78.75% | 83.75% |
| Severity Macro-F1 | 77.29% | 76.36% | 82.70% |
| `is_sufficient` accuracy | 98.75% | 100.00% | 100.00% |
| Strict JSON outputs | 80/80 | 80/80 | 80/80 |
| Schema and output-invariant valid | 80/80 | 80/80 | 78/80 |
| Model-generated evidence quotes found in input | 79/80 | 80/80 | 80/80 |
| Inference failures | 0/80 | 0/80 | 0/80 |

FinLens v2's category Macro-F1 is 9.80 percentage points above the base model and 2.98 points above v1 on this benchmark. These are observed descriptive differences, not proof of general improvement.

## Category recall

| Category | Base | V1 | V2 |
|---|---:|---:|---:|
| LIQUIDITY | 100% | 100% | 100% |
| LEVERAGE | 100% | 100% | 90% |
| PROFITABILITY | 100% | 100% | 100% |
| CASH_FLOW | 100% | 60% | 70% |
| WORKING_CAPITAL | 50% | 90% | 80% |
| REVENUE_QUALITY | 100% | 100% | 100% |
| NO_MATERIAL_RISK | 0% | 20% | 30% |
| INSUFFICIENT_EVIDENCE | 70% | 80% | 100% |

`NO_MATERIAL_RISK` remains the largest classification weakness for all three models. V2 also has lower cash-flow recall than the base model.

## Evidence evaluation

The source-grounding check tests whether each model-generated quotation appears in its input after whitespace normalization. Separately, reference-snippet coverage measures whether the expected evidence snippets are represented in model output using normalized substring matching. This second measure is lexical and does not replace expert assessment of evidence relevance.

| Evidence metric | Base | V1 | V2 |
|---|---:|---:|---:|
| Expected gold snippets covered | 119/131 (90.84%) | 104/131 (79.39%) | 116/131 (88.55%) |
| Cases with all expected snippets covered | 48/60 | 39/60 | 46/60 |
| Generated evidence source-grounded | 79/80 | 80/80 | 80/80 |

## Paired comparison and uncertainty

Two-sided exact paired tests of case-level correctness did not show statistically significant differences for category or severity between any model pair (all p-values greater than 0.05). For category correctness, exact p-values were 0.549 for base vs v1, 0.267 for base vs v2, and 0.774 for v1 vs v2. The 80-case synthetic benchmark is too small to support strong claims of superiority.

## Known issues

Two FinLens v2 outputs (FLB-069 and FLB-077) were classified as `NO_MATERIAL_RISK` with `severity=NONE` and `is_sufficient=true`, but contained non-empty evidence arrays. They passed strict JSON parsing but violated the output invariant for the no-risk category.

The main next improvement areas are `NO_MATERIAL_RISK` detection, cash-flow classification, and enforcement of category-specific output invariants.

## Limitations

- The benchmark contains only 80 synthetic examples, 10 per class.
- Gold labels and evidence rationales have not been independently adjudicated by financial-domain experts.
- Exact-string contamination checks do not rule out semantic overlap with training data.
- Results should not be interpreted as evidence of real-world financial, lending, credit, investment, or regulatory decision quality.
- FinLens AI is experimental and requires human review.

## Reproducibility files

The public benchmark directory contains the inputs and results template. A companion evaluation release can provide the three prediction CSVs and aggregate metric tables. The private answer key and joined per-example file containing expected labels must remain separate from the public release.
