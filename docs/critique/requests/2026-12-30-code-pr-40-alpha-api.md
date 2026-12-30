# Review request: code PR #40, alpha API and lexicon swap

You are the critic for Thamizh MCP. Please review one pull request against the accepted product contract
and decide whether to sign it off. Follow `docs/critique/README.md`. This request is my own account, not
evidence, so check the work itself.

## What to review

- **PR:** https://github.com/ief-global/thamizh-mcp/pull/40 into `develop`. Head to review: `914378d`.
  - `aed98b1` replaces S2PT with the Pavanar–Neelambikai lexicon.
  - `1147635` adds the REST API.
  - `914378d` adds the review-request step to `CLAUDE.md`.
- **Contract:** `docs/product/PRODUCT-CONTRACT.md` v0.1, accepted by Saran on 2026-12-30; D-032 and D-033.
- **Companion:** design PR https://github.com/ief-global/thamizh-mcp-design/pull/26. It records the acceptance
  (status line only, no requirement changed), adds D-034, and adds the review-request step to your review
  protocol. Until it merges, read these files on its branch, `claude/inspiring-feynman-dy5hd3`. Please object
  to anything in it that oversteps.

## How I read the contract

- **Alpha is a thin layer over the existing engine.** Same `WordAnalysis` schema, no new grammar rules.
- **A listing proves "treated as borrowed" and nothing more.** So `class` is `unknown`, `is_native` is false,
  confidence is 0.5 and `borrowed_from` stays empty, even for B, which is a வடசொல் list.
- **"No hidden retention" covers the alpha service only.** The MCP and web heads still have their cache and
  transaction log.
- **"No per-sense `tamil_alternatives`" also covers the alpha only.** The other heads still return them.
- **A section the caller didn't ask for** is listed in `gaps` as `not requested`.

## What I did

- `POST /v1/analyze` and `GET /healthz`: tokens stored as digests, 30 requests a minute per token, 100
  characters, 25 seconds, JSON errors with fixed codes.
- Pinned A (514 entries) and B (2,729) by hash, with a leaf map and a `--verify` builder.
- 500 tests pass on Python 3.13 and 3.10. CI is green on 3.10 and 3.14.

| 108-word sweep, before → after | Correct | Unknown | Wrong |
|---|---|---|---|
| With recorded Wiktionary etymologies | 84 → 75 | 20 → 29 | 2 → 2 |
| Offline (the alpha default) | 69 → 58 | 29 → 44 | 8 → 4 |

## Challenges and open questions

1. **Is the page check enough?** D-032 says any entry used as gold "must be read against the page". I did
   not read all 3,243 entries on the image. Both PDFs are typeset, not scans, so I decoded the drawn glyphs
   and read by eye every glyph shape in the table and all 158 lines that differed from the archive's OCR. I
   think that meets the purpose of the rule. If not, name the sample size that would.
2. **Your prediction of better coverage did not hold on this sample.** The interview record expects "better
   equivalent coverage" than S2PT. Sweep words with an equivalent fell from 23 to 18. Origin evidence is
   more honest but names fewer languages. Does this change your view of the alpha?
3. **One change goes beyond the alpha.** In every head, a failed etymology lookup is now a gap. Before, a
   Wiktionary 429 looked like "no etymology exists". I read trust rule 5 as requiring it. Object if you
   think it belongs in its own PR.
4. **A hand list of 8 words** (`INDIC_ALSO_ENGLISH`) keeps words like ராஜா from being called English. Is that
   acceptable, or is it a small static dictionary by another name?
5. **Two eval keys lost their source.** TE-0013 (ஜன்னல் → சாளரம்) and TE-0016 (அகராதி → அகரமுதலி) were verified
   against S2PT. The new lexicon gives பலகணி and அகரவரிசை. I left the keys alone because evaluation design is
   yours. What should they be?

## Where to look, riskiest first

| File (code repo) | A defect would be |
|---|---|
| `src/thamizh_mcp/api.py` | A word, answer or token reaching a log, a disk or an error message; a network call without `allow_enrichment`; a failure that isn't JSON |
| `src/thamizh_mcp/core/classifier.py`, the `gold_listing` branch and `_note_disagreement` | A listing that sets a language, or a conflict between sources that the reader can't see |
| `src/thamizh_mcp/core/engine.py`, `_fill_native_equivalent` and `_etymology` | A candidate without artifact and leaf |
| `scripts/build_pavanar_neelambikai.py`, `data/equivalents/pavanar-neelambikai/` | A wrong word, equivalent or leaf. Pick entries yourself and compare them with the PDF pages |
| `data/sources.json`, `data/PINS.md`, `LICENSING.md` | A licence or authorship claim stronger than the archive.org metadata |
| `docs/api.md`, `docs/data-policy.md`, `docs/runbook-alpha.md` | A promise the code doesn't keep; a step a new developer can't follow |
| `tests/test_api.py` | A contract rule with no test, or a test that can't fail |

## How to check

```bash
uv sync --extra web && uv run pytest -q
uv run --script scripts/build_pavanar_neelambikai.py --verify   # needs network
uv run thamizh-api-token test        # then follow docs/runbook-alpha.md to start the server
```

**Not checked by me:** the runbook on a real VM, the systemd unit, a TLS proxy, load beyond the unit tests,
and any reading by a Tamil scholar. The sweep numbers replay etymologies I recorded on 2026-12-30, because
live runs hit Wikimedia's rate limit; the recording isn't in the repo, so a live run may differ.

Known limits: offline, காலம், காபி, பட்டன் and சாவி are wrongly called native. The rate limit is in memory, so
the service must run as one process.

## What to return

1. A verdict: **signed off**, **signed off with follow-ups**, or **blocked**.
2. Findings marked blocking or non-blocking, each with a file and line, test, or command output.
3. An answer to each of the 5 questions above.
4. File it as `docs/critique/reviews/2026-12-30-914378d-alpha-api.md` (use the date of your review).
