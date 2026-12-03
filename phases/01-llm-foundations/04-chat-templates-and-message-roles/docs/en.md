# Chat Templates and Message Roles

> A chat template turns a list of messages into the sequence of tokens the model will continue.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 1 · Lessons 1–3
**Time:** ~40 minutes

## Learning Objectives

- Explain how a chat template turns `system`, `user`, `assistant` and `tool` messages into a single token sequence.
- Render llama3.2's template by hand and compare its prompt length and generated reply with Ollama's.
- Find where tools and tool results go in a template, and what that means for agents.
- Use prefill: start the assistant's reply yourself to steer the format.

## The Problem

A weather agent gets a forecast for one city, then answers before looking up the second. The tool still works. Its definition is still in the request. So why did llama3.2 stop calling it?

The server takes the roles, messages and tools in your JSON and lays them out using the model's chat template. The model reads that rendered prompt as tokens. In the Ollama template studied here, the tool definitions appear only when the final message is a user message. After a tool returns a result, the prompt looks different. You can see the difference yourself by rendering the two conversations side by side, as Phase 3 · Lesson 11 did.

## The Concept

### Roles

Read the header before the text. Did the user ask for a lookup, did the assistant request one, or did your program supply the result? Each template has markers for these roles.

| Role | Who writes it | Llama 3 header | ChatML |
|------|---------------|----------------|--------|
| system | You: standing instructions | `system` | `<\|im_start\|>system` |
| user | The user (or your code) | `user` | `<\|im_start\|>user` |
| assistant | The model (or history of it) | `assistant` | `<\|im_start\|>assistant` |
| tool | Your code: a tool's result | **`ipython`** | `tool` (model-specific) |

### llama3.2's template, in plain words

Here are its rules, and what each one means for your agent:

| Rule | Consequence |
|------|-------------|
| A fixed system header with "Cutting Knowledge Date: December 2023", then all system messages joined | Several system messages become one; they are never "turns" |
| With tools: two sentences added to the system message | The model is told it can call tools |
| Tool definitions are inserted **only into the final user message**, after a fixed instruction | After a tool result, the model sees no tools (Phase 3 · Lessons 4, 11) |
| Tool calls are rendered as `{"name": ..., "parameters": ...}` text | The model learned tool calling as writing JSON; the server parses it back |
| Tool results use the `ipython` role | Named after the role Llama 3 was trained with |
| The prompt ends with an open `assistant` header | That's the "generation prompt": the model continues from there |

### Prefill

When the prompt ends immediately after an assistant header, the model supplies the whole reply. You can also supply its first few characters. This is called *prefill*. For example, appending `{"city": "` gives the model a partially written field to continue. You still need to parse and check the completed reply.

## Build It

```bash
cd code
python3 main.py
```

```text
---- llama 3 ----
<|start_header_id|>system<|end_header_id|>

Cutting Knowledge Date: December 2023

You are terse. Answer in at most five words.<|eot_id|><|start_header_id|>user<|end_header_id|>

What is the capital of Australia?<|eot_id|><|start_header_id|>assistant<|end_header_id|>

Canberra.<|eot_id|><|start_header_id|>user<|end_header_id|>

And of New Zealand?<|eot_id|><|start_header_id|>assistant<|end_header_id|>
```

That is what the model really reads. The same conversation in ChatML uses `<|im_start|>role` and `<|im_end|>` instead. It is the same idea with different markers. A model only works properly with the markers it was trained on.

### Step 1: `render_llama3`

It follows Ollama's template for llama3.2 line by line. You can see the template yourself with `ollama show llama3.2 --template`. The renderer builds:

1. the system header
2. the joined system messages
3. the tool preamble
4. each turn

The last user (or tool) turn ends with an open assistant header. Earlier assistant turns are closed with `<|eot_id|>`. A final assistant message, if you send one, stays open.

### Step 2: Tool calls and tool results

Two rules to remember:

- An assistant tool call is rendered as text: `{"name": "lookup", "parameters": {"topic":"K2 height"}}`.
- A tool result is rendered as an `ipython` turn.

Now look at the third rendering `main.py` prints, a conversation after a tool result. The tool list appears nowhere in it. The template only inserts tools when the *last* message is a user message.

### Step 3: Prove it against the real server

Compare the local renderer with the server using the same conversation in both requests.

```bash
python3 main.py --live
```

For each conversation, the live mode does two things:

1. It sends the messages to Ollama's `/api/chat`.
2. It sends *our* rendering to `/api/generate` in raw mode (no template applied).

