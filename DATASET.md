# FinLens AI v2 — Dataset Documentation

## 1. Overview

The FinLens AI v2 dataset is designed for financial risk identification, severity classification, and evidence-grounded reasoning from financial statement excerpts.

Dataset version: FinLens_Financial_Risk_v2_FINAL

Initial curated dataset size: 1,112 examples.

## 2. Dataset Objectives

The dataset aims to teach the model to:

- Identify financial risk categories.
- Assess risk severity.
- Extract supporting evidence from financial text.
- Explain financial risk assessments.
- Distinguish material risks from insufficient evidence.
- Generate structured JSON responses.

## 3. Label Taxonomy

The dataset uses eight categories:

| Category | Meaning |
|---|---|
| LIQUIDITY | Short-term liquidity risk |
| LEVERAGE | Debt and leverage risk |
| PROFITABILITY | Profitability risk |
| CASH_FLOW | Cash generation risk |
| WORKING_CAPITAL | Working capital risk |
| REVENUE_QUALITY | Revenue quality risk |
| NO_MATERIAL_RISK | No material risk identified |
| INSUFFICIENT_EVIDENCE | Insufficient information |

## 4. Output Schema

Each training example is designed around:

- risk_category
- severity
- evidence
- reason
- is_sufficient

Severity levels:

- HIGH
- MEDIUM
- LOW
- NONE

Evidence should be grounded in the supplied financial excerpt.

## 5. Dataset Curation

The initial dataset underwent structural and label-oriented review, including:

- JSON structure checks.
- Category normalization.
- Severity consistency checks.
- Evidence consistency checks.
- Duplicate inspection.
- Insufficient-evidence handling.
- Out-of-taxonomy record review.

Automated structural validation does not guarantee semantic correctness. Further manual review remains necessary.

## 6. Data Augmentation

The v2 training experiment was configured with:

| Component | Selected examples |
|---|---:|
| Initial curated dataset | 1,112 |
| Same-domain augmentation | 9,444 |
| Other-domain augmentation | 9,444 |
| Configured target | 20,000 |

These are configured counts. Final processed dataset statistics will be updated after training.

## 7. Data Quality and Limitations

Important considerations:

- Some generated examples may contain ambiguous financial reasoning.
- Evidence quotations require semantic verification.
- Category balance may affect model performance.
- Synthetic or augmented examples may not represent real-world financial disclosures.
- Independent evaluation is needed to measure generalization.

## 8. Data Splitting and Evaluation

The final model evaluation should use independent examples that are not included in training or augmentation.

Evaluation should cover all eight risk categories and assess classification, severity, evidence extraction, and output validity.

## 9. Dataset Release

Dataset redistribution will be considered separately from model-weight publication. Source permissions, licensing, and redistribution suitability must be verified before releasing the underlying training records.

Final dataset statistics and validation results will be added after the training experiment is completed.
