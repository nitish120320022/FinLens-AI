# FinLens AI v2 — Training Documentation

## 1. Experiment Overview

FinLens AI v2 is a LoRA-adapted financial risk intelligence model based on Qwen/Qwen3.5-4B.

- Training method: Supervised Fine-Tuning (SFT)
- Adaptation: Low-Rank Adaptation (LoRA)
- Training platform: Adaption
- Dataset: FinLens_Financial_Risk_v2_FINAL (augmented)
- Model architecture: Qwen3.5-4B
- Export format: LoRA adapter checkpoint

The objective was to specialize the base model for eight-category financial risk identification, severity assessment, evidence extraction and structured JSON generation.

## 2. Experiment Identifiers

| Field | Value |
|---|---|
| Fine-tuning job ID | 64e36d8a-0073-4eae-8e87-895a4fe395b3 |
| Training experiment ID | fbd05ef2-d27b-408e-8117-96bb6c4900f4 |
| Base model | Qwen/Qwen3.5-4B |
| Training method | SFT |
| Training type | LoRA |
| Training platform | Adaption |

## 3. Dataset Configuration

| Parameter | Value |
|---|---:|
| Initial curated dataset | 1,112 |
| Same-domain augmentation | 9,444 |
| Other-domain augmentation | 9,444 |
| Final augmented dataset | 20,000 |

The initial dataset was curated for financial risk classification and evidence-grounded analysis. It was expanded through Adaption's same-domain and other-domain augmentation workflows.

The eight target categories are:

1. LIQUIDITY
2. LEVERAGE
3. PROFITABILITY
4. CASH_FLOW
5. WORKING_CAPITAL
6. REVENUE_QUALITY
7. NO_MATERIAL_RISK
8. INSUFFICIENT_EVIDENCE

See [DATASET.md](DATASET.md) for the dataset development and curation methodology.

## 4. Actual Hyperparameters

| Parameter | Value |
|---|---|
| Epochs | 3 |
| Batch size | Maximum |
| Learning rate | 0.0002 |
| LoRA rank | 32 |
| LoRA alpha | 64 |
| LoRA dropout | 0 |
| Scheduler | Cosine |
| Scheduler cycles | 0.5 |
| Minimum LR ratio | 0.1 |
| Warmup ratio | 0.05 |
| Weight decay | 0.01 |
| Gradient clipping | 1.0 |
| Evaluation runs | 5 |
| Train on inputs | False |

## 5. Training Completion

| Training metric | Result |
|---|---:|
| Training status | Success |
| Completed epochs | 3 |
| Optimization steps | 564 |
| NaN loss batches | 0 |
| Export format | LoRA adapter |
| Final evaluation loss | 0.80542 |
| Best evaluation loss | 0.79647 |

The training experiment completed successfully across all three configured epochs without NaN loss batches.

## 6. Evaluation Loss

| Step | Evaluation loss |
|---:|---:|
| 116 | 0.80916 |
| 228 | 0.79818 |
| 340 | 0.79647 |
| 452 | 0.80705 |
| 564 | 0.80542 |

The lowest recorded evaluation loss was 0.79647 at step 340. The final evaluation loss was 0.80542.

The increase after step 340 indicates that the best recorded evaluation point occurred before the final training step. This should be considered when interpreting the training run; the final exported checkpoint is not necessarily the checkpoint associated with the minimum evaluation loss.

## 7. Platform Win-Rate Observation

The Adaption dashboard displayed the following training win-rate chart values:

| Model | Dashboard score |
|---|---:|
| Base | 53 |
| Adapted | 47 |

This platform metric is separate from the independently authored financial-risk benchmark. It does not establish superiority or inferiority on the independent benchmark task.

Both observations are retained for transparent reporting.

## 8. Adapter Verification and Inference

The exported V2 adapter was successfully loaded with the canonical Qwen/Qwen3.5-4B base model in a Kaggle GPU environment.

Verified configuration:

- Base model: Qwen/Qwen3.5-4B
- LoRA rank: 32
- LoRA alpha: 64
- GPU environment: 2 × NVIDIA Tesla T4
- Adapter loading: Successful
- Inference generation: Successful

The initial smoke test identified a LIQUIDITY risk with HIGH severity for a synthetic financial statement excerpt.

Subsequent benchmark inference confirmed that the model could generate structured responses across the 80 benchmark examples.

## 9. Independent Three-Model Evaluation

FinLens AI v2 was compared with the original Qwen3.5-4B base model and FinLens AI v1.

The independently authored synthetic benchmark contained 80 examples, with 10 examples for each of the eight financial risk categories.

All three models were evaluated using the same prompts and deterministic decoding settings.

### Aggregate Results

| Metric | Qwen3.5-4B Base | FinLens v1 | FinLens v2 |
|---|---:|---:|---:|
| Category Accuracy | 77.50% | 81.25% | 83.75% |
| Category Macro-F1 | 72.27% | 79.10% | 82.07% |
| Severity Accuracy | 80.00% | 78.75% | 83.75% |
| Severity Macro-F1 | 77.29% | 76.36% | 82.70% |

FinLens AI v2 achieved the highest observed category Macro-F1 on this benchmark:

- 9.80 percentage-point difference versus the original base model.
- 2.98 percentage-point difference versus FinLens v1.

These are observed differences on this benchmark, not statistically established general improvements.

### V2 Output Validation

| Validation metric | Result |
|---|---:|
| Strict JSON responses | 80/80 |
| Schema and output invariant validity | 78/80 |
| Source-grounded evidence quotations | 80/80 |
| Failed inference cases | 0 |

### Statistical and Evaluation Limitations

Paired statistical comparisons did not establish significant differences at the conventional 5% level.

The evaluation is limited by its small, synthetic benchmark and does not establish generalization to real-world financial statements.

Two V2 predictions violated the NO_MATERIAL_RISK output invariant by returning non-empty evidence arrays. No-material-risk classification and evidence-selection precision remain areas for improvement.

See [EVALUATION.md](EVALUATION.md) and the [benchmark directory](benchmark/) for detailed evaluation results, methodology and analysis.

## 10. Model Artifacts

The exported checkpoint contains:

- adapter_model.safetensors
- adapter_config.json
- config.json
- tokenizer.json
- tokenizer_config.json
- chat_template.jinja
- Processor configuration files
- trainer_state.json

The checkpoint is a LoRA adapter, not a standalone foundation model. It requires the compatible Qwen/Qwen3.5-4B base model for inference.

## 11. Public Model Releases

### Hugging Face

[FinLens AI v2 — Model Repository](https://huggingface.co/nitishnama1203/finlens-ai-adaptive-financial-risk-v2)

### Kaggle

[FinLens AI — Model Repository](https://www.kaggle.com/models/nitishnama/finlens-ai)

Available model variations:

- v1-lora-qwen3-5-4b
- v2-lora-qwen3-5-4b

### GitHub

[FinLens AI — Project Repository](https://github.com/nitish120320022/FinLens-AI)

## 12. Reproducibility and Future Work

The following activities have been completed:

- [x] Create and curate the initial financial-risk dataset.
- [x] Expand the V2 dataset to 20,000 examples.
- [x] Train FinLens AI v2 using SFT and LoRA.
- [x] Verify the exported adapter configuration.
- [x] Load the adapter with the canonical Qwen base model.
- [x] Generate inference predictions in a Kaggle GPU environment.
- [x] Evaluate the original base model, FinLens v1 and FinLens v2.
- [x] Document aggregate benchmark metrics and limitations.
- [x] Publish model artifacts on Hugging Face and Kaggle.

Future work:

- Expand evaluation to larger, independently reviewed financial datasets.
- Improve NO_MATERIAL_RISK classification.
- Improve evidence-selection precision and conciseness.
- Investigate the effect of training duration and checkpoint selection.
- Evaluate generalization across financial reporting styles and industries.

---

**Built as part of the Adaptive Intelligence Challenge by Adaption and HackCulture.**