If our rendering is exact, the token counts and the outputs match:

```text
system + user          tokens chat=  43 ours=  43 MATCH
                       chat: 'Canberra.'
                       ours: 'Canberra.'
multi-turn             tokens chat=  61 ours=  61 MATCH
                       chat: 'Wellington.'
                       ours: 'Wellington.'
user + tools           tokens chat= 153 ours= 159 DIFFERENT
                       chat: '[{"arguments":{"topic":"K2"},"index":0,"name":"lookup"}]'
                       ours: '{"name": "lookup", "parameters": {"topic": "K2 height"}}'
after a tool result    tokens chat=  93 ours=  93 MATCH
                       chat: 'The height of Mount K2, the second-highest mountain in the world, is 8'
                       ours: 'The height of Mount K2, the second-highest mountain in the world, is 8'
```

In three cases the reported counts and generated replies match, including the case after a tool result. That's a useful check on the renderer. A token count alone can't tell you whether every token ID matched.

The tool case is 6 tokens off, and here is what we found:

- The template only says `{{ . }}` for each tool. The actual formatting of a tool definition happens in Ollama's Go code.
- We tried eight plausible serialisations (field orders, with and without descriptions or `required`, compact and spaced). None hit 153 exactly.
- So the template file isn't the whole story. The server can transform your input before it reaches the template.
- Because the prompt differed, the output differed too. The server's version asked for `"K2"`, and ours asked for `"K2 height"`.

Also notice that `/api/chat` parsed the model's JSON text back into a structured tool call.

### Step 4: Prefill

```text
prefilled the reply with '{"city": "' -> model continued: 'Tokyo"}'
```

Read the output together with the prefix you supplied. The generated text starts *inside* the field. Whether you can supply that prefix depends on the endpoint and model:

- On Anthropic models that support prefill, end the messages with a partial `assistant` message.
- With OpenAI-style APIs you usually can't.
- Raw mode on a local server can.

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are eight tests:

- the system header and generation prompt
- merged system messages
- closed history turns
- tools only in the last user message
- no tools after a tool result
- the tool preamble
- Go-style compact JSON
- ChatML

## Use It

With open models, you can print the exact string the model receives:

| Where | How to see the template |
|-------|-------------------------|
| Ollama | `ollama show <model> --template`, or `/api/show` |
| Hugging Face | `tokenizer.apply_chat_template(messages, tools=..., tokenize=False)` |
| vLLM / llama.cpp | The model's `chat_template` (Jinja) from `tokenizer_config.json`, or a `--chat-template` override |
| Hosted APIs (OpenAI, Anthropic) | Not visible; you only see your token counts |

When you switch models, inspect one ordinary conversation and one with a tool result. Check where the assistant starts generating in both.

## Ship It

`outputs/skill-template-inspector.md` is a skill that prints and reads a model's chat template. It checks where system messages, tools, tool calls and tool results end up. It flags surprises that matter to agents, like tools vanishing after the first tool result.

## Exercises

1. **Easy.** Send two system messages to `/api/chat` and to our renderer. Confirm the token counts still match.
2. **Medium.** Implement the `keep_tools_visible` workaround from Phase 3 · Lesson 4 at the template level: render the tool list into a final user message every turn. Verify with `--live` that tools now appear after a tool result.
3. **Medium.** Use prefill to force a classification: end the prompt with `Category: ` and limit output to 3 tokens. Compare accuracy with Phase 3 · Lesson 9's `choose()`.
4. **Hard.** Find the exact tool serialisation Ollama uses (read `api/types.go` in the Ollama source) and make the "user + tools" case match.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Chat template | "Prompt format" | Code that renders messages and tools into the single string the model reads |
| Special tokens | "Control tokens" | Vocabulary entries like `<\|eot_id\|>` that mark turns and roles |
| Generation prompt | "Assistant header" | The open assistant header at the end, so the model continues as the assistant |
| Prefill | "Putting words in its mouth" | Writing the start of the assistant's reply yourself |
| Raw mode | "No template" | Sending a pre-rendered string straight to the model |

## Further Reading

- [Hugging Face, Chat templates](https://huggingface.co/docs/transformers/main/en/chat_templating)
- [Meta, Llama 3.2 prompt format](https://www.llama.com/docs/model-cards-and-prompt-formats/llama3_2/)
- [Ollama, Modelfile `TEMPLATE`](https://github.com/ollama/ollama/blob/main/docs/modelfile.md#template)
- [Anthropic, Prefill Claude's response](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/prefill-claudes-response)
