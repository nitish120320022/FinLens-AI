# FinLens AI — Three-Model Independent Benchmark v1

**Evaluation set:** 80 independently authored synthetic financial-risk cases; 10 per each of 8 categories. All three models were run on the same case IDs. The private gold key was not included in model prompts.

## Executive summary

| Metric | Qwen3.5-4B base | FinLens v1 | FinLens v2 |
|---|---:|---:|---:|
| Category accuracy | 77.50% | 81.25% | 83.75% |
| Category Macro-F1 | 72.27% | 79.10% | 82.07% |
| Severity accuracy | 80.00% | 78.75% | 83.75% |
| Severity Macro-F1 | 77.29% | 76.36% | 82.70% |
| Sufficiency accuracy | 98.75% | 100.00% | 100.00% |

### Key interpretation

- Category Macro-F1: v1 improves over base by **6.83 percentage points**; v2 improves over base by **9.80 points**; v2 exceeds v1 by **2.98 points**.
- Category accuracy: base 62/80, v1 65/80, v2 67/80.
- No paired comparison reached conventional statistical significance (two-sided exact McNemar/binomial test, p > 0.05). This 80-case benchmark is small and synthetic; findings are preliminary, not proof of generalization.

## Output and structural quality

| Check | Base | FinLens v1 | FinLens v2 |
|---|---:|---:|---:|
| Strict JSON outputs | 80/80 | 80/80 | 80/80 |
| Schema + category invariants | 80/80 | 80/80 | 78/80 |
| Predicted evidence source-grounded | 79/80 | 80/80 | 80/80 |
| Inference failures | 0/80 | 0/80 | 0/80 |

V2 has two schema/invariant failures: cases FLB-069 and FLB-077 were classified as `NO_MATERIAL_RISK` with severity `NONE` and `is_sufficient=true`, but the model returned non-empty evidence arrays. These violate the FinLens no-risk output contract even though the generated text was strict JSON. Base had one evidence-source matching failure under the notebook validator; v1 had none.

## Category recall

| Category | Base | V1 | V2 |
|---|---:|---:|---:|
| LIQUIDITY | 100.00% | 100.00% | 100.00% |
| LEVERAGE | 100.00% | 100.00% | 90.00% |
| PROFITABILITY | 100.00% | 100.00% | 100.00% |
| CASH_FLOW | 100.00% | 60.00% | 70.00% |
| WORKING_CAPITAL | 50.00% | 90.00% | 80.00% |
| REVENUE_QUALITY | 100.00% | 100.00% | 100.00% |
| NO_MATERIAL_RISK | 0.00% | 20.00% | 30.00% |
| INSUFFICIENT_EVIDENCE | 70.00% | 80.00% | 100.00% |

### Category observations

- `NO_MATERIAL_RISK` is the main weakness for all three systems: recall is 0% base, 20% v1, 30% v2.
- V1 cash-flow recall is 60%; V2 cash-flow recall is 70%, versus 100% base.
- V1 working-capital recall is 90%, V2 is 80%, versus 50% base.
- V2 reaches 100% recall on insufficient-evidence cases; v1 reaches 80%, base 70%.
- Category results should be read per-class because there are only 10 examples in each class.

## Evidence evaluation

Two distinct checks are reported: (1) source-grounding, whether every model-generated evidence quote appears in the input excerpt after whitespace normalization; and (2) reference-snippet coverage, whether each expected gold evidence snippet is contained in, or contains, a model-generated evidence quote after normalization.

| Metric | Base | V1 | V2 |
|---|---:|---:|---:|



| Expected gold snippets covered | 119/131 (90.84%) | 104/131 (79.39%) | 116/131 (88.55%) |
| Cases with all expected evidence snippets covered | 48/60 | 39/60 | 46/60 |
| Predicted quotes source-grounded (not gold coverage) | 79/80 cases | 80/80 cases | 80/80 cases |

Reference-snippet matching is a lexical heuristic, not expert judgement of evidence relevance or sufficiency. The source-grounding flag only confirms that generated quotes occur in the input; it does not guarantee that the quote is the best or most complete supporting evidence.

## Paired statistical comparisons

| Comparison | Metric | A only correct | B only correct | Exact two-sided p-value |
|---|---|---:|---:|---:|
| Base vs FinLens v1 | category correctness | 4 | 7 | 0.549 |
| Base vs FinLens v1 | severity correctness | 10 | 9 | 1.000 |
| Base vs FinLens v2 | category correctness | 4 | 9 | 0.267 |
| Base vs FinLens v2 | severity correctness | 3 | 6 | 0.508 |
| FinLens v1 vs FinLens v2 | category correctness | 5 | 7 | 0.774 |
| FinLens v1 vs FinLens v2 | severity correctness | 5 | 9 | 0.424 |

All paired tests have p > 0.05. The observed score differences are not statistically conclusive on this sample.

## Methodology

- Same 80 benchmark prompt IDs for all models.
- One example per inference call; deterministic decoding (`do_sample=False`) and `max_new_tokens=320` for benchmark runs.
- The same Qwen3.5-4B base model architecture was used for the base and adapter runs; v1 and v2 LoRA adapters were activated separately.
- Category Macro-F1 uses the fixed eight-class taxonomy; severity Macro-F1 uses `HIGH`, `MEDIUM`, `LOW`, `NONE`.
- Exact paired correctness tests compare the same case IDs and use a two-sided exact binomial test on discordant pairs (equivalent to exact McNemar for paired binary correctness).
- Benchmark inputs were held separate from model inference prompts’ expected answer labels. The QA audit found zero exact full-prompt hits and zero exact excerpt hits in the inspected v1/v2 training prompt sets; this exact-match check cannot rule out semantic overlap.

## Limitations and release note

- The benchmark is synthetic, small (80 cases), and author-created. It is not an external audit dataset.
- Gold labels and evidence rationales have not been independently adjudicated by financial-domain experts.
- Only 10 cases per category; per-class estimates are unstable.
- The base/adapted model comparison has not shown statistically significant differences.
- Do not claim that FinLens v2 conclusively outperforms base or v1. Report the observed descriptive scores and limitations.
- V2 requires a targeted fix for the `NO_MATERIAL_RISK` invariant and further attention to `CASH_FLOW` and `NO_MATERIAL_RISK` classification.

## Reproducibility artifacts

- `Qwen3_5_base_predictions.csv` — base predictions.
- `FinLens_v1_benchmark_predictions.csv` — v1 predictions.
- `FinLens_v2_benchmark_predictions.csv` — v2 predictions.
- `FinLens_Three_Model_Benchmark_Summary.csv` — aggregate metrics.
- `FinLens_Three_Model_Category_Metrics.csv` — per-class precision/recall/F1.
- `FinLens_Three_Model_Paired_Tests.csv` — paired statistical tests.
- `FinLens_Three_Model_Evidence_Metrics.csv` — evidence coverage metrics.
- `FinLens_Private_Three_Model_Prediction_Comparison.csv` — private joined predictions and gold labels; do not publish this file if answer-key confidentiality is required.
