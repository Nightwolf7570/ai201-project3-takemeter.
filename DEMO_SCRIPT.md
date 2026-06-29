# Demo Video Notes

Use this as a quick checklist while recording.

## Show Project

- Open `README.md`
- Show project title and label taxonomy
- Mention the four labels: `news`, `analysis`, `opinion`, `clip`

## Show Dataset

- Open `takemeter_dataset.csv`
- Point out the two columns: `text` and `label`
- Mention there are 221 examples
- Mention label distribution:
  - `news`: 126
  - `analysis`: 43
  - `opinion`: 32
  - `clip`: 20

## Correct Prediction

Example:

```text
Post-Match Thread: South Africa 0-1 Canada | World Cup | Round of 32
```

Result:

```text
Predicted: news
Confidence: 0.28
Correct
```

Why it is correct:

- It reports a match result.
- It is a factual match-thread update.
- That fits the `news` definition.

## Incorrect Prediction

Example:

```text
Does anyone else feel like the refereeing in this tournament is pretty average?
```

Result:

```text
True label: opinion
Predicted: news
Confidence: 0.28
Incorrect
```

Why it is wrong:

- The post asks for subjective reactions.
- It is based on personal feeling.
- It should be `opinion`, not `news`.

## Evaluation Report

Show the Evaluation section in `README.md`.

Important numbers:

| Model | Accuracy |
|---|---:|
| Zero-shot Groq baseline | 0.294 |
| Fine-tuned DistilBERT | 0.559 |

Main point:

- Fine-tuning improved accuracy by 0.265.
- But accuracy alone is misleading.

## Confusion Matrix

Show `confusion_matrix.png`.

Main point:

- The fine-tuned model predicted `news` for every test example.
- It got all 19 true `news` examples correct.
- It missed all `analysis`, `opinion`, and `clip` examples.

Matrix:

| True label | Predicted news | Predicted analysis | Predicted opinion | Predicted clip |
|---|---:|---:|---:|---:|
| `news` | 19 | 0 | 0 | 0 |
| `analysis` | 7 | 0 | 0 | 0 |
| `opinion` | 5 | 0 | 0 | 0 |
| `clip` | 3 | 0 | 0 | 0 |

## Final Point

- The model beat the baseline overall.
- The model mostly learned the majority class, `news`.
- A better version would collect more balanced data, especially more `clip`, `opinion`, and `analysis` posts.
