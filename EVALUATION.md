# FinLens AI — Three-Model Evaluation Results

## 1. Evaluation Setup

FinLens AI v1 and v2 were compared with the original Qwen/Qwen3.5-4B base model using the same independently authored, synthetic benchmark.

The benchmark contains:
- 80 financial-risk examples.
- Eight FinLens risk categories.
- 10 examples per category.
- Expected answers kept separate from model prompts.
- Identical prompts and deterministic decoding settings across all three models.

Generation settings:
- Sampling: Disabled (`do_sample=false`)
- Maximum new tokens: 320
- Evaluation models: Qwen3.5-4B Base, FinLens AI v1 and FinLens AI v2.

This is a small synthetic benchmark designed for controlled project-level comparison. It is not an external or expert-adjudicated evaluation.

## 2. Aggregate Results

| Metric | Qwen3.5-4B Base | FinLens AI v1 | FinLens AI v2 |
|---|---:|---:|---:|
| Risk-category accuracy | 77.50% (62/80) | 81.25% (65/80) | **83.75% (67/80)** |
| Risk-category Macro-F1 | 72.27% | 79.10% | **82.07%** |
| Severity accuracy | 80.00% | 78.75% | **83.75%** |
| Severity Macro-F1 | 77.29% | 76.36% | **82.70%** |
| `is_sufficient` accuracy | 98.75% | 100.00% | 100.00% |
| Strict JSON outputs | 80/80 | 80/80 | 80/80 |
| Schema and output-invariant validity | 80/80 | 80/80 | 78/80 |
| Model-generated evidence quotes found in input | 79/80 | 80/80 | 80/80 |
| Inference failures | 0/80 | 0/80 | 0/80 |

FinLens v2 achieved the highest observed category Macro-F1:

- 9.80 percentage points above the original base model.
- 2.98 percentage points above FinLens v1.

These are descriptive differences on this benchmark, not proof of general improvement or statistically established superiority.

## 3. Category-Level Recall

| Category | Base | FinLens v1 | FinLens v2 |
|---|---:|---:|---:|
| LIQUIDITY | 100% | 100% | 100% |
| LEVERAGE | 100% | 100% | 90% |
| PROFITABILITY | 100% | 100% | 100% |
| CASH_FLOW | 100% | 60% | 70% |
| WORKING_CAPITAL | 50% | 90% | 80% |
| REVENUE_QUALITY | 100% | 100% | 100% |
| NO_MATERIAL_RISK | 0% | 20% | 30% |
| INSUFFICIENT_EVIDENCE | 70% | 80% | 100% |

`NO_MATERIAL_RISK` remains the largest classification weakness across all three models.

FinLens v2 also has lower cash-flow recall than the original base model, indicating that domain adaptation did not improve every category.

The results highlight the importance of evaluating category-level behavior alongside aggregate metrics.

## 4. Evidence Evaluation

Two separate evidence checks were performed.

**Source-grounding check:** Measures whether each model-generated quotation appears in its input after whitespace normalization.

**Reference-snippet coverage:** Measures whether expected evidence snippets are represented in model-generated evidence using normalized substring matching. This is a lexical coverage measure and does not replace expert assessment of evidence relevance.

| Evidence Metric | Base | FinLens v1 | FinLens v2 |
|---|---:|---:|---:|
| Expected gold snippets covered | 119/131 (90.84%) | 104/131 (79.39%) | 116/131 (88.55%) |
| Cases with all expected snippets covered | 48/60 | 39/60 | 46/60 |
| Generated evidence source-grounded | 79/80 | 80/80 | 80/80 |

The all-snippets-covered measure uses the 60-case reference-evidence evaluation subset. Source-grounding is evaluated over all 80 benchmark examples.

FinLens v2 produced source-grounded quotations for all 80 examples, but did not cover every expected reference snippet. Source-grounding therefore should not be interpreted as complete evidence extraction accuracy.

## 5. Paired Comparison and Statistical Uncertainty

Two-sided exact paired tests of case-level correctness did not show statistically significant differences for category or severity between any model pair. All reported p-values were greater than 0.05.

Category-correctness exact p-values:

| Model Comparison | Exact p-value |
|---|---:|
| Base vs FinLens v1 | 0.549 |
| Base vs FinLens v2 | 0.267 |
| FinLens v1 vs FinLens v2 | 0.774 |

The 80-case synthetic benchmark is too small to support strong claims of model superiority.

The observed differences are useful for exploratory comparison and identifying areas for further development, but should not be treated as statistically conclusive performance improvements.

## 6. Known Issues and Error Analysis

Two FinLens v2 outputs violated the category-specific output invariant:

- FLB-069
- FLB-077

Both were classified as:

- `risk_category = NO_MATERIAL_RISK`
- `severity = NONE`
- `is_sufficient = true`

However, both contained non-empty evidence arrays.

These outputs passed strict JSON parsing but violated the expected no-risk response contract.

The principal improvement areas are:

1. NO_MATERIAL_RISK classification.
2. CASH_FLOW classification and recall.
3. Enforcement of category-specific output invariants.
4. Evidence selection completeness and precision.

## 7. Limitations and Responsible Use

- The benchmark contains only 80 synthetic examples, with 10 examples per category.
- Gold labels and evidence rationales have not been independently adjudicated by financial-domain experts.
- Exact-string contamination checks do not rule out semantic overlap with training data.
- Lexical evidence matching does not establish semantic relevance or completeness.
- The benchmark does not establish generalization to real-world financial disclosures.
- Results should not be interpreted as evidence of financial, lending, credit, investment or regulatory decision quality.

FinLens AI is an experimental financial intelligence model. Its outputs require human review and should not be used as the sole basis for consequential financial decisions.

## 8. Reproducibility Files

The public GitHub benchmark directory contains:

- `inputs.jsonl` — benchmark inputs without expected answers.
- `results_template.csv` — template for recording model predictions and evaluation results.
- `README.md` — benchmark purpose, categories and methodology.
- Three-model aggregate metrics and evaluation reports.
- Category-level metrics.
- Paired statistical comparison results.

The three-model prediction files are provided in the companion public evaluation release.

The private answer key and joined per-example comparison containing expected labels must remain separate from the public release.

## 9. Model and Project Links

- **GitHub:** https://github.com/nitish120320022/FinLens-AI
- **Hugging Face:** https://huggingface.co/nitishnama1203/finlens-ai-adaptive-financial-risk-v2
- **Kaggle:** https://www.kaggle.com/models/nitishnama/finlens-ai

Available model variations:

- FinLens AI v1: `v1-lora-qwen3-5-4b`
- FinLens AI v2: `v2-lora-qwen3-5-4b`

---

**Built as part of the Adaptive Intelligence Challenge by Adaption and HackCulture.**
