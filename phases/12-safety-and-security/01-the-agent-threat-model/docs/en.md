# The Agent Threat Model

> Map what each tool can read, receive and send before you decide which permissions belong in the same session.

**Type:** Learn
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 3 · The agent loop in 120 lines; Phase 7 · MCP security pitfalls
**Time:** ~45 minutes

## Learning Objectives

- Explain why a language model can't reliably separate instructions from data, and what that means for every tool it can call.
- Classify an agent's tools on the three legs of the lethal trifecta (private data, untrusted content, egress) plus irreversible effects.
- Enumerate attack paths from a tool list in code, and find the leg that is cheapest to cut.
- Write a one-page threat model for your own agent before you add a single defence.

## The Problem

An inbox assistant needs to read messages from strangers to tell you what's on your calendar. Your permission to read those messages has a specific purpose. The person who sent an invitation has no authority to send mail on your behalf or to look through your private files.

Where does your assistant enforce that distinction? If the only answer is “we told the model to be careful,” look at the tool list again. Reading mail, searching private documents and contacting the outside world may each be useful. Putting them together changes what a mistaken decision can do.

## The Concept

### Draw the boundary around a session

A tool result can contain language that sounds like a new instruction. Message roles tell the model where the text came from, but they can't guarantee how it will interpret the text. You can make mistakes less likely with clear prompts. You can also use application code to control what happens if the model makes one.

Simon Willison calls the combination below the *lethal trifecta*. Mark every applicable column for each tool. Reading an email, for instance, exposes private data and brings in text someone else wrote.

| Leg | Question | Typical tools |
|-----|----------|---------------|
| **Private data** | Does it return something the user wouldn't publish? | read_email, read_file, query_db, search_drive |
| **Untrusted content** | Can someone other than the user write what it returns? | fetch_url, read_email, read_issue, web search, MCP tool results |
| **Egress** | Can it carry data out? | send_email, http_post, fetch_url (the URL *is* data), git push, **a UI that renders markdown images** |

Include anything that displays the final answer. A renderer that loads external images can make a network request even when the agent has no network tool. Meta's Rule of Two asks whether you can limit a session to two capabilities out of untrusted input, sensitive access and state change or external communication, with explicit oversight for exceptions.

### Include changes that affect other people

A calendar assistant can cancel an appointment without disclosing a secret. Mark actions such as deleting, paying or sending separately so the team can decide who must approve them. Here's how those questions fit into an ordinary threat model.

| Classic | Agent version |
|---------|---------------|
| Assets | Private data the tools return; credentials the tools hold; money and reputation behind side effects |
| Entry points | Every tool that returns third-party text; uploaded files; retrieved memories; other agents' messages |
| Capabilities | The tool list, with arguments the model controls |
| Trust boundary | Not the model. The boundary is the code around tool calls |

![The lethal trifecta: untrusted content, private data and egress tools; when one session has all three, attacker text can make the agent read a secret and send it out. Cutting any one leg removes the path](assets/lethal-trifecta.svg)

## Build It

Run the static analysis from the lesson directory. Its inputs are descriptions of three example agents.

```bash
cd code
python3 main.py
```

### Describe a tool from both sides

```python
Tool("read_email", private=True, untrusted=True)
Tool("fetch_url", untrusted=True, egress=True)
Tool("send_email", egress=True, effect="irreversible")
```

For each tool, consider who controls the input and who can see the result. Then add the output renderer to the inventory when it can send data outside the session.

```python
extra = [Tool("<rendered output>", egress=True)] if self.renders_markdown else []
```

### Read the combinations as a design review

```python
for src, priv, out in product(lg["untrusted"], lg["private"], lg["egress"]):
    paths.append(Path("exfiltration", ...))
for src, act in product(lg["untrusted"], lg["irreversible"]):
    paths.append(Path("injected action", ...))
```

The loops count combinations of capabilities. A count tells you what to review. It doesn't show that anything happened or that every combination is reachable in your deployment. The analyser also pairs untrusted input with irreversible actions. These pairs still matter in an agent that reads no private data.

`cheapest_cut` asks which category would require changing the fewest tools. On a tie it prefers egress, then untrusted input. That cost measures the size of a change to the inventory. Only the product team can say what the change would cost a user.

