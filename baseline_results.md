# Baseline Results

Zero-shot baseline model: Groq `llama-3.3-70b-versatile`

Test set size: 34 examples

Parseable responses: 34/34

Overall accuracy: 0.294

## Per-Class Metrics

| Label | Precision | Recall | F1 | Support |
|---|---:|---:|---:|---:|
| news | 0.67 | 0.21 | 0.32 | 19 |
| analysis | 0.25 | 0.29 | 0.27 | 7 |
| opinion | 0.24 | 0.80 | 0.36 | 5 |
| clip | 0.00 | 0.00 | 0.00 | 3 |
| accuracy |  |  | 0.29 | 34 |
| macro avg | 0.29 | 0.32 | 0.24 | 34 |
| weighted avg | 0.46 | 0.29 | 0.29 | 34 |

## Initial Observations

The baseline classified every test example with a parseable label, so prompt formatting was successful. Its overall accuracy was low at 29.4%. The weakest label was `clip`, with 0.00 F1, meaning the baseline failed to identify highlight-style posts in this test split. The model had high recall for `opinion` but low precision, suggesting it overused the `opinion` label. For `news`, precision was stronger than recall, meaning the baseline was often correct when it predicted `news` but missed many true news examples.
