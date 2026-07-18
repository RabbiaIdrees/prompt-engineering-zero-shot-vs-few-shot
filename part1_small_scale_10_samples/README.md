# Part 1: Small Scale Test (10 Samples)

## Method
10 customer support messages were manually written and labeled with a ground-truth answer key. Each tool (ChatGPT, Claude, Gemini) was tested in two separate, fresh chats per tool — one for the zero-shot prompt, one for the few-shot prompt — so no chat carried context between the two conditions.

## Dataset & Answer Key

| # | Message | Correct Label |
|---|---|---|
| 1 | "My order arrived two weeks late and the box was crushed." | Complaint |
| 2 | "Does this jacket come in size XL?" | Question |
| 3 | "Just wanted to say your support team fixed my issue in 5 minutes — amazing!" | Praise |
| 4 | "I've been charged twice for the same order, please refund me." | Complaint |
| 5 | "How long does standard shipping usually take?" | Question |
| 6 | "The quality of this product exceeded my expectations, will buy again." | Praise |
| 7 | "Can I change my delivery address after placing the order?" | Question |
| 8 | "This is the third time my package has been delayed, very frustrating." | Complaint |
| 9 | "Your customer service rep Sarah was incredibly helpful and patient." | Praise |
| 10 | "I love the product but I'm annoyed the delivery took so long." | Complaint |

## Prompts
- [`prompts/zero_shot_prompt.txt`](./prompts/zero_shot_prompt.txt)
- [`prompts/few_shot_prompt.txt`](./prompts/few_shot_prompt.txt)

## Results

| Tool | Zero-Shot Accuracy | Few-Shot Accuracy |
|---|---|---|
| ChatGPT | 10/10 (100%) | 10/10 (100%) |
| Claude | 10/10 (100%) | 10/10 (100%) |
| Gemini | 10/10 (100%) | 10/10 (100%) |

## Observation
Every tool classified every message correctly, in both conditions. This is a reasonable outcome — a 3-category classification task with clearly worded, unambiguous messages is well within these models' native zero-shot capability, so there's no headroom for few-shot examples to demonstrate an improvement.

**Limitation:** a flat 10/10 result on both sides doesn't tell us anything about whether few-shot prompting genuinely helps, hurts, or is neutral — it just means this specific test was too easy to distinguish the two approaches. This motivated Part 2.
