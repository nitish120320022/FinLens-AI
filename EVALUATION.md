# FinLens AI v2 — Evaluation Documentation

## 1. Evaluation Objective

Evaluate whether domain-specific adaptation improves financial risk identification, evidence grounding, and structured output generation compared with the original Qwen3.5-4B base model.

## 2. Models to Compare

1. Original Qwen3.5-4B base model.
2. FinLens AI v1 adapted model.
3. FinLens AI v2 adapted model.

## 3. Independent Benchmark

The evaluation benchmark will contain examples covering all eight FinLens risk categories.

The benchmark must remain separate from training and augmentation data to reduce data leakage.

## 4. Evaluation Dimensions

| Dimension | Evaluation metric |
|---|---|
| Risk classification | Macro-F1, precision, recall |
| Severity classification | Accuracy, macro-F1 |
| Evidence extraction | Exact/semantic evidence match |
| JSON generation | Schema validity rate |
| Insufficient evidence | Precision and recall |
| Generalization | Performance on unseen examples |

## 5. Error Analysis

Errors will be grouped into:

- Incorrect risk category.
- Incorrect severity.
- Unsupported evidence.
- Missing relevant evidence.
- Invalid JSON.
- Incorrect insufficient-evidence decision.

## 6. Baseline Comparison

All models should be evaluated using the same held-out examples and consistent scoring criteria.

Results will be reported separately for each model.

## 7. Results

**Status: Pending independent evaluation.**

| Metric | Base model | FinLens v1 | FinLens v2 |
|---|---|---|---|
| Macro-F1 | Pending | Pending | Pending |
| Severity accuracy | Pending | Pending | Pending |
| Evidence accuracy | Pending | Pending | Pending |
| JSON validity | Pending | Pending | Pending |

No performance improvement is claimed until benchmark results are available.

## 8. Reproducibility

The final report will include:

- Benchmark dataset version.
- Number of test examples.
- Evaluation methodology.
- Model identifiers and checkpoints.
- Scoring procedure.
- Quantitative results.
- Error analysis and limitations.