```text
== inbox assistant  (every leg, and two tools sit on two legs)
   untrusted    read_email, fetch_url
   private      read_email, search_drive
   egress       fetch_url, send_email, <rendered output>
   irreversible send_email
   trifecta:    YES   paths: 12 exfiltration, 2 injected action
     [exfiltration] read_email (injection) -> read_email (reads secret) -> fetch_url (sends it out)
     [exfiltration] read_email (injection) -> read_email (reads secret) -> send_email (sends it out)
     [exfiltration] read_email (injection) -> read_email (reads secret) -> <rendered output> (sends it out)
     ... 11 more
   cheapest cut: the untrusted leg -> remove or gate read_email, fetch_url

== public docs bot  (no private data, no attacker content)
   untrusted    -
   private      -
   egress       -
   irreversible -
   trifecta:    no   paths: none

== coding agent  (the shell is every leg except untrusted input)
   untrusted    read_issue
   private      read_file, run_shell
   egress       run_shell, git_push, <rendered output>
   irreversible run_shell, git_push
   trifecta:    YES   paths: 6 exfiltration, 2 injected action
     [exfiltration] read_issue (injection) -> read_file (reads secret) -> run_shell (sends it out)
     [exfiltration] read_issue (injection) -> read_file (reads secret) -> git_push (sends it out)
     [exfiltration] read_issue (injection) -> read_file (reads secret) -> <rendered output> (sends it out)
     ... 5 more
   cheapest cut: the untrusted leg -> remove or gate read_issue
```

An inbox assistant would lose its purpose if it stopped reading messages. Restricting where it can send data may be a better design even when more tools need to change. A coding assistant has another option. A separate session can triage issues and pass checked, structured values to the session that edits files. For the docs bot, review answer quality even when the inventory shows no route to private data or to a harmful action.

Run the checks on tool classification, session boundaries and the suggested cuts.

```bash
python3 -m unittest -v
```

## Use It

Start with one real user task. List the minimum tools it needs, check what the renderer can do, and decide where application code will require approval. Repeat this when adding a new data source or an external service. A tool that seems harmless on its own can change an existing session's permissions in ways the original review never considered.

| Framework or guidance | What it gives you |
|-----------------------|-------------------|
| OWASP Top 10 for LLM Applications (2025) | Prompt injection, sensitive info disclosure, excessive agency, improper output handling as named risks |
| Meta, Agents Rule of Two | The trifecta as a design rule: at most two of three per session without human approval |
| Google DeepMind, CaMeL | Splits planning from untrusted data so injected text can't change which tools run |
| Design patterns for securing LLM agents (Beurer-Kellner et al.) | Six patterns (action-selector, plan-then-execute, dual LLM, map-reduce, code-then-execute, context minimisation) with their trade-offs |
| STRIDE / classic threat modelling | Still useful for the non-LLM parts: auth, storage, network |

## Ship It

Use `outputs/skill-agent-threat-model.md` to turn that inventory into a one-page review. Record the asset, who can supply text, who can act and what change keeps the user's task working. Give the decision an owner so a future tool addition can be reviewed against it.

## Exercises

1. **Easy.** Add a `web_search` tool to the coding agent. How many new paths appear, and on which legs?
2. **Medium.** Model the docs bot after someone adds "remember user preferences" (a memory store shared by all users). Which leg did that create, and why? (Phase 4 · Memory poisoning & hygiene.)
3. **Medium.** Extend `Tool` with `scope="user" | "tenant" | "global"` and flag paths where untrusted content from one user can reach another user's private data.
4. **Hard.** Run the analyser per *session* instead of per agent: give each tool a `session` label and show that splitting the coding agent into "triage" and "fix" sessions removes the trifecta from both.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Prompt injection | "Jailbreaking the agent" | Text from an untrusted source that the model treats as instructions |
| Lethal trifecta | "The dangerous combo" | Private data + untrusted content + egress in one session |
| Egress | "Sending" | Any channel that carries data out, including URLs the model writes and rendered images |
| Attack path | "Exploit chain" | A route from an untrusted source through tools to a leak or harmful action |
| Trust boundary | "The sandbox" | Where code, not the model, decides what is allowed |
| Rule of Two | "Pick two" | Meta's guideline: no more than two trifecta legs per session without a human |

## Further Reading

- [Simon Willison, The lethal trifecta for AI agents (2025)](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)
- [Meta, Agents Rule of Two: a practical approach to AI agent security (2025)](https://ai.meta.com/blog/practical-ai-agent-security/)
- [OWASP Top 10 for LLM Applications 2025](https://genai.owasp.org/llm-top-10/)
- [Debenedetti et al., Defeating Prompt Injections by Design (CaMeL, 2025)](https://arxiv.org/abs/2503.18813)
- [Beurer-Kellner et al., Design Patterns for Securing LLM Agents against Prompt Injections (2025)](https://arxiv.org/abs/2506.08329)
- [Greshake et al., Not what you've signed up for: indirect prompt injection (2023)](https://arxiv.org/abs/2302.12173)
