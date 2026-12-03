# Tool Results That Fit the Context

> Return the rows, counts and units the user needs, and make partial results easy to recognize.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 1 · Lessons 2 and 8; Phase 2 · Lesson 6
**Time:** ~40 minutes

## Learning Objectives

- Shape a search tool's results: select fields, paginate with a total and a cursor, use a compact table, and filter and sort in the tool.
- Measure the real token cost of each shape, and a model's accuracy with it.
- Explain why smaller results are often *more* accurate, not just cheaper.
- Avoid the traps of shaping: dropped units, partial pages read as complete, and lucky passes.

## The Problem

Someone asks for the cheapest kettle that's in stock. Your catalogue has 40 kettles. Returning every field for every kettle takes about 33,000 characters, roughly 9,200 tokens in the measured prompt. A later agent step may send the same result again.

The model still has to check stock and compare prices across those rows. In the recorded run, llama3.2 picked the wrong kettle. Your search function already has the data to filter, sort and count exactly. Let's try six ways of returning it and see which ones let the model report the answer accurately.

## The Concept

### Six shapes of the same result

| Shape | What it returns | Who does the work |
|-------|-----------------|-------------------|
| raw | All matches, all fields, indented JSON | The model, over 9,000 tokens |
| fields | Only `id, name, price, in_stock` | The model, over less text |
| page | Those fields, 10 rows, `total`, `next_cursor` | The model, but it only sees 10 |
| table | The page as `id \| name \| price \| in_stock` lines | The same, in fewer tokens |
| filtered | The tool applies `in_stock`, `max_price`, `sort` first | The tool filters, the model picks |
| top | Only the count and the first row after filtering and sorting | The tool answers; the model reports |

### Four rules

1. **Return a total** with any partial result, so "how many" questions don't count the visible rows.
2. **Push filtering, sorting and counting into the tool.** Code does them exactly. Small models don't (Phase 1 · Lesson 10).
3. **Keep the units.** If you drop `currency`, the model will make one up.
4. **Say what's missing**: "showing 10 of 40; next_cursor 10".

## Build It

```bash
cd code
python3 main.py
```

```text
raw        33,206 chars  ~ 8,301 tokens (estimate)
fields      3,349 chars  ~   837 tokens (estimate)
page          869 chars  ~   217 tokens (estimate)
table         500 chars  ~   125 tokens (estimate)
filtered      505 chars  ~   126 tokens (estimate)
top           167 chars  ~    41 tokens (estimate)
```

### Step 1: A catalogue with realistic bulk

The seeded catalogue gives each run the same 200 products in five categories. Descriptions, specifications and three reviews per product make the raw result large enough to measure. Because the products repeat across runs, each output format is tested against the same correct answers.

### Step 2: `search`

Follow one query through `search`. First select the category and apply `in_stock` and `max_price`. Sort the matches, count them, then take the requested slice with `cursor` and `limit`. Only after that does `fields` select columns. This order lets `total` describe every matching product even when the user sees one page. A non-null `next_cursor` identifies the next slice.

### Step 3: `shaped`

`shaped` builds each of the six shapes from the same `search`. `as_table` writes a header line saying how many rows are shown, then one line per row.

### Step 4: Measure tokens and answers

```bash
python3 main.py --live
```

Each question is asked with the tool call already made, and one shape of the result as the tool message. The settings are temperature 0 and `num_ctx` 16384, so nothing is cut off. Real prompt token counts come from Ollama:

```text
raw       correct 1/4   mean prompt tokens   9183
fields    correct 1/4   mean prompt tokens   1454
page      correct 2/4   mean prompt tokens    447
table     correct 2/4   mean prompt tokens    298
filtered  correct 2/4   mean prompt tokens    281
top       correct 4/4   mean prompt tokens    151
```

In this run, only `top` passed all the answer checks. Its prompt used about one sixtieth as many tokens as the raw version. Check the units independently, though. The scoring missed a currency error in the replies.

### Step 5: Read the answers, not just the scores

1. **Counting needs a total.**
   - "How many mugs?" passed with every shape, because every shape includes `total: 40`.
   - "How many teapots under 1000?" failed with raw, fields and page ("There are 40 teapots that cost under 1000 rupees"). It also failed with the table ("There are 10", the number of visible rows).
   - It passed only when the tool did the filtering and returned the count: 7.
2. **The model misread short, sorted tables.**
   - With the filtered, cheapest-first table, it answered "Everyday kettle 25… P-1025, priced at $584.73". That is row 4. Row 1 was P-1165 at 271.97.
   - For the most expensive pan, it picked row 3.
   - Fewer tokens didn't make it read accurately. Only `top`, with a single row to report, got both right.
3. **Two passes were luck.** "Most expensive pan" passed with the unsorted page and table, because the most expensive pan happened to be among the first 10 rows. Check *why* something passed.
4. **Dropped units get invented.** Our `FIELDS` left out `currency`, and the answers said "$3998" for prices in rupees. Field selection is a design decision. Keep units, dates and anything else needed to read a value correctly.

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are seven tests:

- fields, pages and cursors
- filters and sort
- totals counting matches rather than the page
- shapes shrinking
- the table format
- the `top` shape answering every question
- the dropped `currency` field

## Use It

| Pattern | Where you'll see it |
|---------|---------------------|
| Field selection | GraphQL; `fields=` / `$select` query parameters in REST APIs |
| Cursor pagination | Stripe, Slack, GitHub GraphQL; MCP `cursor` / `nextCursor` on list operations |
| Server-side filters and aggregation | SQL `WHERE` / `ORDER BY` / `COUNT`; search engine facets |
| Response size limits | Claude Code truncates long tool output; Anthropic's tool-writing guidance recommends pagination, filtering and truncation with sensible defaults |
| Concise vs detailed modes | A `response_format` parameter letting the agent ask for more only when needed |

## Ship It

`outputs/skill-tool-result-shaping.md` is a skill that measures an agent's tool results in real tokens, then reshapes them. It selects fields while keeping units, adds totals and cursors, moves filters and sorts into the tool, uses compact formats, and returns answer-shaped results for common questions.

## Exercises

1. **Easy.** Add `currency` back to `FIELDS`. Re-run `--live`. Do the "$" answers go away? What does it cost in tokens?
2. **Medium.** Give the model the real `search` tool with all its parameters and let it choose the filters (one round trip, tools kept). Does it pass `in_stock` and `sort` on its own?
3. **Medium.** Add a `response_format: "concise" | "detailed"` parameter. Which questions need `detailed`?
4. **Hard.** Run the raw shape with `num_ctx` 4096. What happens to the 9,000-token result, and what does the model answer? (Phase 0 · Lesson 3.)

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Projection | "Field selection" | Returning only some fields of each record |
| Cursor | "Next page" | A token for fetching the rows after this page |
| Total | "Count" | The number of matches before paging, so partial results aren't mistaken for complete ones |
| Answer-shaped result | "Just the answer" | A result computed for the question (count, top item), not raw rows |
| Context cost | "Token bloat" | Tokens a result adds to this call and every later step |

## Further Reading

- [Anthropic Engineering, *Writing effective tools for agents*: returning meaningful context and token efficiency](https://www.anthropic.com/engineering/writing-tools-for-agents)
- [Model Context Protocol, Pagination](https://modelcontextprotocol.io/specification/2025-06-18/server/utilities/pagination)
- [Stripe API, Pagination](https://docs.stripe.com/api/pagination)
- [Liu et al., *Lost in the Middle* (2023)](https://arxiv.org/abs/2307.03172)
