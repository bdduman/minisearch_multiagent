# Product Requirements Document
## MiniSearch v2 — Web Crawler & Search Engine (Built via Multi-Agent AI Workflow)
**Course:** ITU AI Aided Computer Engineering — Homework 2
**Student:** Berdan Duman — 150210029
**Date:** April 2026
**Version:** 2.0

---

## 1. Overview

MiniSearch v2 delivers the same functional product as Project 1 — a concurrent web crawler and real-time search engine built from Python's standard library — but its **development process** is the deliverable. The codebase is designed, decomposed, and produced by a coordinated set of AI agents, each with a narrow responsibility. A human engineer acts as orchestrator and final decision-maker. This PRD is written to be consumable by those agents as the authoritative source of truth.

The end-user-visible artifact is identical to Project 1: a local web dashboard that starts/stops crawls, shows live metrics (queue depth, back-pressure, processed URLs, errors), and serves search queries concurrently with active indexing. The novelty is **how** the system was built, documented in `multi_agent_workflow.md`.

---

## 2. Goals & Non-Goals

### Goals
- Crawl from a seed URL to depth **k**, never visiting the same URL twice.
- Support concurrent search while indexing is active — new documents appear in results as they are indexed, with no restart.
- Apply controlled back-pressure (bounded queue, per-worker rate limit) so the system degrades gracefully under load.
- Use **language-native** facilities (`urllib.request`, `html.parser`, `threading`, `queue.Queue`) for the core work; no high-level crawl/index libraries.
- Provide a **UI/CLI** to initiate indexing, run searches, and inspect live state (progress, queue depth, back-pressure status).
- Persist state so the system can be **resumed after interruption** without re-crawling (bonus).
- Build the project through a **multi-agent AI workflow** — documented agents, prompts, hand-offs, and decisions.

### Non-Goals
- JavaScript-rendered pages (SPAs).
- Distributed / multi-machine crawling (single-machine scope; scale is addressed in `recommendation.md`).
- Full `robots.txt` compliance (acknowledged, deferred).
- High-level libraries (Scrapy, BeautifulSoup, Elasticsearch, Solr).
- An agent runtime in production — the multi-agent workflow is a **build-time** process, not a runtime architecture requirement.

---

## 3. Public API Contract

The two contract methods the assignment requires:

### `index(origin: str, k: int) -> CrawlSessionId`
Initiate a web crawl starting at `origin` to maximum depth `k` (number of hops from `origin`). Must:
- Track visited URLs in a thread-safe set so the same URL is never crawled twice **within a session** and — where applicable — across sessions on the same domain.
- Apply back-pressure via a bounded URL frontier. When full, new URL enqueue attempts are dropped silently (never block the workers).
- Run asynchronously; return a session identifier the caller can use to monitor progress and to stop/resume.
- Be safe to call while a previous indexer session is still running.

### `search(query: str) -> list[tuple[str, str, int]]`
Return `(relevant_url, origin_url, depth)` triples for every indexed page relevant to the query.
- Must be callable **while indexing is active**. Results reflect whatever has been indexed **at the moment of the call**.
- Reads are guarded by a reader-compatible lock (`threading.RLock`) so they never block writers catastrophically nor observe torn state.
- Relevancy = (a) URL-path token match (+10), (b) title match (+5), (c) body token frequency (+1 per occurrence). Multi-token queries rank first by token coverage, then by score.
- The public return type is the triple the assignment requires; the UI may expose a richer shape `(url, origin, depth, title, score)` internally for ranking and display.

---

## 4. Functional Requirements

### 4.1 Indexer

| ID | Requirement | Priority |
|----|-------------|----------|
| F-01 | Accept `origin`, `k` (depth), and optional knobs: `workers`, `rate_limit`, `max_queue`, `max_urls` | P0 |
| F-02 | Crawl recursively from seed to depth `k` | P0 |
| F-03 | Track visited URLs in a thread-safe set; never visit the same URL twice | P0 |
| F-04 | Fetch HTML using `urllib.request` only | P0 |
| F-05 | Parse links and titles using `html.parser` (stdlib) | P0 |
| F-06 | Per-worker rate limit to cap requests/second | P1 |
| F-07 | Back-pressure: bounded `queue.Queue`; drop excess URLs with `put_nowait` | P0 |
| F-08 | Record `url`, `title`, `body`, `origin_url`, `depth` per page | P0 |
| F-09 | Support multiple concurrent crawl sessions | P1 |
| F-10 | Share the visited set across sessions on the same domain | P1 |
| F-11 | Bound per-session work by `max_urls` (0 = unlimited) | P1 |

### 4.2 Search

| ID | Requirement | Priority |
|----|-------------|----------|
| S-01 | Search must run while indexing is active | P0 |
| S-02 | Return `(url, origin_url, depth)` triples — assignment contract | P0 |
| S-03 | Score = URL +10, title +5, body +1/occurrence | P1 |
| S-04 | Rank multi-token queries by coverage first, then by total score | P1 |
| S-05 | Filter common English stop words at index and query time | P1 |
| S-06 | All index reads/writes guarded by `threading.RLock` | P0 |

