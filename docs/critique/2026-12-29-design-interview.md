# Design interview and critic review — Thamizh MCP

**Status:** reference record; not normative. The current target is the
[Product Contract — alpha API v0.1](../product/PRODUCT-CONTRACT.md).
**Date:** 2026-12-29
**Participants:** Saran Saravanan (project owner); DeepSeek (critic, running in DSH Desktop).
**Method:** written Q&A, followed by the critic's analysis. Answers are lightly copy-edited for
readability; meaning is unchanged. Subsequent decisions and corrections are in the last section.

> **Later same day:** the S2PT replacement question was resolved by D-032, and D-033 added the full
> Neelambikai work (accepted for later primary under PDM 1.0, but not in alpha because its OCR and
> `djvu.txt` are not an acceptable transcription). The active source is the Pavanar–Neelambikai lexicon
> described in
> [`sources/lexicon/pavanar-neelambikai/README.md`](../../sources/lexicon/pavanar-neelambikai/README.md).
> The source check corrected the author attribution: items B and C are by T. Neelambikai Ammaiyar, not
> by Pavanar, and item A is a compilation of Pavanar's words. See D-032 and D-033.

> Read the product contract first if you are building. Read this if you are reviewing, challenging,
> or extending the design. The contract is the target; this file is the reasoning and memory behind it.

## Short version

The product is a **developer-facing Tamil capability layer**, not a dictionary: source-grounded
analysis of Tamil words for use by other software and LLM systems. The first customer is a developer;
the long-term beneficiary is a wider set of LLM users. The MCP server is a delivery channel, not the
product. Success is better Tamil output in context, not the size of the analyser's inventory.

The critic's main conclusions:

- The project is strong on the **supply side** (sources, citations, morphology, provenance) and still
  hypothesis-driven on the **demand side** (who calls it, in which loop, at what token/latency cost,
  and what changes for them).
- The stated rationale fuses two theses: **tokenisation/representation** and **MCP distribution**.
  They are related but not the same; an MCP call does not fix how a model tokenises Tamil.
- The five "non-negotiables" mix invariants, policies and hypotheses. Only provenance and honest
  uncertainty are invariants; the rest need to be labelled and tested.
- The output is written for an auditor, not yet for an LLM under a context budget. The server's own
  token cost is unmeasured.
- "Return all analyses" is defensible for an analyser but insufficient for an LLM answer. Context is
  the key missing input, not a v2 nicety.
- Curation is a strength, but it does not prove that a cited verse supports the claim, nor that a
  model's final answer is faithful to the evidence. Both need measurement.

## The interview

### 1. The user and the job
**Question.** "Native Tamil speaker" is broad. Pick the one user you most want to serve in the next
six months — student, teacher, translator, editor, developer — and the one job the MCP must win. What
does an LLM do today, and what visibly changes when the server is attached?

**Answer.** "If I have to pick one audience, I'll pick developer. Since I envision a system-to-system
communication tool, it first needs to cater to developers who can use this Tamil MCP server in their
tool integration, so they can further develop Tamil-native products using them. Current LLMs apply
statistical inference based on their learned data. In their learned datasets there isn't much
representation of native Tamil texts. Even if they are trained on Tamil datasets, the agglutinative
nature of Tamil causes the LLM's learning method to lose meaning (token explosion, lost lemma and
meaning). The intention of the tool is to solve that problem."

### 2. Why MCP, and what is the release test?
**Question.** Why is an MCP server the right primary interface rather than a library or REST API? You
have 442 tests and no published release; what is the adoption path, and what evidence would make you
conclude the MCP-first hypothesis was wrong? What has to be true before you stop adding sources and
ship to real users?

**Answer.** "The idea is to interface this with all future LLM models, not limit it to IT developers,
who are the only population comfortable with library or REST API calls. We need to reach a wider
audience and increase adoptability; providing this solution/product in an MCP format will help increase
that."

