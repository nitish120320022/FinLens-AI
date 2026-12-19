# FinLens AI — Independent Benchmark v1

## 1. Purpose

FinLens AI Independent Benchmark v1 is an independently authored synthetic benchmark designed to compare:

1. Original Qwen/Qwen3.5-4B base model.
2. FinLens AI v1.
3. FinLens AI v2.

The benchmark evaluates financial risk classification, severity assessment, evidence grounding and structured output validity.

It contains 80 examples across the eight FinLens financial risk categories, with 10 examples per category.

## 2. Public Benchmark Files

| File | Description |
|---|---|
| `inputs.jsonl` | Benchmark prompts without expected answers |
| `results_template.csv` | Template for recording model predictions |
| `FinLens_Three_Model_Benchmark_Summary.csv` | Aggregate comparison metrics |
| `FinLens_Three_Model_Category_Metrics.csv` | Category-level evaluation metrics |
| `FinLens_Three_Model_Paired_Tests.csv` | Paired statistical comparison results |
| `FinLens_Three_Model_Final_Evaluation_Report.md` | Detailed evaluation findings and limitations |

Three-model prediction files are also included in the companion public evaluation release.

## 3. Risk Categories

Each category contains 10 benchmark examples.

- `LIQUIDITY`
- `LEVERAGE`
- `PROFITABILITY`
- `CASH_FLOW`
- `WORKING_CAPITAL`
- `REVENUE_QUALITY`
- `NO_MATERIAL_RISK`
- `INSUFFICIENT_EVIDENCE`

## 4. Evaluation Protocol

All three models were evaluated using:

- The same 80 benchmark inputs.
- Identical prompts.
- Deterministic decoding (`do_sample=false`).
- Maximum generation length of 320 new tokens.
- The same expected labels and scoring methodology.

Expected answers were kept separate from model prompts.

The evaluation covered:

- Risk-category accuracy and Macro-F1.
- Per-category precision and recall.
- Severity accuracy and Macro-F1.
- `is_sufficient` accuracy.
- Evidence quotation source-grounding.
- Reference evidence coverage.
- Strict JSON output validity.
- Schema and category-specific output invariants.
- Inference failure rates.

## 5. Three-Model Results

### Aggregate Performance

| Metric | Qwen3.5-4B Base | FinLens v1 | FinLens v2 |
|---|---:|---:|---:|
| Risk-category accuracy | 77.50% | 81.25% | **83.75%** |
| Risk-category Macro-F1 | 72.27% | 79.10% | **82.07%** |
| Severity accuracy | 80.00% | 78.75% | **83.75%** |
| Severity Macro-F1 | 77.29% | 76.36% | **82.70%** |
| `is_sufficient` accuracy | 98.75% | 100.00% | 100.00% |
| Strict JSON outputs | 80/80 | 80/80 | 80/80 |
| Schema and output-invariant validity | 80/80 | 80/80 | 78/80 |
| Model-generated evidence source-grounded | 79/80 | 80/80 | 80/80 |
| Inference failures | 0/80 | 0/80 | 0/80 |

FinLens AI v2 achieved the highest observed risk-category Macro-F1 on this benchmark.

Its observed difference was:

- +9.80 percentage points over Qwen3.5-4B.
- +2.98 percentage points over FinLens AI v1.

These differences are descriptive benchmark results and do not establish statistically significant or general performance improvements.

## 6. Category-Level Findings

| Category | Base Recall | V1 Recall | V2 Recall |
|---|---:|---:|---:|
| LIQUIDITY | 100% | 100% | 100% |
| LEVERAGE | 100% | 100% | 90% |
| PROFITABILITY | 100% | 100% | 100% |
| CASH_FLOW | 100% | 60% | 70% |
| WORKING_CAPITAL | 50% | 90% | 80% |
| REVENUE_QUALITY | 100% | 100% | 100% |
| NO_MATERIAL_RISK | 0% | 20% | 30% |
| INSUFFICIENT_EVIDENCE | 70% | 80% | 100% |