### 4.3 Persistence (bonus)

| ID | Requirement | Priority |
|----|-------------|----------|
| P-01 | On stop, save `index.json` (page contents) | P2 |
| P-02 | On stop, save `state.json` (visited set + frontier) | P2 |
| P-03 | On resume, restore exactly where the crawler left off | P2 |
| P-04 | Per-URL crawl log as `logs.jsonl` for observability | P2 |

### 4.4 UI / CLI

| ID | Requirement | Priority |
|----|-------------|----------|
| D-01 | Live dashboard: processed, queue depth, visited, errors, index size | P0 |
| D-02 | Back-pressure indicator (queue fill %) with visual cue when throttled | P0 |
| D-03 | Search box usable while crawl runs | P0 |
| D-04 | Controls: Start, Stop, Resume, Clear | P1 |
| D-05 | Detail view per session: crawl log, frontier contents, visited list | P1 |
| D-06 | All URLs are clickable links | P2 |

---

## 5. Non-Functional Requirements

| Category | Requirement |
|----------|-------------|
| **Concurrency** | `threading.Lock`, `threading.RLock`, `queue.Queue` on all shared state |
| **Performance** | Worker count configurable (default 5); I/O-bound workload — threads are sufficient |
| **Reliability** | HTTP 4xx/5xx, SSL, timeout, malformed HTML — logged and skipped, never crash |
| **Portability** | Python 3.9+; single external dependency: `flask` (for the dashboard) |
| **Observability** | Per-URL JSONL log; SSE metrics stream; inspectable queue and visited set |
| **Recoverability** | State is serialised to disk on stop and rehydrated on resume |

---

## 6. Concurrency & "Search-While-Indexing" Design

The assignment specifically asks how search can be served while the indexer is active. The design:

- A single `InvertedIndex` object lives in-process. Writers (workers) call `add_page()`; readers (search) call `search()`.
- The index uses `threading.RLock`. Writes are short (append to token → entries lists); reads iterate the same structures under the lock.
- The inverted-index map is only ever **appended** to during a session (no entry deletion), so readers holding the lock briefly see a consistent snapshot.
- Search returns whatever tokens are present at query time. A freshly indexed page becomes searchable the instant `add_page()` returns.
- The workers and the Flask search handler run in the same process but on different threads; the GIL does not hurt throughput because the bottleneck is the network.

The same property falls out naturally when the indexer is designed as an **append-only write path** and search as a **point-in-time reader** — a pattern worth preserving in any future distributed rewrite.

---

## 7. Multi-Agent Build Process (summary — full detail in `multi_agent_workflow.md`)

The project is built by the following agents, each with a narrow charter and a well-defined hand-off contract:

| Agent | Responsibility |
|-------|---------------|
| **Orchestrator** | Decomposes this PRD, assigns tasks, integrates outputs, resolves conflicts |
| **Crawler Engineer** | Designs the URL frontier, worker pool, fetcher, back-pressure logic |
| **Indexer Engineer** | Designs the inverted index, tokenizer, stop-word filter, scoring |
| **Search Engineer** | Designs the query engine, multi-token ranking, concurrent-safe reads |
| **Platform/UI Engineer** | Designs the Flask app, SSE dashboard, REST endpoints, persistence |
| **QA & Reviewer** | Writes edge-case tests, reviews diffs, validates PRD coverage |

The human engineer is the final design authority. See `multi_agent_workflow.md` for prompts, interaction patterns, and the decision log.

---

## 8. Milestones

| Phase | Content |
|-------|---------|
| M0 | PRD review by all agents; Orchestrator publishes task decomposition |
| M1 | Crawler core: queue, workers, fetcher, back-pressure (Crawler Engineer) |
| M2 | Inverted index, tokenizer, scoring (Indexer Engineer) |
| M3 | Concurrent search, multi-token ranking (Search Engineer) |
| M4 | Flask dashboard, SSE, REST (Platform Engineer) |
| M5 | Persistence: save/resume (Platform Engineer) |
| M6 | Multi-session + shared visited dedup (Crawler Engineer) |
| M7 | QA pass: edge cases, thread-safety audit, PRD coverage review (QA) |
| M8 | Documentation: readme, recommendation, workflow writeup |

---

## 9. Success Criteria

- [x] `index(origin, k)` crawls to depth k with no duplicate visits.
- [x] `search(query)` returns `(url, origin, depth)` triples while indexing runs.
- [x] Back-pressure never crashes the system — only slows it.
- [x] Shared state is race-free under concurrent worker + search load.
- [x] A stopped crawler can be resumed from the exact checkpoint.
- [x] The dashboard shows live indexing state and accepts search queries.
- [x] Every agent's charter, prompt, and output is documented.

---

## 10. Out of Scope (Future Work)

- PageRank / link-graph scoring.
- TF-IDF or BM25 ranking.
- JavaScript rendering.
- Distributed crawling — addressed in `recommendation.md`.
- `robots.txt` compliance and per-domain politeness budgets (acknowledged, deferred).
- Full-text engine integration (Elasticsearch/Solr).
