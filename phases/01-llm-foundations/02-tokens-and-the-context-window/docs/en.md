# Tokens and the Context Window

> Models do not read characters or words directly. They read tokens. Token counts affect how much text fits in a prompt and how much a model call costs.

**Type:** Build
**Languages:** Python 3.10+ (standard library only)
**Prerequisites:** Phase 1 · Lesson 1
**Time:** ~50 minutes

## What you'll learn

- Understand what a token is and build a simple byte-level BPE tokenizer.
- See why real tokenizers split text into chunks before merging tokens.
- Compare token counts for English, code, JSON, numbers, other scripts, and emoji using a real tokenizer.
- Calculate how much conversation history fits inside a model's context window.

## Why token counts matter

You may hear that a model has a 128K context window and assume that is plenty of space. But an agent can fill that space with tool results, previous messages, and instructions.

You may also find that:

- A report with 4,000 characters uses about 1,000 tokens.
- JSON uses more tokens than you expected.
- The same question written in Hindi can use several times as many tokens as it does in English.

In Phase 0, Lesson 3, you saw how a local model can silently drop part of a prompt when it exceeds the context limit. To avoid that, you need to understand tokens and know how to count them.

In this lesson, you will build a small tokenizer to understand how tokenization works. Then you will compare it with a real model tokenizer.

## Understand tokens

### A token is a learned piece of bytes

A tokenizer has a fixed vocabulary, often containing tens of thousands or hundreds of thousands of entries. Each entry represents a sequence of bytes. It might be:

- A common word, such as `" agent"`.
- Part of a less common word, such as `"un"`.
- Punctuation.
- A single byte.

The tokenizer breaks your text into pieces from that vocabulary. The model receives a list of integer token IDs, not the original characters.

### How byte-pair encoding works

Byte-pair encoding (BPE) is a common way to build a tokenizer vocabulary. It starts with small pieces and repeatedly joins the pairs that appear together most often.

| Step | What happens |
|------|--------------|
| Start | Each byte, from 0 to 255, is its own token. This means any text can be represented. |
| Count | Find the most common pair of neighboring tokens in the training text. |
| Merge | Create a new token from that pair and replace the pair wherever it appears. |
| Repeat | Keep merging until the vocabulary reaches the target size. |
| Encode new text | Apply the learned merges in the order they were created. |

The result is simple:

- Common sequences become larger tokens.
- Rare sequences remain split into smaller pieces.
- Text from scripts that were less common in the training data may use more byte-level pieces. Many scripts use two to four UTF-8 bytes per character, which can increase token counts.

### Why tokenizers split text before merging

Plain BPE has a problem: it can merge across word boundaries. With repetitive training data, it might even learn an entire sentence as one token. The first version of this lesson's tokenizer did exactly that.

Real tokenizers usually split text into smaller chunks first, using a regular expression. The chunks may include:

- Words, often including the space before the word.
- Runs of punctuation.
- Groups of digits, often up to three at a time.

BPE merges happen only inside each chunk. This keeps the vocabulary more useful.

### The context window is shared

The context window is not reserved only for your prompt. Several things use it on every model call:

| What uses tokens | Notes |
|------------------|-------|
| System prompt | Included with every call |
| Tool definitions | Included when tools are available |
| Conversation history | Usually grows with each agent step |
| Model output | Must fit in the space left after the input |

![Characters per token for six kinds of text with the llama3.2 tokenizer, how our BPE splits a seen phrase and an unseen word, and one context window shared by system prompt, tool definitions, growing history and reserved output](assets/context-window.svg)

## Build it

Run the example from the lesson's `code` folder:

```bash
cd code
python3 main.py
```

Example output:

```text
trained 118 merges on 837 characters
first merges: [' t', ' a', 'he', ' the', 'oo', ' m', 'on', 'es', ' i', ' r']
later merges: [' grow', ' grows', ' of', ' A', 'or', ' arg', ' argu', ' argume', ' argument', ' arguments']
'the agent calls a tool' -> ['t', 'he', ' agent', ' call', 's', ' a', ' tool']
'unbelievable' -> ['un', 'b', 'e', 'l', 'i', 'e', 'v', 'a', 'b', 'l', 'e']
```

The tokenizer learned common pieces such as `" the"`, `" agent"`, and `" tool"`. It also learned `" argument"` and then extended it to `" arguments"` through another merge.

The word `unbelievable` was not in the training text, so it breaks into many small pieces. That is the main idea: familiar text often uses fewer tokens, while unfamiliar text may use more.

### 1. Train the tokenizer

`chunks()` uses a regular expression to split the training text. It counts each distinct chunk and stores its bytes with the number of times it appears.

Each training round then:

1. Counts neighboring token pairs across all chunks, taking their frequency into account.
2. Merges the most common pair into a new token ID.
3. Stops early when the most common pair appears only once.

### 2. Encode and decode text

`encode` splits new text into chunks and applies the learned merges in order. `decode` converts token IDs back into bytes and joins them.

The round-trip tests cover normal text, Hindi, emoji, accented characters, tabs, and the empty string. Byte-level BPE can represent all of them because every possible byte is included in the starting vocabulary.

### 3. Compare text with a real tokenizer

