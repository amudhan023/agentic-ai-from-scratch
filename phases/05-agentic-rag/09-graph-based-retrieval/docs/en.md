# Graph-Based Retrieval

> When the answer is a chain (this service depends on that one, which that team owns, which that person leads), store the links and walk them. Similarity search finds documents that look like the question; a graph finds the documents connected to it.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 5 · Lessons 1 and 5
**Time:** ~55 minutes

## Learning Objectives

- Extract (subject, relation, object) triples from text and build a graph you can walk in both directions.
- Implement entity linking and k-hop neighbourhood retrieval, rendering the triples as context.
- Measure, per question, how many facts on the answer path reach the context, for vector top-k and for 1 to 3 graph hops.
- Explain the costs: extraction loses facts, and every extra hop grows the context.

## The Problem

"Who should I page if a checkout dependency breaks?" The answer is spread over six sentences in the documentation:

```
checkout service --depends_on--> inventory service    inventory service <--owns-- warehouse team <--leads-- Mina Shah
checkout service --depends_on--> fraud service        fraud service     <--owns-- risk team      <--leads-- Tom Berg
```

None of those six sentences looks like the question. "Mina Shah leads the warehouse team" shares no words with "page if a checkout dependency breaks".

- **Vector search** finds the first hop (the sentences that mention checkout) and stops.
- **Lesson 5's decomposition** can chain searches, but it costs one model call per hop, and only works if the model plans the right steps.

Many organisational and technical questions have this shape: ownership, dependencies, reporting lines, which policy applies to which product. Their answers are paths. Graphs store paths.

## The Concept

### Text to triples

A **triple** is one fact in the form (subject, relation, object).

| Sentence | Triple |
|----------|--------|
| Mina Shah leads the warehouse team. | (mina shah, leads, warehouse team) |
| The inventory service is owned by the warehouse team. | (warehouse team, owns, inventory service) |
| The checkout service depends on the fraud service. | (checkout service, depends_on, fraud service) |
| The payments team meets on Tuesdays. | *(nothing: no pattern for it)* |

Here, extraction is a list of regular expressions. In practice a model does it, with a schema of allowed relations (Phase 1 · Lesson 6).

Either way, extraction **loses information**. Anything that doesn't fit a relation is gone from the graph. Keep the source sentence id on every triple, so you can get back to the text.

### Graph retrieval

1. **Link.** Find the graph nodes the question mentions (`checkout service`).
2. **Expand.** Collect every triple within k hops, following edges in both directions.
3. **Render.** Give the triples to the model as text, one per line.

### Hops cost context

Each hop adds every neighbour of every node reached so far. In a real graph, popular nodes (a shared library, a large team) have hundreds of edges. Three hops can then reach most of the graph.

Two ways to keep this manageable:

- Restrict which relations you follow, or rank paths.
- Do what Microsoft's GraphRAG does: cluster the graph into communities and pre-write a summary of each. Broad questions are then answered from summaries instead of by walking edges.

## Build It

```bash
cd code
python3 main.py
```

```text
14 sentences -> 13 triples (not extracted: ['The payments team meets on Tuesdays.'])

Q (1 hop): Who leads the payments team?
  linked entities: ['payments team']
  vector top-3  facts on path 1/1   context  3 lines
  vector top-6  facts on path 1/1   context  6 lines
  graph 1 hop   facts on path 1/1   context  2 lines
  graph 2 hops  facts on path 1/1   context  6 lines
  graph 3 hops  facts on path 1/1   context  9 lines

Q (2 hops): Who is the deputy of the payments team lead?
  linked entities: ['payments team']
  vector top-3  facts on path 1/2   context  3 lines
  vector top-6  facts on path 2/2   context  6 lines
  graph 1 hop   facts on path 1/2   context  2 lines
  graph 2 hops  facts on path 2/2   context  6 lines
  graph 3 hops  facts on path 2/2   context  9 lines

Q (3 hops): Who should I page if a checkout dependency breaks?
  linked entities: ['checkout service']
  vector top-3  facts on path 2/6   context  3 lines
  vector top-6  facts on path 2/6   context  6 lines
  graph 1 hop   facts on path 2/6   context  4 lines
  graph 2 hops  facts on path 4/6   context  8 lines
  graph 3 hops  facts on path 6/6   context 12 lines
```

"Facts on path" counts how many of the facts the answer needs are in the context. A fact counts when both of its entities appear on one line.

Read across each block:

