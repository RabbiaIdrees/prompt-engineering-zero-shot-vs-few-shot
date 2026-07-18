# Disagreement Analysis: Where Zero-Shot and Few-Shot Answers Diverged

This document lists every message where a tool's zero-shot and few-shot answers disagreed, showing which condition got it right. These are the rows that actually explain the accuracy differences in the summary table — everywhere else, both conditions agreed (right or wrong together).

---

## Claude — 5 disagreements, all wins for Zero-Shot

| # | Message | Correct Label | Zero-Shot | Few-Shot |
|---|---|---|---|---|
| 82 | "Can someone explain why my order keeps getting cancelled automatically?" | Complaint | Complaint ✅ | Question ❌ |
| 83 | "Is it normal for refunds to take this long, or is something wrong?" | Complaint | Complaint ✅ | Question ❌ |
| 91 | "Your website says in stock but checkout says otherwise, what's going on?" | Complaint | Complaint ✅ | Question ❌ |
| 93 | "Appreciate the discount code, though it didn't apply at checkout, any idea why?" | Complaint | Complaint ✅ | Question ❌ |
| 98 | "Why does your loyalty program keep resetting my points?" | Complaint | Complaint ✅ | Question ❌ |

**Pattern:** every one of these messages is a complaint dressed up as a rhetorical question. Claude's zero-shot response correctly identified the underlying frustration in all five. After seeing the few-shot example `"How do I reset my account password?" → Question`, Claude appears to have leaned on surface grammar (question mark + "why/how" phrasing) rather than intent, misclassifying all five as `Question`.

---

## ChatGPT — 1 disagreement, a win for Zero-Shot

| # | Message | Correct Label | Zero-Shot | Few-Shot |
|---|---|---|---|---|
| 95 | "At least the box wasn't damaged this time, small wins I guess." | Complaint | Complaint ✅ | Praise ❌ |

**Pattern:** sarcastic, backhanded complaint. Zero-shot caught the sarcasm. Few-shot, primed by the Praise example (`"Thank you so much, your team resolved my issue quickly!"`), appears to have keyed on the positive-sounding words ("at least," "wasn't damaged") and missed the sarcastic undertone.

---

## Gemini — 4 disagreements, all wins for Few-Shot

| # | Message | Correct Label | Zero-Shot | Few-Shot |
|---|---|---|---|---|
| 88 | "Can you tell me why the item I received looks nothing like the photos?" | Complaint | Question ❌ | Complaint ✅ |
| 89 | "Just curious, will the quality control team ever look into this?" | Complaint | Question ❌ | Complaint ✅ |
| 94 | "Not sure if this is a bug or a feature, but my cart keeps emptying itself." | Complaint | Question ❌ | Complaint ✅ |
| 95 | "At least the box wasn't damaged this time, small wins I guess." | Complaint | Praise ❌ | Complaint ✅ |

**Pattern:** the exact same disguised-complaint style that tripped up Claude and ChatGPT *in few-shot* was where Gemini struggled *in zero-shot*. Here, the few-shot examples provided scaffolding Gemini's zero-shot reasoning didn't already have, and it correctly generalized to catch the underlying complaint sentiment in all four cases.

---

## Interpretation
All 10 disagreements across all three tools cluster around the same message type: **complaints that are grammatically phrased as questions, or complaints wrapped in sarcasm/backhanded language.** This is a genuinely hard sub-category for sentiment classification, since it requires reading intent rather than surface structure.

- For **Gemini**, which had the weakest zero-shot instinct on this pattern, few-shot examples helped it generalize correctly.
- For **Claude and ChatGPT**, which already handled this pattern well zero-shot, the few-shot examples — none of which included a disguised-complaint case — nudged both models toward simpler, more literal pattern matching, and both got worse on exactly this sub-category as a result.

This is consistent with a broader idea in prompt engineering: few-shot examples don't just teach the *category*, they teach a *style of reasoning*. If your examples are all "easy" cases, a model that already handles hard cases well zero-shot may narrow its reasoning to match your simpler examples.
