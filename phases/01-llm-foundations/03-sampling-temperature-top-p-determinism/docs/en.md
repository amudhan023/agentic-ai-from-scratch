# Sampling: Temperature, Top-p, and Repeatability

> A model assigns probabilities to possible next tokens. Sampling settings control how it chooses one. Temperature 0 makes the choice greedy, but it does not guarantee that every run is identical.

**Type:** Build
**Languages:** Python 3.10+ (standard library only)
**Prerequisites:** Phase 1 · Lessons 1 and 2
**Time:** ~40 minutes

## What you'll learn

- Implement softmax, temperature, top-k, top-p, and seeded sampling.
- Choose sampling settings for tool calls, extraction, normal answers, and brainstorming.
- Compare how repeatable a real model is at different temperatures and with a seed.
- Understand why identical requests can still produce slightly different results at temperature 0.

## Why the same prompt can give different answers

Your agent passes an eval on Monday, then fails the same eval on Tuesday. You did not change the code. Or the score moves from 7/10 to 5/10 and then to 8/10.

That variation can come from a few places:

1. The model had several plausible next tokens, and sampling picked a different one.
2. The sampling settings allow more variety than the task needs.
3. The model-serving system made tiny numerical changes, even at temperature 0.

Before you can debug this, you need to know what each sampling setting changes.

## Understand the sampling process

### From model scores to the next token

For each position, the model produces a score for every token in its vocabulary. These scores are called *logits*. Sampling settings turn the logits into probabilities and then choose the next token.

| Step | Operation | What it changes |
|------|-----------|-----------------|
| Temperature `T` | Divide each logit by `T` | Below 1 makes the top choices more likely; above 1 spreads probability across more choices |
| Softmax | `exp(score) / sum(exp(scores))` | Converts scores into probabilities that add up to 1 |
| Top-k | Keep only the `k` most likely tokens | Removes all but a fixed number of candidates |
| Top-p | Keep the smallest group of tokens whose total probability reaches `p` | Removes the low-probability tail, with the number of candidates changing based on the distribution |
| Sample | Choose one token according to the probabilities | A seed can make the random choices repeatable |

Temperature 0 is the greedy-decoding case: always choose the token with the highest probability.

### Choose settings based on the task

A useful starting point is: use less randomness when there is one correct result, and more randomness when you want different ideas.

| Task | Starting settings | Why |
|------|-------------------|-----|
| Tool calls, JSON, extraction, classification | Temperature 0 or low | Randomness can make structured output less reliable |
| Final answers in prose | 0.2–0.7 | Allows some variety while keeping the answer focused |
| Brainstorming and idea generation | 0.8–1.2, often with top-p | You want a wider range of possible answers |
| Evals | Use production settings and run several trials | You want to measure the behavior users will actually see |

These are starting points, not universal rules. Test the settings with your own model and task.

## Build it

Run the example from the lesson's `code` folder:

```bash
cd code
python3 main.py
```

Example output:

```text
next token after "The capital of Australia is"

temperature 0          entropy 0.00 bits  Canberra:1.00
temperature 0.5        entropy 0.22 bits  Canberra:0.97  Sydney:0.03
temperature 1.0        entropy 1.13 bits  Canberra:0.78  Sydney:0.13  Melbourne:0.04  a:0.02  the:0.01  located:0.01
temperature 1.5        entropy 1.83 bits  Canberra:0.60  Sydney:0.18  Melbourne:0.09  a:0.05  the:0.04  located:0.02  not:0.01
T=1, top_k 3           entropy 0.83 bits  Canberra:0.82  Sydney:0.14  Melbourne:0.05
T=1, top_p 0.9         entropy 0.59 bits  Canberra:0.86  Sydney:0.14
T=1.5, top_p 0.9       entropy 1.43 bits  Canberra:0.65  Sydney:0.20  Melbourne:0.09  a:0.06

1,000 samples each:
  T=1.0              didn't start with Canberra: 215   {' Canberra': 785, ' Sydney': 120, ' Melbourne': 48, ' a': 27}
  T=1.0, top_p 0.9   didn't start with Canberra: 146   {' Canberra': 854, ' Sydney': 146}
  T=1.5              didn't start with Canberra: 369   {' Canberra': 631, ' Sydney': 149, ' Melbourne': 81, ' a': 53}

same seed, same sequence: True
```

![The sampling pipeline (logits, divide by temperature, softmax, top-k or top-p, sample) and the probability of each candidate token at temperature 0, 0.5, 1.0, 1.5 and with top_p 0.9, plus how many of 1,000 samples did not start with Canberra](assets/sampling.svg)

The example uses made-up scores, but the pattern is common: one likely answer and several less likely alternatives.

- At temperature 1.0, about one sample in five does not start with `Canberra`.
- At temperature 1.5, more than one in three does not.
- Top-p 0.9 removes some low-probability choices. In this example, it keeps `Canberra` and `Sydney`, but removes `Melbourne`.

Top-p can reduce the number of possible choices. It does not guarantee that the model picks the correct answer.

### 1. Apply temperature and softmax

The `softmax` function divides each score by the temperature, then converts the adjusted scores into probabilities.

Before calling `exp`, the implementation subtracts the maximum score. This avoids overflow when scores are very large. The test `test_large_scores_do_not_overflow` checks this behavior.

At temperature 0 or below, the implementation puts all probability on the highest-scoring token. `entropy` measures how spread out the distribution is, in bits. An entropy of zero means there is only one possible choice.

### 2. Apply top-k and top-p

Both methods sort tokens by probability, keep some of them, and then adjust the remaining probabilities so they add up to 1.