### 3. Mission and "pure Tamil"
**Question.** Is the project fundamentally descriptive (what Tamil is), prescriptive (what good Tamil
should be), or LLM-capability infrastructure? Is "pure Tamil equivalent" a recommendation the server
should make, or one mode among several? What would you change if many native speakers used only the
borrowed form?

**Answer.** "It's a simple, light nudge for native Tamil users to use a pure Tamil equivalent. We don't
want to thrust or enforce pure Tamil, but let the users decide. We want to provide an alternative and
show the users that an alternative exists. It should be focused on LLM-capability infrastructure rather
than a purist Tamil movement."

### 4. Authority for modern Tamil
**Question.** Does "Tholkappiyam-first" mean the classical text governs every grammar claim, including
modern technical Tamil, dialects, and code-mixed usage? Where it is silent or contested, what is the
source hierarchy — and who is allowed to overrule it? How do you keep "classical rule" and "modern
convention" distinguishable in the output?

**Answer.** "No, Tholkappiyam cannot dictate modern technical Tamil and dialects, since it does not have
them in it. Same with Nannūl, a medieval Tamil grammar that can address changes until its release (13th
century). Modern Tamil explanations should be built as an extension of Tholkappiyam and Nannūl grammar.
Classical and modern convention should be blended, with a subtle push to use classical Tamil — to
re-introduce it into modern Tamil usage."

### 5. Ambiguity and context
**Question.** Returning all analyses is defensible for an analyser, but an LLM answer needs a choice;
leaving that choice to the model is where errors enter. Is "return all analyses" a hard principle?
Would you accept optional sentence context in v1 and a context-resolved result with alternatives
retained? If not, what is the intended division of labour between server and model?

**Answer.** "Yes, I accept optional sentence context in v1."

### 6. Attestation, correctness, and error tolerance
**Question.** The top-level rule says "attested-only," but the schema allows `attestation:
"proposed"`. Which is the real policy? More deeply, is "attested" a quality bar or merely an evidence
class? On the 108-word sweep you accept 12 unknowns but 2 wrong. What target precision do you want for
a tool an LLM may trust, and how should the server behave when it has a partial answer?

**Answer.** "`attestation` is an evidence class, where attested words have more weight, but if none can
be found/attested, a `proposed` based on the rule engine is an acceptable middle path. Again, the
intention is not purist, but for known and attested words, we want to gently push them to mainstream
use."

### 7. Provenance depth
**Question.** You verify that every cited verse resolves in the pinned edition and every source is
registered. But resolving a citation is not the same as the verse *entailing* the rule. Who does that
semantic audit, how is disagreement recorded, and can a user reproduce what an evolving source said at
retrieval time? Do you store snapshots/hashes or only URLs and dates?

**Answer.** "Much of what you are asking is not built yet and is open for discussion. I'm open to
building it in whatever is the optimized way to make this product successful. The idea is not to get
bogged down with presumed assumptions and not leave that for open interpretation. We need to work on
some fundamentals, but anything the fundamentals can't answer, we need to evolve."

### 8. Tool surface and token economics
**Question.** Nine overlapping tools with long descriptions and rich nested JSON may be right for a
scholar, but MCP exists to make an LLM use the data under a context budget. Have you measured
tool-selection precision/recall, tokens added per call, and whether the verbose evidence improves final
answers? Would you collapse the surface or offer compact versus full output modes if the data said so?
What is the primary constraint: auditability or model utility?

**Answer.** "I agree with you on this. When the Phase 0 design was finalized, we didn't anticipate
this, but it is now visible. I was even thinking of breaking these tools into individual services or
small products to keep them lightweight and purpose-built. For example, word separation and join
(பகுபத உறுப்பிலக்கணம்) alone could be a separate tool. We haven't tested tool-selection precision,
tokens added, etc. This whole exercise of revisiting the tool build is because it is taking time and we
didn't get to the tool-testing phase; we want to evaluate whether we are going in the right direction.
The idea is to rewrite the design with another LLM serving as a critic and direct the coding LLM in the
right direction. We used one LLM to design, code, and test — all by one. Now I see the value of one LLM
critiquing the other without writing the actual code."

