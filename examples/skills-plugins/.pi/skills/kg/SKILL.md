---
name: kg
description: >-
  History-first ticket knowledge-graph lookup. Use at session start or whenever
  orienting on a bug/area — before grepping data/changes/. Surfaces related
  prior tickets and danger zones from the graphify-built index (or STATUS fallback).
version: 2026-12-06.3
---

# kg — ticket knowledge graph query

> **In Pi:** invoke as `/skill:kg <ticket|topic>`, or let the model auto-load it at the orient stage. Ports
> **unchanged** — it is deterministic scripts over `graph.json`, no agent step.

## When to use

- Stage **1 Orient** of the methodology.
- User mentions a ticket id, symptom area, extractor, or “have we seen this before?”.
- Before broad reads under `data/changes/`.

## Procedure

1. If the repo has knowledge-graph scripts (often under `docs/knowledge-graph/` or `data/knowledge-graph/`), run the local query helper, e.g.:

```bash
# Adjust path to the real script in this repo
./docs/knowledge-graph/kg_query.sh "<ticket-or-topic>"       # neighbours (explain)
./docs/knowledge-graph/kg_query.sh "<A>" "<B>"              # shortest path between two tickets/topics
./docs/knowledge-graph/kg_query.sh find <substring>         # discover exact node names
```

If a topic resolves to the wrong node, run `find <substring>` to get the exact node id, then re-query.

On Windows PowerShell, prefer the same script via `bash`/`wsl` if that is how the project runs it.

2. Read **only** the files/nodes the query says to read (related tickets + sharp-edge / danger zone).
3. Also check live state: `git branch -a`, `gh pr list` (status-first).
4. Summarize for the human: prior art, locked invariants, suggested base branch — **do not start coding**.

## Requirements and freshness

- `kg_query.sh` needs a **Python 3.10+** that can `import graphify` (pin the interpreter in
  `graphify-out/.graphify_python`; never a bare `pip install` into the system Python — PEP 668 refuses it).
  Without it the script exits with *"graphify package not importable"*; `find` mode still works (plain python3).
- **Freshness:** the graph is only as current as the last refresh. A ticket filed this week may not be a node yet —
  say so if a lookup for a recent ticket comes up empty. Graph missing or stale → pull first (`/skill:day start`);
  still stale → file a request (`kg_refresh.sh request "<why>"`) and push. Only the **publisher** rebuilds
  (`/skill:kg-refresh`, whose extraction step stays in Claude Code — Pi has no subagents).
- Node labels can carry client names → the graph stays internal, under the gitignored `data/`.

## Fallback (no graph)

If query tools/artifacts are missing:

1. Search `data/changes/STATUS.md` for the topic / symptom terms.
2. Open the newest matching `data/changes/<id>/<id>.md`.
3. Skim `data/changes/SHARP_EDGES.md`.
4. Use `git log --oneline -- <paths>` for file-overlap history.

State clearly that you used the fallback.

## Output format

```text
KG / history-first
- Query: …
- Related tickets: …
- Danger zones / sharp edges: …
- Live status (branch/PRs): …
- What to read next: …
- Recommendation: (base / constraints / whether to proceed to triage)
```
