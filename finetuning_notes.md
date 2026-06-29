# Fine-Tuning Notes

Base model: `distilbert-base-uncased`

Training setup:

- Epochs: 3
- Learning rate: 2e-5
- Batch size: 16
- Runtime: Google Colab T4 GPU

## Training Log

| Epoch | Training Loss | Validation Loss | Validation Accuracy |
|---:|---:|---:|---:|
| 1 | 1.377669 | 1.348584 | 0.575758 |
| 2 | 1.325048 | 1.283446 | 0.575758 |
| 3 | 1.249555 | 1.181744 | 0.575758 |

Fine-tuning completed successfully.

## Initial Interpretation

The validation accuracy stayed at 57.6% across all three epochs, but validation loss improved from 1.348584 to 1.181744. This suggests the model was learning stronger class probabilities even though the validation accuracy did not increase during the short three-epoch run.

## Test Results

Fine-tuned model accuracy: 0.559

Test set size: 34 examples

| Label | Precision | Recall | F1 | Support |
|---|---:|---:|---:|---:|
| news | 0.56 | 1.00 | 0.72 | 19 |
| analysis | 0.00 | 0.00 | 0.00 | 7 |
| opinion | 0.00 | 0.00 | 0.00 | 5 |
| clip | 0.00 | 0.00 | 0.00 | 3 |
| accuracy |  |  | 0.56 | 34 |
| macro avg | 0.14 | 0.25 | 0.18 | 34 |
| weighted avg | 0.31 | 0.56 | 0.40 | 34 |

## Test Result Interpretation

The fine-tuned model reached 55.9% accuracy, which is higher than the 29.4% zero-shot Groq baseline. However, the per-class metrics show that the fine-tuned model learned a majority-class shortcut: it predicted `news` for every test example. That produced perfect recall for `news` but zero precision/recall/F1 for `analysis`, `opinion`, and `clip`.

## Confusion Matrix

Rows are true labels. Columns are predicted labels.

| True label | Predicted news | Predicted analysis | Predicted opinion | Predicted clip |
|---|---:|---:|---:|---:|
| news | 19 | 0 | 0 | 0 |
| analysis | 7 | 0 | 0 | 0 |
| opinion | 5 | 0 | 0 | 0 |
| clip | 3 | 0 | 0 | 0 |

The confusion matrix confirms that the fine-tuned model predicted `news` for all 34 test examples.