### 9. The usage contract
**Question.** Should the server only supply data, or should it actively shape how the model cites,
reports gaps, treats low confidence, and avoids extending beyond the evidence? Should that contract
live in tool descriptions, MCP prompts/resources, output fields, or client instructions — and how do
you test that the model actually follows it?

**Answer.** "How big will the task be if MCP dictates the usage contract, or which layer it should lie
in? If LLMs are going to have more reasoning power, then I'll let the MCP just supply the data and let
the LLMs infer it. Again, based on the critique outcome, this can change."

### 10. Self-enrichment, consent, and untrusted sources
**Question.** What exactly turns a transaction "gold": a query, a cached pull, or independent
verification? For the hosted service, what are the consent, retention, and privacy rules? How do you
prevent a wrong answer from re-entering as future evidence, and how do you handle prompt injection or
manipulation in evolving web sources?

**Answer.** "If a word has been cited in our gold sources before, then it is considered a gold record.
Also, if a word can be explained based on our rule engine built from our gold sources and citations,
then that is considered settled. Other than that, all other checks and balances to avoid wrong answers
re-entering as future evidence etc. are yet to be built. Currently we don't have a clear path for it."

### 11. Evaluation and the north star
**Question.** "Morphological lift" on exam-style questions is a useful proxy, but it may not capture real
usage. What real tasks should v1 be judged on — reading, editing, translation, writing, code-mixed
chat — and what would make the lift metric misleading? Do you also measure citation faithfulness,
overconfidence, unnecessary tool calls, latency, and token cost? How do you grow fixtures without
turning the eval into a memorisation target?

**Answer.** "Our citation faithfulness will be high, as we are hand-picking and curating the content.
In fact, one of the strengths of our MCP is the selection of source materials. These are vetted by
scholars over the years and are considered the north star for high Tamil syntax accuracy. The real task
should be judged on the way the LLM and harness produce/write the tokens/words back. They need to be
meaningful, with full reasoning of the context. That's our north star to measure the output. For the
rest of your questions, I don't have the answer for it and I need you/the LLM models to guide me to
get to the right place."

### 12. Which principle is actually a hypothesis?
**Question.** Of the five non-negotiables, which are commitments you would keep even if the evidence
turned against you, and which would you give up first? Which one are you least sure about right now?

**Answer.** "To answer this, the principle that the tool follows needs to be listed first. Once we know
the principles captured, we can try to answer this question."

## What the critic heard

1. **The centre of gravity is the LLM, not the word.** The analyzer is the substrate; the product is
   better Tamil in generated or understood context.
2. **The first customer is a developer, but MCP is the reach channel.** The delivery format is not the
   product contract.
3. **The linguistic stance is layered.** Classical grammar is authoritative where it applies; it does
   not legislate modern technical Tamil or dialects. There is a preference for classical/pure forms,
   but not a purity enforcement product.
4. **The evidence stance is graded.** Attested evidence should carry more weight; rule-derived or
   proposed alternatives are acceptable when attestation is absent. The current schema does not yet
   distinguish those classes cleanly.
5. **The interface is still open.** Context is now accepted; the tool surface is being questioned;
   token/tool measurements do not exist yet.
6. **The trust infrastructure is known debt.** Semantic citation audit, snapshots and reproducibility,
   gold promotion, consent, and evaluation are not built.
7. **The process is being corrected.** One model designed, coded, and tested everything. A critic
   role is being added before more code is committed.

## The central issue

The project fuses two theses:

**A. Representation thesis.** LLMs handle Tamil badly partly because tokenisation fragments
agglutinative words and loses lemma and meaning. The fix belongs in representation: de-agglutinated
retrieval, morpheme-aware embeddings, lemma-plus-feature generation, possibly tokenizer or pretraining
work.

**B. Distribution thesis.** Agents should call an MCP server for reliable Tamil analysis. The fix
belongs in tool invocation: context, compact outputs, host compatibility, and an interface the model
reaches for.

