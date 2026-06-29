# TakeMeter Planning Spec

## Community

I chose `r/worldcup`, a public Reddit community focused on World Cup soccer discussion. This community is a good fit for a discourse-quality classifier because the posts are varied: some users share factual updates, some post highlights, some make emotional claims, and some write longer tactical or statistical analysis. These differences matter to regular readers because a match thread, a highlight clip, a news update, and a serious argument all serve different purposes even when they are about the same game or player.

My classifier will measure the type of soccer discourse in a post or comment. Instead of judging whether a take is simply "good" or "bad," the model will classify the structure of the post: whether it is evidence-based analysis, a highlight clip, a subjective opinion, or a factual news update.

## Label Taxonomy

The dataset will use four mutually exclusive labels: `analysis`, `clip`, `opinion`, and `news`.

### `analysis`

An `analysis` post or comment explains a match outcome, player performance, tactical decision, statistic, lineup choice, or tournament trend using specific evidence or reasoning.

Example 1:

> The 48-team format has produced some great underdog stories, but it has also created more lopsided group-stage matches. There have already been several four-goal wins, which suggests the format may need time before the new qualifiers become as competitive as established teams.

Example 2:

> Qatar did not qualify by accident. They had a strong qualifying record and won a continental championship in the previous cycle, which shows they were a serious team within their region even if they struggled at the World Cup.

### `clip`

A `clip` post mainly shares or describes a video highlight, goal, save, foul, replay, celebration, or press-conference moment from a match.

Example 1:

> Japan full goal compilation from their 4-0 win against Tunisia at the World Cup. Video link included.

Example 2:

> Tunisia manager reacts angrily after the team's poor first-half performance. Video link included.

### `opinion`

An `opinion` post gives a subjective take, complaint, prediction, hot take, or personal reaction with little or no concrete evidence.

Example 1:

> Unpopular opinion: letting more contact go has made this World Cup better. The games feel like they flow better, and players spend less time rolling around after every challenge.

Example 2:

> Japan will be the first non-European and non-South American country to win the World Cup. Their tactics, training, and fan support are becoming too strong to ignore.

### `news`

A `news` post shares a factual update such as an announcement, injury report, disciplinary update, score result, schedule change, roster update, official FIFA statement, or verified report.

Example 1:

> Morocco captain Achraf Hakimi will stand trial, French prosecutors have confirmed.

Example 2:

> Curacao goalkeeper Eloy Room makes World Cup history with 15 saves in one match.

## Hard Edge Cases and Decision Rules

Some posts will sit between two labels, so I will use the following decision rules during annotation.

### `news` vs. `opinion`

If the main purpose of the post is to report a factual update, I will label it `news`, even if the title has a small amount of emotional wording. If the main purpose is the author's reaction to the update, I will label it `opinion`.

Hard example:

> FIFA confirms the new stoppage-time rules will continue, and honestly this is ruining the rhythm of the tournament.

Decision: `opinion`, because the factual update is being used as a setup for the author's judgment.

### `opinion` vs. `analysis`

If the post gives specific evidence, compares alternatives, or explains why a claim is true, I will label it `analysis`. If it only states a conclusion, prediction, complaint, or preference without evidence, I will label it `opinion`.

Hard example:

> LeBron is overrated as an athlete compared with World Cup players because soccer requires more constant running.

Decision: `opinion`, because it makes a broad comparison but does not provide soccer-specific evidence, match data, or a structured argument.

### `clip` vs. `news`

If the post is mainly a video or highlight, I will label it `clip`, even if the clip shows something newsworthy. If the post is mainly reporting the event in text without centering the video, I will label it `news`.

Hard example:

> Red card incident from Argentina vs. France. Referee sends off the defender after VAR review. Video link included.

Decision: `clip`, because the purpose is to share the replay.

## Data Collection Plan

I will collect at least 200 public posts or comments from `r/worldcup`. I will save them in a single CSV file with at least these columns:

- `text`: the post or comment text
- `label`: one of `analysis`, `clip`, `opinion`, or `news`
- `notes`: optional notes for difficult or borderline examples

My target is about 50 examples per label so the model does not learn to over-predict one class. If one label is underrepresented after the first pass, I will intentionally search for more examples of that label before training. For example, if `analysis` is underrepresented, I will look for longer discussion posts and tactical comments; if `clip` is underrepresented, I will search for posts with highlight or replay language.

The notebook will split the full labeled CSV into train, validation, and test sets using the required 70% / 15% / 15% split. I will avoid manually editing the split after seeing test performance.

## Evaluation Metrics

I will evaluate both the zero-shot Groq baseline and the fine-tuned model on the same test set.

The main metrics will be:

- Overall accuracy, because it gives a simple measure of how often the classifier chooses the correct label.
- Per-class precision, because I need to know whether the model over-predicts any label. For example, low precision on `analysis` would mean the model is calling posts analytical when they are actually opinions or news updates.
- Per-class recall, because I need to know whether the model misses certain labels. For example, low recall on `clip` would mean highlight posts are being confused with news or opinion.
- Per-class F1, because it balances precision and recall and is useful when comparing the four labels.
- Confusion matrix, because the most important errors will likely be directional, such as `opinion` being confused with `analysis`.

Accuracy alone is not enough for this project because a model could perform well overall while failing on one important label. Since the labels represent different types of community discourse, I need to know which categories are reliable and which boundaries remain weak.

## Definition of Success

A successful classifier should beat the zero-shot Groq baseline on the same test set and reach at least 70% overall accuracy. I would consider the model good enough for a simple community moderation or sorting tool if each label has an F1 score of at least 0.60 and no single label is ignored by the model.

For a real deployment, I would want stronger performance: at least 80% accuracy, clearer handling of `opinion` vs. `analysis`, and confidence scores that are reliable enough to hide low-confidence predictions or send them to human review.

## AI Tool Plan

### Label Stress-Testing

Before finalizing the dataset, I will ask an AI tool to generate 5-10 borderline World Cup posts that could sit between `analysis`, `clip`, `opinion`, and `news`. I will classify those examples using my rules. If I cannot classify them consistently, I will tighten the label definitions before labeling the full dataset.

### Annotation Assistance

To save time, I may use an LLM to pre-label some examples using the definitions in this planning document. If I do that, I will still personally review every label before adding the example to the final CSV. I will disclose this process in the README and mention that AI suggestions were treated as drafts, not final labels.

### Failure Analysis

After fine-tuning, I will give an AI tool the model's wrong predictions and ask it to identify possible error patterns. I will then verify those patterns myself by rereading the examples and checking the confusion matrix. The final README will only include patterns I can confirm from the actual model output.

## Stretch Features

I am not planning to attempt a stretch feature until the required project is complete. If time remains, the most realistic stretch feature would be error pattern analysis, because it directly supports the required evaluation report.