- **One hop.** Everything works. A graph adds nothing for direct questions, and it costs you extraction.
- **Two hops.** Vector top-3 misses the deputy. Top-6 happens to include it, because "deputy" is a word in the question. The graph needs 2 hops, because the path has 2 edges.
- **Three hops.** Vector search tops out at 2 of 6, however many results you take. The leaders' sentences don't resemble the question. The graph gets 4 of 6 at two hops and all 6 at three. That costs 12 lines of context, which is 12 of the 13 triples in this small graph. Three hops also pulled in the search service and the growth team, which are irrelevant. On a real graph, this is where the context explodes.

### Step 1: `extract()` and `Graph`

`extract()` tries each pattern and returns a triple or nothing. Active and passive phrasing ("owns" and "is owned by") produce the same triple, so the graph doesn't care how a sentence was written.

`Graph` indexes every triple under both of its nodes, so walks go both ways. From the checkout service you can reach the team that *owns* it.

### Step 2: `link()`

It matches node names in the question, or a node's first word ("mina" finds `mina shah`).

Real entity linking also handles aliases, abbreviations and typos. It is often the weakest step in graph RAG. A question that links to no entity retrieves nothing.

### Step 3: `neighbourhood()`

It works breadth-first. Each hop:

1. Collects all triples touching the current frontier.
2. Moves the frontier to their other ends.

Triples are deduplicated, and each node is visited once.

### Step 4: Ask a real model

```bash
export AGENT_BASE_URL=http://localhost:11434/v1
export AGENT_MODEL=llama3.2
python3 main.py --live
```

For each question, the model answers once from vector top-3, and once from the graph neighbourhood at the question's hop count. Check three things:

1. For the 3-hop question, does it answer "Mina Shah and Tom Berg" from the triples?
2. Does it say what's missing from the vector context, or does it guess?
3. Can it follow `-->` arrows reliably, or would plain sentences ("Mina Shah leads the warehouse team") work better as context?

### Run the tests

```bash
python3 -m unittest -v test_main
```

There are eight tests:

- extraction patterns
- active and passive phrasing giving one triple
- linking, including punctuation
- neighbourhood growth in both directions
- fact coverage
- the 3-hop scoreboard
- every case covered at its hop count
- context growing with hops

## Use It

| Tool | Graph retrieval |
|------|-----------------|
| Microsoft GraphRAG | LLM extraction, community detection, community summaries, local and global search |
| LightRAG | Graph plus vector retrieval at entity and relation level |
| Neo4j + LLM | Store the graph in a graph database; have the model write Cypher, or retrieve neighbourhoods |
| LlamaIndex | `PropertyGraphIndex` with LLM extractors and graph retrievers |
| LangChain | `LLMGraphTransformer` for extraction; graph QA chains |

## Ship It

`outputs/skill-graph-retrieval.md` is a skill that decides whether a corpus needs graph retrieval. If it does, the skill sets up:

- schema-guided extraction with source ids
- entity linking
- relation-filtered neighbourhood retrieval with a hop limit
- a path-coverage test against vector search

## Exercises

1. **Easy.** Add a pattern for "X meets on Y" so no sentence is lost. What relation name would you use, and does it help any question?
2. **Medium.** Make `neighbourhood()` accept a set of allowed relations. For the paging question, which relations are enough, and how many lines does 3 hops take now?
3. **Medium.** Store the source sentence index with each triple, and render the original sentences instead of arrows. Compare the two context formats with `--live`.
4. **Hard.** Replace `extract()` with a model call that returns JSON triples for a fixed list of relations. Run it over the 14 sentences five times. How often does it miss a triple, invent one, or reverse one?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Knowledge graph | "A graph of facts" | Entities as nodes, relations as typed edges, here built from text |
| Triple | "A fact" | (subject, relation, object), the unit a graph stores |
| Entity linking | "Finding the entity" | Mapping words in the question to nodes in the graph |
| k-hop neighbourhood | "Nearby facts" | Every triple reachable within k edges of the linked entities |
| GraphRAG | "Graph-based RAG" | Retrieval over an extracted graph; in Microsoft's version, with community summaries |

## Further Reading

- [Edge et al., From Local to Global: A Graph RAG Approach to Query-Focused Summarization (2024)](https://arxiv.org/abs/2404.16130)
- [Guo et al., LightRAG: Simple and Fast Retrieval-Augmented Generation (2024)](https://arxiv.org/abs/2410.05779)
- [Pan et al., Unifying Large Language Models and Knowledge Graphs: A Roadmap (2023)](https://arxiv.org/abs/2306.08302)
- [Microsoft GraphRAG documentation](https://microsoft.github.io/graphrag/)
