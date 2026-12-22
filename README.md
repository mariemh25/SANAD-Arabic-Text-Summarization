
# SANAD | سَنَد — Arabic Text Summarization

An Arabic abstractive text summarization system using 
Qwen2.5-1.5B-Instruct and LoRA fine-tuning, with an 
interactive Gradio interface.

## Academic Information

- **University:** Helwan National University
- **Faculty:** Computer Science and Information Technology
- **Course:** Natural Language Processing
- **Academic Year:** 2026/2027

## Project Overview

SANAD generates concise Arabic news summaries using a 
decoder-only Transformer model adapted through 
response-only LoRA supervised fine-tuning.

## Features

- Arabic abstractive text summarization
- Interactive Gradio GUI
- Multiple summarization systems
- Prompt robustness analysis
- Automatic and human evaluation
- Training-data scaling experiments
- Experimental reproducibility

## Technologies

- Python
- PyTorch
- Hugging Face Transformers
- Qwen2.5-1.5B-Instruct
- LoRA / PEFT
- Gradio
- Google Colab
- ROUGE and BERTScore

## Dataset

XL-Sum Arabic — official dataset splits.

- Training: 37,519 articles
- Validation: 4,689 articles
- Testing: 4,689 articles
- Fixed evaluation sample: 500 articles

## Experimental Results

All systems were evaluated using the same 500 test articles.

| System | ROUGE-1 | ROUGE-2 | ROUGE-L | BERTScore F1 |
|---|---:|---:|---:|---:|
| Lead-1 | 14.7287 | 3.4775 | 11.4704 | 0.6984 |
| Zero-shot | 15.9225 | 4.3501 | 12.1501 | 0.6990 |
| LoRA 1K | 21.7808 | 7.7837 | 18.3033 | 0.7403 |
| LoRA 3K | **22.0200** | **7.9365** | **18.4480** | **0.7403** |
| Paraphrase | 21.6917 | 7.5062 | 18.1283 | 0.7395 |

## Advanced Experiments

- Human evaluation with two independent reviewers
- Cohen's Kappa and weighted Kappa
- Qualitative error analysis
- Prompt sensitivity and robustness
- Training-data scaling: 1K vs 3K
- Paired bootstrap statistical analysis
- Reproducibility and checkpoint verification

## Google Colab Notebooks

- [Main Research Notebook](https://colab.research.google.com/drive/1y7MgjW1x-dmqbvkVgNXa7az82kj4spnR?usp=sharing)
- [Interactive GUI Notebook](https://colab.research.google.com/drive/1K_U5bJfK9i6ccBZAoB8wrkbhQZt6I2jI?usp=sharing)

## Repository Structure

- `notebooks/` — Research and GUI notebooks
- `models/` — Trained LoRA adapters
- `results/` — Evaluation results and training curves
- `reproducibility/` — Experimental metadata
- `app.py` — Interactive Gradio application
- `requirements.txt` — Required dependencies

## Key Findings

LoRA fine-tuning improved Arabic summarization performance
compared with the zero-shot baseline.

The expanded 3K experiment achieved the highest observed 
ROUGE scores. However, its improvement over LoRA 1K was 
not statistically significant.

Human evaluation demonstrated that higher automatic 
evaluation scores do not necessarily guarantee factual 
faithfulness.

## Limitations

- Generated summaries may contain factual inaccuracies.
- GPU acceleration is recommended for inference.
- Full base-model weights are not included.
- Reproducing historical saved results requires access
  to the original experimental artifacts.
