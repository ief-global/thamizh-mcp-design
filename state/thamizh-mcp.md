# State: server and grammar (thamizh-mcp)

> Stream file. Rules: [`docs/session-rules.md`](../docs/session-rules.md) ("How STATE works").
> **The code repo's `CLAUDE.md` is authoritative for code state** ("Current state" and "Next tasks").
> [`CODE-STATUS.md`](../CODE-STATUS.md) mirrors it. This file adds only what waits on Saran and what
> comes next, so a session sees the whole stream in one place. Where a line here is copied, the code
> repo wins.

**Last updated:** 2026-12-29 (alpha product contract and critic loop added)

## Status

🔄 Building. Nine MCP tools and 442 tests (copied 2026-11-29 from the code repo's "Current state
(2026-11-25)"). The latest decision is D-031 (2026-11-25). An alpha API product contract was drafted
2026-12-29 and awaits Saran's acceptance (`docs/product/PRODUCT-CONTRACT.md`). Ruling (b) and the Pali
question wait on Saran. Version 0.1.0, no release yet.

## Facts

Read on 2026-11-29 unless the row says otherwise.

| Fact | Value |
|---|---|
| Tools and tests | 9 MCP tools, plus web/REST and a CLI over one engine. 442 tests pass; the FST tests skip without a live foma install (code repo `CLAUDE.md`, 2026-11-25) |
| Everyday sweep (108 words) | Origin 92 correct, 12 honest `unknown`, 2 wrong (காலம், பட்டன்). Formation 26 of 29 in scope decoded, all rebuild (`CODE-STATUS.md`, 2026-11-25) |
| Pinned classical texts | Tholkappiyam 1,602 நூற்பா, Nannūl 462, from Project Madurai (`thamizh-ai` `status.json`, verified 2026-11-25) |
| Latest decision | D-031, 2026-11-25: தேவநேயப் பாவாணர் breaks ties; the letter after the பகுதி is the சந்தி |
| Branches | In both `thamizh-mcp` and this repo, `develop` and `main` hold the same content. Last promotions: code repo PR #38 (2026-11-25), design repo PR #24 (2026-11-29) |
| CI and protection | CI runs the suite on every PR; `ci-ok` is the required check on `main`; `main` is PR-only, no force push, no delete (code repo `CLAUDE.md`) |
| Release | Version 0.1.0. No published release |

## Waiting on Saran

Copied 2026-11-29 from the code repo's "Next tasks", item 0. Do not guess these; they stay marked
open until he rules.

1. **Ruling (b):** the 15 running-head candidates in the code repo's `data/PINS.md`. Our reading is a
   proposal, and it contradicts itself twice: 139 and 242 share a structure but get opposite
   verdicts, and so do 181 and 182.
2. **Pali:** after ruling (e) (D-022), Pali is not covered by பிராகிருதம் and stays `loanword` until
   ruled.
3. **The sweep's expected labels** are assessments, not authority, and need Saran's eye
   (`CODE-STATUS.md`).
4. **Accept or amend the alpha product contract** at `docs/product/PRODUCT-CONTRACT.md`.
5. **Choose the replacement for S2PT** — the TVA collection on archive.org is the lead. S2PT is out
   because it is stale (2026-12-29); the replacement is not pinned yet.

## Next actions

**Alpha API first (Saran, 2026-12-29).** If Saran accepts the product contract, Claude Code builds the
narrow self-hosted REST preview and DeepSeek reviews it against the contract. The code repo's build
order below still applies to the engine.

Copied 2026-11-29 from the code repo's build order, items 2 to 8. The code repo wins.

1. **Loanword lexicon.** The native-by-default branch is the last unprincipled one. The Madras Tamil
   Lexicon is the intended anchor, ahead of Wiktionary.
2. **FST coverage:** non-finite forms (கொடுக்க, கொடுத்து, கொடுக்கும்) and more lemmas. Stem changes are
   rules now (D-030), so a new lemma needs no stem entry of its own.
3. **Storage backend abstraction (D-013).** SQLite stays the zero-config default; the product must
   never require containers or Postgres. Test both backends.
4. **Phase 4 eval re-measure (D-005).** Paused; the harness in `thamizh-eval/` can resume.
5. **Release rungs:** PyPI through uvx, then Docker/GHCR, then registry listings.
6. A network session for the TVA கலைச்சொல் snapshot, and finding and licensing Aalamaram (D-008).
7. Lift `classify_origin` further with the Thamizhi Validator.

## Known gaps

From `CODE-STATUS.md` "Not done" unless marked.

1. Non-finite FST coverage, and the full புணர்ச்சி sandhi engine.
2. One catalogued stem change is not applied yet (முதல் நீளல்; D-030).
3. en.wiktionary's newer `{{ety}}` and `{{af}}` etymology templates are not parsed, which is why
   காலம் comes back wrong.
4. S2PT, the source of native equivalents, is provisional: its licence is unstated (code repo
   `CLAUDE.md`).
5. The code repo's build order, item 2, still quotes an older sweep ("3 wrong", "11 unknowns"); the
   current figures are 2 and 12. The session that owns the code repo should update it (seen
   2026-11-29).
6. **S2PT is out of the alpha** (Saran, 2026-12-29): it is stale, not a licensing decision. The alpha
   must not use it in any path, including as an origin signal. Its replacement — TVA material on
   archive.org is the lead — is not chosen or pinned yet.

## Decisions

Grammar and design decisions are in [`DECISIONS.md`](../DECISIONS.md), D-001 to D-031 as of
2026-11-29. Rows here are only for how this stream is run.

| Date | Decision | Why |
|---|---|---|
| 2026-11-29 | This file copies only what waits on Saran and what comes next; code state stays in the code repo | A third copy of the code state would drift |
| 2026-12-29 | DeepSeek is the critic and Claude Code the developer; contract and reviews live under `docs/product/` and `docs/critique/` | Saran's direction. The contract is still draft; `CLAUDE.md` in the code repo remains authoritative for code state |

## Session log

| Date | Who and where | Outcome |
|---|---|---|
| 2026-11-29 | Claude (Duet thread) | Created this file from the code repo's `CLAUDE.md`, `CODE-STATUS.md` and `DECISIONS.md` |
| 2026-12-29 | DeepSeek (critic, DSH Desktop) | Added the alpha product contract, critique protocol and design-interview record; no code changes |
