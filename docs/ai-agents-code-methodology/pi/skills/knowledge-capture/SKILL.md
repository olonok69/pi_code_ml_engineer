---
name: knowledge-capture
version: 2026-12-06.3
description: >-
  One-off capture of the durable knowledge this machine holds locally (agent memory, rules and
  plans, session notes, unpublished files, unpushed commits) into the shared record as one file per
  item under data/changes/knowledge/<owner>/. Run once per machine, after day start, when asked to
  "capture my knowledge" or on first adoption of the shared knowledge record.
---

# knowledge-capture — move what this machine knows into the shared record

> **In Pi:** invoke as `/skill:knowledge-capture`. Pi has **no auto-memory**, so the inventory finds
> nothing Pi-specific on its own: list your Pi sources by hand (Step 1). Everything else ports
> unchanged — it is a stdlib Python tool plus the review below.

Tool: `data/changes/tools/knowledge_capture/knowledge_capture.py` in the project repo (course copy:
`examples/methodology/tools/knowledge_capture/`). Item format: `data/changes/knowledge/README.md` in the
project. After this one-off run, `day end` (step 1b) does the same thing daily for that day's work.

**The rule.** Agent memory holds only personal, in-flight working state. Anything durable — a
lesson, a constraint, a design decision, a convention — is written once into the shared record.
Test: would a different person, on a different machine, with a different agent, be worse off
not knowing it? Yes → item. Only matters to my current task → stays local.

## Step 0 — locate, and do a dry run first

```bash
REPO="$(git rev-parse --show-toplevel)"
KC="$REPO/data/changes/tools/knowledge_capture/knowledge_capture.py"
python3 "$KC" owner                       # who you write as (git user.email; KNOWLEDGE_OWNER overrides)
python3 "$KC" machine                     # <machine> in every file name below (file-name-safe form)
python3 "$KC" inventory --dry-run --tool pi
```

Read the per-kind counts aloud. `absent` is normal for a tool you do not use. If a kind you know
you have reads 0, STOP and report it — that is a bug in the inventory, not an empty machine.
Then the full inventory (adds unpublished `data/` files and unpushed commits):

```bash
python3 "$KC" inventory --tool pi
```

`_capture/` holds an inventory (paths + sha256, never contents) and a report skeleton. It is
**never synced** — it names memory files, plans and branches.

## Step 1 — add what the inventory cannot see (Pi)

Ask the user for, and add one source row each (and 1 to `inventoried:`) for:

- `~/.pi/agent/AGENTS.md` and any repo `AGENTS.md` lines written for this machine only (`pi-agents-md:<path>`);
- session notes they keep (`pi-session:<file>`) — Pi sessions are greppable JSONL; read only what the user points at;
- any third-party memory package's store, if one is installed (`pi-memory:<path>`).

## Step 2 — classify every row of the report

Open `_capture/report-<machine>-<date>.md` and fill the `disposition` of **every** row:

| disposition | when | target column |
|---|---|---|
| `personal` | in-flight state, preferences, this machine's setup | empty |
| `already-shared` | the fact is already in a common file (ticket doc, STATUS, PLAYBOOK, SHARP_EDGES, CONVENTIONS, FOLLOWUPS) — check by searching, do not assume | that file's path |
| `promote` | durable, and not in any common file | the item file(s) you write, `;`-separated |
| `publish-needed` | not knowledge but unpublished work: a local-only `data/` file, an unpushed commit | empty — list them to the user at the end |

Classify by **content**, not by file name. One source can yield several items; several sources can yield one.

## Step 3 — write the items

One file per item: `data/changes/knowledge/<owner>/<YYYY-MM-DD>-<slug>.md`, today's date, the
front matter from `knowledge/README.md`, `status: raw`, `origin_tool: pi`, `origin_source` = the
source row, and `domain:`, a list — `[product]` (how the product, its inputs, the platform or the
environments behave), `[methodology]` (how we work: agents, the shared record, gates, process), or
`[product, methodology]` only when a reader of EACH would be worse off without it; `validate` rejects
an item without it. Write the knowledge in plain words: what, why, where it was earned, how to apply.
**No client names** — refer to documents by role. Only ever create or edit files in your own owner folder.

Client names you meet that are not yet in the list: propose them to the user (never write them into
items). Approved ones go one per line into a new file `data/changes/sanitise-names.d/<YYYY-MM-DD>-<machine>.txt`.

## Step 4 — gates (all must pass)

```bash
K="$REPO/data/changes/knowledge/$(python3 "$KC" owner)"
python3 "$KC" verify "$K"/_capture/report-*-"$(date +%F)".md     # counts reconcile
python3 "$KC" validate "$K"
python3 "$KC" names-check "$K" --names "$REPO/data/changes/sanitise-names.d"
```

`verify` fails when a row has no disposition, a `promote`/`already-shared` row has no target, or the
counts do not add up. Fix the report; never edit `inventoried:` to make it pass.

## Step 5 — review with the user

Show the items grouped by type, one line each: title + domain + source. The user approves, edits or
drops — the domain included. Re-run Step 4 after any change. Also list the `publish-needed` rows — the
user decides whether to publish or push them (the agent never pushes a branch).

## Step 6 — record the run and publish

Append one line to `data/changes/knowledge/<owner>/CAPTURES-<machine>.md` (one file per machine):

```
| <date> | <machine> | pi | inventoried N | personal a | already-shared b | promote c | publish-needed d | items written k |
```

Then publish with `/skill:day end` (its preview must list the items and `CAPTURES-<machine>.md`, and
**no** `_capture/` path — if one appears, STOP: the sync scripts on this machine are out of date).
