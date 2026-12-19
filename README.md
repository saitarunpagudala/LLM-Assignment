# Assignment 1B: Domain LLM Adaptation and Production Optimization

Variant 3: Regulatory Compliance Q&A (RBI KYC, SEBI LODR, IRDAI life insurance, Basel III, FATF).

- Base model: Qwen2.5-3B-Instruct. Draft model for speculative decoding: Qwen2.5-0.5B-Instruct.
- Fine-tuning: QLoRA Adapter C (r=32, alpha=32, q_proj / v_proj / o_proj).
- Hardware: one T4 GPU (Colab or Kaggle). A full run takes about 1.5 to 2 hours.

## Contents
| Path | Description |
|---|---|
| `assignment_1b_final.ipynb` | Parts A, B and C with inferences |
| `instruction_dataset.jsonl` | Instruction dataset (`instruction`, `response`) |
| `domain_corpus/*.txt` | Cleaned text of the 5 source documents |
| `pdfs/` | Source PDFs read by the notebook |

## Run
Open `assignment_1b_final.ipynb` from the repository root, run the setup cell, restart the session, then run all cells.
The last cell exports `assignment_1b_final.html` and `submission.zip`.
