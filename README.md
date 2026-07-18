# Zero-Shot vs Few-Shot Prompting: Customer Support Message Classification

**Task:** Classify customer support messages into `Complaint`, `Question`, or `Praise` using zero-shot prompting (instruction only) vs few-shot prompting (instruction + 3 labeled examples). Tested across ChatGPT, Claude, and Gemini.

This repo documents the experiment in two stages: a small 10-message pilot, and a scaled-up 100-message test that actually revealed a meaningful difference between the two prompting styles.

---

## Why two stages?

The first run used only 10 messages, all fairly clear-cut. Every tool scored 10/10 on both zero-shot and few-shot — a flat result that didn't actually show whether few-shot prompting helps, hurts, or does nothing. That's not a fair test on its own: 10 easy examples don't have enough room to expose a difference.

So the experiment was scaled to **100 messages**, deliberately including ~25 ambiguous/tricky cases (sarcasm, backhanded praise, complaints phrased as questions) designed to actually stress-test the two prompting approaches. That's where the real differences showed up.

---

## Part 1 — Small Scale (10 samples)
📁 [`part1_small_scale_10_samples/`](./part1_small_scale_10_samples/)

| Tool | Zero-Shot | Few-Shot |
|---|---|---|
| ChatGPT | 10/10 | 10/10 |
| Claude | 10/10 | 10/10 |
| Gemini | 10/10 | 10/10 |

**Result:** No difference — every tool got every message right both times. **Conclusion:** the sample size and message difficulty were too low to draw any real conclusion about few-shot's effect.

---

## Part 2 — Large Scale (100 samples)
📁 [`part2_large_scale_100_samples/`](./part2_large_scale_100_samples/)

| Tool | Zero-Shot | Few-Shot | Change |
|---|---|---|---|
| ChatGPT | 92% | 91% | ↓ 1 pt |
| Claude | 99% | 94% | ↓ 5 pts |
| Gemini | 90% | 94% | ↑ 4 pts |

**Result:** A real, measurable difference appeared — and it wasn't the direction most people expect. Few-shot examples *hurt* accuracy for ChatGPT and Claude, and only helped Gemini.

---

## Key Takeaway

> Contrary to the common assumption that few-shot prompting always improves accuracy, results were mixed: ChatGPT and Claude performed slightly *worse* with few-shot examples, while Gemini improved. Row-by-row analysis showed the pattern is not random — Claude and ChatGPT's zero-shot judgment correctly caught disguised complaints (sarcasm, complaints phrased as rhetorical questions), but after seeing few-shot examples, both models leaned toward more literal surface-level pattern matching and mislabeled several of those same messages. Gemini's zero-shot baseline was weaker on exactly these ambiguous cases, so the same examples helped it generalize better. This suggests few-shot prompting's value depends on how strong a model's zero-shot instincts already are on a given task — it can expand weaker judgment, but sometimes narrows a stronger one.

Full row-level evidence for this claim is in [`analysis/disagreement_analysis.md`](./part2_large_scale_100_samples/analysis/disagreement_analysis.md).

---

## Repo Structure

```
├── part1_small_scale_10_samples/
│   ├── README.md                   → pilot test writeup
│   └── prompts/                    → zero-shot & few-shot prompts used
│
└── part2_large_scale_100_samples/
    ├── README.md                   → full methodology & results
    ├── prompts/                    → zero-shot & few-shot prompts (100 messages)
    ├── data/                       → dataset with correct labels (CSV)
    ├── results/                    → scored spreadsheet (all 3 tools × 2 conditions)
    └── analysis/                   → row-by-row disagreement breakdown & reasoning
```

## Tools Tested
- ChatGPT (OpenAI)
- Claude (Anthropic)
- Gemini (Google)
