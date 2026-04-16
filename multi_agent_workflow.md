# Multi-Agent Workflow
## How MiniSearch v2 was designed, built, and reviewed by a team of AI agents

**Student:** Berdan Duman — 150210029
**Course:** ITU AI Aided Computer Engineering — Homework 2

---

## 1. Philosophy

The assignment does not require the **runtime** to be multi-agent. It requires the **development process** to demonstrate clear multi-agent collaboration. Accordingly, MiniSearch v2's agents are **build-time collaborators** — each is given a narrow charter, a pinned interface it consumes from upstream agents, and a pinned interface it produces for downstream agents. The human engineer is the system architect, the final decision-maker, and the integrator of last resort.

This choice is deliberate:

- A runtime multi-agent system for a crawler would be over-engineered at this scale.
- A build-time multi-agent workflow produces clean subsystem boundaries (each agent's output tends to become a module), which directly improves testability and future horizontal scaling — see `recommendation.md`.
- It lets each agent be evaluated on a small, concrete surface (its charter), which is a much cleaner evaluation than "did the whole thing work?".

---

## 2. Agents at a glance

| # | Agent | Charter | Primary output |
|---|-------|---------|---------------|
| 1 | **Orchestrator** | Decomposes the PRD, assigns work, resolves conflicts, keeps the decision log | Task DAG, integration plan |
| 2 | **Crawler Engineer** | URL frontier, worker pool, fetcher, back-pressure, rate-limiting | `crawler.py` — `Crawler` class |
| 3 | **Indexer Engineer** | Inverted index, tokenizer, stop-word filter, scoring | `crawler.py` — `InvertedIndex` class |
| 4 | **Search Engineer** | Query engine, multi-token ranking, concurrent-safe reads | `InvertedIndex.search()` + API wiring |
| 5 | **Platform / UI Engineer** | Flask app, REST, SSE dashboard, persistence | `app.py`, dashboard HTML/JS |
| 6 | **QA & Reviewer** | Edge cases, thread-safety audit, PRD coverage, test scenarios | Review notes, test plan |

Each agent has a dedicated charter file under `/agents/` that captures its system prompt, inputs, outputs, and acceptance criteria.

---

## 3. Interaction pattern

The workflow is **plan → parallel fan-out → converge → review**, repeated per milestone:

```
                         ┌──────────────┐
                         │   Human      │
                         │ (architect,  │
                         │  decider)    │
                         └──────┬───────┘
                                │ PRD
                                ▼
                      ┌─────────────────┐
                      │  Orchestrator    │
                      │  (task DAG,      │
                      │   conflict res.) │
                      └──┬────────┬──────┘
                         │        │
          ┌──────────────┘        └──────────────┐
          │                                      │
          ▼                                      ▼
 ┌──────────────────┐                 ┌────────────────────┐
 │ Crawler Engineer │                 │ Indexer Engineer    │
 │  (frontier, pool,│   pinned IFC    │  (InvertedIndex,    │
 │   fetcher, BP)   │ ──────────────► │   add_page, search) │
 └────────┬─────────┘                 └──────────┬──────────┘
          │                                      │
          │                                      ▼
          │                            ┌────────────────────┐
          │                            │ Search Engineer     │
          │                            │ (ranking, stop-word │
          │                            │  filter, triples)   │
          │                            └──────────┬──────────┘
          │                                       │
          └──────────────────────┬────────────────┘
                                 ▼
                      ┌────────────────────────┐
                      │ Platform / UI Engineer │
                      │ (Flask, SSE, persist)  │
                      └───────────┬────────────┘
                                  │
                                  ▼
                      ┌────────────────────────┐
                      │  QA & Reviewer         │
                      │  (edge cases, audit)   │
                      └───────────┬────────────┘
                                  │
                                  ▼
                              Human reviews,
                              merges, ships
```

Hand-offs are **contract-based**: each agent is given the exact signature of the method or class it may call. That is what keeps a fan-out parallel — no agent has to wait for another's implementation, only its contract.

---

## 4. Contracts between agents

| Upstream → Downstream | Pinned contract |
|-----------------------|-----------------|
| Indexer → Crawler | `InvertedIndex.add_page(url, title, body, origin_url, depth)` |
| Indexer → Search | `InvertedIndex.search(query: str) -> list[result]` (guarded by RLock) |
| Crawler → Platform | `Crawler.start() / stop() / resume() / status() / queue_snapshot()` |
| Search → Platform | REST: `POST /search {query}` returns JSON results |
| All → Platform | SSE metrics contract: `{processed, queued, visited, errors, backpressure}` |
| All → QA | Each agent produces test hooks + a list of invariants it claims to preserve |

Because contracts are pinned before implementation, the agents can work in parallel and still integrate cleanly at the merge point.

---

## 5. Prompts (abbreviated)

Each agent is driven by a system prompt that names its charter, its pinned contracts, and its acceptance criteria. Full prompts live in `/agents/`. Shortened shape:

```
You are the <AGENT_NAME>.
Scope: <one-sentence charter>
You may touch only: <files/modules>
You consume: <pinned upstream contracts>
You produce: <pinned downstream contracts>
Constraints: <native stdlib only, thread-safety rules, performance budget>
Definition of done: <bulleted acceptance criteria>
When uncertain about a design choice, propose 2 options with trade-offs; do not pick.
```

The "propose 2 options, do not pick" rule is deliberate — final design choices remain with the human.

---

## 6. Sample interactions (illustrative)

### 6.1 Indexer ↔ Search, resolving the lock contract
- **Indexer Engineer** proposes: `RLock`, writes are append-only, reads iterate posting lists under the lock.
- **Search Engineer** asks: "Can I hold the lock across a multi-token rank to avoid torn reads?"
- **Orchestrator** flags the risk — holding the lock during ranking stalls writers.
- **Human decision:** copy out the posting-list references under the lock (O(tokens)), release the lock, rank in the clear.
- Recorded in decision log as **D-03**.

### 6.2 Crawler ↔ Platform, back-pressure semantics
- **Crawler Engineer** proposes: `queue.Queue(maxsize=N)` + `put_nowait` (drop on full).
- **Platform Engineer** asks: "How should the dashboard tell the user the queue is saturated?"
- **Agreement:** the metrics stream emits `backpressure: bool` derived from `queue.qsize() / maxsize >= 0.95`.
- Recorded as **D-07**.

### 6.3 QA → everyone, edge cases
- **QA & Reviewer** generates a scenario list: redirect loops, `mailto:` links, non-HTML `Content-Type`, self-referencing anchors (`#`), malformed HTML, very large pages, slow servers (timeout path), 403/429 rate-limited responses.
- Each owner is asked to show which code path handles which scenario; gaps become tickets.

---

## 7. Decision log (excerpt)

| ID | Decision | Rationale |
|----|----------|-----------|
| D-01 | Use `threading`, not `asyncio` | I/O-bound workload; simpler; sufficient at target scale |
| D-02 | Back-pressure by drop, not block | Blocking the producer stalls workers; dropping only costs discoverability |
| D-03 | Copy posting refs out of lock, rank outside | Short critical sections; writers not stalled by ranking |
| D-04 | URL match weighted 10× body token | URL path is a near-deterministic topic signal |
| D-05 | Stop words filtered at index time, not just query time | Smaller index; faster search |
| D-06 | Persist `index.json` and `state.json` separately | Allows index to accumulate across sessions |
| D-07 | Back-pressure surfaced as a boolean + queue-fill ratio | One flag for UI colour, one number for the progress bar |
| D-08 | `search()` returns triples from public API; UI gets richer shape internally | Assignment compliance + useful UX |
| D-09 | Shared visited map per domain, not per session | Prevents duplicate fetches across parallel sessions |
| D-10 | Build-time multi-agent, not runtime | Right tool for the scale; still informs service decomposition later |

---

## 8. Evaluating the agents

Each agent is evaluated on:

1. **Charter fidelity** — did the agent stay within its scope? (Reviewer + human.)
2. **Contract compliance** — did the produced API match the pinned contract? (QA.)
3. **PRD coverage** — does the subsystem satisfy every requirement tagged to it? (QA.)
4. **Code quality inside its files** — naming, locking discipline, no hidden state, no high-level libraries. (Reviewer.)
5. **Proposal discipline** — when uncertain, did the agent offer options rather than picking unilaterally? (Human.)

The acceptance bar was: QA signs off, Reviewer approves, and the human can explain every non-obvious line.

---

## 9. On search while indexing is active — and how this workflow supports it

The requirement that search must work *during* indexing is the single most design-shaping constraint in the PRD, and it's where the multi-agent decomposition earns its keep:

- **Indexer Engineer** owns the append-only invariant on the posting lists.
- **Search Engineer** owns the short-critical-section read pattern.
- These two agents share a single pinned contract (`InvertedIndex` with `RLock`), so neither can break the other's invariant without updating the contract — which routes through the Orchestrator.

The payoff: when someone later asks *"can we make the index distributed?"*, the answer is scoped to the Indexer Engineer's charter, and the Search Engineer's contract changes only if the read shape changes. That is the same reason production teams separate write and read paths.

---

## 10. Resumability & partial-failure story

- **Crawler Engineer** owns `state.json` (visited + frontier).
- **Indexer Engineer** owns `index.json` (page contents).
- **Platform Engineer** owns the orchestration: on stop, both are flushed; on resume, the same `Crawler` object is rehydrated from both files and restarted.

Splitting the persistence responsibilities across two agents forced us to keep the on-disk schemas narrow and separable — which is why the index can be loaded without the frontier and vice versa, and why a future rewrite that moves state to Redis/PostgreSQL can move the two tables independently.

---

## 11. What I'd do differently

- **Add a Security/Politeness agent.** In v2 this was folded into Crawler Engineer; for production it deserves its own charter (`robots.txt`, per-domain budgets, circuit breakers).
- **Have QA run continuously, not just at the end.** In this project QA ran per milestone; in a longer project it should be permanent CI.
- **Introduce an Evaluator agent** that grades outputs against the PRD using structured rubrics, not just free-form review notes.

---

## 12. Files in this repo

```
product_prd.md         ← this build's PRD, consumable by AI agents
readme.md              ← runtime usage + where to find the workflow docs
recommendation.md      ← production deployment plan
multi_agent_workflow.md← this file
agents/
  orchestrator.md      ← Orchestrator charter + prompt
  crawler_engineer.md  ← Crawler Engineer charter + prompt
  indexer_engineer.md  ← Indexer Engineer charter + prompt
  search_engineer.md   ← Search Engineer charter + prompt
  platform_engineer.md ← Platform / UI Engineer charter + prompt
  qa_reviewer.md       ← QA & Reviewer charter + prompt
```
