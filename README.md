# Pi — A course in three parts (deck + guides)

> 🇪🇸 **Versión en español:** [`README_ES.md`](./README_ES.md) · [`GUIA_PRESENTACION.md`](./GUIA_PRESENTACION.md) ·
> [`GUIA_TECNICA.md`](./GUIA_TECNICA.md) · [`DEMO_RUNBOOK_ES.md`](./DEMO_RUNBOOK_ES.md). The deck is English only.

> **The Pi volume of a course series.** Same course, same method, different tool:
>
> | Volume | Tool | Folder |
> |---|---|---|
> | 1 | Claude Code | [`../claude_code_ml_engineer`](https://github.com/olonok69/claude_code_ml_engineer/blob/master/README_EN.md) |
> | 2 | Cursor | [`../cursor_code_ml_engineer`](https://github.com/olonok69/cursor_code_ml_engineer/blob/main/README_EN.md) |
> | 3 | **Pi** | this repo |
> | 4 | GitHub Copilot | [`../copilot_code_ml_engineer`](https://github.com/olonok69/copilot_code_ml_engineer/blob/main/README.md) |
> | 5 | Codex CLI | [`../codex_code_ml_engineer`](https://github.com/olonok69/codex_code_ml_engineer/blob/main/README.md) |
> | 6 | OpenClaw | [`../openclaw_code_ml_engineer`](https://github.com/olonok69/openclaw_code_ml_engineer/blob/main/README.md) |
>
> Links to sibling volumes assume the folders sit side by side.

Material for a **course/workshop** on **Pi** — the minimal terminal coding agent (`pi`, npm package
`@earendil-works/pi-coding-agent`, formerly `badlogic/pi-mono`). A single presentation (`.pptx`) with
**three distinct parts**, two written guides, a demo runbook, and real, runnable examples. Aimed at
**developers**. Every Pi claim was checked against **Pi 1.3.0 on 17 October 2026** and is traceable to
[`docs/research/PI_FINDINGS_2026-10-17.md`](./docs/research/PI_FINDINGS_2026-10-17.md); the delta to **Pi 1.5.0**
was re-checked on **6 November 2026** ([`docs/research/PI_UPDATE_2026-11-06.md`](./docs/research/PI_UPDATE_2026-11-06.md)).

Why Pi is an interesting third volume: Claude Code and Cursor ship permission prompts, subagents and plan
mode as product features. Pi deliberately **doesn't** ("What we didn't build": no permission popups, no
sub-agents, no plan mode) and hands you a TypeScript extension API instead. Porting the methodology to Pi
separates what was **discipline** from what was **product convenience**.

- **Part 1 — Pi:** install, auth and modes (interactive, print `-p`, JSON, RPC, SDK) · providers and
  models · **local models on a 4 GB GPU** (llama.cpp router built in, Ollama / LM Studio, Qwen3.5-4B) · memory (`AGENTS.md` walk-up, `AGENTS.override.md`, `CLAUDE.md` fallback, `SYSTEM.md` /
  `APPEND_SYSTEM.md` — no nested-subdir loading, no scoped rules, no `@imports`) · permissions (none by
  design → trust, `--tools`, extensions, containers) · sessions (tree JSONL, `/tree` `/fork` `/clone`
  `/export` `/share`) · context window + compaction · prompt caching · **MCP (built in since 0.99)** ·
  skills (`/skill:name`), prompt templates and packages · subagents (not built in) · **extensions as
  hooks** · automation (print/JSON/RPC/SDK in CI and their gotchas).
- **Part 2 — The methodology (tool-agnostic):** the real 11-stage workflow with gates · tool prevalence
  (CodeGraph, Serena, oracles) · the five-check outbound gate · the transfer — **from Claude Code to Pi**
  ([`PI_ADAPTATION.md`](./docs/ai-agents-code-methodology/PI_ADAPTATION.md) + a ready-to-copy
  [`pi/`](./docs/ai-agents-code-methodology/pi/) surface) · machine sync **and the shared engineering
  record over S3**.
- **Part 3 — The ticket knowledge graph:** the same case built with **graphify** — corpus with manifest,
  `kg-refresh` pipeline, zero-LLM `kg` query, the real graph (507 nodes · 35 communities, pseudonymised).
  The `kg` skill works in Pi unchanged; `kg-refresh` needs subagents for its extraction step (extension,
  or keep that step in Claude Code).

## Contents

| File | What it is |
|---|---|
| [`SPEAKER_GUIDE.md`](./SPEAKER_GUIDE.md) · ES [`GUIA_PRESENTACION.md`](./GUIA_PRESENTACION.md) | Speaker guide: narrative per slide + closing one-liners 🗣️ + links to the code. |
| [`TECHNICAL_GUIDE.md`](./TECHNICAL_GUIDE.md) · ES [`GUIA_TECNICA.md`](./GUIA_TECNICA.md) | Copy-paste implementation reference (configs, commands, code), sections 1–16 + the **Claude Code → Cursor → Pi** equivalence table. |
| [`DEMO_RUNBOOK.md`](./DEMO_RUNBOOK.md) · ES [`DEMO_RUNBOOK_ES.md`](./DEMO_RUNBOOK_ES.md) | Live-demo cheatsheet: preflight, command per slide, timings, common failures. |
| [`presentation/Pi_Presentation.pptx`](./presentation/) | The deck (16:9, 37 slides), same visual system as the sibling decks. |
| [`presentation/build_pptx_pi.py`](./presentation/build_pptx_pi.py) | Generator for the deck (regenerable). |
| [`AGENTS.md`](./AGENTS.md) + [`.pi/`](./.pi/) | This repo's own Pi surface: lean orientation, live skills, the git-gate extension, MCP. |
| [`examples/`](./examples/) | Real artifacts adapted for Pi, grouped by course section. |
| [`docs/`](./docs/) | **Reference**: the methodology pack (with the Pi adaptation), the knowledge graph, sync runbooks, and the research notes. |

### Naming choices (English first, Spanish copies)

The Claude Code and Cursor volumes are Spanish originals plus `_EN` copies. **This volume is written in English
first**, so the English files use plain names; the four main documents also have **Spanish copies** (since
2026-11-06). The deck and the `examples/` / `docs/` material are **English only** (exception:
[`examples/local-models/README_ES.md`](./examples/local-models/README_ES.md)).

| Sibling volumes (ES / EN) | This volume (EN / ES) |
|---|---|
| `README.md` / `README_EN.md` | `README.md` / `README_ES.md` |
| `GUIA_TECNICA.md` / `GUIA_TECNICA_EN.md` | `TECHNICAL_GUIDE.md` / `GUIA_TECNICA.md` |
| `GUIA_PRESENTACION.md` / `GUIA_PRESENTACION_EN.md` | `SPEAKER_GUIDE.md` / `GUIA_PRESENTACION.md` |
| `DEMO_RUNBOOK.md` / `DEMO_RUNBOOK_EN.md` | `DEMO_RUNBOOK.md` / `DEMO_RUNBOOK_ES.md` |
| `ejemplos/` (`metodologia_en/`) | `examples/` (`methodology/`) |
| `presentacion/` | `presentation/` |
| `Cursor_Presentacion_EN.pptx` | `Pi_Presentation.pptx` |

## Examples (by course section)

**Part 1:**
- [`examples/local-models/`](./examples/local-models/) — **local models on a 4 GB GPU**: llama.cpp router preset (Qwen3.5-4B), Ollama/LM Studio `models.json`, per-model compaction/thinking settings, agent and server comparison, and a no-GPU rehearsal script `verify/run.sh` (§01, slide 6).
- [`examples/agents-md/`](./examples/agents-md/) — two-tier `AGENTS.md`, `AGENTS.override.md`, `APPEND_SYSTEM.md` (§02).
- [`examples/permissions/`](./examples/permissions/) — no allowlist by design: trust, `--tools` / `defaultTools`, containers, `settings.json.example` (§02).
- [`examples/context/`](./examples/context/) — compaction, `/compact`, `/tree`, lean levers (§03).
- [`examples/prompt-caching/`](./examples/prompt-caching/) — the caching mechanism (Anthropic API demo) + what Pi controls (§03).
- [`examples/mcp/`](./examples/mcp/) — `mcp.json` with `exposure` / `toolExposure` (§04).
- [`examples/skills-plugins/`](./examples/skills-plugins/) — skills under `.pi/skills/` incl. the real project's `day`, `kg`, `atlassian` (read-only Jira/Confluence) `evidence` (read-only run evidence) and `preview` (local before/after in the real preview page); their tools are in [`examples/methodology/tools/`](./examples/methodology/tools/) (§05).
  **Live in this repo:** [`.pi/skills/`](./.pi/skills/) (`audit`, `audit-python`, `deploy-staging`).
  **Demo targets:** [`ex_npm/`](./ex_npm/) (`/skill:audit`) · [`ex_app/`](./ex_app/) (`/skill:audit-python`) · [`ex_staging/`](./ex_staging/) (`/skill:deploy-staging`).
- [`examples/subagents/`](./examples/subagents/) — read-only agent files for the subagent example extension + the extension-vs-parallel-processes diagram (§06).
- [`examples/extensions/`](./examples/extensions/) — the hooks analogue: the **tested** `block-external-git.ts` + untested patterns (§07). **Live:** [`.pi/extensions/`](./.pi/extensions/).
- [`examples/automation/`](./examples/automation/) — print/JSON/RPC/SDK, and a GitHub Actions **pattern** (not an official action) (§07).

**Part 2:**
- [`examples/methodology/`](./examples/methodology/) — the 11-stage flow, one end-to-end example, tool prevalence, the five-check outbound gate, the ops runbook (machine sync → shared record), the flow diagram; plus the real `tools/` (atlassian, evidence, knowledge_capture) and `s3-sync/` scripts (overwrite guard v2) (§08, §11).
- [`examples/gsd/`](./examples/gsd/) · [`examples/codegraph/`](./examples/codegraph/) · [`examples/serena/`](./examples/serena/) — the method's tools in Pi (§09).
- [`docs/ai-agents-code-methodology/`](./docs/ai-agents-code-methodology/) — the portable starter kit: [`PI_ADAPTATION.md`](./docs/ai-agents-code-methodology/PI_ADAPTATION.md) + [`pi/`](./docs/ai-agents-code-methodology/pi/) (`AGENTS.md.example`, `mcp.json.example`, `settings.json.example`, `extensions/block-external-git.ts`, skills `day`, `atlassian`, `evidence`, `preview`, `kg`, `kg-refresh`, `methodology-plan`, `sanitise-diff`, `knowledge-capture`), the test-integrity gate in `scripts/`. The Cursor and Copilot adaptations ship in the same pack (§10).
- **Methodology revision: 2026-12-06.3** — what changed since 2026-11-01: [`METHODOLOGY_REVISION.md`](./docs/ai-agents-code-methodology/METHODOLOGY_REVISION.md).
- [`docs/synchro/`](./docs/synchro/) — sync runbooks: `machine-sync/`, `laptop-to-main/`, and `s3-sync/` (§11).

**Part 3:**
- [`docs/knowledge-graph/`](./docs/knowledge-graph/) — design, scripts (`kg_query.sh`, `kg_refresh.sh`, `build_manifest.py`, `stage_corpus.py`), tests, manifest and the real output (`output/graph.html` + `GRAPH_REPORT.md`) (§12).
- [`docs/KNOWLEDGE_GRAPH.md`](./docs/KNOWLEDGE_GRAPH.md) — narrative summary.
- [`presentation/kg_graph.png`](./presentation/) — the graph capture used in the deck.

## Regenerating the deck and diagrams

```bash
uv run --with python-pptx --with pillow python presentation/build_pptx_pi.py   # -> presentation/Pi_Presentation.pptx
uv run --with pillow python examples/methodology/render_flow.py                # -> examples/methodology/flow.png
uv run --with pillow python examples/subagents/render_agents.py                # -> examples/subagents/agents.png
uv run --with playwright python presentation/capture_kg_graph.py               # -> presentation/kg_graph.png (needs Chrome + network for the vis CDN)
```

## Technology documentation

| Technology | Role in the course | Documentation |
|---|---|---|
| **Pi** | The tool (Part 1) | <https://pi.dev/docs/latest> · [source](https://github.com/earendil-works/pi/tree/main/packages/coding-agent) · [changelog](https://pi.dev/changelog) · [packages](https://pi.dev/packages) |
| **llama.cpp / Ollama / LM Studio** | Local models (§01, slide 6) | [Pi llama.cpp guide](https://pi.dev/docs/latest/llama-cpp) · [llama.cpp](https://github.com/ggml-org/llama.cpp) · [Ollama](https://ollama.com) · [LM Studio](https://lmstudio.ai) |
| **Agent Skills** | Skill format Pi implements (§05) | <https://agentskills.io> |
| **MCP** | The connection standard (§04) | <https://modelcontextprotocol.io> |
| **CodeGraph** | The code graph (§09) | <https://colbymchenry.github.io/codegraph/> · [repo](https://github.com/colbymchenry/codegraph) |
| **Serena** | Semantic LSP navigation (§09) | <https://github.com/oraios/serena> |
| **GSD** | The productised method — Claude Code only (§09) | <https://github.com/tomascortereal/claude-code-setup> |
| **graphify** | The ticket knowledge graph (Part 3) | <https://graphify.net> · [repo](https://github.com/Graphify-Labs/graphify) |
| **Playwright MCP** | Contract verification (§09) | <https://github.com/microsoft/playwright-mcp> |
| **Context7** | Up-to-date library docs (§09) | <https://context7.com> |

## Sources

Pi docs <https://pi.dev/docs/latest>, homepage <https://pi.dev>, changelog <https://pi.dev/changelog>,
source <https://github.com/earendil-works/pi>, npm
<https://www.npmjs.com/package/@earendil-works/pi-coding-agent>, Pi 1.0 announcement
<https://earendil.com/posts/pi-1-0/> — **verified 2026-10-17, Pi 1.3.0; delta re-checked 2026-11-06, Pi 1.5.0
([`docs/research/PI_UPDATE_2026-11-06.md`](./docs/research/PI_UPDATE_2026-11-06.md)). Pi moves fast (1.0 shipped
2026-10-01, six releases since); re-check before reuse.** Markers used throughout: **[TESTED]** (run
locally), **[3rd-party]** (community package, untested), **NOT DOCUMENTED**. Full notes:
[`docs/research/PI_FINDINGS_2026-10-17.md`](./docs/research/PI_FINDINGS_2026-10-17.md).

> Examples derived from a real professional project are **sanitised**: ticket keys are pseudonymised
> (`TKT-1xx`), client names replaced (`ClientX`), no account IDs, bucket names, emails or secrets. The
> Confluence publication pack that ships with the Cursor volume was left out of this one.
