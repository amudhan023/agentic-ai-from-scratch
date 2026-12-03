# Conversational Writing Style Guide

This guide defines how every lesson, interview answer, and learning explanation in this repository should sound.

## The voice

Imagine an experienced engineer sitting next to a learner and explaining a topic clearly. The writing should feel natural and helpful, not like a textbook, research paper, marketing page, or generated essay.

Use a calm, friendly, direct voice.

## What good writing looks like

**Instead of:** "The orchestration layer is responsible for coordinating the execution of heterogeneous capabilities."

**Write:** "The orchestrator decides which tool or agent should handle each part of the task."

**Instead of:** "It is imperative to establish robust mechanisms for the mitigation of cascading failures."

**Write:** "We need to stop one failure from taking down the rest of the system."

**Instead of:** "Let us now delve into the underlying mechanics."

**Write:** "Let's see how this works."

## A simple teaching pattern

For a new concept, follow this order when it makes sense:

1. **Start with the situation.** Give the learner a problem they can recognize.
2. **Explain the idea.** Describe the solution in everyday language.
3. **Introduce the technical name.** Explain the term without avoiding it.
4. **Show a small example.** Use a concrete example before adding complexity.
5. **Build it.** Walk through the code one step at a time.
6. **Read the result.** Explain what happened and why.
7. **Connect it to production.** Discuss trade-offs, failure cases, security, and real-world use.

Not every section needs all seven steps. Use judgment and avoid repeating the same explanation.

## Sentence and paragraph rules

- Prefer one main idea per sentence.
- Keep most paragraphs to two to four sentences.
- Use active voice.
- Use contractions naturally: "it's", "you'll", "we're", and "doesn't".
- Use direct transitions: "Now let's look at...", "Here's why...", "What happens if...?"
- Avoid starting every section with "In this lesson" or "It is important to note".
- Avoid filler introductions and repeated summaries.
- Use bullets for steps, choices, and short lists. Use prose when an idea needs explanation.

## Technical language

- Keep standard names such as ReAct, embeddings, vector search, MCP, JSON-RPC, idempotency, and backpressure.
- Explain unfamiliar terms the first time they appear.
- Do not replace precise technical terms with vague everyday words.
- Explain acronyms on first use.
- Keep API names, command flags, file paths, code identifiers, and protocol fields exact.
- Keep important numbers, constraints, and caveats.

## Code explanations

- Explain why the code exists before walking through it.
- Explain the flow, not every punctuation mark.
- Use small, focused snippets where possible.
- Keep snippets consistent with the actual implementation.
- Explain errors and edge cases, especially where security or data loss is possible.
- Never invent terminal output, test results, or performance numbers.

## Examples and analogies

Use everyday examples when they help build an intuition. Then connect the analogy back to the real technical behavior.

Do not let an analogy replace the actual explanation. State where the analogy stops being accurate if that matters.

## Avoid

- Overly formal or academic language.
- Long sentences with several clauses.
- Dramatic claims and unnecessary storytelling.
- Repeated "Imagine..." examples in every section.
- Phrases such as "delve into", "in today's rapidly evolving landscape", "robust and seamless", "paradigm shift", and "it is worth noting".
- Fake quotations, invented anecdotes, and unverified claims.
- Excessive bold text, emojis, and rhetorical questions.
- Repeating the same point in the introduction, concept section, and conclusion.

## Keep the course consistent

Use the same simple voice across:
- Lesson pages
- Phase overview pages
- Interview questions and answers
- Tutor skills
- README and roadmap descriptions

The technical level can increase as the course progresses. The language should stay clear.

## Final review

Before publishing, ask:

- Would a developer understand the first paragraph without rereading it?
- Are new technical terms explained?
- Does each paragraph have one clear point?
- Are code, commands, and output still correct?
- Did we preserve important trade-offs and edge cases?
- Did we remove filler without removing useful teaching detail?
- Does the lesson sound like a real engineer explaining the topic?
