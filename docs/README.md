# docs: design, architecture and decisions for the ief-global track

This repo is the hub for every **ief-global** build: the thamizh-mcp server, the thamizh-ai.org
site, the wiki and the IEF website. This folder is the index of where each plan, design and
decision lives, so a session or a reader finds them in one place.

Most of the documents below still sit at the repo root, and they stay there for now. The code repo,
the website and the README all link to them by those paths, and the decision log is appended to on
every working day. Moving them is an open question in [`session-rules.md`](session-rules.md).

**New plans and designs go in this folder**, one `.md` file each, with a status line at the top and
open questions at the end. Add a row to the right table below in the same PR.

## Working rules and live state

| Document | What it is |
|---|---|
| [`session-rules.md`](session-rules.md) | How Claude sessions share work across the five ief-global repos: branches, PRs, state and reporting back |
| [`../STATE.md`](../STATE.md) | Index of live state, one row per work stream |
| [`../state/`](../state/) | One state file per stream, all with the same fixed sections |
| [`../CODE-STATUS.md`](../CODE-STATUS.md) | What is live in the server, mirrored from the code repo's `CLAUDE.md`. The code repo wins when they differ |

## The server and its grammar (thamizh-mcp)

| Document | Where | What it is |
|---|---|---|
| Program design | [`../DESIGN.md`](../DESIGN.md) | The top-level program document. Read **§4a** first: Tholkappiyam-first priority and how a citation is written |
| Server architecture | [`../Thamizh-MCP-blueprint.md`](../Thamizh-MCP-blueprint.md) | How the server is built |
| Decision log | [`../DECISIONS.md`](../DECISIONS.md) | Every non-obvious choice, with its trigger and consequences. **Append only**; never rewrite an old entry |
| Grammar reference | [`../thamizh-mcp-builder/references/tamil-grammar.md`](../thamizh-mcp-builder/references/tamil-grammar.md) | The reference the code is built against, with the source-priority table |
| Decoder audit | [`../DECODER-AUDIT-D014.md`](../DECODER-AUDIT-D014.md) | A worked check of where output drifted from classical naming |
| Glossary | [`../Glossary.md`](../Glossary.md) | Computational-linguistics terms mapped onto Tamil grammar terms |
| Sources and licensing | [`../sources/`](../sources/) | Which texts ground which rule, how they are cited, and what may be redistributed |
| Lexicon integration | [`../sources/INTEGRATING-A-LEXICON.md`](../sources/INTEGRATING-A-LEXICON.md) | How a new lexicon is brought in |
| Equivalent lexicon (D-032, D-033) | [`../sources/lexicon/pavanar-neelambikai/README.md`](../sources/lexicon/pavanar-neelambikai/README.md) | Source of native equivalents: Pavanar compilation + T. Neelambikai's 1938 abridgement (CC0); her full work accepted for later primary under PDM 1.0, not alpha |

## Alpha product contract and critic loop

| Document | What it is |
|---|---|
| [`product/PRODUCT-CONTRACT.md`](product/PRODUCT-CONTRACT.md) | One-page, normative contract for the alpha REST API research preview. Claude Code implements against it |
| [`critique/README.md`](critique/README.md) | Critic/developer working loop: roles, review protocol and evidence standard |
| [`critique/requests/`](critique/requests/) | One short review request per PR that needs the critic's sign-off, written by the developer |
| [`critique/2026-12-29-design-interview.md`](critique/2026-12-29-design-interview.md) | The design Q&A that led to the contract, the critic's analysis, and the revised principle hierarchy |

## Roadmaps and plans

| Document | Where | Last changed | What it is |
|---|---|---|---|
| Program roadmap | [`../TAMIL-HIGH-RESOURCE-ROADMAP.md`](../TAMIL-HIGH-RESOURCE-ROADMAP.md) | 2026-08-07 | Near, medium and long term, toward Tamil as a high-resource language |
| Distribution | [`../distribution-roadmap.md`](../distribution-roadmap.md) | 2026-08-01 | Publishing the server, mobile and web integration. Has open decisions at the end |
| Hosting | [`../thamizh-mcp-hosting-plan.md`](../thamizh-mcp-hosting-plan.md) | 2026-08-01 | A hosted endpoint for the server. Has open decisions at the end |
| Website plan | [`../WEBSITE-PLAN.md`](../WEBSITE-PLAN.md) | 2026-08-19 | Design and architecture of thamizh-ai.org, including the rule that `status.json` is the only place a measured number lives |
| Description optimization | [`../RUN-OPTIMIZATION.md`](../RUN-OPTIMIZATION.md) | 2026-08-01 | How to run the tool-description optimization loop |

## Skills, eval and release

| Folder | What it is |
|---|---|
| [`../thamizh-mcp-builder/`](../thamizh-mcp-builder/) | The build skill and its references |
| [`../thamizh-eval/`](../thamizh-eval/) | The Phase 4 eval harness, fixtures and results (paused) |
| [`../thamizh-data-curation/`](../thamizh-data-curation/) | The data-curation skill |
| [`../thamizh-release/`](../thamizh-release/) | The release skill (no release rung shipped yet) |

## Public-facing material

| Document | What it is |
|---|---|
| [`../BRAND.md`](../BRAND.md) | Brand brief |
| [`../PRESENTATION-SOURCE.md`](../PRESENTATION-SOURCE.md), [`../deck/`](../deck/) | Presentation source and the HTML deck |
| [`../anti-ai-writing-style.md`](../anti-ai-writing-style.md) | Writing rules for public prose |

## Research and history (read-only)

| Document | Note |
|---|---|
| [`../tamil_llm_tokenization_analysis_gemini.md`](../tamil_llm_tokenization_analysis_gemini.md), [`../Tamil-Small-Language-Models-by-Gemini.md`](../Tamil-Small-Language-Models-by-Gemini.md) | Background research reports, kept for reference |
| [`../NEXT-SESSION.md`](../NEXT-SESSION.md) | **Superseded** 2026-07-03 snapshot. Do not resume from it |

## Design and decisions kept in other ief-global repos

These stay where they are, because each belongs to its repo's own build. Link to them from here
rather than copying them.

| Repo | Document | What it is |
|---|---|---|
| `thamizh-mcp` | `CLAUDE.md` | **Authoritative** current state and build order for the code |
| `thamizh-ai` | `CLAUDE.md` | How the site is built and deployed |
| `ief-web` | `WORKFLOW.md` | How a change moves from an edit to ief-global.org |
| `ief-web` | `docs/ADR-001-astro.md` | Decision (2026-08-23): stay on the Python page compiler for now, with the triggers to revisit |
| `ief-web` | `docs/BLUEPRINT-schools-and-donate.md`, `docs/BLUEPRINT-schools-data-refresh.md` | Plans for the school pages and the donate flow |
