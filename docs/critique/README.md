# Critique and review record

**Status:** working method set up 2026-12-29 (Saran's direction); review requests added 2026-12-30 (D-034).
**Normative sibling:** [Product contract — alpha API v0.1](../product/PRODUCT-CONTRACT.md)
**Purpose:** keep design, implementation and testing from being one self-confirming loop. The critic
checks the work against the contract and against evidence; the developer implements; Saran decides.

## Roles

| Role | Owns | Does not |
|---|---|---|
| Saran (project owner) | Accepts contracts, rulings and merges; sets priorities | — |
| DeepSeek (critic) | Product contract, evaluation design, design record, review findings | Write production code, silently rewrite decisions, or turn a review into a new manifesto |
| Claude Code (developer) | Code, tests, deployment, implementation notes, a review request per PR, and keeping the other design docs in step with what was built (D-034) | Redefine the contract or the product without raising it |

The exchange happens through the repo: the developer commits code on `develop`; the critic commits
reviews and rationale to this design repo. The critic may read and run the code repo but does not edit
it. If the contract and the code disagree, the contract wins for the target and the code repo's
`CLAUDE.md` wins for current state. The disagreement is a finding.

## Review protocol

0. **The developer writes a review request** for every PR that needs sign-off (Saran, 2026-12-30): a short
   prompt, specific to that PR, saved as `requests/YYYY-MM-DD-<repo>-pr-<number>-<subject>.md` and given
   to Saran to pass on. See "Review requests" below.
1. The developer reports the reviewed SHA, the contract version, what changed, commands/tests run,
   known gaps, and any contract ambiguity.
2. The critic reads the diff, the relevant tests and docs, and runs available checks where possible.
   A finding that cannot be reproduced or pointed to in the work is labelled as a question, not a
   defect.
3. The review records: reviewed SHA, contract version, what passed, blocking findings, non-blocking
   findings, questions, and the checks that would resolve them.
4. No review without evidence: cite a file/line, test, command output, or reproduction. No sign-off
   based on a promise.
5. Findings use two levels: **blocking** (violates the contract or the trust rules) and
   **non-blocking** (quality, clarity, follow-up). Product-direction changes go to the contract or
   `DECISIONS.md`, not into a review.
6. The developer fixes, states what changed, and the critic rechecks. The critic does not rewrite the
   implementation.

## Review requests

Keep it to about one page. Ask for what this PR needs, not for a general review. It has these parts:

1. **What to review:** repo, PR, commit SHAs, contract version.
2. **How I read the contract:** the choices made where the text left room.
3. **What I did:** a few lines, with measured results.
4. **Challenges and open questions:** each one names the contract line and gives a reason.
5. **Where to look:** files in order of risk, and what would count as a defect there.
6. **How to check:** commands, and what the developer did *not* check.
7. **What to return:** verdict, findings by level, and where the review is filed.

If the PR changes after the request, add a dated line with the new SHA. A request is not evidence: the
critic checks the work, not this summary.

## Questions every review must ask

1. What is the claim, and what evidence supports it? What would falsify it?
2. Which user and which job does this improve? Is there a measurement, or only an assumption?
3. What does it cost in tokens, latency, follow-up calls, or context?
4. What happens when the source is wrong, silent, or ambiguous? Is there an honest gap?
5. Does it create an unadvertised write, network call, log, or data retention?
6. Is the source licensed, attributated, and version-pinned? Are any licence or trust claims
   overstated?
7. Does it respect the contract's scope, or quietly expand the product?
8. Is this a principle, a default, or a hypothesis? If it is a hypothesis, what test updates it?

## File naming

- Interviews and analyses: `YYYY-MM-DD-<subject>.md` (this folder).
- Review requests: `requests/YYYY-MM-DD-<repo>-pr-<number>-<subject>.md`.
- Implementation reviews: `reviews/YYYY-MM-DD-<reviewed-sha>-<subject>.md`.
- Corrections are recorded in place with a dated note; never silently rewrite an older record. If a
  review is superseded, link the new one from the old one.

## Guardrails

- These repos are public: no hostnames, internal paths, account details, secrets, or private
  conversation content.
- Do not let the critic's fluency substitute for measurements or scholar review.
- Do not let the developer's test suite define the product; tests check the contract, not the other
  way round.
- The critic's own predictions, including the ones in the interview record below, are hypotheses to
  be tested.

## Open questions

1. Should the critic review be required for every alpha change, or only at milestone gates?
2. Should the critic have write access to the code repo for tests/fixtures, or remain read-only there?
3. What minimal usage evidence should be collected from the alpha without storing user words?
