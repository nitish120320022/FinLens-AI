# FinLens AI — Independent Benchmark v1

## Purpose

This is an independently authored synthetic benchmark for comparing the original Qwen3.5-4B base model, FinLens v1, and FinLens v2 on financial risk classification.

It contains 80 examples, with 10 examples for each of the eight FinLens risk categories.

## Public Files

| File | Description |
|---|---|
| `inputs.jsonl` | Benchmark input examples without expected answers |
| `results_template.csv` | Template for recording predictions and evaluation results |

## Risk Categories

- LIQUIDITY
- LEVERAGE
- PROFITABILITY
- CASH_FLOW
- WORKING_CAPITAL
- REVENUE_QUALITY
- NO_MATERIAL_RISK
- INSUFFICIENT_EVIDENCE

## Evaluation Protocol

Evaluate all three models using exactly the same benchmark inputs and inference settings.

Keep the expected labels separate from model inputs.

Evaluate:

- Risk-category Macro-F1
- Per-category precision and recall
- Severity classification
- Evidence quotation validity
- JSON schema validity
- Insufficient-evidence precision and recall

## Data Separation

The expected category, severity, evidence, and rationale labels are maintained separately for scoring. They are not included in the public model-input file.

The benchmark was prepared as a held-out synthetic evaluation set. Exact-match and lexical contamination checks do not establish complete semantic independence from training data.

## Important Notes

- Do not include expected answers in model prompts.
- Do not fine-tune models using benchmark examples.
- Use identical evaluation inputs for all model versions.
- Report actual results without fabricating performance improvements.
- Record benchmark and model versions for reproducibility.

## Status

Benchmark v1 prepared. Manual review and final evaluation are pending.