- **Top-k** keeps a fixed number of tokens.
- **Top-p** keeps adding tokens until their combined probability reaches `p`.

When the model strongly prefers one token, the top-p group can be very small. For example, at temperature 1, `top_p(0.5)` keeps only `Canberra` in this example.

### 3. Sample with a seed

`sample` walks through the cumulative probabilities and uses a random number to select a token.

If you use a seeded `random.Random`, the same seed produces the same sequence of choices. Provider APIs often expose a `seed` option for the same purpose.

### 4. Try a real model several times

Run:

```bash
python3 main.py --live
```

The example sends the same prompt to `llama3.2` ten times for each setting: `Write a one-line tagline for a coffee shop run by robots.`

```text
temperature 0              distinct  1/10   most common x10: '"Brewed with precision, served with efficiency."'
temperature 0.8            distinct  9/10   most common x2: '"Brewed with precision, powered by innovation."'
temperature 0.8, seed 42   distinct  1/10   most common x10: '"Fueling innovation, one precision-crafted cup at a time."'
temperature 1.5, top_p 0.5 distinct  7/10   most common x2: '"Brewed to perfection, calculated to delight."'

first-token probability at temperature 0, 10 identical requests: min 88.8210%  max 89.0976%  distinct values 2
```

Here is what happened:

1. **Temperature 0 returned the same text in all ten runs.** At temperature 0.8, nine of the ten outputs were different.
2. **A seed made temperature 0.8 repeatable.** All ten seeded runs returned the same tagline. It was different from the temperature-0 answer. This is useful when you want variety but still need repeatable evals.
3. **Top-p narrowed the choices at temperature 1.5.** The example produced seven different taglines in ten runs.
4. **Temperature 0 did not produce identical probabilities.** The first token's probability changed slightly across identical requests.

### 5. Why can temperature 0 still vary?

One possible cause is the model server's prompt cache. The example alternates the same request with an unrelated prompt to compare a fresh calculation with a cached one:

```text
['after other prompt: 89.0976%', 'repeat: 88.8210%', 'after other prompt: 89.0976%', 'repeat: 88.8210%', ...]
```

The two values line up with the two request paths:

- A prompt calculated from scratch gives 89.0976%.
- A repeated prompt that uses the cached prompt gives 88.8210%.

Both results are valid. Floating-point calculations can produce tiny differences when values are added in a different order. Floating-point addition is not perfectly associative. Hosted services can have similar effects when requests are batched with other users' requests.

In this example, the top token was far ahead, so the selected token did not change. If two tokens have almost the same probability, a small numerical difference may change which one wins. That can change every token that follows.

This is why an agent that uses temperature 0 still needs repeated eval runs. Greedy decoding reduces randomness, but it does not promise bit-for-bit identical output in every serving environment.

### Run the tests

```bash
python3 -m unittest -v test_main
```

The nine tests check that softmax probabilities add up and stay in order, temperature 0 is greedy, entropy increases with temperature, large scores do not overflow, top-k and top-p work, seeds are repeatable, sampled frequencies follow the probabilities, and rounding works at the end of the distribution.

## Use sampling settings with real providers

Provider APIs expose similar controls, but the available options differ:

| API | Sampling options |
|-----|-------------------|
| OpenAI | `temperature`, `top_p`, `seed` (best effort), and `logprobs`. Some reasoning models fix or ignore certain options. |
| Anthropic | `temperature`, `top_p`, and `top_k`. Its guidance recommends changing temperature or top-p rather than both together. |
| Ollama | `temperature`, `top_p`, `top_k`, `min_p`, `seed`, and `repeat_penalty` in `options`; several are also available through `/v1`. |
| vLLM / llama.cpp | Similar options, with deterministic or batch-invariant modes available in some builds. |

## Take it further

`outputs/skill-sampling-settings.md` contains instructions for a coding agent to review sampling settings for different call types, such as tool calls, extraction, normal answers, and brainstorming. It also recommends where to use seeds and how to evaluate run-to-run variation.

## Exercises

1. **Easy.** Add `min_p` sampling. Remove tokens whose probability is below `min_p` multiplied by the probability of the top token. Compare it with top-p using `LOGITS`.
2. **Medium.** Use real `top_logprobs` values from a live request as your logits. Reshape the probabilities with different temperatures and compare the results.
3. **Medium.** Run the live trials from Phase 3, Lesson 3 at temperature 0 instead of 0.8. Do the scores become more stable? Do they improve?
4. **Hard.** Find a prompt where the two most likely first tokens from `llama3.2` are within five percentage points of each other. Run it 20 times at temperature 0, alternating cached and uncached requests. Does the selected token ever change?

## Key terms

| Term | In simple words |
|------|-----------------|
| Logit | The model's raw score for a possible next token, before converting it to a probability |
| Temperature | A setting that changes how concentrated or spread out the token probabilities are |
| Top-p | Nucleus sampling: choose only from the smallest group of tokens whose combined probability reaches `p` |
| Greedy decoding | Always choose the token with the highest probability; the temperature-0 case |
| Seed | A starting value for random sampling that can make the sequence repeatable |
| Entropy | A measure, in bits, of how spread out the probability distribution is |

## Further reading

- [Holtzman et al.: The Curious Case of Neural Text Degeneration (2019)](https://arxiv.org/abs/1904.09751)
- [Thinking Machines Lab: Defeating Nondeterminism in LLM Inference (2025)](https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/)
- [OpenAI API reference: `seed`, `temperature`, and `top_p`](https://platform.openai.com/docs/api-reference/chat/create)
- [Ollama: Modelfile parameters](https://github.com/ollama/ollama/blob/main/docs/modelfile.md#valid-parameters-and-values)