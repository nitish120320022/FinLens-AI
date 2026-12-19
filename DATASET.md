# FinLens AI v2 — Dataset Documentation

## 1. Overview

The FinLens AI v2 dataset was developed for financial risk identification, severity classification, evidence extraction and structured financial reasoning from financial statement excerpts.

**Dataset version:** `FinLens_Financial_Risk_v2_FINAL`

**Initial curated dataset size:** 1,112 examples.

**Configured augmented training dataset:** 20,000 examples.

The dataset was used to adapt Qwen/Qwen3.5-4B through supervised fine-tuning with LoRA.

## 2. Dataset Objectives

The dataset was designed to teach the model to:

- Identify financial risk categories.
- Assess financial risk severity.
- Extract supporting evidence from financial text.
- Explain financial risk assessments.
- Distinguish material risks from insufficient evidence.
- Generate structured JSON responses.
- Ground financial conclusions in the supplied excerpts.

## 3. Label Taxonomy

The dataset uses eight financial risk categories.

| Category | Meaning |
|---|---|
| LIQUIDITY | Short-term liquidity and payment risk |
| LEVERAGE | Debt burden and capital structure risk |
| PROFITABILITY | Profitability deterioration |
| CASH_FLOW | Cash generation and cash conversion risk |
| WORKING_CAPITAL | Receivables, inventory and payables risk |
| REVENUE_QUALITY | Revenue sustainability and quality |
| NO_MATERIAL_RISK | No material risk identified from available evidence |
| INSUFFICIENT_EVIDENCE | Insufficient information for a reliable assessment |

## 4. Output Schema

Each training example follows a structured instruction-response format.

The expected output fields are:

- `risk_category`: Identified financial risk category.
- `severity`: Assigned risk severity.
- `evidence`: Supporting quotation or quotations from the supplied excerpt.
- `reason`: Explanation for the classification.
- `is_sufficient`: Whether the supplied information is sufficient for assessment.

### Severity Levels

- HIGH
- MEDIUM
- LOW
- NONE

### Category-Specific Output Rules

For `NO_MATERIAL_RISK`:

- Severity must be `NONE`.
- Evidence must be an empty array.
- `is_sufficient` must be `true`.

For `INSUFFICIENT_EVIDENCE`:

- Severity must be `NONE`.
- Evidence must be an empty array.
- `is_sufficient` must be `false`.

For other risk categories:

- Severity must be HIGH, MEDIUM or LOW.
- `is_sufficient` must be `true`.

Evidence should be grounded in the supplied financial excerpt and must not introduce fabricated financial figures or statements.

## 5. Dataset Curation

The initial dataset underwent structural and label-oriented review.

The curation process included:

- JSON structure validation.
- Category normalization.
- Severity consistency checks.
- Evidence quotation checks.
- Duplicate inspection.
- Insufficient-evidence handling.
- Out-of-taxonomy record review.
- Category-specific output consistency checks.

Automated validation helps identify structural and consistency problems but does not guarantee semantic correctness.

Human review remains important for financial reasoning, evidence relevance and ambiguous classifications.

## 6. Data Augmentation

The V2 experiment used Adaption's same-domain and other-domain data augmentation workflow.

### Configured Dataset Composition

| Component | Examples |
|---|---:|
| Initial curated dataset | 1,112 |
| Same-domain augmentation | 9,444 |
| Other-domain augmentation | 9,444 |
| Configured augmented target | 20,000 |

The augmentation configuration was selected to expand the original financial-risk dataset while introducing additional domain-related and broader examples.

The 20,000 figure represents the configured training target. It should not be interpreted as an independently audited count of unique or semantically valid examples after processing.

## 7. Data Quality and Limitations

Important dataset considerations include:

- Generated examples may contain ambiguous financial reasoning.
- Evidence quotations require semantic verification.
- Category distribution can influence classification performance.
- Synthetic and augmented examples may not represent real-world financial disclosures.
- Structural validation does not guarantee financial-domain accuracy.
- Dataset expansion does not automatically translate into better generalization.
- Additional expert review is needed for high-impact financial applications.

## 8. Independent Benchmark and Evaluation

FinLens AI v1 and v2 were evaluated against the original Qwen/Qwen3.5-4B base model using a separate 80-example synthetic benchmark.

The benchmark contains:

- Eight financial risk categories.
- Ten examples per category.
- Separate expected labels and model inputs.
- Category, severity, evidence and output-validity evaluation.

The benchmark was used for evaluation rather than as an intentional fine-tuning dataset.

Exact-match and lexical checks do not establish the complete absence of semantic overlap between benchmark and training examples.

### Key Evaluation Results

| Metric | Base | FinLens v1 | FinLens v2 |
|---|---:|---:|---:|
| Category Accuracy | 77.50% | 81.25% | 83.75% |
| Category Macro-F1 | 72.27% | 79.10% | 82.07% |
| Severity Accuracy | 80.00% | 78.75% | 83.75% |
| Severity Macro-F1 | 77.29% | 76.36% | 82.70% |

The results are exploratory and do not establish statistically significant improvement or real-world generalization.

See [EVALUATION.md](EVALUATION.md) for the complete three-model comparison, error analysis and limitations.

## 9. Dataset Release and Licensing

The dataset and model weights are treated as separate release artifacts.

The public project repository provides benchmark inputs and evaluation documentation. The private benchmark answer key and joined per-example evaluation data are not included in the public release.

Redistribution of the complete training dataset is subject to source permissions, licensing and redistribution suitability.

No unrestricted redistribution rights are claimed for records whose source permissions have not been independently verified.

## 10. Future Dataset Improvements

Potential improvements include:

- Increasing coverage of NO_MATERIAL_RISK examples.
- Improving CASH_FLOW category representation.
- Reviewing evidence precision and completeness.
- Adding expert-reviewed financial examples.
- Expanding industry and reporting-period diversity.
- Conducting larger independent evaluations.
- Performing more extensive semantic contamination checks.

---

**Built as part of the Adaptive Intelligence Challenge by Adaption and HackCulture.**
