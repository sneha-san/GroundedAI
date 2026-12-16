# GroundedAI
### Evidence-Grounded Document Reasoning with Adaptive Intelligence

**Adaption Adaptive Intelligence Challenge | December 2026**

Developed by Sneha Santoshkumar

![Model](https://img.shields.io/badge/Model-Qwen3.5--2B-blue)
![Method](https://img.shields.io/badge/Fine--Tuning-LoRA-purple)
![Dataset](https://img.shields.io/badge/Dataset-1000%20Examples-orange)
![Platform](https://img.shields.io/badge/Platform-Adaption-teal)

## 1. Project Overview

GroundedAI is a customized language model designed to improve
evidence-grounded document reasoning, factual consistency,
uncertainty awareness, and hallucination resistance.

The project uses Adaption's Adaptive Intelligence system to
develop training data, fine-tune a language model, analyze
dataset quality, and publicly release trained adapter weights.

## 2. Problem Statement

Large language models can generate confident but unsupported
answers when interpreting documents. This creates reliability
risks in enterprise knowledge systems, policy interpretation,
business analysis, and document-based question answering.

GroundedAI aims to encourage models to:

- Answer using available document evidence.
- Recognize insufficient or conflicting information.
- Avoid unsupported assumptions.
- Perform numerical and multi-step reasoning.
- Resist adversarial instructions within documents.
- Communicate uncertainty when appropriate.

## 3. Project Workflow

```mermaid
flowchart TD
    A[Document Reasoning Dataset] --> B[Adaptive Data]
    B --> C[300 Original Examples]
    C --> D[Dataset Augmentation]
    D --> E[1000 Training Dataset Examples]
    E --> F[AutoScientist]
    F --> G[Qwen3.5-2B LoRA Adaptation]
    G --> H[Comparative Evaluation]
    E --> I[Visualize]
    I --> J[Dataset Quality Insights]
    H --> K[Export Adapter Weights]
    K --> L[Hugging Face]
    K --> M[Kaggle]
```

## 4. Adaptive Data

The GroundedAI Document Reasoning v1 dataset was developed
and expanded using Adaption's Adaptive Data workflow.

| Dataset Metric | Value |
|---|---:|
| Original examples | 300 |
| Augmented examples | 700 |
| Total examples | 1,000 |
| Dataset expansion | 3.33x |
| Original data proportion | 30% |
| Augmented data proportion | 70% |

The dataset covers multiple document domains, including
corporate and business, human resources, education,
product advice, legal, and instructional content.

### Training Examples by Category

![Training examples by category](charts/Training%20examples%20by%20category.png)

### Reasoning Scenarios

- Evidence-grounded factual question answering
- Numerical reasoning
- Conflicting evidence
- Insufficient evidence
- Prompt injection resistance
- Multi-step reasoning
- Misleading questions

## 5. AutoScientist Fine-Tuning

Adaption's AutoScientist was used to customize Qwen3.5-2B
for the targeted document-reasoning behavior.

| Configuration | Details |
|---|---|
| Base model | Qwen3.5-2B |
| Fine-tuning method | LoRA / PEFT |
| Training platform | Adaption AutoScientist |
| Dataset size | 1,000 examples |
| Weight format | Safetensors |
| Adapter size | Approximately 43.7 MB |
| Release type | Parameter-efficient adapter |

The released adapter requires a compatible base model
for inference. It is not a standalone full model.

## 6. Evaluation Results

AutoScientist reported the following comparative win rates:

| Model | Win Rate |
|---|---:|
| Base model | 44% |
| Adapted GroundedAI model | 56% |
| Adapted model advantage | 12 percentage points |

![Comparative win rates](charts/win-rates.png)

The adapted model achieved a higher win rate than the base
model in Adaption's platform-reported evaluation.

These results represent comparative win rates rather than
independent accuracy or hallucination-rate measurements.

### Training and Evaluation Loss

![Training and evaluation loss](charts/train-eval-loss.png)

Loss curves provide visibility into optimization behavior
during the training and evaluation process.

### Learning Rate Schedule

![Learning rate schedule](charts/train-eval-learning-rate.png)

The learning rate visualization documents the optimization
schedule used during model adaptation.

### Gradient Norm

![Gradient norm](charts/train-eval-gradient-norm.png)

Gradient norms provide diagnostic information about
parameter updates and optimization behavior.

## 7. Visualize: Dataset Quality Analysis

Adaption's Visualize capability was used to analyze dataset
composition, domain distribution, reasoning scenarios,
and observable response-quality markers.

![Dataset composition and observable markers](charts/GroundedAI%20dataset%20composition%20and%20observable%20markers.png)

### Key Findings

- Corporate and business content accounts for 557 examples,
  representing 55.7% of the dataset.
- Human resources accounts for 143 examples.
- Numerical reasoning is the most common inferred reasoning
  scenario, appearing in 498 examples.
- Legal content is underrepresented, with only three examples.
- One exact duplicate-prompt group covering two rows
  was identified.
- Fifteen of the 300 strict document-based examples lacked
  observable evidence markers in enhanced completions.

Reasoning scenario categories are overlapping, rule-based
inferences rather than independently validated labels.

### Observable Completion Markers

| Marker | Original | Enhanced |
|---|---:|---:|
| Evidence or quotation markers | 45.2% | 58.2% |
| Uncertainty markers | 7.8% | 14.1% |
| Structured-answer markers | 14.8% | 73.1% |

These findings suggest that enhanced completions contain
more explicit evidence references, uncertainty expressions,
and structured response patterns.

These textual markers do not independently establish factual
correctness, instruction adherence, or model performance.

## 8. Potential Applications

- Enterprise document question answering
- Business report analysis
- Human resources policy interpretation
- Internal knowledge assistants
- Evidence-based information extraction
- AI reliability and evaluation research

These are intended applications, not validated production
deployments.

## 9. Open Model Release

The trained LoRA adapter weights are publicly available on
both Hugging Face and Kaggle.

### Hugging Face

https://huggingface.co/snehasan/GroundedAI-Qwen3.5-2B

### Kaggle

https://www.kaggle.com/models/snehasantoshkumar/groundedai-qwen3-5-2b

The model repositories contain adapter weights, configuration
files, tokenizer files, and processor configurations.

## 10. Limitations

- Dataset coverage is concentrated in corporate and
  business domains.
- Legal and certain adversarial scenarios are underrepresented.
- Augmented examples may introduce synthetic-data biases.
- Observable evidence markers do not guarantee factual accuracy.
- Platform-reported win rates require independent validation.
- Independent inference and held-out benchmark testing
  remain future evaluation tasks.
- Hallucination elimination is not guaranteed.

## 11. Future Improvements

- Expand underrepresented document domains.
- Review duplicate and insufficient-evidence examples.
- Improve adversarial and multi-step reasoning coverage.
- Evaluate the adapted model on unseen documents.
- Measure factual correctness and hallucination rates.
- Compare performance against the original base model
  using a reproducible evaluation framework.
- Develop an interactive document question-answering demo.

## 12. Technology Stack

- Adaption Adaptive Data
- Adaption AutoScientist
- Adaption Visualize
- Qwen3.5-2B
- LoRA / PEFT
- Safetensors
- Hugging Face
- Kaggle
- GitHub

## 13. Repository Structure

```text
GroundedAI/
├── README.md
└── charts/
    ├── README.md
    ├── GroundedAI dataset composition and observable markers.png
    ├── Training examples by category.png
    ├── train-eval-gradient-norm.png
    ├── train-eval-learning-rate.png
    ├── train-eval-loss.png
    └── win-rates.png
```

## 14. Challenge Completion

- [x] Adaptive Data development
- [x] Dataset augmentation
- [x] AutoScientist model customization
- [x] Comparative model evaluation
- [x] Visualize dataset analysis
- [x] Hugging Face model release
- [x] Kaggle model release
- [x] Project documentation
- [ ] Independent inference validation

## 15. License and Attribution

The model repositories identify Apache 2.0 as the model
release license. Use of the adapter and compatible base
model remains subject to applicable upstream license
conditions and attribution requirements.

GroundedAI was developed using Adaption's Adaptive
Intelligence system and the Qwen model architecture.

## 16. Author

**Sneha Santoshkumar**

AI Quality, Evaluation and Applied AI Project

Developed for the Adaption Adaptive Intelligence Challenge.

---

GroundedAI explores how adaptive data and parameter-efficient
fine-tuning can support more reliable, evidence-grounded
language model behavior.
