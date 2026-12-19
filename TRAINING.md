# FinLens AI v2 — Training Documentation

## Experiment Overview

FinLens AI v2 is a LoRA-adapted financial risk intelligence model based on Qwen3.5-4B.

- Training method: Supervised Fine-Tuning (SFT)
- Adaptation: LoRA
- Training platform: Adaption
- Dataset: FinLens_Financial_Risk_v2_FINAL (augmented)

## Experiment Identifiers

| Field | Value |
|---|---|
| Fine-tuning job ID | 64e36d8a-0073-4eae-8e87-895a4fe395b3 |
| Training experiment ID | fbd05ef2-d27b-408e-8117-96bb6c4900f4 |
| Base model | Qwen/Qwen3.5-4B |
| Training method | SFT |
| Training type | LoRA |

## Dataset Configuration

| Parameter | Value |
|---|---:|
| Initial curated dataset | 1,112 |
| Same-domain augmentation | 9,444 |
| Other-domain augmentation | 9,444 |
| Augmented dataset | 20,000 |

## Actual Hyperparameters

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

## Training Completion

- Training status: Success
- Completed epochs: 3
- Optimization steps: 564
- NaN loss batches: 0
- Export: LoRA adapter

## Evaluation Loss

| Step | Evaluation loss |
|---:|---:|
| 116 | 0.80916 |
| 228 | 0.79818 |
| 340 | 0.79647 |
| 452 | 0.80705 |
| 564 | 0.80542 |

The lowest recorded evaluation loss was 0.79647 at step 340. The final evaluation loss was 0.80542.

## Platform Win-Rate Observation

The Adaption dashboard displayed a training win-rate chart with a base score of 53 and adapted score of 47.

This platform metric does not establish performance on an independent financial risk benchmark. Independent evaluation is required.

## Model Artifact

The exported checkpoint contains:

- adapter_model.safetensors
- adapter_config.json
- config.json
- tokenizer and processor configuration
- chat template
- trainer state

The artifact is a LoRA adapter and requires its compatible base model.

## Next Steps

- Verify adapter loading against the canonical Qwen base model.
- Run the independent 80-example benchmark.
- Compare base, FinLens v1 and FinLens v2.
- Document actual metrics and error analysis.
- Publish verified model artifacts on Hugging Face and Kaggle.
