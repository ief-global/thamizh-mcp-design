# State: knowledge base (thamizh-ai-wiki)

> Stream file. Rules: [`docs/session-rules.md`](../docs/session-rules.md) ("How STATE works").

**Last updated:** 2026-12-30 (equivalents source renamed; PR open)

## Status

⬜ Idle. The wiki was written in one commit on 2026-07-20 and has not changed since, while the server
moved on (D-014 to D-031). Some counts in it are out of date.

## Facts

Read on 2026-11-29 from the `thamizh-ai-wiki` repo.

| Fact | Value |
|---|---|
| Contents | Three sections: 01 Origin (Tamil first with English recaps, for readers with no IT background), 02 Engineering, 03 The LLM layer; plus a glossary and a presentation guide |
| History | One commit, 2026-07-20. Default branch `main` since 2026-11-30 (Saran switched it); `develop` stays for direct pushes |
| Out of date | The README says "87 tests passing"; the code repo now reports 442 |

## Waiting on Saran

1. **What should the wiki be?** Keep it current, fold it into thamizh-ai.org, or freeze it with a
   note that points readers to the site?

## Next actions

1. Once Saran answers, either refresh the counts and the decisions since D-013, or add a dated
   "frozen" note at the top of the README.

## Known gaps

1. Nothing ties the wiki's numbers to `status.json` or `CODE-STATUS.md`, so they drift.

## Decisions

| Date | Decision | Why |
|---|---|---|

## Session log

| Date | Who and where | Outcome |
|---|---|---|
| 2026-11-29 | Claude (Duet thread) | Created this file from the repo's README and history |
| 2026-11-30 | Claude (Duet thread) | Recorded the default-branch switch to `main` |
| 2026-12-30 | Claude Code (cloud session, server stream) | Opened a PR that replaces the retired word lists with the D-032 lexicon in three pages. Nothing else was refreshed |
