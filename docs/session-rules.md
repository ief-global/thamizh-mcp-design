# How Claude sessions share work on the ief-global repos

**Status:** working rules, set by Saran on 2026-11-29 for every Claude session (chat, Claude Code
and Cowork); branch flow updated 2026-11-30. This page applies them to the five public `ief-global` repos. Rules marked *(Saran)*
are his decisions. The rest come from what went wrong on another track and are proposals until he
says otherwise. Open questions are at the end.

Every session meets in GitHub. This page says which repo holds what, where plans and state live,
how branches and pull requests work, and how a session reports back.

## Decided (Saran, 2026-11-29 and 2026-11-30)

| # | Rule |
|---|---|
| 1 | **The GitHub remote is the golden source.** Laptop folders are clones for reading and small fixes |
| 2 | **Two tracks, kept apart.** Saran's home software builds live in a separate org. The ief-global track (this page) keeps its own design, decisions and state, and never mixes with the other |
| 3 | **This repo is the hub** for ief-global: design, architecture and decisions live here, indexed in [`docs/README.md`](README.md) |
| 4 | **State is split per work stream**, with strict sections: [`STATE.md`](../STATE.md) is an index and each stream has one file in [`state/`](../state/) |
| 5 | **No stacked PRs.** Saran left this to experience; the reason is under branch rule 3 |
| 6 | **Push straight to `develop`** (2026-11-30). Sessions commit to the remote `develop` branch, not to a branch of their own. `develop` reaches `main` only through a pull request that Saran merges. `develop` stays in every repo; in `ief-web` it also runs the preview site |

## The map

```
                   Saran (phone, laptop, web)
                              |
               Claude Duet: main chat + channels
          tasks, routing, briefs, status for Saran
          /                   |                   \
   Remote Control          Laptop               Cloud sessions
   Code sessions           Cowork + Obsidian    Code + Cowork
   build, test, run        reads the clones     repo work on develop
          \                   |                   /
              GitHub ief-global org (all public)
              thamizh-mcp-design  <- hub: design, decisions, state
              thamizh-mcp          the server (code, rule tables, tests)
              thamizh-ai           thamizh-ai.org site
              thamizh-ai-wiki      knowledge base
              ief-web              ief-global.org
```

## The five repos

| Repo | What | Branches | Goes live | Its own rules |
|---|---|---|---|---|
| `thamizh-mcp-design` | Design, decisions, roadmap, sources, eval, **and the state of every stream** | `develop` integrates; `main` is stable | Not deployed | `CLAUDE.md`, `README.md` |
| `thamizh-mcp` | The server: code, cited rule tables, pinned classical texts, tests | `develop` → PR → `main` | No release yet (version 0.1.0) | `CLAUDE.md` (authoritative for code state) |
| `thamizh-ai` | The thamizh-ai.org site (Astro, static) | `develop` → PR → `main` | A push to `main` deploys the site | `CLAUDE.md` |
| `thamizh-ai-wiki` | The knowledge base: origin, engineering, LLM layer | `develop` → PR → `main` (default branch `main` since 2026-11-30) | Not deployed | `README.md` |
| `ief-web` | The IEF website (static, English and Tamil) | `develop` deploys a preview; `main` deploys production | A merge to `main` deploys ief-global.org | `CLAUDE.md`, `WORKFLOW.md` |

## Who works where

| Place | Owns | Hands back to Saran |
|---|---|---|
| Duet main chat | The task list, routing work, and briefs to other sessions | Decisions and approvals |
| Duet thamizh-mcp channel | The thamizh-mcp work stream: plans, doc PRs, briefs. The channel that sends a brief owns its follow-up | Rulings, merges and choices |
| Remote Control Code sessions for `thamizh-mcp` and `thamizh-mcp-design` | Building, testing and running the server; appending decisions | Grammar rulings, merges |
| Cloud Code and Cowork sessions | Repo work, pushed to `develop` | Merges |
| Laptop Cowork | Reading the clones in Obsidian; Saran's own small fixes | Nothing by default |
| Saran | Grammar rulings, merging PRs, promoting `develop` to `main`, reading the Tamil before anything goes public | |

## Where things live

| What | Where | Rule |
|---|---|---|
| Design, architecture, decisions | This repo, indexed in [`docs/README.md`](README.md) | New plans go in `docs/`, one `.md` each, status line at the top, open questions at the end |
| Decision log | [`DECISIONS.md`](../DECISIONS.md) at the root | Append only. Pull first and take the next free D-number, because more than one session appends |
| Live state of each stream | [`STATE.md`](../STATE.md) + `state/<stream>.md` | See "How STATE works" |
| Code state (tests, tools, build order) | `thamizh-mcp` `CLAUDE.md` | **Authoritative.** [`CODE-STATUS.md`](../CODE-STATUS.md) here mirrors it; the code repo wins |
| Measured numbers on the website | `thamizh-ai` `src/data/status.json` | The only place a number lives on the site. Update it when `CODE-STATUS.md` changes ([`WEBSITE-PLAN.md`](../WEBSITE-PLAN.md) §6) |
| What waits on Saran | The stream file's "Waiting on Saran" section, and Saran's Duet task list | One task per open item |
| Secrets, hosts, personal details | **Never in these repos** | They are public. Record nothing private here, not even a location |

## How STATE works

