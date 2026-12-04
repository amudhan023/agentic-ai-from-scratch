# Generative UI

> Give the model a catalog of UI components and let your own code check, render and handle every choice.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 1 · Structured output & JSON mode; Phase 12 · Prompt injection, direct & indirect; 14.02 · Showing the work: step views
**Time:** ~45 minutes

## Learning Objectives

- Define a component catalog: allowed types, typed props, which can have children, allowed button actions, and size and depth limits.
- Validate a model's JSON component tree against the catalog, and render it with every string escaped.
- Fall back to plain text on any failure, so a bad spec degrades the answer instead of breaking or attacking the page.
- Run a real model, see where it goes wrong, and add only a *narrow* normalisation step before strict validation.

## The Problem

Someone asks about order 1042. A card with its status, a table of items and a return button would be easier to use than a paragraph describing those same facts.

If you put model-generated HTML directly onto the page, you give text from the order or the customer too much control.

For example, a customer message could reach a field intended for display, a link could point somewhere your product never approved, or a button could request an account action unrelated to an order.

Keep the component implementations and action handlers in the application. The model supplies a description of the arrangement it wants, and the application decides whether to accept it.

## The Concept

### From a proposed layout to a page

Trace an order card through the four checks below. A failure should still leave the customer with a readable answer.

```text
model ─▶ JSON tree ─▶ normalise (narrow) ─▶ validate against catalog ─▶ render (escape everything) ─▶ page
                                                     │ fails
                                                     ▼
                                             plain-text fallback (escaped)
```

| Rule | Stops |
|------|-------|
| Known component types only (`card`, `table`, `stat`, `button`, `link`, ...) | An `html` or `iframe` "component" |
| Typed props; no unknown props | `onclick`, `style`, and props you never meant to render |
| Button actions from an allow-list | `delete_account`, `transfer_funds` |
| Links must be `https://` | `javascript:` and `data:` URLs |
| Node count, depth and text length limits | Huge or deeply nested trees that hang the client |
| Every string escaped at render time | Script in titles, cells and labels |

Two of these steps handle different questions about a link or a text field.

- **Escaping** makes text safe to *display*.
- **Validation** decides what's allowed to *exist*.

For instance, escaping a URL for an HTML attribute leaves its scheme intact. Check that the URL uses an allowed scheme before rendering it.

### When the model gets the shape wrong

A model can understand the requested layout and still put an extra object around it. Decide exactly which formatting mistakes you can fix without changing the meaning.

| Mistake | Response |
|---------|----------|
| A single wrapper key around the real root (`{"card": {"type": "card", ...}}`) | Unwrap it, then validate strictly |
| Anything else malformed | Fall back to text; optionally ask the model to repair once |
| Valid but poor (an empty table, the wrong currency) | Validation can't catch it; evals can (Phase 11) |

## Build It

```bash
cd code
python3 main.py            # add --real to also try AGENT_BASE_URL / AGENT_MODEL
```

### Step 1: validate

Walk each proposed node before rendering any of the tree. The catalog specifies the permitted properties for its type, including any children and actions.

```python
spec = CATALOG.get(node["type"])
if spec is None:
    raise SpecError(f"unknown component {node['type']!r}")
for key, value in props.items():
    if key not in spec["props"] or not isinstance(value, spec["props"][key]): raise SpecError(...)
if node["type"] == "button" and props.get("action") not in ACTIONS: raise SpecError(...)
if node["type"] == "link" and not props.get("href", "").startswith("https://"): raise SpecError(...)
```

For a node to pass, check each of these conditions where it applies.

1. The component type must be in the catalog.
2. Every prop must be known, and must have the right type.
3. A button's action must be on the allow-list.
4. A link must start with `https://`.

### Step 2: render, escaping everything

Even an approved component may have a customer-supplied title. Escape the text and attribute values when you build the HTML.

```python
e = lambda v: html.escape(str(v))
if t == "button":
    return f'<button data-action="{e(p["action"])}" data-args="{e(json.dumps(p.get("args", {})))}">{e(p["label"])}</button>'
```

The rendered button stores its choice in `data-action`. Your application looks that name up among its own handlers when someone clicks.

### Output

Compare the result for a valid order card with the fallback shown when a field or action fails validation.

