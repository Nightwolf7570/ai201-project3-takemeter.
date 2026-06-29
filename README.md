# TakeMeter: r/worldcup Discourse Classifier

TakeMeter is a text classifier for `r/worldcup`, a Reddit community focused on World Cup soccer discussion. The goal was to classify posts by type. The model assigns each post to one of four labels: `news`, `analysis`, `opinion`, or `clip`.

## Community

I chose `r/worldcup` because it's something that is taking place right now as we speak. Also the discourse is incredibly interesting and stretches across media types like clips, pictures, text, and bot artifacts showing scores.

## Label Taxonomy

| Label | Definition | Example 1 | Example 2 |
| --- | --- | --- | --- |
| `news` | A post that shares a factual update such as an announcement, injury report, score result, schedule change, roster update, official FIFA statement, or verified report. | "Curacao goalkeeper Eloy Room makes World Cup history with 15 saves in one match." | "Post-Match Thread: South Africa 0-1 Canada | World Cup | Round of 32." |
| `analysis` | A post or comment that explains a match outcome, player performance, tactical decision, statistic, lineup choice, or tournament trend using specific evidence or reasoning. | "The 48-team format has produced some great underdog stories, but it has also created more lopsided group-stage matches." | "Qatar did not qualify by accident. They had a strong qualifying record and won a continental championship in the previous cycle." |
| `opinion` | A post that gives a subjective take, complaint, prediction, hot take, or personal reaction with little or no concrete evidence. | "Unpopular opinion: letting more contact go has made this World Cup better." | "Japan will be the first non-European and non-South American country to win the World Cup." |
| `clip` | A post that mainly shares or describes a video highlight, goal, save, foul, replay, celebration, or press-conference moment from a match. | "Japan full goal compilation from their 4-0 win against Tunisia at the World Cup." | "Goal from Canada vs. South Africa game - Telemundo feed." |

## Data

The dataset is saved in [takemeter_dataset.csv](takemeter_dataset.csv). I collected public `r/worldcup` posts using Apify's `automation-lab/reddit-scraper`, then converted the raw scrape into a two-column CSV with `text` and `label`. The raw scrape is included as [apify_worldcup_raw.json](apify_worldcup_raw.json).

Label distribution:

| Label | Count |
| --- | --- |
| `news` | 126 |
| `analysis` | 43 |
| `opinion` | 32 |
| `clip` | 20 |
| **Total** | **221** |

The dataset is imbalanced toward `news`. I kept the scrape because of the time limit, but this imbalance became the most important factor in the model's final behavior.

## Difficult Labeling Decisions

| Example | Possible labels | Final decision | Why |
| --- | --- | --- | --- |
| "Top 10 Highest-Rated Players After the FIFA World Cup Group Stage. Source: Sofascore." | `news`, `analysis` | `analysis` | It is short and headline-like, but the main signal is a data ranking. |
| "Does anyone else feel like the refereeing in this tournament is pretty average?" | `opinion`, `analysis` | `opinion` | It asks for discussion, but the core claim is subjective and based on personal feeling. |
| "Red card incident from Argentina vs. France. Referee sends off the defender after VAR review. Video link included." | `news`, `clip` | `clip` | The main purpose is to share the replay, even though the event itself is newsworthy. |

## Fine-Tuning Approach

I fine-tuned `distilbert-base-uncased` in Google Colab using the starter notebook. The notebook split the data into train, validation, and test sets using a 70% / 15% / 15% split. I used the default training setup because the dataset was small and the goal was to compare a simple fine-tuned model against a zero-shot baseline.

Key hyperparameters:

| Hyperparameter | Value |
| --- | --- |
| Epochs | 3 |
| Learning rate | 2e-5 |
| Batch size | 16 |
| Base model | `distilbert-base-uncased` |

Training log:

| Epoch | Training Loss | Validation Loss | Validation Accuracy |
| --- | --- | --- | --- |
| 1 | 1.377669 | 1.348584 | 0.575758 |
| 2 | 1.325048 | 1.283446 | 0.575758 |
| 3 | 1.249555 | 1.181744 | 0.575758 |

## Baseline

The baseline was a zero-shot Groq prompt using `llama-3.3-70b-versatile`. The prompt defined the four labels, gave one example per label, and instructed the model to output only one valid label name. The baseline was evaluated on the same 34-example test set as the fine-tuned model.

## Evaluation

Summary:

| Model | Accuracy |
| --- | --- |
| Zero-shot baseline (Groq) | 0.294 |
| Fine-tuned DistilBERT | 0.559 |

Fine-tuning improvement: **0.265**

The fine-tuned model beat the zero-shot baseline on accuracy, but the per-class metrics show a major failure mode: the fine-tuned model predicted `news` for every test example.

### Baseline Metrics

| Label | Precision | Recall | F1 | Support |
| --- | --- | --- | --- | --- |
| `news` | 0.67 | 0.21 | 0.32 | 19 |
| `analysis` | 0.25 | 0.29 | 0.27 | 7 |
| `opinion` | 0.24 | 0.80 | 0.36 | 5 |
| `clip` | 0.00 | 0.00 | 0.00 | 3 |
| **Accuracy** |  |  | **0.29** | 34 |

### Fine-Tuned Metrics

