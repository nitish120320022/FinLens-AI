# FinLens AI

### Adaptive Financial Risk Intelligence using Qwen3.5-4B, LoRA and Evidence-Grounded AI

FinLens AI is a domain-specialized financial intelligence model designed to identify, classify, and explain financial risks from financial statement excerpts.

Built through domain-specific dataset curation, supervised fine-tuning and parameter-efficient adaptation, FinLens transforms unstructured financial disclosures into structured, evidence-grounded risk assessments.

**Project Status:** Training, adaptation, and three-model benchmark evaluation completed. FinLens AI v1 and v2 are publicly released.

---

## Project Overview

Financial statements contain critical risk indicators across liquidity, leverage, profitability, cash flow, working capital and revenue quality.

Extracting and interpreting these indicators consistently from unstructured financial disclosures is challenging.

FinLens AI addresses this problem by generating structured risk classifications, severity assessments, supporting evidence and explanations.

## Key Capabilities

- Financial risk identification and classification.
- Risk severity assessment.
- Evidence-grounded financial explanations.
- Structured JSON generation.
- Explicit handling of insufficient evidence.
- Identification of disclosures without material risk.
- Domain-specific financial document analysis.

## Risk Taxonomy

| Category | Description |
|---|---|
| LIQUIDITY | Short-term payment and liquidity risks |
| LEVERAGE | Debt and capital structure risks |
| PROFITABILITY | Profitability deterioration |
| CASH_FLOW | Cash generation and cash conversion risks |
| WORKING_CAPITAL | Receivables, inventory and payables risks |
| REVENUE_QUALITY | Revenue sustainability and quality |
| NO_MATERIAL_RISK | No material financial risk identified |
| INSUFFICIENT_EVIDENCE | Insufficient information for reliable assessment |

## Technical Architecture

| Component | Technology |
|---|---|
| Base model | Qwen/Qwen3.5-4B |
| Fine-tuning | Supervised Fine-Tuning (SFT) |
| Adaptation | Low-Rank Adaptation (LoRA) |
| Training platform | Adaption |
| Dataset format | JSONL instruction-response |
| Model architecture | Transformer-based language model |
| Model weights | LoRA adapter checkpoint |
| Model hosting | Hugging Face and Kaggle |
| Source and documentation | GitHub |

FinLens AI v1 and v2 are parameter-efficient adapters built on the same Qwen3.5-4B base model. They are not independently trained foundation models.

## Dataset Development

The FinLens financial risk dataset was designed for eight-category financial risk identification, severity assessment and evidence extraction.

### Dataset composition

- Initial curated dataset: 1,112 examples.
- Same-domain and other-domain augmentation performed through Adaption.
- Final augmented dataset size: 20,000 examples, as recorded in the Adaption training dataset dashboard.
- Training format: Structured instruction-response examples.

Dataset development focused on improving category coverage, financial-domain relevance, evidence grounding and structured response consistency.

See [DATASET.md](DATASET.md) for dataset methodology and documentation.

## Model Training

FinLens AI v2 was trained using supervised fine-tuning with LoRA on Qwen3.5-4B.

### Verified V2 training configuration

| Parameter | Value |
|---|---|
| Base model | Qwen/Qwen3.5-4B |
| Training method | SFT |
| Adaptation | LoRA |
| Epochs | 3 |
| Learning rate | 0.0002 |
| LoRA rank | 32 |
| LoRA alpha | 64 |
| LoRA dropout | 0 |
| Batch size | Maximum supported |
| Scheduler | Cosine |
| Warmup ratio | 0.05 |
| Weight decay | 0.01 |
| Gradient clipping | 1.0 |
| Evaluation runs | 5 |
| Train on inputs | False |

Training was performed on the Adaption platform.

The exported V2 checkpoint contains the trained LoRA adapter weights and configuration. Inference requires the compatible Qwen3.5-4B base model.

See [TRAINING.md](TRAINING.md) for the experiment identifiers, configuration and training details.

## Evaluation Methodology

Three models were evaluated using the same independently authored synthetic benchmark:

