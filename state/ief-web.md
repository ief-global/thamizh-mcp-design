# State: IEF website (ief-web)

> Stream file. Rules: [`docs/session-rules.md`](../docs/session-rules.md) ("How STATE works").
> How a change goes live: the `ief-web` repo's `WORKFLOW.md`. Plans and decisions: its `docs/`
> (see open question 3 in the rules page).

**Last updated:** 2026-11-29 (new file)

## Status

✅ ief-global.org is live from `main`. One change on `develop` (2026-08-25) has not been promoted
to production. Nothing else has moved since.

## Facts

Read on 2026-11-29 from the `ief-web` repo.

| Fact | Value |
|---|---|
| What | Static website for the International Educational Foundation, English and Tamil |
| Build | `html/compile_site.py` builds 40 pages, including 30 per-school pages from `html/data/schools.json`. Tailwind and Alpine come from a CDN; there is no framework build |
| Deploy | CI builds and publishes to Cloudflare Pages. `develop` deploys a preview; `main` deploys production (`WORKFLOW.md`) |
| Not on `main` yet | `develop` commit of 2026-08-25: auto-advancing reels, one Students tile, singular labels |
| Old branch | `claude/school-page-development-26590c` (2026-08-23, the Pallikaranai pilot) is still on the remote; `develop` has moved past it |
| Framework decision | ADR-001 (2026-08-23): stay on the Python compiler; revisit when the triggers in the ADR are met |

## Waiting on Saran

1. **Promote or hold the 2026-08-25 change.** `WORKFLOW.md` says: check the preview on desktop and a
   real phone, in both `/en/` and `/ta/`, then merge `develop` to `main` and fast-forward `develop`.
2. **The old pilot branch:** delete it, or keep it?

## Next actions

1. None recorded here yet. The school and donate plans are in the repo's
   `docs/BLUEPRINT-schools-and-donate.md` and `docs/BLUEPRINT-schools-data-refresh.md`.

## Known gaps

1. The repo's `README.md` structure section is partly out of date (its `CLAUDE.md` says so).
2. Media is committed to git; if it grows large, the plan is Cloudflare R2 (blueprint).

## Decisions

| Date | Decision | Why |
|---|---|---|
| 2026-08-23 | Stay on `compile_site.py`, not Astro (ADR-001) | Two of three adopt-triggers were met; the call was made on purpose rather than by drift |

## Session log

| Date | Who and where | Outcome |
|---|---|---|
| 2026-08-25 | Not recorded | Reels, one Students tile, singular labels, on `develop` only |
| 2026-11-29 | Claude (Duet thread) | Created this file from the repo's `CLAUDE.md`, `WORKFLOW.md` and branches |