| Label | Precision | Recall | F1 | Support |
| --- | --- | --- | --- | --- |
| `news` | 0.56 | 1.00 | 0.72 | 19 |
| `analysis` | 0.00 | 0.00 | 0.00 | 7 |
| `opinion` | 0.00 | 0.00 | 0.00 | 5 |
| `clip` | 0.00 | 0.00 | 0.00 | 3 |
| **Accuracy** |  |  | **0.56** | 34 |

### Confusion Matrix

Rows are true labels. Columns are predicted labels.

| True label | Predicted `news` | Predicted `analysis` | Predicted `opinion` | Predicted `clip` |
| --- | --- | --- | --- | --- |
| `news` | 19 | 0 | 0 | 0 |
| `analysis` | 7 | 0 | 0 | 0 |
| `opinion` | 5 | 0 | 0 | 0 |
| `clip` | 3 | 0 | 0 | 0 |

The image version is included as [confusion_matrix.png](confusion_matrix.png). The exported metrics file is [evaluation_results.json](evaluation_results.json).

## Wrong Prediction Analysis

The model made 15 wrong predictions out of 34 test examples. All 15 wrong predictions were cases where the true label was `analysis`, `opinion`, or `clip`, but the model predicted `news`.

| Text | True | Predicted | Confidence | Analysis |
| --- | --- | --- | --- | --- |
| "Toni Kroos at WC2014: 53 switches of play, sole occupant of the high-volume + high-progressive quadrant. Full data breakdown." | `analysis` | `news` | 0.28 | This contains statistics and a data-breakdown frame, but the model treated the headline style as news. |
| "Does anyone else feel like the refereeing in this tournament is pretty average?" | `opinion` | `news` | 0.28 | The first-person wording is clearly subjective, but the model did not learn opinion signals strongly enough. |
| "The Ecuador coach celebration is killing me man..." | `clip` | `news` | 0.28 | This is a celebration/media-style post, but short clip posts were underrepresented in the training data. |

The main error pattern is majority-class collapse. Because `news` was the largest class and many posts used headline-like sports language, the model learned that predicting `news` was usually the safest option. It improved accuracy over the baseline, but it did not learn the intended four-way discourse distinction.

## Sample Classifications

Because the fine-tuned model predicted `news` for every test example, the sample classifications show both correct and incorrect outcomes.

| Text | Predicted label | Confidence | Outcome |
| --- | --- | --- | --- |
| "Post-Match Thread: South Africa 0-1 Canada | World Cup | Round of 32" | `news` | 0.28 | Correct. This is a factual match-thread update, so `news` is reasonable. |
| "Toni Kroos at WC2014: 53 switches of play... Full data breakdown." | `news` | 0.28 | Incorrect. This should be `analysis`. |
| "Does anyone else feel like the refereeing in this tournament is pretty average?" | `news` | 0.28 | Incorrect. This should be `opinion`. |
| "The Ecuador coach celebration is killing me man..." | `news` | 0.28 | Incorrect. This should be `clip`. |

## Reflection

I intended the model to learn discourse structure: evidence-based analysis, factual updates, subjective opinions, and media/highlight posts. What it actually learned was a much simpler shortcut: most World Cup posts in the dataset looked like sports headlines, and the majority class was `news`, so the model collapsed into predicting `news` for everything.

This shows the difference between label design and dataset reality. The taxonomy itself was meaningful, but the dataset did not provide enough balanced examples for `clip`, `opinion`, and `analysis`. A better version would collect more examples for the underrepresented labels, especially short clips and casual opinion posts, and then retrain with a balanced split or class weighting.

## Spec Reflection

The planning spec helped by forcing me to define labels before training. That made the final failure easier to understand: the model did not fail because the labels were missing; it failed because the collected data did not represent those labels evenly enough.

The implementation diverged from the original data plan because I planned to collect about 50 examples per label, but the fast Apify scrape produced a heavily `news`-weighted dataset. I kept the dataset because of the deadline, then documented the imbalance as the main reason the fine-tuned model behaved poorly.

## AI Usage

I used AI assistance in several specific ways:

1. I used AI to polish `planning.md` from rough notes into a structured project spec. I reviewed the labels and kept the same community and taxonomy instead of changing the project direction.
2. I used AI assistance to create labeling rules and convert the Apify scrape into the final `takemeter_dataset.csv`. The labels were generated from the project definitions and then inspected through label counts and sample rows.
3. I used AI assistance for failure analysis by organizing the wrong predictions into a pattern: the fine-tuned model predicted `news` for every test example. I verified this pattern against the confusion matrix and per-class metrics.

## Demo Video

Loom demo: https://www.loom.com/share/897901443d3f49038ddec570a60f4b75

## Files

| File | Purpose |
| --- | --- |
| [planning.md](planning.md) | Project planning spec and label design |
| [takemeter_dataset.csv](takemeter_dataset.csv) | Final labeled dataset |
| [apify_worldcup_raw.json](apify_worldcup_raw.json) | Raw Apify scrape |
| [evaluation_results.json](evaluation_results.json) | Exported evaluation summary |
| [confusion_matrix.png](confusion_matrix.png) | Confusion matrix image |
| [baseline_results.md](baseline_results.md) | Saved baseline metrics |
| [finetuning_notes.md](finetuning_notes.md) | Saved training and test metrics |
| [wrong_predictions.md](wrong_predictions.md) | Detailed wrong prediction notes |
