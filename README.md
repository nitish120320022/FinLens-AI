# FinLens AI
### Adaptive Financial Risk Intelligence using Qwen3.5, LoRA and Evidence-Grounded AI

FinLens AI is an adaptive financial intelligence model designed to identify, classify, and explain financial risks from financial statement excerpts.

The project explores how domain-specific dataset curation, supervised fine-tuning, and parameter-efficient adaptation can improve structured financial risk analysis.

**Project status:** Model training and evaluation in progress.

---

## Problem Statement

Financial reports contain important risk indicators across liquidity, leverage, profitability, cash flow, working capital, and revenue quality.

Extracting these signals consistently from unstructured financial disclosures is challenging.

FinLens AI aims to transform financial text into structured risk assessments with traceable evidence and explanations.

## Key Capabilities

- Financial risk identification and classification.
- Risk severity assessment.
- Evidence-grounded explanations.
- Structured JSON output.
- Handling insufficient or ambiguous evidence.
- Domain-specific financial analysis.

## Risk Taxonomy

| Category | Description |
|---|---|
| LIQUIDITY | Short-term payment and liquidity risks |
| LEVERAGE | Debt and capital structure risks |
| PROFITABILITY | Profitability deterioration |
| CASH_FLOW | Cash generation and cash conversion risks |
| WORKING_CAPITAL | Receivables, inventory, and payables risks |
| REVENUE_QUALITY | Revenue sustainability and quality |
| NO_MATERIAL_RISK | No material risk identified |
| INSUFFICIENT_EVIDENCE | Insufficient information for assessment |

## Technical Approach

| Component | Technology |
|---|---|
| Base model | Qwen/Qwen3.5-4B |
| Fine-tuning | Supervised Fine-Tuning |
| Adaptation | LoRA |
| Training platform | Adaption |
| Dataset format | JSONL |
| Output | Structured JSON |
| Model repository | Hugging Face |

## Dataset Development

The FinLens v2 dataset was curated for financial risk identification and evidence-grounded classification.

The initial curated dataset contains 1,112 examples. The training experiment also uses same-domain and other-domain data augmentation.

Dataset quality, category distribution, and final processed data statistics will be documented as part of the reproducible release.

## Training Configuration

The configured v2 experiment uses:

- Base model: Qwen/Qwen3.5-4B
- Training method: SFT
- Epochs: 1
- Learning rate: 1e-5
- LoRA rank: 16
- LoRA alpha: 32
- Scheduler: Cosine
- Warmup ratio: 0.05

Final experiment details will be documented from the completed training run.

## Evaluation Strategy

The model will be evaluated against the original base model using an independent held-out benchmark.

Evaluation dimensions:

- Macro-F1 and category-level recall.
- Severity classification performance.
- Evidence extraction accuracy.
- JSON schema validity.
- Insufficient-evidence handling.
- Generalization to unseen financial examples.

**Benchmark results are pending. No performance improvement is claimed until independently verified.**

## Intended Applications

- Financial statement screening.
- Financial research automation.
- Financial document intelligence.
- Enterprise risk analysis workflows.
- Evidence-grounded financial reporting.

## Responsible Use

FinLens AI is an experimental financial analysis model. Its predictions may be incomplete or incorrect and require human review.

It is not intended to replace professional financial judgment or serve as the sole basis for investment, lending, credit, or regulatory decisions.

## Project Links

- Hugging Face: FinLens AI model repository — release pending.
- Kaggle: Model release pending.
- HackCulture: Adaptive Intelligence Challenge.

## Roadmap

- [x] Create FinLens AI v2 dataset.
- [x] Configure adaptive model training.
- [x] Create Hugging Face model repository.
- [x] Prepare initial model documentation.
- [x] Create public GitHub repository.
- [ ] Complete v2 model training.
- [ ] Validate trained adapter and checkpoint.
- [ ] Run independent benchmark evaluation.
- [ ] Publish verified model artifacts.
- [ ] Release reproducibility documentation.

---

**Built as part of the Adaptive Intelligence Challenge.**
