# STATE: ief-global track (index)

> The one place for progress across the **ief-global** repos: `thamizh-mcp`, `thamizh-mcp-design`
> (this repo, the hub), `thamizh-ai`, `thamizh-ai-wiki` and `ief-web`. This file is a short index.
> Each work stream has its own file in [`state/`](state/), with the same fixed sections.
> Saran's home software builds are a separate track and keep their state elsewhere, never here.
>
> Every session: read the repo's `CLAUDE.md`, [`docs/session-rules.md`](docs/session-rules.md), this
> index, then your stream's file. Update your stream's file in the same PR as the change it describes.
> These repos are public, so nothing private goes in any of these files.

**Last updated:** 2026-12-29 (alpha product contract, critic loop and D-032/D-033 source decisions)

## Work streams

| Stream | File | Status | Plans | Repos |
|---|---|---|---|---|
| Server and grammar | [`state/thamizh-mcp.md`](state/thamizh-mcp.md) | 🔄 9 tools, 442 tests, last decision D-033 (2026-12-29): full Neelambikai work accepted for later primary but not alpha; D-032 A/B source active, pin pending. Alpha API contract drafted 2026-12-29 and awaits Saran's acceptance; ruling (b) waits too. No release yet | `DESIGN.md`, `Thamizh-MCP-blueprint.md`, `DECISIONS.md`, `docs/product/PRODUCT-CONTRACT.md`, `sources/lexicon/pavanar-neelambikai/README.md`, roadmaps | `thamizh-mcp`, `thamizh-mcp-design` |
| thamizh-ai.org site | [`state/thamizh-ai.md`](state/thamizh-ai.md) | ✅ Built and deployed from `main`; numbers match the 2026-11-25 measurements | `WEBSITE-PLAN.md` | `thamizh-ai` |
| IEF website | [`state/ief-web.md`](state/ief-web.md) | ✅ Live. One change on `develop` not promoted since 2026-08-25 | `ief-web/docs/` | `ief-web` |
| Knowledge base | [`state/thamizh-ai-wiki.md`](state/thamizh-ai-wiki.md) | ⬜ One commit (2026-07-20), not updated since; some counts are out of date | Its own `README.md` | `thamizh-ai-wiki` |

Statuses: ⬜ not started or idle · 🔄 in progress · ✅ done or live · ⛔ blocked (say why)

The eval harness, release, distribution and hosting are part of the server stream until one of them
has its own work going on. Then it gets its own file.

## Open questions that cover the whole track

These are in [`docs/session-rules.md`](docs/session-rules.md) under "Open questions for Saran":
moving the root design documents into `docs/`, where ief-web decisions live, an internal server name in `CODE-STATUS.md`, and retiring `NEXT-SESSION.md`.

## Standing decisions (apply to every stream)

| Date | Decision | Why |
|---|---|---|
| 2026-07-03 | One commit identity for every ief-global repo, set in each repo's `CLAUDE.md` | These repos are public; no personal address is ever written into them |
| 2026-08-02 | `develop` integrates, `main` is stable, and Saran merges `develop` to `main` | 26 of the first 28 design commits went straight to `main`, so `develop` drifted. Same cadence in every repo |
| 2026-08-10 | `DECISIONS.md` lives at this repo's root and is append-only | It was hard to find under `thamizh-mcp-builder/references/` |
| 2026-08-18 | The site's measured numbers live only in `thamizh-ai/src/data/status.json` | Numbers typed into prose drift. `WEBSITE-PLAN.md` §6 |
| 2026-11-29 | **Session rules** (Saran): the GitHub remote is the golden source; no stacked PRs; this repo is the ief-global hub; state split per stream | [`docs/session-rules.md`](docs/session-rules.md) |
| 2026-11-30 | **Push straight to `develop`; keep `develop` in every repo** (Saran). `develop` reaches `main` only by a PR he merges. All five repos now have `main` as their default branch | Saran prefers direct pushes to `develop` over a new branch for every session, with the `develop` → `main` PR as the review step. In `ief-web`, `develop` also runs the preview site he checks before production |
