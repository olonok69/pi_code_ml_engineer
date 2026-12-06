# Pending deck update — methodology revision 2026-12-06.3

**Status: NOT applied.** `Pi_Presentation.pptx` was deliberately not rebuilt: the build is a fragile two-step
(`build_pptx_pi.py` → `capture_kg_graph.py` image) and the slide count (37) is deliberate. This file lists the
exact text changes to make when the deck is next rebuilt. No slide is added or removed.

Numbering: **printed** slide number = position in `SLIDES` (because `slide_05b` sits at position 6, every
`slide_NN` with NN ≥ 6 prints as NN+1). Each item names both, plus the matching heading in `SPEAKER_GUIDE.md`
(English notes) and `GUIA_PRESENTACION.md` (Spanish notes) — the deck itself is English-only, so there is no
Spanish-keyed translation line to change; update the two speaker guides in step.

What changed: see `docs/ai-agents-code-methodology/METHODOLOGY_REVISION.md`.

---

## 1. Printed slide 23 — `slide_22()` "The real 11-stage flow"

Speaker notes: `SPEAKER_GUIDE.md` § "Slide 23 — The 11-stage workflow"; `GUIA_PRESENTACION.md`, same slide.

| Current (in `steps`) | New |
|---|---|
| `("6", "Implement: TDD RED → GREEN, minimal", False)` | `("6", "Implement: TDD RED → GREEN; RED is frozen (test-integrity gate)", True)` — becomes a **gate** (coral) |
| `("11", "Review + persist lessons (/skill:kg-refresh)", True)` | `("11", "Review + persist: knowledge items + /skill:day end", True)` |

Speaker note to add (EN): "Stage 6 is now a gate: once the test is RED, the author may not weaken it. The
gate script diffs the test against the RED commit; only the human approves a weakening, with a reason."
(ES): "La etapa 6 es ahora una puerta: una vez el test está en RED, el autor no puede debilitarlo. El script
compara el test con el commit RED; solo la persona aprueba un debilitamiento, con su motivo."

⚠️ Turning step 6 coral changes the gate count shown on the slide (6 coral boxes instead of 5). Check the
footer line still reads correctly ("Coral boxes are GATES.").

## 2. Printed slide 24 — `slide_23()` "The outbound gate is five checks"

Speaker notes: § "Slide 24 — The outbound gate is five checks".

| Current | New |
|---|---|
| row `("0 · Instrument", "Canary every _diag_*/_sweep_* on a KNOWN-ANSWER case before trusting it")` | `("0 · Instrument", "Canary on a KNOWN-ANSWER case — the negative too: prove a clean result can change")` |
| quote `"Identical role in Claude Code, Cursor and Pi — only which agent runs it changes."` | `"An instrument that cannot report a problem is indistinguishable from one reporting there is none."` |

Speaker note to add (EN): "The failure that looks like success: a guard whose check never runs, a counter
whose pattern never matches. Code review and tests both miss it; only a case that should fail catches it."
(ES): "El fallo que parece un éxito: una salvaguarda cuya comprobación nunca se ejecuta, un contador cuyo
patrón nunca coincide. La revisión y los tests no lo ven; solo lo atrapa un caso que debería fallar."

## 3. Printed slide 30 — `slide_29()` "The real proof: from Claude Code to Pi"

Speaker notes: § "10. Transferring the methodology".

| Current (bottom card) | New |
|---|---|
| `"skills day/atlassian/evidence/preview/kg…) ready to copy"` | `"skills day/kg/atlassian/evidence/preview/knowledge-capture…) + test_integrity_gate.py, ready to copy"` |
| `"kg-refresh caveat: its extraction step needs subagents → extension, or keep that one step in Claude Code"` | `"kg-refresh: the rebuild's extraction step STAYS in Claude Code (needs subagents); request/queue/query run in Pi"` |

## 4. Printed slide 31 — `slide_30()` "From transporting (tarball) to sharing (S3)"

Speaker notes: § "11. Machine synchronization".

| Current (card B) | New |
|---|---|
| `"Dry-run by default; guard BOTH directions"` | `"Dry-run by default; guard v2: every file, both ways (pull exit 6 · push exit 4)"` |

| Current (bottom card, line 2) | New |
|---|---|
| `"AGENTS.md points to IDENTITY.md — the session reads its role BEFORE acting; /skill:day start \| end packages the habit"` | `"AGENTS.md points to IDENTITY.md — role read BEFORE acting; /skill:day start \| end: kit check, knowledge items, KG due"` |

Speaker note to add (EN): "Guard v2 keeps your unpushed edit on a pull, skips a stale file on a push, and stops
on a both-sides edit. Make an overwrite reversible before you make it — then make it unnecessary."
(ES): "La guarda v2 conserva tu edición sin publicar en un pull, se salta un fichero viejo en un push y se
detiene si ambos lados lo editaron. Haz reversible una sobrescritura antes de hacerla — y luego innecesaria."

## 5. Printed slide 34 — `slide_33()` "Pipeline and skills — kg and kg-refresh in Pi"

Speaker notes: § "12b. The pipeline and the skills in Pi (slide 34)".

| Current | New |
|---|---|
| card "In Pi", item `"/skill:kg-refresh — bookends work; the extraction step assumes Claude Code's Agent tool"` | `"/skill:kg-refresh — bookends work; the extraction step stays in Claude Code"` |
| panel, "Honest split for Pi" text `"keep Pi for the deterministic bookends and queries; run the semantic step from Claude Code, or adapt it to the subagent extension."` | `"keep Pi for the deterministic bookends and queries; run the semantic step from Claude Code. Knowledge items (with a domain) are now part of the corpus."` |

## Not changing

Slides 1–22 (Pi itself: unchanged facts, last verified on Pi 1.5.0), the Part 3 graph image, and the closing
slide. After applying: rebuild with the usual two steps, check the page count is still 37, and spot-check
slides 23, 24, 30, 31 and 34 for overflow (the new strings are slightly longer).
