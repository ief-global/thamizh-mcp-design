# Product Contract — Thamizh MCP alpha API (v0.1)

**Status:** accepted by Saran 2026-12-30 (D-034) · drafted 2026-12-29 (revised for D-032/D-033)
**Normative for:** the alpha implementation (Claude Code)
**Rationale:** [Design interview and critic review](../critique/2026-12-29-design-interview.md)
**Source decisions:** [D-032](../../DECISIONS.md) — S2PT retired; active A/B gold lexicon selected;
[D-033](../../DECISIONS.md) — full Neelambikai work accepted for later primary promotion
**Scope:** for the alpha, this file overrides older design docs; the code repo's `CLAUDE.md` still
governs current code state.

**Alpha source status.** The active equivalents artifacts are the Pavanar compilation and the 1938
Neelambikai abridgement. The full Neelambikai work is accepted for later primary promotion (PDM 1.0)
but is **not** in alpha: its OCR is not an acceptable transcription. See D-033.

## Product

Thamizh MCP is a developer-facing capacity layer for source-grounded Tamil word analysis. The alpha is
a narrow research preview.

## Alpha 0.1 — the contract

A token-gated REST API on a self-hosted VM, over the existing engine.

- **Endpoints:** `POST /v1/analyze` and `GET /healthz`.
- **Input:** one Tamil word (≤100 characters); optional `sections` from `origin`, `root`, `meaning`,
  `formation`, `grammar`, `native_equivalent`; optional `allow_enrichment` (default `false`). Reject
  empty, multi-word and non-Tamil input.
- **Output:** the current [WordAnalysis schema](https://github.com/ief-global/thamizh-mcp/blob/develop/src/thamizh_mcp/schema.py)
  in a versioned envelope (`api_version`, `request_id`, `analysis`), with stable machine-readable
  errors. Unsupported fields are explicit gaps, never invented values.
- **Native equivalents:** in scope only from the D-032 gold lexicon; cite artifact + leaf/page. No
  S2PT and no per-sense `tamil_alternatives` from Wiktionary.
- **Enrichment:** evolving sources are queried only when `allow_enrichment=true`; otherwise no network.
  Document this.
- **Access:** invite-only bearer tokens, documented rate limits, timeouts and input limits. No
  accounts, UI or anonymous access.
- **Out of scope:** MCP transport, context/sentence resolution, generation, the full Neelambikai work
  until its transcription is verified (D-033), other new sources or rules, production SLA. MCP and
  context are the next milestone.

## Trust rules (must)

1. **S2PT is forbidden.** No fallback. The replacement is used only after its pin, not as a raw OCR
   shortcut.
2. **Gold has a narrow role.** It is the source of record for native-equivalent candidates and
   borrowed-word evidence — not grammar, meaning or etymology. Membership does not identify source
   language.
3. **Claims are supportable.** A resolved claim carries a source reference or gap; ambiguity stays
   visible.
4. **No hidden retention.** No durable storage/logging of words, responses or tokens; transaction
   logging off; no persistent word cache. Operational logs may carry route, status, timing and
   `request_id` only; aggregate counts allowed.
5. **Errors are truthful.** Missing capability is a gap, not a guess; structured errors, not HTML.
6. **Attribution follows the artefacts.** Name Pavanar's words (compiled by வள்ளுவர் வள்ளலார் வட்டம்)
   and T. Neelambikai Ammaiyar's 1938 அகர வரிசை. CC0 1.0 comes from archive.org item metadata, not a
   publisher release.
7. **No overclaiming.** No context, purity or attestation claims the data cannot support.

## Definition of done

- Validation, auth, rate limits, timeouts, error envelope, health check and no-logging are tested.
- Both active D-032 editions are pinned with hashes and a manual leaf map; the derived lexicon is
  checked against the page images (method: D-036); no raw OCR is promoted as gold.
- S2PT is gone from every service path; native equivalents come only from the pinned gold lexicon with
  artefact + leaf/page and correct attribution.
- API docs, attribution, data policy and a self-hosted deployment runbook are included; no secrets in
  the repo. The critic signs off against this contract.

## Success — first research preview

3–5 invited developers complete a first call using only the docs; 20+ genuine calls; no breach of the
trust rules; the top integration blockers are captured. Then decide: continue, adjust or stop.
Language coverage, extra sources and benchmark scores are not alpha success criteria.

## Open questions

1. ~~Saran to accept this contract.~~ Accepted 2026-12-30.