[`STATE.md`](../STATE.md) is a short index. Each work stream has one file in [`state/`](../state/)
with the same fixed sections:

| Section | Holds |
|---|---|
| Status | One line: where the stream stands, and the date |
| Facts | Values read first-hand for this stream, with the date read. Never guessed |
| Waiting on Saran | Numbered items only he can do, like a grammar ruling or a merge |
| Next actions | What a session does next, in order |
| Known gaps | Things that are not done and must not go quiet |
| Decisions | Date, decision, why. Add rows; don't rewrite old ones. A grammar or design decision goes in `DECISIONS.md` and the row points to its D-number |
| Session log | One row per session: date, who and where, outcome |

Rules:

1. Each fact lives in one place. When another file owns a fact (the code repo's `CLAUDE.md`, a
   `D-` entry, `status.json`), point to it. If you copy a line so the stream file reads on its own,
   mark it "copied on <date>" and say which file wins.
2. Update your stream's file in the same PR as the change it describes, and its row in the index
   when the status changes.
3. Edit only your own stream's file. If you must change another stream's file, say so in the PR.
4. When something is done, take it out of "Waiting on Saran" or "Next actions" and note it in the
   session log.
5. A new stream gets a new file with the same sections and a row in the index.
6. Nothing from the other track goes in here, and nothing from here goes there.

## Branches and pull requests

1. **`main` is the stable golden source** *(Saran)*. It changes only through a pull request from
   `develop` that Saran merges, at milestones. In `ief-web`, that merge deploys production. After
   each such merge, bring `develop` level with `main`, so GitHub doesn't show `develop` as behind
   (`ief-web`'s `WORKFLOW.md` does the same). On `develop`:
   `git merge --ff-only origin/main`, then push. Merge the PR with a merge commit, not a squash: a
   squash makes that step fail. While the PR is in review, push only its fixes to `develop` (D-037).
2. **Push straight to `develop`** *(Saran, 2026-11-30)*. Don't make a branch of your own. Pull first
   with `git pull --rebase origin develop`, so other sessions' commits come before yours. If the push
   is rejected because someone pushed first, pull again and push again. If GitHub refuses you write
   access to `develop`, push a branch named `<stream>/<what>`, open a pull request into `develop`,
   and say so in your report.
3. **No stacked PRs.** If one piece needs another that isn't merged yet, wait for that merge and then
   branch again, or put both pieces in one PR.
   *Why:* GitHub merges a stacked PR into the branch below it and still shows "Merged". On the other
   track that left two milestones off `main` for a day and took an extra PR to fix.
4. **"Merged" isn't the same as "on main".** After a merge, check that the change is on the target
   branch (`git log origin/develop` or `origin/main`) before deleting any branch.
5. Pull before you write, and check open PRs and branches for the same files. Several sessions work
   in these repos.
6. In STATE, edit only your own stream's file.
7. No force push and no hard reset. This repo's `.claude/settings.json` blocks both.
8. **These repos are public.** Commit with the identity the repo's `CLAUDE.md` sets, and check it
   with `git log --format='%an <%ae>' -1` before pushing. Never commit a hostname, IP address,
   internal path, personal email, account detail, secret or third-party file without a licence to
   share it.

## How a session reports back

A Code session can't post into a Duet channel. So its report has to sit where Duet can read it.

1. The channel that sent the brief owns the follow-up. It reads the session's reply, tells Saran
   what needs him, and updates the task.
2. The session ends each milestone with a report in its own reply, in this order:
   - Done and checked, with the checks that passed (test counts, sweep numbers)
   - Not done or failed, with the output
   - Waiting on Saran, numbered (rulings named by their letter or D-number)
   - Repo state: branch, PR number, PR base, merged or not
   - Notes for another stream, each with that stream's name
3. The same "waiting on Saran" lines go into the stream's state file in the same PR.

## Before you start (any session)

1. Pull. Read the repo's `CLAUDE.md`, this page, [`STATE.md`](../STATE.md), then your stream's file.
2. For grammar work, read [`DESIGN.md`](../DESIGN.md) §4a and the newest entries of
   [`DECISIONS.md`](../DECISIONS.md).
3. Check open PRs and branches for the files you will touch.
4. If you can't open a repo, ask for it to be added to your session, rather than handing the reading
   to another session.
5. Check out `develop` and pull it before your first commit (see branch rule 2).

## Open questions for Saran

1. **Move the root design documents into `docs/`?** `DESIGN.md`, `DECISIONS.md`, the blueprint and
   the roadmaps sit at the root today. Moving them means updating links in the README, `CLAUDE.md`,
   the code repo, and the site's `status.json`, and pausing appends to `DECISIONS.md` for that PR.
   Proposed: leave them at the root and index them from `docs/README.md`.
2. ~~Branch flow for the build sessions.~~ **Settled 2026-11-30 (Saran):** every session pushes
   straight to `develop`; see branch rule 2.
3. **ief-web decisions.** `ief-web` keeps its own ADR and blueprints in its `docs/`. Keep new ief-web
   decisions there, with an index row here, or write them here?
4. **`CODE-STATUS.md` names an internal server and port** in its "Shape" section. Reword it to "runs
   on the project's own server"? That file mirrors the code repo, so the session that keeps it in
   sync should make the change.
5. **`NEXT-SESSION.md`** is a superseded July snapshot. Delete it, or keep it as history?