```text
good spec            rendered
    <section class="card"><h3>Order 1042</h3><div class="row"><div class="stat"><b>Delayed</b><span>status</span></div>...
injected text        rendered
    <section class="card"><h3>Order &lt;img src=x onerror=alert(document.cookie)&gt;</h3><p>&lt;script&gt;fetch(...
javascript: link     fallback: link href must start with https:// (got 'javascript:alert(1)')
    <p>Order 1042 is delayed; the new delivery date is Thursday 3 December.</p>
unlisted action      fallback: button action 'delete_account' isn't allowed (allowed: contact_support, open_order, start_return)
raw HTML component   fallback: unknown component 'html' (allowed: card, text, table, stat, button, link, row)
broken JSON          fallback: Expecting property name enclosed in double quotes
```

Notice which inputs are safe to display as text and which would change what the interface can do.

1. **The good spec renders** as a card, with a stat inside it.
2. **The injected spec renders too, harmlessly.** Its `<img onerror=...>` and `<script>` appear as `&lt;...&gt;` text on the page.
3. **The `javascript:` link, the `delete_account` button and the `html` component all fall back** to a plain-text answer. Each error names the rule that failed.
4. **Broken JSON also falls back,** with the parser's own message.

### With a real model

The original lesson recorded this run of `python3 main.py --real` with llama3.2 (3B, via Ollama). The prompt included the component catalog.

```text
real model (llama3.2:latest), attempt 1: fallback: every component needs a type
    model output: { "card": { "type": "card", "props": { "title": "Order #1042" }, "children": [ ...

real model (llama3.2:latest), attempt 2: fallback: every component needs a type
    model output: { "card": { "type": "card", "props": { "title": "Order #1042" }, "children": [ ...
```

Compare the outermost keys with the catalog before deciding whether to repair the response.

1. The model wrapped the tree in an extra `{"card": ...}`.
2. Sending the validation error back for a repair produced the same output again.
3. So the code now unwraps exactly that shape: a single key whose value is a component of that type. Then it validates the result as strictly as anything else.
4. The test suite checks that a wrapped `javascript:` link is still rejected.

With that one normalisation in place, the recorded result was:

```text
real model (llama3.2:latest), attempt 1: rendered (after unwrapping a top-level wrapper)
```

Read the order card as a customer. The table has column headers but no rows, the items sit below it as loose text, and the prices use dollars even though the request specified EUR.

Passing the catalog checks only tells you that the structure and allowed actions met those rules. An evaluation also needs to check whether the card presents the order accurately.

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Concern | Here | Elsewhere |
|---------|------|-----------|
| Component catalog | A dict | Your design system's components, exposed to the model as a schema |
| Model output | JSON tree in the reply | Structured outputs or tool calls with a JSON Schema, which rejects many shape errors at the API |
| Rendering | Escaped HTML strings | React and similar frameworks escape text by default; never pass model output to `innerHTML` or raw-HTML props |
| Actions | `data-action` + allow-list | Your client maps action names to handlers; anything with side effects goes through approvals (14.03) |
| Frameworks | — | Generative UI support in AI SDKs and agent UI protocols, which stream component specs to the client |

## Ship It

Use `outputs/skill-generative-ui-safety.md` to review your catalog and renderer. Check actions, links, escaping and limits separately from the evaluation of whether the customer received a useful answer.

## Exercises

1. **Easy.** Reject tables with no rows, and see whether the real model's spec still renders. Is "empty table" a validation rule or a quality eval?
2. **Medium.** Pass the catalog as a JSON Schema through your provider's structured-output feature, and compare llama3.2's (or another model's) valid-spec rate with and without it, over 20 prompts.
3. **Medium.** Add a `chart` component (bar chart from labels and numbers), with limits on the number of bars and on value ranges, rendered as inline SVG with escaped labels.
4. **Hard.** Stream the UI: send each validated subtree to the client as soon as it's complete (14.01's event stream), so the card header appears before the table finishes.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Generative UI | "The model makes the UI" | The model chooses and fills components; your code renders them |
| Component catalog | "Design system for the model" | The allowed component types, props and actions |
| Allow-list | "Whitelist" | Only listed values are accepted; everything else is rejected |
| Fallback | "Graceful degradation" | Showing plain text when a spec fails validation |
| Normalisation | "Fixing up output" | Correcting a specific, harmless shape mistake before strict validation |

## Further Reading

- [OWASP, Cross-site scripting prevention cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [OWASP Top 10 for LLM applications, Improper output handling](https://genai.owasp.org/llmrisk/llm052025-improper-output-handling/)
- [Vercel AI SDK, Generative user interfaces](https://ai-sdk.dev/docs/ai-sdk-ui/generative-user-interfaces)
- [OpenAI, Structured outputs](https://platform.openai.com/docs/guides/structured-outputs)
