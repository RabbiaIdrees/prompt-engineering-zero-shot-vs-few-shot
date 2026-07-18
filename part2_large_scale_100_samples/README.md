# Part 2: Large Scale Test (100 Samples)

## Why scale up?
Part 1's 10-message test was too easy — every tool hit 10/10 on both zero-shot and few-shot, leaving no evidence either way about few-shot's actual effect. This stage uses 100 messages, including a deliberate mix of ambiguous and tricky cases, to create real headroom for a difference to show up.

## Dataset composition (100 messages)

| Category | Count | Notes |
|---|---|---|
| Clear Complaint | 25 | Straightforward negative feedback |
| Clear Question | 25 | Straightforward informational requests |
| Clear Praise | 25 | Straightforward positive feedback |
| Tricky / Ambiguous | 25 | Sarcasm, backhanded praise, complaints phrased as questions, mixed sentiment |

Full dataset with ground-truth labels: [`data/dataset_100_messages.csv`](./data/dataset_100_messages.csv)

## Method
1. Wrote and labeled all 100 messages with a ground-truth answer key.
2. For each tool (ChatGPT, Claude, Gemini), opened a **fresh chat** and pasted the [zero-shot prompt](./prompts/zero_shot_prompt.txt) containing all 100 messages at once.
3. Opened a **new, separate fresh chat** and pasted the [few-shot prompt](./prompts/few_shot_prompt.txt) (same instruction + 3 labeled examples + same 100 messages).
4. Used separate chats per condition so no chat's context/history could leak between zero-shot and few-shot runs — keeping the comparison fair.
5. Logged every answer into a spreadsheet against the ground-truth labels, with formulas auto-scoring each row as correct/incorrect.

## Results

| Tool | Zero-Shot Accuracy | Few-Shot Accuracy | Change |
|---|---|---|---|
| ChatGPT | 92% | 91% | ↓ 1 pt |
| Claude | 99% | 94% | ↓ 5 pts |
| Gemini | 90% | 94% | ↑ 4 pts |

Full scored data: [`results/full_scored_results.xlsx`](./results/full_scored_results.xlsx)

## Reasoning — why the results went this way
See [`analysis/disagreement_analysis.md`](./analysis/disagreement_analysis.md) for the full row-by-row evidence. Summary:

- **Claude (-5 pts):** 5 messages flipped from correct (zero-shot) to incorrect (few-shot) — all were complaints phrased as rhetorical questions (e.g. *"Why does your loyalty program keep resetting my points?"*). Zero-shot correctly read the underlying frustration; few-shot, primed by an example pairing a literal question with the "Question" label, appears to have shifted Claude toward classifying by sentence structure ("has a question mark") rather than intent.
- **ChatGPT (-1 pt):** one message flipped — a sarcastic, backhanded complaint (*"At least the box wasn't damaged this time, small wins I guess."*) was correctly read as a Complaint zero-shot, but mislabeled Praise after few-shot, likely because the few-shot Praise example primed the model toward the positive-sounding surface words.
- **Gemini (+4 pts):** 4 messages flipped from incorrect (zero-shot) to correct (few-shot) — Gemini's zero-shot baseline struggled with exactly the same disguised-complaint pattern that tripped up the other two models in few-shot. Here, the examples gave Gemini a needed anchor it didn't already have, improving its judgment rather than narrowing it.

## Key Insight
Few-shot prompting's effect depends on how strong a model's zero-shot instincts already are for the task. For models with weaker zero-shot judgment (Gemini here), examples provide useful scaffolding and improve accuracy. For models with already-strong zero-shot judgment (Claude, ChatGPT here), a small set of examples can anchor the model toward the literal pattern in those examples, occasionally overriding better contextual judgment it already had — particularly on sarcasm and disguised-intent messages.
