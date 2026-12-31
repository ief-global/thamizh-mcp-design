# State: server and grammar (thamizh-mcp)

> Stream file. Rules: [`docs/session-rules.md`](../docs/session-rules.md) ("How STATE works").
> **The code repo's `CLAUDE.md` is authoritative for code state** ("Current state" and "Next tasks").
> [`CODE-STATUS.md`](../CODE-STATUS.md) mirrors it. This file adds only what waits on Saran and what
> comes next, so a session sees the whole stream in one place. Where a line here is copied, the code
> repo wins.

**Last updated:** 2026-12-30 (critic review on code PR #40; PR-native review workflow D-035)

## Status

🔄 Alpha 0.1 is built and signed off with follow-ups on code PR #40: it adds the token-gated REST API
and replaces the native-equivalents source with the pinned D-032 A/B lexicon. The critic review is on
PR #40; Saran's merge and the non-blocking follow-ups (F1–F9) remain. 500 tests pass. Saran accepted
the product contract on 2026-12-30 (`docs/product/PRODUCT-CONTRACT.md`). The latest decision is D-035.
Ruling (b) and the Pali question wait on Saran. Version 0.1.0, no release yet.

## Facts

Read on 2026-11-29 unless the row says otherwise. Rows dated 2026-12-30 describe code PR #40, which is
not merged yet.

| Fact | Value |
|---|---|
| Tools and tests | 9 MCP tools, plus web/REST, the alpha API and a CLI over one engine. 500 tests pass; the FST tests skip without a live foma install (2026-12-30) |
| Everyday sweep (108 words) | Origin 75 correct, 29 honest `unknown`, 2 wrong (காலம், பட்டன்), 2 disputed. Offline: 58, 44, 4 and 2. Formation 26 of 29 in scope decoded, all rebuild (`CODE-STATUS.md`, 2026-12-30) |
| Pinned classical texts | Tholkappiyam 1,602 நூற்பா, Nannūl 462, from Project Madurai (`thamizh-ai` `status.json`, verified 2026-11-25) |
| Latest decision | D-035, 2026-12-30: reviews live on the GitHub PR as `dsh-critic`; request/review files retired; labels carry state; manual trigger for now |
| Critic review | Code PR #40: **signed off with follow-ups** by `dsh-critic[bot]` on 2026-12-30; review on the PR; F1/F2 first, then F3–F9 |
| Branches | In both `thamizh-mcp` and this repo, `develop` and `main` hold the same content. Last promotions: code repo PR #38 (2026-11-25), design repo PR #24 (2026-11-29) |
| CI and protection | CI runs the suite on every PR; `ci-ok` is the required check on `main`; `main` is PR-only, no force push, no delete (code repo `CLAUDE.md`) |
| Release | Version 0.1.0. No published release |

## Waiting on Saran

Items 1–3 copied 2026-11-29 from the code repo's "Next tasks", item 0. Item 4 is added here. Do not
guess these; they stay marked open until he rules.

1. **Ruling (b):** the 15 running-head candidates in the code repo's `data/PINS.md`. Our reading is a
   proposal, and it contradicts itself twice: 139 and 242 share a structure but get opposite
   verdicts, and so do 181 and 182.
2. **Pali:** after ruling (e) (D-022), Pali is not covered by பிராகிருதம் and stays `loanword` until
   ruled.
3. **The sweep's expected labels** are assessments, not authority, and need Saran's eye
   (`CODE-STATUS.md`).
4. **Merge order after the critic's sign-off:** code PR #40 first, then the site PR, because the site
   describes the new source. The critic signed off with follow-ups on 2026-12-30; the review is on the
   PR.

## Next actions

**Alpha API first (Saran, 2026-12-29).** Code PR #40 is signed off with follow-ups; the review is
[on the PR](https://github.com/ief-global/thamizh-mcp/pull/40#pullrequestreview-6569707769). Next:
Saran merges; Claude Code works the follow-ups (F1/F2 first, then F3–F9) and replaces the superseded
`CLAUDE.md` review-request paragraph (F9); then the API goes onto the VM with the code repo's
`docs/runbook-alpha.md`. The full Neelambikai work is a later build task once its transcription is
page-verified (D-033). See `DECISIONS.md` D-032, D-033, D-035 and
`sources/lexicon/pavanar-neelambikai/README.md`. The code repo's build order below still applies to
the engine.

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
4. **Eval keys to re-verify.** TE-0013 (ஜன்னல் → சாளரம்) and TE-0016 (அகராதி → அகரமுதலி) were verified
   against the retired lists. The critic ruled in the PR #40 review (Q5) to re-ground them on
   பலகணி and அகரவரிசை; the live fixtures are not yet updated. சாளரம் is also the example in the deck,
   the blueprint and the builder skill.
5. The code repo's build order, item 2, still quotes an older sweep ("3 wrong", "11 unknowns"); the
   current figures are 2 and 12. The session that owns the code repo should update it (seen
   2026-11-29).
6. **The packaged `.skill` files are older than their folders** and still name earlier sources. Rebuild
   them before anyone installs one.
7. **Full Neelambikai work (D-033) is not in alpha.** It is accepted for later primary promotion
   under PDM 1.0, but its OCR/`djvu.txt` is much noisier than B's and its columns are fragmented. A
   page-verified transcription/re-OCR must exist before promotion.
8. **Non-blocking review follow-ups F1–F9 remain on code PR #40.** The first two are the stale I2PT
   sentence and the missing 158-line cross-check evidence; the rest are listed in the review.

## Decisions

Grammar and design decisions are in [`DECISIONS.md`](../DECISIONS.md), D-001 to D-035 as of
2026-12-30. Rows here are only for how this stream is run.

| Date | Decision | Why |
|---|---|---|
| 2026-11-29 | This file copies only what waits on Saran and what comes next; code state stays in the code repo | A third copy of the code state would drift |
| 2026-12-29 | DeepSeek is the critic and Claude Code the developer; contract and reviews live under `docs/product/` and `docs/critique/` | Saran's direction. The contract was accepted 2026-12-30; `CLAUDE.md` in the code repo remains authoritative for code state |

## Session log

| Date | Who and where | Outcome |
|---|---|---|
| 2026-11-29 | Claude (Duet thread) | Created this file from the code repo's `CLAUDE.md`, `CODE-STATUS.md` and `DECISIONS.md` |
| 2026-12-29 | DeepSeek (critic, DSH Desktop) | Added the alpha product contract, critique protocol and design-interview record; no code changes |
| 2026-12-29 | DeepSeek (critic, DSH Desktop) | Recorded D-032 and the Pavanar–Neelambikai source record; corrected the author attribution and selected the S2PT replacement; code pin pending |
| 2026-12-29 | DeepSeek (critic, DSH Desktop) | Recorded D-033: PDM 1.0 accepted, full Neelambikai work staged for future primary; its OCR/djvu.txt is not gold; 1938 abridgement remains active and permanent secondary |
| 2026-12-30 | Claude Code (cloud session) | Built the alpha API and the lexicon swap (code PR #40, CI green); aligned this repo and the site; recorded D-034; wrote the critic's review request |
| 2026-12-30 | DeepSeek (critic, DSH Desktop) | Posted the code PR #40 review as `dsh-critic[bot]` (signed off with follow-ups); migrated reviews to PR threads; removed the request/review files; recorded D-035 |