Both are real. **A is not solved by B.** An MCP call is an inference-time action; it does not change
how the model tokenises Tamil, and it helps only when the model chooses to call it. The roadmap has
interventions closer to A (de-agglutinated retrieval, the realizer, the tokenizer). If A is the
mission, an MCP-only v1 is insufficient. If B is v1, success is measured in the agent loop, and a
single-word analyzer is not yet designed for that loop.

The related diagnosis: the **supply side** is rigorous; the **demand side** is still a hypothesis.

## Challenges

1. **Developer-first points to API-first.** A developer needs a stable, versioned service contract,
   SDK, predictable costs, error semantics, and deployment options. MCP is a host integration
   protocol; it is a useful channel but not a sufficient developer contract. The current test suite is
   engineering maturity, not adoption.
2. **"Tholkappiyam-first" is a scoped authority policy, not a universal rule.** The owner's own answer
   says classical grammar cannot govern modern technical Tamil or dialects. The public schema still
   renders grammar authority as `Tholkappiyam | Nannūl`, while the build already uses commentaries,
   Pāvāṇar, TVA and modern lexicons. Applicability, evidence and preference need to be separate axes.
   The word "extension" cannot substitute for evidence that a modern form follows a classical rule.
3. **The evidence classes are three concepts with two labels.** Attested, rule-derived and proposed
   are distinct. The schema offers `attested | proposed` and requires a source on every candidate;
   using a rule table as that source conflates attestation with derivation. The code README says
   attested-only, the blueprint allows proposed, and the owner allows rule-based proposals. The LLM
   cannot tell which one it is looking at.
4. **The output is an auditor's dossier, not an LLM decision record.** Section-level and word-level
   source lists, grades, verse texts, all analyses and gaps are good for a scholar. They are not
   evidence that the model reasons better. The current schema has no detail mode, no context ranking
   and no size cap; the product premise is token explosion. The default should be a compact answer
   with evidence handles; full evidence should be on request.
5. **Context is now in v1, but not in the engine.** Current tools accept one word; the FST returns
   analyses; nothing resolves them against context. If the server ignores the context it accepts, it
   misleads. If the host model must still choose, the server has not solved the choice. This is a
   product fork: server-side context resolution, or an agreement that the host resolves and the
   server only exposes alternatives. Both are valid; they need different output and evaluation.
6. **Provenance currently verifies resolution, not support.** Tests prove that a verse exists and a
   source is registered. They do not prove the verse entails the applied rule. Source curation raises
   the prior; it does not establish the mapping. The "citation faithfulness will be high" answer is a
   hypothesis about that mapping. The final LLM answer's faithfulness is a third relation, measured
   only downstream.
7. **The gold flywheel is circular until there is independent verification.** Logging a query or a
   rule-derived answer does not create new authority. It records a demand signal or repeats the
   engine's current opinion. "Gold" should mean an independently verified claim. For a developer-first
   product, query text may belong to that developer's users; logging cannot be a hidden condition of
   use. Untrusted web sources also need snapshotting and safe handling.
8. **Evaluation tests the engine, not the product.** The 442 tests and 108-word sweep measure engine
   behaviour. The 0% spontaneous tool invocation under neutral prompts is the most product-relevant
   result so far. There is still no measurement of tool selection precision, unnecessary calls, token
   cost, latency, citation compliance, or the real tasks the owner named. The 108-word sweep is a
   thermometer, not a market test.
9. **Operational readiness is part of the product.** No release, a native `foma` install dependency,
   and unresolved source-rights questions block developer adoption. A narrow research preview does not
   need complete linguistic coverage, but it needs a stable API, a clear data policy, documented
   limits, and an install path.

## What is invariant, what is policy, what is a hypothesis

