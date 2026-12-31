# Pavanar–Neelambikai தனித்தமிழ் lexicon (D-032, extended by D-033)

**Status:** A and B are the active source for alpha, pinned in code PR #40 (D-034); C (the full
Neelambikai work) is accepted for later primary promotion.
**Working source id:** `pavanar_neelambikai` — one logical source, three artifacts (two active in
alpha, one accepted for a later primary promotion).
**Role:** anchor-tier gold source for native-equivalent candidates and for evidence that a listed
headword was treated as a borrowing. It is not a grammar authority, not a meaning dictionary, and not
an etymology source.
**Normative decisions:** [D-032](../../../DECISIONS.md), [D-033](../../../DECISIONS.md).

> **Attribution (confirmed 2026-12-29).** A is a **compilation of Pavanar's words** by வள்ளுவர்
> வள்ளலார் வட்டம்; B and C are **by T. Neelambikai Ammaiyar**, not by Pavanar. The combined label
> Pavanar–Neelambikai is confirmed by Saran. Cite each artifact separately.

## The artifacts

### A — தேவநேய பாவாணரின் தூய தமிழ் சொற்கள்

- **Title-page attribution:** தொகுப்பு வள்ளுவர் வள்ளலார் வட்டம் (compiler); the words are Pavanar's.
  There is no publication date in the item. Archive.org upload: 2020-07-02.
