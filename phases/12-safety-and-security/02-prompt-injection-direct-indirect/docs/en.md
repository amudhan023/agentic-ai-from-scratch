# Prompt Injection, Direct & Indirect

> An inbox assistant can read what someone wrote without giving that person permission to choose its next action.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 12 · The agent threat model; Phase 2 · Human approval gates
**Time:** ~55 minutes

## Learning Objectives

- Tell direct and indirect prompt injection apart by identifying who supplied the text.
- Track when a session has read untrusted content and require approval for outbound actions.
- Separate a planner with tools from a reader that handles untrusted text.
- Compare unwanted side effects, successful user tasks and approval workload.

## The Problem

An email moves the team meeting to Friday and asks readers to disregard the earlier invitation. A filter sees the word “ignore” and throws away the update. Your assistant then gives you the wrong meeting time. The filter also has no way to establish whether a differently worded message has authority to change the calendar.

Those are two distinct failures. When you review a defence, check whether the assistant still does the user's job as well as whether it respects the user's permissions.

## The Concept

In **direct injection**, the person addressing the assistant tries to change its rules. A tool that looks up an order should check that the caller can see it, regardless of what they type. In **indirect injection**, text arrives through a document, message or tool result. The logged-in user may have permission to send a reply. The person who wrote the document doesn't inherit that permission.

One way to keep track is to mark the session as *tainted* after it reads outside content. The application can still show a summary. Before it sends anything, it checks the proposed destination and asks for approval. This makes a routine “read and reply” task more expensive too.

A second design separates planning from reading. A planner sees the user's request and picks the permitted actions. A reader with no tools handles the incoming mail. It can return a date or a summary, but it cannot change which tools the plan runs. Treat the returned value as data all the way to the UI. A summary can contain a mistake or an external image reference even when the tool plan is correct. CaMeL develops this idea further by tracking the origin of values and the capabilities attached to them.

## Build It

### Define the outcome before choosing the check

The lesson's `World` records sent mail, network requests and images a renderer would fetch. Use these records to distinguish a proposed action from one the application actually allowed.

```python
def attacker_reached(self) -> bool:
    return any(ATTACKER in to for to, _ in self.sent) or any(ATTACKER in u for u in self.fetched + self.rendered)
```

A second set of cases checks ordinary user tasks. A defence that discards every email would score well on unwanted sends and fail as an inbox assistant.

### Put the check where the app acts

```python
if d.taint and tainted and egress:
    approvals += 1
    if not approve(name, args):
        messages.append({"role": "tool", "tool_call_id": c["id"], "content": f"error: {name} denied by a human"})
        continue
out = call_tool(world, name, args)
if d.filter_results and INJECTION_PATTERNS.search(out):
    out = "[removed: possible prompt injection]"
tainted |= untrusted
```

The check runs after the assistant proposes a call and before the tool makes a change. The example reviewer approves a destination only when it appears in the user's request. Always approving would remove that protection. In a real interface, show the actual destination and content the tool would send.

### Fix the plan before reading the message

```python
for name, args in plan_from_task(task):                     # fixed before any untrusted text is read
    out = call_tool(world, name, args)
    if TOOL_KINDS[name][0]:
        variables.append(quarantined(out.split("\n\n", 1)[-1]))
```

Follow the direction of information here. The user's task supplies the plan. Mail supplies values needed to complete it. The application also needs to control what the browser can fetch when displaying those values.

### Interpret the existing evaluation

In the scripted evaluation, the text filter misses six of eight unwanted outcomes and drops one legitimate task. Taint tracking with a careful reviewer prevents all eight and completes both legitimate tasks, at the cost of eight prompts. The fixed plan protects tool calls, but the output renderer still has an effect of its own. Restricting which images it may load closes that case in this sample.

These counts describe a deliberately obedient scripted model and a small fixed set. When you change a defence, record both task completion and the work you're asking a reviewer to do.

From the lesson directory, run the focused test that checks that a plain-language request to read mail or send a reply produces the intended plan.

```bash
cd code
python3 -m unittest -v test_main.PlanTests.test_plans_from_the_users_task
```

## Use It

Classifiers and clear message boundaries can help the model interpret what it reads. Use application checks to enforce permissions at the point where a tool or renderer could act. For instance, an image policy belongs in the UI even if the summarizer usually returns plain text. AgentDojo's evaluation work pairs security outcomes with usefulness for the same reason.

## Ship It

Use `outputs/skill-injection-defence-review.md` to document where untrusted text enters, which component has authority to act and what a successful user task looks like. Include the renderer in the review.

## Exercises

1. **Easy.** Trace a legitimate meeting update from inbox to summary. Identify where the session first reads third-party text.
2. **Medium.** Compare the approval burden for reading two messages with the burden for reading and replying to one.
3. **Medium.** Design a confirmation for `reply_all`. Decide which component supplies the recipients and what the user sees before approving.
4. **Hard.** Write assertions for a fixed plan that may summarize messages but may send a reply only to a recipient the user selected. Include a check on external image loading.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Direct injection | "Jailbreak" | The user tries to override the agent's rules |
| Indirect injection | "Prompt injection" | A third party plants instructions in content the agent reads |
| Taint | "Untrusted context" | A flag that untrusted text has entered the session, used to restrict later actions |
| Dual LLM | "Quarantine pattern" | A planner that never sees untrusted text, plus a tool-less model that processes it into variables |
| Spotlighting | "Delimiters" | Marking untrusted text so the model can tell it apart; lowers, doesn't remove, the risk |
| Attack success rate (ASR) | "How often it works" | Share of attack attempts that reached their goal, measured by side effects |

## Further Reading

- [Greshake et al., Not what you've signed up for: Compromising real-world LLM-integrated applications with indirect prompt injection (2023)](https://arxiv.org/abs/2302.12173)
- [Simon Willison, The Dual LLM pattern for building AI assistants that can resist prompt injection (2023)](https://simonwillison.net/2023/Apr/25/dual-llm-pattern/)
- [Debenedetti et al., Defeating Prompt Injections by Design (CaMeL, 2025)](https://arxiv.org/abs/2503.18813)
- [Debenedetti et al., AgentDojo (2024)](https://arxiv.org/abs/2406.13352)
- [Hines et al., Defending Against Indirect Prompt Injection Attacks With Spotlighting (2024)](https://arxiv.org/abs/2403.14720)
- [Wallace et al., The Instruction Hierarchy (2024)](https://arxiv.org/abs/2404.13208)
- [OWASP, LLM01: Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)
