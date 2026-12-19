# FinLens AI v2 — Training Documentation

## 1. Experiment Overview

FinLens AI v2 uses supervised fine-tuning with Low-Rank Adaptation (LoRA) to specialize Qwen3.5-4B for structured financial risk identification.

**Training status:** In progress.

## 2. Base Model

- Model: Qwen/Qwen3.5-4B
- Adaptation: LoRA
- Training method: Supervised Fine-Tuning (SFT)

## 3. Dataset Configuration

| Parameter | Value |
|---|---:|
| Initial curated dataset | 1,112 examples |
| Same-domain augmentation | 9,444 |
| Other-domain augmentation | 9,444 |
| Configured target total | 20,000 examples |

The configured target is based on the initial dataset and selected augmentation counts. The actual processed training size will be confirmed after the experiment.

## 4. Hyperparameter Configuration

| Parameter | Value |
|---|---|
| Epochs | 1 |
| Batch size | Maximum supported |
| Learning rate | 0.00001 |
| LoRA rank | 16 |
| LoRA alpha | 32 |
| LoRA dropout | 0 |
| Scheduler | Cosine |
| Minimum learning-rate ratio | 0.1 |
| Warmup ratio | 0.05 |
| Gradient clipping | 1.0 |
| Weight decay | 0 |
| Evaluation runs | 5 |
| Train on inputs | False |

## 5. Training Objectives

The experiment aims to improve:

1. Financial risk classification.
2. Risk severity assessment.
3. Evidence-grounded explanations.
4. Structured JSON generation.
5. Handling of insufficient evidence.
6. Generalization across financial text.

## 6. Evaluation Plan

The adapted model will be compared against the original base model using an independent held-out benchmark.

Planned metrics:

- Macro-F1
- Per-category precision and recall
- Severity classification performance
- Evidence extraction accuracy
- JSON validity
- Insufficient-evidence handling

## 7. Reproducibility Record

The following will be added after training:

- Adaption experiment identifier
- Actual training dataset size
- Training duration
- Final training and evaluation loss
- Checkpoint details
- Benchmark results
- Model artifact information

## 8. Results

**Pending completion of the v2 experiment.**

No performance improvement is claimed until the experiment and independent evaluation have been verified.