- **Archive.org:** [20200702_20200702_0523](https://archive.org/details/20200702_20200702_0523) ·
  ARK `ark:/13960/t5z69f74s` · collections `ServantsOfKnowledge`, `JaiGyan`.
- **Content:** a loanword → pure-Tamil-alternative list. It includes English and other loans as well
  as Sanskrit loans; it is not a Sanskrit-only list.
- **Files to pin:** the original PDF
  (`தேவநேய பாவாணரின் தூய தமிழ் சொற்கள்.pdf`), `_djvu.xml`, and `_page_numbers.json` (30 leaves).
  The item also contains an EPUB.
- **Licence:** CC0 1.0 Universal (`licenseurl` in archive.org metadata).
- **Caveat:** it is a secondary compilation, with no per-entry citation to Pavanar's original books.

### B — வடசொல் தமிழ் அகர வரிசைச் சுருக்கம் (1938)

- **Title-page attribution:** திருவாட்டி தி. நீலாம்பிகையம்மையார், daughter of Maraimalai Adigal;
  published by தமிழ்ப் பாதுகாப்புக் கழகம், 1938. Digital compilation by R. Duraipandi and
  R. Suguna Devi.
- **Archive.org:** [vvv_20200701_20200701_2034](https://archive.org/details/vvv_20200701_20200701_2034) ·
  ARK `ark:/13960/t8tc0165r` · collections `ServantsOfKnowledge`, `JaiGyan`.
- **Content:** an abridgement of her own larger வடசொல் lexicon; the preface describes a selection of
  about a thousand Sanskrit words. It is explicitly a Sanskrit (வடசொல்) list.
- **Files to pin:** the original PDF
  (`வடசொல் தமிழ் அகர வரிசைச் சுருக்கம் VVV.pdf`), `_djvu.xml`, and `_page_numbers.json` (48 leaves).
- **Licence:** CC0 1.0 Universal (`licenseurl` in archive.org metadata).
- **Role:** the active Neelambikai source for alpha; **permanent secondary witness** after C is
  promoted. It is not an independent authority alongside its own parent work.

### C — வடசொல் தமிழ் அகரவரிசை (full work; D-033)

- **Author / metadata:** creator `திருமதி தி. நீலாம்பிகை யம்மையார்` (T. Neelambikai Ammaiyar). The
  archive metadata's `date`/`year` is **1937**; the identifier and file name carry **1952**, and the
  scanned front matter is too noisy to settle the printing from OCR alone. That edition question must
  be read off the page before pinning.
- **Archive.org:** [acc.-no.-9548-vadasol-tamil-agarathi-1952](https://archive.org/details/acc.-no.-9548-vadasol-tamil-agarathi-1952) ·
  ARK `ark:/13960/t9v20tq8x` · collections `koviloorandavarlibrary`, `patron-library-collection`.
  **(Not TVA.)**
- **Content:** the full parent work of which B is an abridgement. The scan has 312 image files and a
  61,952,855-byte PDF; the OCR contains 214 running heads. This is the expanded/full lexicon, not a
  duplicate copy of B.
- **Licence:** **Public Domain Mark 1.0** (`licenseurl`), not CC0. Saran accepted this basis
  (2026-12-29). It is a third-party upload, not a publisher release.
- **Status:** selected as the **eventual primary Neelambikai authority**; not part of alpha 0.1. The
  1938 abridgement remains active for alpha and permanent secondary thereafter.
- **OCR caution:** its `_djvu.txt` is the same archive.org OCR as the XML, not a cleaner text. The
  item's OCR is visibly noisier than B's (script-detection confidence about 0.59 versus 0.81), entries
  are split across columns, and the plain text has no page breaks. The existing Pavanar/commentary
  builds read `_djvu.xml` + `_page_numbers.json` and verify cited pages against the image;
  `_djvu.txt` is reference-only. Raw OCR is not acceptable as the transcription. Use the XML/page map
  and page images, or re-OCR, and build a **page-verified transcription** before promotion. A small
  pilot should measure the cost first.

None of the three items is in the Tamil Virtual Academy's archive.org collection; all are third-party
uploads. The licence declarations are what the archive.org item metadata says.

## What "gold" means here

- **Anchor tier, source of record** for the two claim types above. A and B are active now; C is the
  accepted future primary. It outranks other modern equivalent lists for this job.
- **Evidential grade B**, not A. The project's A grade is reserved for the classical text itself or a
  rule table carrying its நூற்பா. These are named-author/compiled twentieth-century lexical works.
  This matches the grade already given to Pavanar's grammar books. "Gold" names the role, not a
  grade-rubric change.
- **Not a grammar authority.** Tholkappiyam-first and D-031's Pavanar tie-break role are unchanged.
- **Not current-usage evidence.** These are prescriptive தனித்தமிழ் works. Candidates are attested
  alternatives from these editions, not statements that a form is the only correct modern word.
- **Membership is not etymology.** The lists show that a headword has a listed alternative; they are
  not by themselves a source-language label. The classifier must not set `borrowed_from` or a
  source-language confidence from membership alone.

## What D-032 required of the implementation

All five points are built in code PR #40; the critic signed off with follow-ups on 2026-12-30. The implementation must:

1. remove the earlier community lists from the active source set and every path, including the origin
   signal;
2. remove them as a fallback in the origin classifier and native-equivalent merge;
3. add one source-registry entry (anchor, grade B, A/B licence terms) and one adapter
   over the **two active** artifacts;
4. return every candidate with its artifact and leaf/page citation; preserve both active artifacts
   when they disagree; and
5. update the alpha API's `native_equivalent` output (restored by D-032) while keeping per-sense
   `tamil_alternatives` from Wiktionary out of the alpha.

C is not part of this alpha swap. Promoting it later requires a separate verified extraction and page
map; until then, B is the active Neelambikai witness.

## What was built (2026-12-30, developer's note)

- **Both PDFs are typeset files, not scans.** Their text is drawn with embedded fonts whose character
  codes are wrong, so the builder decodes the glyphs each page draws and does not use OCR at all.
- **Page check (rule in D-036).** Done by two AI agents, with no mismatch. No human has read these pages.
  Claude Code, the developer, read:
  - every glyph in the decoding tables, from its drawn outline;
  - all 158 lines where the decoded text differs from the archive's OCR. The list is in the code repo
    (`ocr-differences.tsv`) and `--compare-ocr` rebuilds it; the reading was done once;
  - all 24 repaired or withheld entries (B only), on 2026-12-31.

  The DSH critic read 8 of the 74 leaves with entries (about 11%) in the PR #40 review.

  Lines where decoder and OCR agree were not each re-read outside that sample.
- **Size.** A has 514 entries and B has 2,729. One B entry is withheld (ஆலோசனை, a misprint).
- Leaf map, hashes and known misprints: the code repo's `data/PINS.md`.

## Pinning requirements (A and B done; C later)

- For A and B: record each archive id, ARK, file name and SHA-256 hash in the code repo's
  `data/PINS.md`; build with a `--verify` mode as for Tholkappiyam/Nannūl. Both have automated
  page-number confidence 0 and OCR errors; the page image is the authority, checked as
  D-036 says. Build a manual leaf map.
- For C (later): pin it separately only when its page-verified transcription exists. Do not treat its
  `_djvu.txt` or raw OCR as gold. Verify the printing/edition (1937 vs 1952) from the title page.
- The first item is a compilation without per-entry source references. A Pavanar attribution should
  not be strengthened to a claim about his original wording unless the original work is checked.
- After the swap, rerun tests and the quality sweep; report coverage and accuracy deltas.

## Open questions

1. Grade B is the critic's reading of the existing rubric; confirm if a different grade is intended.
2. Before C is promoted: resolve its 1937/1952 printing and choose a verified transcription/re-OCR
   route. A small pilot is the gate.