| Existing non-negotiable | What it actually is | Revised formulation |
|---|---|---|
| Tholkappiyam-first | Policy | Classical-first **within its scope**; modern/dialect claims cite modern evidence; scope and conflicts are visible. |
| Self-enriching, not a static dictionary | Strategy / hypothesis | Coverage may grow automatically from sources; only verified claims gain authority; logs are observations. |
| Attested-only equivalents | Evidence policy, already relaxed | Attested > rule-derived > proposed; label them separately; proposed never masquerades as attested. |
| Provenance on every claim | Invariant | Keep; deepen to reproducible claim records: evidence, versions, mapping, review. |
| Honest gaps, never LLM-as-source | Invariant | Keep; add "no silent resolution": context may rank, not erase. |
| Classical/pure-Tamil nudge | Preference | Visible and configurable; separate from the evidence layer. |
| MCP-first | Distribution hypothesis | Test it. API/SDK is the developer contract; MCP is an agent facade. |
| Single-word v1 | Scope decision | Context was accepted; record that as a new scope decision. |
| Nine tools / full JSON / no context | Interface hypotheses | Measure them before treating them as architecture. |

If the constitution were rewritten, only these should be invariants:

1. **No unsupported certainty.** Every claim is source-backed or explicitly derived/proposed.
2. **No silent resolution.** Alternatives, conflicts and ambiguities stay visible; context may rank.
3. **Reproducible evidence.** A claim can be reconstructed from source versions, rule versions and
   mappings.
4. **User sovereignty over norms.** The evidence layer does not choose linguistic politics for the
   user.
5. **Consent and privacy over data.** User text is not training data by default.

Everything else is a default or a hypothesis. Of the original five, "self-enriching" is a mechanism
and "Tholkappiyam-first" is a scoped policy; "attested-only" needs to be rewritten as evidence classes.
Provenance and honest gaps are the real moat.

## Principles for the LLM-facing layer

1. **One task, one call.** Expose a small number of task-level tools. Keep admin tools such as
   `enrich_word` and `refresh_sources` out of the LLM's surface. The service layer can be modular
   without the agent surface being modular.
2. **Decision first, evidence second.** Default to a compact answer with support status, chosen sense
   and evidence handles. Full evidence is an explicit request.
3. **Context is a first-class input.** Use it to rank or resolve; show that it was used; keep
   alternatives. Do not claim context support without a mechanism.
4. **Encode semantics, not obedience.** Future LLMs can infer if the data says what it means. If a
   field does not distinguish derived from attested, more reasoning power cannot recover that. Keep
   instructions brief and make the output self-describing.
5. **Optimise total cost per successful task.** Tool descriptions, calls, output tokens and follow-up
   calls are all part of the budget. Measure them.
6. **Design for host independence.** The capability contract should survive an MCP client, an SDK
   user, or a future protocol. MCP is one adapter.

On the "how large is the usage contract?" question: the data contract is essential and modest; the
behavioural contract is not something the server can enforce. Put short guidance in tool descriptions
and documentation, make the output self-describing, and test compliance. Trying to make the server
dictate model behaviour is brittle and host-specific. The hard part is measurement, not implementation.

## What would change the critic's mind

The critic's claims are hypotheses too. These results would weaken or overturn them:

- Tool invocation is reliable and cheap under neutral prompts, without long descriptions.
- Verbose evidence measurably improves task outcomes enough to justify its token cost.
- The host model reliably resolves context, so server-side context resolution is unnecessary.
- A semantic audit shows near-zero claim-to-verse mapping errors, making that audit lower priority.
- Real developer demand is for MCP clients, not a service API.
- The gold-data flywheel produces verified new claims at low review cost.
- The selected S2PT replacement (D-032) survives page verification, gives better equivalent coverage
  and origin evidence than S2PT, and is usable without a new licence problem. It is selected; the
  measurement is still ahead.

## Decisions and corrections after the interview (2026-12-29)

- **Alpha first:** ship a *self-hosted, token-gated REST API* as a narrow research preview before an
  MCP release. The product contract is `docs/product/PRODUCT-CONTRACT.md`. MCP and context are the
  next milestone.
