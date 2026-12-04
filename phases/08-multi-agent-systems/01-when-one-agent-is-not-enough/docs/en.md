# When One Agent Is Not Enough

> A second agent can help when a task has too many similar tools, too much context, independent work, or steps that need different permissions.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 3 · Lessons 1 and 11; Phase 4 · Lesson 1; Phase 2 · Lesson 6
**Time:** ~35 minutes

## Learning Objectives

- Measure tool-choice errors for one agent with 24 tools versus a router plus domain specialists, and see what each design gets wrong.
- Compute peak context and total tokens read when independent work shares one window versus separate windows.
- Name the four pressures that justify more than one agent, and the cheaper fixes to try first.
- Write a decision rule that returns "one agent" or "multi-agent" with reasons.

## The Problem

A support agent sees four tools named `search`. A request to find an incident belongs in the ticket system, but the agent searches the calendar. Would giving each domain its own agent help? First try giving the tools clearer descriptions.

Look for the same choice elsewhere. Three researchers can read vendor reports in separate windows. An email reader can pass a limited record to a payment service without having payment privileges itself. For each split, identify the problem it solves and compare it with the simplest change you could make to one agent. Phase 8 · Lessons 11 and 12 cover the extra failure modes and cost.

## The Concept

| Pressure | Symptom | Try first | Split when |
|----------|---------|-----------|------------|
| Tool overload | Wrong tool among similar ones; long tool lists in every call | Better tool names and descriptions (Phase 2 · Lesson 6); select tools per task (Phase 7 · Lesson 9) | Tools fall into clear domains with their own vocabulary |
| Context overload | Early results crowd out later work; window overflow | Summarise or compress results (Phase 4) | The work splits into independent parts that each fit a window |
| Parallelism | Long sequential runs of independent work | Parallel tool calls in one agent (Phase 2 · Lesson 4) | Each part needs its own multi-step loop |
| Separation of trust | Untrusted input and dangerous tools in one context | Approval gates (Phase 2 · Lesson 8) | One part must never be steerable by another's input (Phase 12) |

Routing introduces another decision. First the router must pick the right domain. Then the specialist must pick the right tool within that domain. Multiply the chance of correct routing by the chance of a correct choice *given* correct routing. Allow for the extra call and for details that might disappear in the handoff.

## Build It

```bash
cd code
python3 main.py
```

The offline picker compares words in the request with words in each tool's name and description. It picks the closest match, breaking ties in list order. This gives you a repeatable way to study overlapping descriptions. Use `--live` to compare the same requests with a model.

### Step 1: 24 tools, four of them called `search`

The test has 24 labelled requests and four domains (docs, tickets, CRM and calendar). Each domain offers six tools. Verbs including `search`, `get`, `create` and `update` appear in multiple domains.

### Step 2: one agent versus a router

```python
def single_agent(request, pick):
    options = all_tools()
    return pick(request, options), 1, tokens(options)

def routed(request, pick, domain_text=DOMAINS):
    domains = {d: f"Handles {desc}." for d, desc in domain_text.items()}
    domain = pick(request, domains)
    tools = {f"{domain}.{t}": desc for t, desc in TOOLS.get(domain, {}).items()}
    return pick(request, tools), 2, tokens(domains) + tokens(tools)
```

```text
Tool choice with 24 tools (word-overlap stand-in)
  one agent, all tools                     19/24 right, 24 calls, ~335 tokens of options per request
  router (vague domains) + specialist      15/24 right, 48 calls, ~153 tokens of options per request
  router (specific domains) + specialist   20/24 right, 48 calls, ~194 tokens of options per request
```

Compare the first two rows. Shortening the specialist's list reduced the number of tokens per request, but vague descriptions sent five requests to the wrong domain. A specialist can't select a tool outside its own list.

Next look at the specific router. Descriptions that mention phrases like “report a bug” and IDs like `INC-311` helped it finish one request ahead of the single agent. That extra success took twice as many calls.

### Step 3: read the misses

```text
  one agent misses:
    'Open document DOC-88': picked docs.search, wanted docs.get
    'Fix a typo in the travel policy document': picked docs.search, wanted docs.update
    'Which incidents are still open?': picked tickets.create, wanted tickets.list_open
    'Show event EVT-3': picked calendar.search, wanted calendar.get
    'Set up a meeting with Ana and Ben on Friday': picked crm.log_call, wanted calendar.create
```

```text
  specific router misses:
    'Open document DOC-88': picked docs.search, wanted docs.get
    'Fix a typo in the travel policy document': picked docs.search, wanted docs.update
    'Which incidents are still open?': picked docs.search, wanted tickets.list_open
    'Show event EVT-3': picked calendar.search, wanted calendar.get
```

Look at “Open document DOC-88.” Both designs chose document search. The tool for getting a document by ID never mentions “open.” Adding that word can help either design without an extra call. Of the single agent's five misses, only “Set up a meeting” went to the wrong domain. It landed on the CRM's `log_call`.