`NO_MATERIAL_RISK` remains the main classification weakness.

FinLens v2 also shows lower cash-flow recall than the original base model.

These findings identify opportunities for further dataset curation and model improvement.

## 7. Evidence Evaluation

Evidence evaluation uses two separate measures:

**Source-grounding:** Checks whether model-generated evidence quotations appear in the supplied input after whitespace normalization.

**Reference-snippet coverage:** Measures whether expected evidence snippets are represented in generated evidence using normalized substring matching.

| Evidence Metric | Base | V1 | V2 |
|---|---:|---:|---:|
| Expected snippets covered | 119/131 (90.84%) | 104/131 (79.39%) | 116/131 (88.55%) |
| Cases with all expected snippets covered | 48/60 | 39/60 | 46/60 |
| Generated evidence source-grounded | 79/80 | 80/80 | 80/80 |

Reference-snippet coverage is calculated on a 60-case evidence-evaluation subset. Source-grounding is evaluated across all 80 examples.

Lexical matching does not establish the semantic correctness, relevance or completeness of extracted evidence.

## 8. Statistical Comparison

Two-sided exact paired tests were performed on case-level category and severity correctness.

The category-correctness p-values were:

| Comparison | Exact p-value |
|---|---:|
| Base vs FinLens v1 | 0.549 |
| Base vs FinLens v2 | 0.267 |
| FinLens v1 vs FinLens v2 | 0.774 |

All reported paired comparisons were above the conventional 0.05 significance threshold.

The small benchmark does not support strong claims of model superiority.

## 9. Known Issues

Two FinLens v2 predictions, `FLB-069` and `FLB-077`, violated the `NO_MATERIAL_RISK` output invariant.

Both outputs used:

- `risk_category = NO_MATERIAL_RISK`
- `severity = NONE`
- `is_sufficient = true`

However, they contained non-empty evidence arrays.

They passed JSON parsing but failed category-specific output validation.

Key areas for improvement:

- NO_MATERIAL_RISK classification.
- CASH_FLOW classification.
- Category-specific output invariants.
- Evidence-selection completeness.

## 10. Data Separation and Reproducibility

The expected category labels, severity values, reference evidence and rationales are maintained separately from public benchmark inputs.

The benchmark was designed as a held-out synthetic evaluation set.

Exact-match and lexical contamination checks do not establish complete semantic independence from training data.

The private answer key and joined per-example prediction comparison must remain separate from public repository files.

Use the same benchmark version, prompts, decoding settings and scoring methodology when reproducing these results.

## 11. Limitations

- The benchmark contains only 80 synthetic examples.
- Gold labels and evidence rationales have not been independently adjudicated by financial-domain experts.
- Synthetic examples may not represent real-world financial disclosures.
- Lexical evidence metrics do not replace expert assessment.
- No statistically significant differences were established in paired comparisons.
- Results do not establish real-world financial, credit, lending, investment or regulatory decision quality.

FinLens AI is experimental and requires human review.

## 12. Benchmark Status

**Status: Three-model evaluation completed.**

- [x] Prepare 80 synthetic benchmark inputs.
- [x] Cover all eight financial risk categories.
- [x] Keep expected answers separate from model prompts.
- [x] Evaluate Qwen3.5-4B base.
- [x] Evaluate FinLens AI v1.
- [x] Evaluate FinLens AI v2.
- [x] Calculate aggregate and category-level metrics.
- [x] Perform paired statistical comparisons.
- [x] Document known issues and limitations.
- [x] Publish evaluation documentation and aggregate artifacts.

Manual financial-domain expert adjudication and larger-scale external evaluation remain future work.

---

**Part of FinLens AI — Adaptive Financial Risk Intelligence.**

Built for the Adaptive Intelligence Challenge by Adaption and HackCulture.
