# Critique and review record

**Status:** working method set up 2026-12-29 (Saran's direction); PR-native review workflow from
2026-12-30 (D-035).
**Normative sibling:** [Product contract — alpha API v0.1](../product/PRODUCT-CONTRACT.md)
**Purpose:** keep design, implementation and testing from being one self-confirming loop. The critic
checks the work against the contract and against evidence; the developer implements; Saran decides.

## Roles

| Role | Owns | Does not |
|---|---|---|
| Saran (project owner) | Accepts contracts, rulings and merges; sets priorities; final human approval | — |
| DeepSeek (critic) | Product contract, evaluation design, design record, review findings; posts reviews as `dsh-critic[bot]` | Write production code, silently rewrite decisions, approve or merge, or turn a review into a new manifesto |
| Claude Code (developer) | Code, tests, deployment, implementation notes, the review request in the PR, and keeping the other design docs in step | Redefine the contract or product without raising it; approve or merge |

The dedicated critic commenter is the org-level GitHub App **`dsh-critic`**; the human account is
**`ssaravanan3`**. `ief-admin` and `asaravanan75-eng` are not used for reviewer comments. Only Saran
approves and merges.

The exchange happens in the PR: the developer opens the PR and writes the review request in it; the
critic posts a GitHub review; the developer replies and pushes. The critic may read and run the code
repo but does not edit production code. If the contract and the code disagree, the contract wins for
the target and the code repo's `CLAUDE.md` wins for current state; the disagreement is a finding.

## Review protocol

1. The developer pushes to `develop`, opens the PR from `develop` into `main` (D-037), writes the review request in the PR description or first comment
   (parts below), and applies `critic:ready`.
2. The critic reviews the PR at its head SHA: reads the diff, relevant tests and docs, and runs
   available checks. The critic posts **one GitHub review on the PR** with a verdict, findings and
   answers; file/line evidence goes in inline comments where useful. The critic sets
   `critic:blocked` or `critic:signed-off`. The critic **does not approve or merge**.
3. The developer replies in the review threads, pushes fixes (and nothing else) to `develop`, resolves or answers the threads, and
   sets `dev:fixed` (and `critic:ready` for another round).
4. The critic re-reviews only the new head and updates the review and labels.
5. Saran reads the PR and the critic's sign-off, then approves and merges. Where branch protection
   requires a formal GitHub approval from a non-author and the PR author is Saran's account, use a
   non-author identity for the PR; otherwise the owner merge is the human approval.

Review starts are **manual for now** (D-035): there is no scheduled DSH task and no PR watcher. Saran
triggers a review. DSH's native GitHub webhook overlay exists but is not adopted.

Labels carry the visible state in both repos:

| Label | Meaning |
|---|---|
| `critic:ready` | Developer has finished and requests review |
| `critic:blocked` | The critic has blocking findings |
| `critic:signed-off` | The critic signed off; Saran may approve or merge |
| `dev:fixed` | Developer has addressed findings and is ready for re-review |

## Review request (in the PR)

Keep it to about one page; put it in the PR description or the first comment:

1. **What to review:** repo, PR, commit SHAs, contract version.
2. **How the developer reads the contract:** choices made where the text left room.
3. **What changed and what was measured.**
4. **Challenges and open questions:** each names the contract line and gives a reason.
5. **Where to look:** riskiest files or areas first.
6. **How to check:** commands, and what the developer did not check.
7. **What to return:** verdict, findings by level, answers to the questions; the review is filed on
   this PR.

If the PR changes after the request, add a dated line with the new SHA. A request is not evidence: the
critic checks the work, not the summary.

## Review content and evidence

A review records the reviewed SHA, contract version, what passed, blocking findings, non-blocking
findings, questions, answers to them, and the checks that would resolve open points. No review without
evidence: cite a file and line, a test, command output or a reproduction. A finding is **blocking**
when it violates the contract or the trust rules and **non-blocking** otherwise (quality, clarity,
follow-up). Product-direction changes go to the contract or `DECISIONS.md`, not into a review. The
developer fixes, states what changed, and the critic rechecks. A machine-readable verdict block is
optional; if used, the prose review remains authoritative.

## Questions every review must ask

1. What is the claim, and what evidence supports it? What would falsify it?
2. Which user and which job does this improve? Is there a measurement, or only an assumption?
3. What does it cost in tokens, latency, follow-up calls, or context?
4. What happens when the source is wrong, silent, or ambiguous? Is there an honest gap?
5. Does it create an unadvertised write, network call, log, or data retention?
6. Is the source licensed, attributed, and version-pinned? Are any licence or trust claims
   overstated?
7. Does it respect the contract's scope, or quietly expand the product?
8. Is this a principle, a default, or a hypothesis? If it is a hypothesis, what test updates it?

## File naming

- Interviews and analyses: `YYYY-MM-DD-<subject>.md` in this folder.
- Design decisions: `DECISIONS.md`; append-only.
- Implementation reviews: the GitHub review on the PR under review; not committed.
- Review requests: the PR description or first comment; not committed.
- A review that changes durable design: a D-numbered entry in `DECISIONS.md` with a link to the PR.
- Historical review and request files were removed from this repo in D-035.

## Guardrails

- These repos are public: no hostnames, internal paths, account details, secrets, or private
  conversation content.
- Do not commit review transcripts or review requests to this repo; GitHub PRs are the record.
- Do not let the critic's fluency substitute for measurements or scholar review.
- Do not let the developer's test suite define the product; tests check the contract, not the other
  way round.
- The critic's own predictions, including the ones in the interview record below, are hypotheses to
  be tested.
- No third-party review bot is used; the agents are the DSH critic and Claude Code, and Saran makes
  the decisions.

## Open questions

1. Should the critic review be required for every alpha change, or only at milestone gates?
2. Should the critic have write access to the code repo for tests/fixtures, or remain read-only there?
3. What minimal usage evidence should be collected from the alpha without storing user words?
4. When should the manual review trigger be replaced by a scheduled DSH task or the native GitHub
   webhook overlay?
5. If formal GitHub approvals are required, which non-author identity should open PRs?
