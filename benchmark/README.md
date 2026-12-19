# FinLens AI — Independent Benchmark v1

## Purpose

This is a draft, independently authored synthetic benchmark for comparing the original Qwen3.5-4B base model, FinLens v1, and FinLens v2 on the same financial-risk prompts. It contains 80 cases, with 10 cases for each of the eight FinLens categories.

## Files

- `FinLens_Benchmark_v1_inputs.jsonl`: model inputs only. Do not expose the gold labels to the model during inference.
- `FinLens_Benchmark_v1_gold.csv`: expected category, severity, evidence, rationale, and sufficiency labels. Keep this file separate from the model inputs.
- `FinLens_Benchmark_v1_gold.jsonl`: same gold labels in JSONL format.
- `FinLens_Benchmark_v1_results_template.csv`: blank prediction log with one row per case for the base model, FinLens v1, and FinLens v2.

## Category balance

Each category has exactly 10 examples: LIQUIDITY, LEVERAGE, PROFITABILITY, CASH_FLOW, WORKING_CAPITAL, REVENUE_QUALITY, NO_MATERIAL_RISK, and INSUFFICIENT_EVIDENCE.

## Important controls

1. Do not use any benchmark inputs or labels for training, fine-tuning, augmentation, or prompt optimization.
2. Run the exact same prompts against the base model, FinLens v1, and FinLens v2.
3. Use consistent decoding settings across all three models; record settings and model/checkpoint identifiers.
4. Do not include expected labels in the prompt supplied to a model.
5. Preserve raw model outputs before scoring.
6. These are fictional synthetic examples, not excerpts from real companies or investment research.
7. This is a draft benchmark with proposed gold labels. Review labels and rationales before using scores in a public claim or formal submission. Automated structural checks do not establish expert-level correctness.

## Suggested metrics

- 8-class risk-category accuracy and macro-F1.
- Severity accuracy and macro-F1.
- `is_sufficient` accuracy, precision, and recall.
- Evidence quotation validity: percentage of predicted evidence strings that occur verbatim in the provided excerpt.
- Evidence coverage: percentage of cases with at least one appropriate supporting quotation when sufficient evidence exists.
- JSON validity: percentage of outputs parsing as a single JSON object with the required keys and valid field types.

Report each metric per model. Also include per-category recall and a short error analysis. A claim that v2 improves on baseline should be made only if the held-out results support it.

## Scoring cautions

The expected category is a single primary label. Some real financial excerpts can support multiple risks; these test cases are deliberately written to make one principal category the expected answer. For `NO_MATERIAL_RISK`, expected severity is `NONE`, evidence is an empty array, and `is_sufficient` is true. For `INSUFFICIENT_EVIDENCE`, expected severity is `NONE`, evidence is an empty array, and `is_sufficient` is false.
