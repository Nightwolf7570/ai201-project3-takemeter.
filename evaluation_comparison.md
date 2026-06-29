# Evaluation Comparison

| Model | Accuracy |
|---|---:|
| Zero-shot baseline (Groq) | 0.294 |
| Fine-tuned DistilBERT | 0.559 |

Fine-tuning improvement: 0.265

The fine-tuned model improved overall accuracy by 26.5 percentage points compared with the zero-shot Groq baseline. However, this improvement must be interpreted carefully because the fine-tuned model predicted `news` for every test example.
