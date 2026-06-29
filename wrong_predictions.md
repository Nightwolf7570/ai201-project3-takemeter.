# Wrong Predictions

Fine-tuned model wrong predictions: 15 / 34

All 15 wrong predictions were predicted as `news`, which matches the confusion matrix pattern.

## Examples

### 1

Text:

> The Ecuador coach celebration is killing me man 😂😂 — Only football can bring this joy ❤️😭

True label: `clip`

Predicted label: `news`

Confidence: 0.28

Analysis: This is a media/reaction-style post about a celebration, so it should be `clip`. The model likely treated the short event-like wording as a factual update.

### 2

Text:

> Pico Lopes: ‘What’s not to look forward to?’ – Shamrock Rovers star on facing Messi and Argentina at World Cup - LOI Talk

True label: `opinion`

Predicted label: `news`

Confidence: 0.28

Analysis: The title looks like a linked article or headline, which makes it resemble `news`, but the content centers on a subjective quote and anticipation.

### 3

Text:

> Toni Kroos at WC2014: 53 switches of play, sole occupant of the high-volume + high-progressive quadrant. Full data breakdown.
>
> WC2014 was the tournament that made the Kroos case -- though Bayern had a...

True label: `analysis`

Predicted label: `news`

Confidence: 0.28

Analysis: This post contains statistics and a data-breakdown framing, so it fits `analysis`. The model missed the analytical structure and defaulted to the majority `news` label.

### 4

Text:

> AFC World Cup 2026: Worst Performance By Combined Teams Representing a Confederation?
>
> With few games to spare, I think it’s safe to say Asian teams have seen a major downturn. Bar Japan and Australia...

True label: `analysis`

Predicted label: `news`

Confidence: 0.28

Analysis: This post discusses confederation-level performance and gives a reasoned claim, so it should be `analysis`. The model likely relied on tournament/news terms rather than the explanatory structure.

### 5

Text:

> The Stadium was a whole vibe as soon as the Final Whistle Blow , Canada R32
>
> It was worth It

True label: `clip`

Predicted label: `news`

Confidence: 0.27

Analysis: This is a short atmosphere/media-style post, not a factual update. Short `clip` examples were underrepresented in the dataset, so the model did not learn this boundary.

### 6

Text:

> Egypt-Iran Seattle this Friday: share any lore, insight, traditions?
>
> I’ve gotten tickets for my family for the match Friday. We are local to Seattle, all born in US, and all footy fans we were Sounde...

True label: `opinion`

Predicted label: `news`

Confidence: 0.29

Analysis: This is a personal discussion prompt asking for community input, so it fits `opinion`. The model may have focused on the fixture-like title and date.

### 7

Text:

> Mexico has three wins, nine points, and is now the ninth ranked team in the world. Why not dream?
>
> Let me break down the first three games, and the emotion that came with them. It began with two men. ...

True label: `clip`

Predicted label: `news`

Confidence: 0.28

Analysis: The model saw score/ranking language and predicted `news`. This example is also borderline because the text includes both factual stats and emotional framing.

### 8

Text:

> Strawpoll: If FIFA never revert back to 32 teams World Cup, which format do you want to see for future World Cups? 48 teams or 64 teams
>
> https://strawpoll.com/PbZqbXeOlyN Make a choice: 48 teams World...

True label: `analysis`

Predicted label: `news`

Confidence: 0.28

Analysis: This asks about tournament format, which connects to the analysis label, but the post is short and poll-like. It is a difficult boundary case.

### 9

Text:

> is it really gonna be another france v argentina final??
>
> not that i would mind but it’s looking likely since they are on opposite sides of the bracket and arguably the best teams … please give me a r...

True label: `analysis`

Predicted label: `news`

Confidence: 0.29

Analysis: The post reasons about bracket structure, but it is written casually as a prediction. The model did not pick up the analysis signal.

### 10

Text:

> Offside Rule explained so people can understand why Iran wasn’t robbed.
>
> So the rule states the attacker can’t be passed the second to last defender. It has nothing to do with who the defender is it’s...

True label: `analysis`

Predicted label: `news`

Confidence: 0.29

Analysis: This is clearly explanatory and should be `analysis`. The error shows the model failed to learn that rule explanations count as analysis.

### 11

Text:

> The World Cup Legend Ochoa bids farewell at Azteca
>
> This guy appeared on out TVs every 4 years for 24 years and just disappeared inyo oblivion in between. What a legend! And a deserved goodbye at the ...

True label: `opinion`

Predicted label: `news`

Confidence: 0.28

Analysis: The title resembles a news headline, but the body is a subjective appreciation post. The model over-weighted headline style.

### 12

Text:

> Does anyone else feel like the refereeing in this tournament is pretty average?
>
> I dunno, I have watched many games, from many different teams and across the board I have felt like the refereeing just...

True label: `opinion`

Predicted label: `news`

Confidence: 0.28

Analysis: This is explicitly subjective and should be `opinion`. The model did not reliably learn first-person and question-style opinion signals.

### 13

Text:

> Top 10 Highest-Rated Players After the FIFA World Cup Group Stage
>
> Source: Sofascore

True label: `analysis`

Predicted label: `news`

Confidence: 0.28

Analysis: This is a data-ranking post, so it belongs under `analysis`. The model likely treated it as a factual update because it is short and headline-like.

### 14

Text:

> Is there a system in which you can follow just your team and only as far as they go?
>
> Let’s say you’re a fan of the favorites to win, a team who might make it far but unsure of how they’ll go, or a te...

True label: `analysis`

Predicted label: `news`

Confidence: 0.29

Analysis: This is a structural/tournament-format question, but it may be ambiguous because it asks for help rather than making a full argument.

### 15

Text:

> It's happening again..., who do you think will win?

True label: `opinion`

Predicted label: `news`

Confidence: 0.28

Analysis: This is a prediction/opinion prompt. Its short length gave the model little evidence beyond general World Cup context.

## Error Pattern

The main error pattern is majority-class collapse. The model predicted `news` for every test example, including all wrong predictions. This probably happened because the dataset is imbalanced toward `news` and many non-news posts still use headline-like sports language, match names, teams, scores, and tournament terms. The model learned topic and headline cues more strongly than the intended discourse-quality distinctions.