1. Original Qwen3.5-4B base model.
2. FinLens AI v1.
3. FinLens AI v2.

The benchmark contains 80 financial-risk examples covering all eight taxonomy categories, with 10 examples per category.

All models were evaluated using identical benchmark prompts and deterministic decoding settings.

Evaluation metrics include:

- Category accuracy.
- Category Macro-F1.
- Severity accuracy and Macro-F1.
- Evidence source-grounding checks.
- JSON formatting and schema validity.
- Insufficient-evidence handling.

## Benchmark Results

### Three-model comparison

| Metric | Qwen3.5-4B Base | FinLens v1 | FinLens v2 |
|---|---:|---:|---:|
| Category Accuracy | 77.50% | 81.25% | **83.75%** |
| Category Macro-F1 | 72.27% | 79.10% | **82.07%** |
| Severity Accuracy | 80.00% | 78.75% | **83.75%** |
| Severity Macro-F1 | 77.29% | 76.36% | **82.70%** |

FinLens AI v2 achieved the highest observed category Macro-F1 on this benchmark, representing a 9.80 percentage-point increase over the original Qwen3.5-4B baseline.

### V2 Output Validation

| Validation | Result |
|---|---:|
| Strict JSON responses | 80/80 |
| Schema and output invariant validity | 78/80 |
| Source-grounded evidence quotations | 80/80 |
| Failed inference cases | 0 |

### Evaluation Limitations

The benchmark is small and synthetic. Paired statistical comparisons did not establish significant improvements at the conventional 5% level.

The V2 model also showed weaknesses in no-material-risk classification and produced two outputs that violated the associated output invariants.

These results are preliminary and do not establish generalization to real-world financial disclosures. Further evaluation using larger, diverse and independently reviewed financial datasets is necessary.

See [EVALUATION.md](EVALUATION.md) and the [benchmark directory](benchmark/) for detailed methodology and results.

## Intended Applications

- Financial statement screening.
- Financial research automation.
- Financial document intelligence.
- Corporate financial risk analysis.
- Enterprise research workflows.
- Evidence-grounded financial reporting.

## Responsible Use

FinLens AI is an experimental financial analysis model.

Its predictions may be incomplete, incorrect or sensitive to the quality of the supplied financial disclosures. All outputs require appropriate human review.

It is not intended to replace professional financial judgment or serve as the sole basis for investment, lending, credit or regulatory decisions.

## Public Model Releases

### Hugging Face

[FinLens AI v2 — Model Repository](https://huggingface.co/nitishnama1203/finlens-ai-adaptive-financial-risk-v2)

### Kaggle

[FinLens AI — Model Repository](https://www.kaggle.com/models/nitishnama/finlens-ai)

Available variations:

- `v1-lora-qwen3-5-4b`
- `v2-lora-qwen3-5-4b`

### Project Repository

[FinLens AI — GitHub](https://github.com/nitish120320022/FinLens-AI)

## Reproducibility

The repository contains:

- Dataset methodology and documentation.
- Training configuration and experiment details.
- Independent benchmark inputs.
- Evaluation methodology.
- Three-model evaluation results.
- Category-level and statistical comparison reports.

The benchmark answer key is kept separate from the public benchmark inputs to avoid evaluation leakage.

## Development Roadmap

- [x] Design the eight-category financial risk taxonomy.
- [x] Create the initial financial risk dataset.
- [x] Curate and augment the V2 training dataset.
- [x] Train FinLens AI v1 and v2.
- [x] Export and verify LoRA adapter checkpoints.
- [x] Publish Hugging Face model repository.
- [x] Publish Kaggle model repository.
- [x] Create independent 80-example benchmark.
- [x] Evaluate the original base model.
- [x] Evaluate FinLens AI v1 and v2.
- [x] Publish three-model evaluation documentation.
- [ ] Extend evaluation to larger real-world financial datasets.
- [ ] Further improve no-material-risk and evidence-selection performance.

---

**Built as part of the Adaptive Intelligence Challenge by Adaption and HackCulture.**
