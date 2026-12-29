# Product Contract — Thamizh MCP alpha API (v0.1)

**Status:** draft for Saran's acceptance · 2026-12-29
**Normative for:** the alpha implementation (Claude Code)
**Rationale:** [Design interview and critic review](../critique/2026-12-29-design-interview.md)
**Scope:** for the alpha, this file overrides conflicting parts of older design docs. The code repo's
`CLAUDE.md` still governs current code state.

## Product

Thamizh MCP is a developer-facing Tamil capability layer: source-grounded analysis of one Tamil word,
for use by other software and LLM systems. The alpha is a narrow research preview that tests whether
developers can integrate that capability.

## Alpha 0.1 — the contract

A token-gated REST API on a self-hosted VM, backed by the existing engine.

- **Endpoints:** `POST /v1/analyze` and `GET /healthz`.
- **Input:** one Tamil word (≤100 characters); optional `sections` drawn from `origin`, `root`,
  `meaning`, `formation`, `grammar`; optional `allow_enrichment` (default `false`). Reject empty,
  multi-word and non-Tamil input.
- **Output:** the current [WordAnalysis schema](https://github.com/ief-global/thamizh-mcp/blob/develop/src/thamizh_mcp/schema.py)
  inside a versioned envelope (`api_version`, `request_id`, `analysis`), with stable
  machine-readable error codes. Unsupported fields are explicit gaps, never invented values.
- **Meaning and live sources:** a field is returned from an evolving source only when the request sets
  `allow_enrichment=true`; this must be documented. With it off, no network lookup is made.
- **Access:** invite-only bearer tokens, documented rate limits, timeouts and input limits. No
  accounts, UI, or public anonymous access.
- **Out of scope:** MCP transport, context/sentence resolution, generation, native-equivalent or
  pure-Tamil candidates in any field (including `native_equivalent` and per-sense
  `tamil_alternatives`), new linguistic rules or sources, production SLA. MCP and context are the next
  milestone. The alpha uses no S2PT data.

## Trust rules (must)

1. **S2PT is removed** from the alpha, including its use as an origin signal. It is stale; do not
   reintroduce it. Its replacement is a separate source-pinning task (TVA on archive.org is the lead).
   Expect more honest gaps in origin classification until that lands; do not fill them by guessing.
2. **Support is visible.** Every resolved claim carries a source reference or an explicit gap.
   Ambiguity is returned, never silently resolved.
3. **No hidden retention.** No durable storage or logging of words, responses, or bearer tokens.
   Transaction logging is off; no persistent cache of user words. Operational logs may contain route,
   status, timing and `request_id` — never word text. Aggregate counters are allowed.
4. **Errors are truthful.** Missing capability is a gap, not a guess; structured errors, not HTML
   or bare prose.
5. **Source rights stay attached.** Licence and attribution metadata must be preserved in responses.
6. **No overclaiming.** The API must not claim context, purity, attestation-only, or grounding it does
   not have.

## Definition of done

- Input validation, auth, rate limits, timeouts, error envelope, health check and no-logging behaviour
  are tested.
- API docs show curl examples, limits, data policy, attribution and supported sections.
- No S2PT call path remains in the alpha service; no native-equivalent claims are made.
- A self-hosted VM deployment with a runbook; no secrets in the repo.
- The critic has reviewed the implementation against this contract and signed off.

## Success — first research preview

3–5 invited developers complete a first call using only the docs; 20+ genuine calls; no breach of the
trust rules; the top integration blockers are captured. Then decide: continue, adjust, or stop.
Language coverage, extra sources and benchmark scores are not alpha success criteria.

## Open questions

1. Saran to accept this contract.
2. Which TVA/archive.org source replaces the removed S2PT path? The
   [TamilVirtualAcademy collection](https://archive.org/details/TamilVirtualAcademy) is the lead. It does
   not gate this alpha.
