# MiniSearch v2
**Concurrent Web Crawler & Real-Time Search Engine — built via a multi-agent AI workflow**
ITU — AI Aided Computer Engineering, Homework 2
Berdan Duman — 150210029

---

## What this project is

MiniSearch v2 is the same end-product as Project 1 — a Python-stdlib web crawler + real-time search engine with a live web dashboard — but the **build process** was reorganised around a team of specialised AI agents coordinated by a human engineer.

The code runs exactly as before. What changed is how the code was produced and documented:

- The PRD (`product_prd.md`) is written to be consumed by AI agents, not just humans.
- Each major subsystem (crawler, indexer, search, UI, QA) has a dedicated agent with a narrow charter.
- Every agent's role, prompt template, inputs, outputs, and hand-off contract is captured in `/agents/*.md`.
- The collaboration pattern — who talks to whom, how conflicts are resolved, how the human stays in the loop — is described in `multi_agent_workflow.md`.

## Requirements

- Python 3.9+
- Flask (only external dependency)

```bash
git clone <repo-url>
cd minisearch-main-4
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## Running

```bash
python3 app.py
# Open http://localhost:5000
```

## Usage

1. Enter a seed URL and pick depth/workers/rate.
2. Click **▶ Start** — crawler begins immediately.
3. Search from the search box **while the crawler is still running**.
4. Click **▼ Details** to inspect logs, frontier queue, and visited URLs.
5. Click **■ Stop** — state is saved to disk.
6. Click **▶ Resume** — crawler picks up exactly where it left off.
7. Click **✕ Clear** — stop everything, delete storage.

### Parameters

| Parameter | Default | Meaning |
|-----------|---------|---------|
| Seed URL | — | Starting point for the crawl (the `origin`) |
| Depth (k) | 2 | Max hops from origin |
| Workers | 5 | Concurrent fetcher threads |
| Rate/s | 2 | Requests per second per worker |
| Max Queue | 500 | Frontier size cap — back-pressure triggers when full |
| Max URL | 200 | New URLs per session (0 = unlimited) |

## Architecture (runtime)

```
app.py          →  Flask web server, SSE dashboard, REST API
crawler.py      →  Crawler, InvertedIndex, HTMLParser (all stdlib)
storage/
  crawlers/{id}/
    index.json    ← page contents (inverted index rebuilt on load)
    state.json    ← visited set + frontier queue
    logs.jsonl    ← per-URL crawl log
  shared/
    {domain}.json ← cross-session visited coordination
```

### Key design decisions (runtime)

- **Back-pressure** — `queue.Queue(maxsize=N)`; `put_nowait()` drops new URLs silently when full. The dashboard shows queue fill as a progress bar that turns red when throttled.
- **Thread safety** — `threading.RLock` guards the inverted index; a separate `Lock` guards the visited set.
- **Concurrent search** — the search engine reads the live index under the same RLock that writers use; new pages become searchable the instant they are indexed.
- **Native parsing** — `urllib.request` + `html.parser`. No Scrapy, BeautifulSoup, requests, lxml, or any high-level crawl library.
- **Inverted index scoring** — URL match +10, title match +5, body frequency +1/occurrence. Multi-token queries rank by coverage (matched / total tokens), then score.
- **Persistence** — `index.json` + `state.json` per session; resume from exact checkpoint.
- **Cross-session dedup** — when multiple crawlers run on the same domain, they share a visited set so the same URL is never fetched twice.

## How the project was built (multi-agent)

The headline difference from Project 1 is in `multi_agent_workflow.md` and `/agents/`. In short:

1. The human engineer (Orchestrator-in-chief) wrote the PRD and seeded each agent with its charter.
2. An **Orchestrator Agent** turned the PRD into a task DAG and distributed work.
3. Specialist agents (**Crawler**, **Indexer**, **Search**, **Platform/UI**, **QA**) produced designs and code for their subsystem.
4. Hand-offs were contract-based — each agent consumed a previous agent's output through a pinned interface (e.g., `InvertedIndex.add_page()`, `InvertedIndex.search()`).
5. The **QA & Reviewer Agent** ran edge-case scenarios and validated PRD coverage.
6. The human made the final decision at each design fork and merged the outputs.

See `/agents/` for per-agent system prompts, inputs/outputs, and acceptance criteria. See `multi_agent_workflow.md` for the interaction diagram and the decision log.

## API endpoints (runtime)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/start` | Start a crawl session |
| POST | `/stop` | Stop a session (state persisted) |
| POST | `/resume` | Resume a stopped session |
| POST | `/clear` | Stop all, wipe storage |
| POST | `/search` | Query the live index |
| GET | `/stream` | SSE metrics stream |
| GET | `/crawler/{id}/logs` | Per-URL crawl log |
| GET | `/crawler/{id}/queue` | Current frontier snapshot |
| GET | `/crawler/{id}/visited` | Visited URL list |
| GET | `/shared/visited` | Cross-session visited sets by domain |

## Requirements coverage

| Requirement | Status |
|------------|--------|
| `index(origin, k)` — recursive crawl to depth k | ✅ |
| Never crawl the same page twice | ✅ |
| Bounded queue / back-pressure | ✅ |
| Native `urllib` + `html.parser` only | ✅ |
| `search(query)` returns `(url, origin, depth)` | ✅ |
| Search works while indexing is active | ✅ |
| Thread-safe shared state | ✅ |
| Live UI with progress / queue / back-pressure | ✅ |
| Resume after interruption | ✅ (bonus) |
| Multi-agent build workflow documented | ✅ |