### Step 4: context pressure

For the context experiment, follow three researchers who study pricing, security and integrations. Each brings back several thousand tokens of material.

```text
Context: three research threads (16000-token window)
  one agent holds every result:   peak 31100 tokens (over the window)
  worker 'pricing':       peak 10100 tokens
  worker 'security':      peak 9100 tokens
  worker 'integrations':  peak 11900 tokens
  lead agent reads 3 summaries:   1200 tokens
  tokens read over all model calls: one agent 166600, split 71600
  (each call re-reads its own context; workers never re-read each other's results)
```

Compare peak size with total reading. A single window holds 31,100 tokens at its largest. The pricing, security and integrations workers each fit within 16,000. A worker rereads only its own thread, and the lead receives three 400-token summaries.

This comparison holds the work fixed. Anthropic reported about 15 times a chat's token use for its multi-agent research system and about four times for a single agent. Extra searches and checks can use up the savings from smaller windows.

### Step 5: the decision

```python
def assess(t, tool_limit=12, window=WINDOW):
    if t["separate_permissions"]: ...   # isolate
    if t["independent_parts"] > 1 and t["context_tokens"] > window: ...   # orchestrator-worker
    if t["tools"] > tool_limit: ...     # route to specialists, or select tools per task
    if t["context_tokens"] > window and t["independent_parts"] == 1: ...  # compress, don't split
```

```text
Decisions
  Answer a question about the expense policy
    -> one agent: fits one agent: small tool set, one window
  Triage a support inbox using tickets, docs and CRM (24 tools)
    -> multi-agent: 24 tools > 12: route to specialists (or select tools per task)
  Research 3 vendors on pricing, security and integrations
    -> multi-agent: 3 independent parts and 34000 tokens > 16000 window: orchestrator-worker
  Read untrusted emails and also send payments
    -> multi-agent: parts need different trust levels: isolate them (reader without side-effect tools)
  Refactor one function and run its tests
    -> one agent: fits one agent: small tool set, one window
```

Treat 12 tools and 16,000 tokens as starting values for this example. In your own traces, find where tool-choice errors rise and where earlier material starts getting lost.

### Run the tests

```bash
python3 -m unittest -v
```

### Try a real model

```bash
export AGENT_BASE_URL=http://localhost:11434/v1
export AGENT_MODEL=llama3.2
python3 main.py --live
```

The live run makes 72 model calls (24 single-agent picks and 48 routed ones). Compare which requests a real model confuses with the stand-in's misses.

## Use It

| Pattern | Addresses | Lesson |
|---------|-----------|--------|
| Orchestrator–worker | Context overload, parallel independent work | 8.2 |
| Handoffs | Tool overload by domain; a conversation moving between specialists | 8.3 |
| Supervisor hierarchies | Many specialists, too many for one router | 8.4 |
| Shared blackboard | Specialists contributing to one evolving picture | 8.5 |
| Debate and critique | Checking work with a second, independent context | 8.6 |
| Reader / actor split | Separation of trust | Phase 12 |

## Ship It

`outputs/skill-should-i-split-my-agent.md` is a skill that decides whether an agent should become several. It:

- measures tool-choice errors and context growth from traces
- tries the single-agent fixes first
- names the pressure and the pattern if splitting is justified
- estimates the extra calls

## Exercises

1. **Easy.** Rewrite the four `get` descriptions to mention "open" and "show". How many misses disappear for each design?
2. **Medium.** Add a fifth domain (`hr`) with the same four verbs. Plot one-agent accuracy as the tool count grows from 6 to 30.
3. **Medium.** Change `tokens_read` so the lead agent makes three calls (plan, check, write) and each worker re-reads a 2,000-token shared background. Where is the break-even?
4. **Hard.** Run `--live` with a small and a large model. Does the router help the small model more than the large one? Explain why with the misses.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Tool overload | "Too many tools" | Choice errors and context cost that grow with the number of similar tools |
| Context overload | "Context rot" | Earlier material crowding out or confusing later work in one window |
| Router | "Triage agent" | A step that picks which specialist handles a request; its errors can't be recovered downstream |
| Specialist | "Sub-agent" | An agent with a narrow tool set and instructions for one domain |
| Separation of trust | "Isolation" | Keeping untrusted input away from contexts that hold dangerous tools |

## Further Reading

- [Anthropic, How we built our multi-agent research system (2025)](https://www.anthropic.com/engineering/multi-agent-research-system)
- [Anthropic, Building effective agents (2024)](https://www.anthropic.com/engineering/building-effective-agents)
- [Cognition, Don't Build Multi-Agents (2025)](https://cognition.ai/blog/dont-build-multi-agents)
- [Cemri et al., Why Do Multi-Agent LLM Systems Fail? (2025)](https://arxiv.org/abs/2503.13657)
- [OpenAI, A practical guide to building agents (2025)](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf)
