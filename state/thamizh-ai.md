# State: thamizh-ai.org site (thamizh-ai)

> Stream file. Rules: [`docs/session-rules.md`](../docs/session-rules.md) ("How STATE works").
> Plan: [`WEBSITE-PLAN.md`](../WEBSITE-PLAN.md). Build and deploy rules: the `thamizh-ai` repo's
> `CLAUDE.md`.

**Last updated:** 2026-12-30 (new equivalents source; PR open)

## Status

✅ Built and deployed from `main` by GitHub Actions. The draft flag is off on `main`. The measured
numbers in `status.json` match `CODE-STATUS.md` as of 2026-11-25. The live site was not opened on
2026-11-29.

## Facts

Read on 2026-11-29 from the `thamizh-ai` repo unless the row says otherwise.

| Fact | Value |
|---|---|
| Stack | Astro, static pages, with a Tamil mirror (`WEBSITE-PLAN.md` §3 to §5) |
| Deploy | Cloudflare Workers static assets, deployed by GitHub Actions on every push to `main`. Cloudflare's own Git integration is off on purpose: if it is ever reconnected, disconnect it, or both would deploy. Never deploy from a laptop (repo `CLAUDE.md`) |
| Draft flag | `DRAFT = false` in `src/layouts/Base.astro` on `main` |
| Measured numbers | Only in `src/data/status.json`, `verified_on` 2026-11-25: 9 tools, 442 tests, sweep 92 / 12 / 2, formation 26 of 29 |
| Branches | `develop` and `main` hold the same content; last promotion PR #18, 2026-11-25 |
| After every deploy | Check `/render-check`; broken Tamil shaping fails there first (repo `CLAUDE.md`) |

## Waiting on Saran

1. **The Tamil text.** `WEBSITE-PLAN.md` says Saran reads the Tamil before launch. The draft flag is
   already off on `main`, and his read is not recorded as done anywhere these files can see. Confirm
   it, or say which pages still need it.

## Next actions

1. When a measured number changes in `CODE-STATUS.md`, update `status.json` (figures, `not_done`
   and `verified_on`) in the same session (`WEBSITE-PLAN.md` §6), and note it here.
2. When a decision changes wording on the site (like D-031 on the சந்தி), update the page and add a
   session log row here.

## Known gaps

1. Nothing checks `status.json` against `CODE-STATUS.md` automatically; it relies on the rule in
   both repos' `CLAUDE.md`.

## Decisions

| Date | Decision | Why |
|---|---|---|
| 2026-08-18 | Measured numbers live only in `status.json` | Numbers typed into prose drift (`WEBSITE-PLAN.md` §6) |

## Session log

| Date | Who and where | Outcome |
|---|---|---|
| 2026-11-25 | Not recorded | Site text updated for D-031; promoted to `main` (PR #18) |
| 2026-11-29 | Claude (Duet thread) | Created this file from the repo's `CLAUDE.md`, `status.json` and `WEBSITE-PLAN.md` |
| 2026-12-30 | Claude Code (cloud session, server stream) | Opened a PR that replaces the retired word lists with the D-032 lexicon on `/sources`, `/engine`, `/status` and `/sources/tva`, re-syncs the registry and updates `status.json`. Merge it after code PR #40 |