- **Roles:** DeepSeek is the critic; Claude Code is the developer. The critic writes contracts,
  evaluation design, design records and reviews; the developer writes production code. The working
  method is in [`README.md`](README.md).
- **S2PT correction:** Saran ruled that S2PT is to be avoided because it is **stale**, not because of
  licensing. The critic's earlier licence-gate framing is corrected here. The replacement source is to
  be pinned from a current source; the TVA collection on archive.org is the lead. The alpha contract
  excludes S2PT from all paths, including its current use as an origin signal.
- **Alpha scope accepted:** REST-only, invite-only, existing engine, no context/MCP/generation, no new
  sources, no durable request logging, explicit opt-in for live enrichment. See the contract for the
  binding list. Later the same day D-032 added the one allowed new source and restored
  `native_equivalent`; the per-sense Wiktionary alternatives stay out.
- **S2PT replacement (later 2026-12-29, D-032):** the replacement is the two-edition
  Pavanar–Neelambikai lexicon: Pavanar's words compiled by வள்ளுவர் வள்ளலார் வட்டம், and T. Neelambikai
  Ammaiyar's 1938 வடசொல் abridgement. Both archive.org items declare CC0 1.0. They are one logical
  source with two artifacts. The code pin and page verification are pending. The title pages contradict
  the brief's "Pavanar author" description for item B; the actual attribution is recorded in D-032 and
  the source record.
- **Full Neelambikai work (later 2026-12-29, D-033):** the full parent work
  `acc.-no.-9548-vadasol-tamil-agarathi-1952` is accepted into the source family for **later primary
  promotion** under Public Domain Mark 1.0. It is **not** in alpha: its OCR is much noisier and its
  `djvu.txt` is the same OCR with broken column order, not a clean transcription. The 1938 abridgement
  remains the active Neelambikai source for alpha and a permanent secondary witness. The label
  Pavanar–Neelambikai and the Neelambikai attribution are confirmed.

## Documentation drift observed

On 2026-12-29 the code repo's README still said 171 tests and an 82 / 23 / 1 sweep, while
`CODE-STATUS.md` records 442 tests and 92 / 12 / 2. The design repo and code repo also describe the
"rules the project does not bend" differently. For a product whose value is provenance, this is
material: the docs need one generated source of truth. It is recorded here as an observed drift, not
as a permanent claim; fix it in the owning repo.

## Open questions

1. Does Saran accept the alpha product contract as written?
2. **Resolved later 2026-12-29 by D-032/D-033:** the replacement is the Pavanar–Neelambikai lexicon:
   the Pavanar compilation and the 1938 abridgement are active (CC0 1.0); the full Neelambikai work is
   accepted for later primary under PDM 1.0 but is not in alpha because its OCR is not acceptable.
   The label, the Neelambikai attribution, and the 1938 abridgement's permanent-secondary role are
   confirmed. Remaining: code pin and page verification for the active artifacts; a verified
   transcription before promoting the full work. See
   [`sources/lexicon/pavanar-neelambikai/README.md`](../../sources/lexicon/pavanar-neelambikai/README.md).
3. Should live enrichment be on by default at launch, or strictly opt-in as the contract says?
4. What review cadence does the critic follow: every alpha change, or milestone gates?
5. Which usage evidence can the alpha collect without storing user words? The contract allows only
   aggregate counters and operational logs without word text.
6. What operational metric will the alpha use for "top blockers"? Suggestions: time to first
   successful call, auth failures, validation errors, upstream failures, token/time per call.

## How to enhance this record

- Keep it as history: correct errors with dated notes; do not silently rewrite what was said.
- Update the "What would change the critic's mind" section when measurements arrive.
- Add each review under `reviews/` and link it here when it changes a principle.
- Feed future critics the diff, tests, actual model/tool outputs and measurements, not only prose. The
  critic's failure mode is elegant reasoning without new evidence.
- The product contract is the target; this record is the reasoning. If they diverge, fix the contract
  deliberately and record why. Do not let the rationale become an alternative authority.