Now compare the small tokenizer with the tokenizer used by a real model:

```bash
python3 main.py --live
```

The live mode asks Ollama to count tokens using the `llama3.2` tokenizer. It uses raw mode, so the chat template is skipped. The raw count includes one beginning-of-text token, which the script measures and subtracts.

Example results:

```text
kind           chars bytes  our BPE chars/tok  llama3.2  chars/tok
English prose     68    68       24      2.83        13      5.23
Python code       48    48       37      1.30        18      2.67
JSON              68    68       61      1.11        23      2.96
Numbers           36    36       36      1.00        21      1.71
Hindi             61   157      157      0.39        34      1.79
Emoji              5    19       19      0.26        14      0.36
```

Here is what these results show:

1. **English prose uses fewer tokens per character.** This example averages about 5.23 characters per token. The common estimate of four characters per token is only a rough guide. Phase 0, Lesson 3 measured about 5.26 on a longer sample.
2. **Code and JSON use more tokens per character.** Braces, quotes, punctuation, and indentation all count. Agent tool calls and tool results often contain JSON, so they can use a large part of the context.
3. **Numbers can be expensive.** A value such as `1,234,567` may be split into several tokens. This is one reason models can struggle with arithmetic, which you will explore in Lesson 10.
4. **Hindi uses more tokens per character in this example.** It costs about three times as many tokens per character as English. Other languages and tokenizers will vary, but language choice can affect context use and cost.
5. **Five emoji use 14 tokens** with this tokenizer.

The small tokenizer uses 118 learned merges and a vocabulary of about 150 entries. It was trained on only 837 characters of English. The `llama3.2` tokenizer has a vocabulary of roughly 128,000 entries, so it handles common patterns much better. Both can fall back to bytes for text they have not learned.

### 4. Calculate a context budget

Now use token counts to decide how much conversation history can fit:

```text
window budget, 8,192 tokens: {'fixed': 2524, 'history_total': 10000, 'kept_messages': 14, 'dropped_messages': 11, 'free': 68}
```

`budget()` works in two steps:

1. It subtracts the fixed costs: the system prompt, tool definitions, and the output space you want to reserve.
2. It adds the newest history messages first, stopping when the next message will not fit.

In this example, the fixed costs are 600 tokens for the system prompt, 900 for tool definitions, and 1,024 for the reserved output. That leaves room for only 14 of the 25 history messages. Phase 4 looks at ways to handle the other 11.

### Run the tests

```bash
python3 -m unittest -v test_main
```

The eight tests check text round-trips, compression on trained text, the merge operation, merges staying inside chunks, byte fallback for unseen scripts, the minimum vocabulary, and context budgeting.

## Use real tokenizers in your projects

You normally will not train your own tokenizer for production. Use the tokenizer that matches your model:

| Tool | What it does |
|------|--------------|
| `tiktoken` | Fast BPE tokenizers used by OpenAI models |
| Hugging Face `tokenizers` / `AutoTokenizer` | Loads the exact tokenizer for open models such as Llama, Qwen, and Mistral |
| Anthropic `count_tokens` endpoint | Counts Claude input tokens, including tools and images |
| Ollama raw mode / `prompt_eval_count` | Gets token counts from local models |

Use the model's own tokenizer whenever possible. Estimates are useful for rough planning, but do not rely on them for a hard context limit.

## Take it further

`outputs/skill-token-budget-check.md` contains instructions for a coding agent to inspect how an agent uses its context window. It estimates the tokens used by the system prompt, tools, history, tool results, and reserved output. It uses the model's real tokenizer and flags content that costs more tokens than expected.

## Exercises

1. **Easy.** Add a sample in your own language and measure it with `--live`. How does its token cost compare with English?
2. **Medium.** Train the tokenizer without pre-tokenization. Run the old algorithm against the raw byte list and print the ten longest learned tokens. What went wrong?
3. **Medium.** Compare one tool result as pretty-printed JSON, minified JSON, and a plain-text table. Which version uses the fewest tokens with a real tokenizer?
4. **Hard.** Train a tokenizer with a vocabulary of 1,000 entries using a larger English text, such as a public-domain book. Plot characters per token against vocabulary size.

## Key terms

| Term | In simple words |
|------|-----------------|
| Token | A vocabulary entry representing a sequence of bytes, often a word or part of a word |
| BPE | Byte-pair encoding: building a vocabulary by repeatedly merging the most common neighboring pair |
| Pre-tokenization | Splitting text into chunks before BPE so merges do not cross chunk boundaries |
| Context window | The maximum number of input and output tokens allowed for one model call |
| BOS token | A special beginning-of-text token. It is counted even though you do not see it in the text. |

## Further reading

- [Sennrich et al.: Neural Machine Translation of Rare Words with Subword Units (2016)](https://arxiv.org/abs/1508.07909)
- [Andrej Karpathy: Let's build the GPT Tokenizer and minbpe](https://github.com/karpathy/minbpe)
- [OpenAI tiktoken](https://github.com/openai/tiktoken)
- [Petrov et al.: Language Model Tokenizers Introduce Unfairness Between Languages (2023)](https://arxiv.org/abs/2305.15425)