# Pavanar–Neelambikai தனித்தமிழ் lexicon (D-032)

**Status:** selected replacement for S2PT (D-032, 2026-12-29); **code pin still pending**.
**Working source id:** `pavanar_neelambikai` — one logical source, two artifacts.
**Role:** anchor-tier gold source for native-equivalent candidates and for evidence that a listed
headword was treated as a borrowing. It is not a grammar authority, not a meaning dictionary, and not
an etymology source.
**Normative decision:** [D-032](../../../DECISIONS.md).

> **Attribution check.** The brief called Pavanar the author of both items. The scans' title pages do
> not support that. Item A is a **compilation of Pavanar's words** by வள்ளுவர் வள்ளலார் வட்டம்; item B
> is **authored by T. Neelambikai Ammaiyar**, not by Pavanar. The combined label uses both names; the
> artifacts must always be cited separately.

## The two artifacts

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

### B — வடசொல் தமிழ் அகர வரிசைச் சுருக்கம்

- **Title-page attribution:** திருவாட்டி தி. நீலாம்பிகையம்மையார், daughter of Maraimalai Adigal;
  published by தமிழ்ப் பாதுகாப்புக் கழகம், 1938. Digital compilation by R. Duraipandi and
  R. Suguna Devi. **Not by Pavanar.**
- **Archive.org:** [vvv_20200701_20200701_2034](https://archive.org/details/vvv_20200701_20200701_2034) ·
  ARK `ark:/13960/t8tc0165r` · collections `ServantsOfKnowledge`, `JaiGyan`.
- **Content:** an abridgement of her own larger வடசொல் lexicon; the preface describes a selection of
  about a thousand Sanskrit words. This is an explicitly Sanskrit (வடசொல்) list.
- **Files to pin:** the original PDF
  (`வடசொல் தமிழ் அகர வரிசைச் சுருக்கம் VVV.pdf`), `_djvu.xml`, and `_page_numbers.json` (48 leaves).
- **Licence:** CC0 1.0 Universal (`licenseurl` in archive.org metadata).

Neither item is in the Tamil Virtual Academy's archive.org collection; both are third-party uploads.
The CC0 declaration is what the item metadata says. It is not a publisher's release.

## What "gold" means here

- **Anchor tier, source of record** for the two claim types above. It outranks S2PT and other
  modern equivalent lists for this job.
- **Evidential grade B**, not A. The project's A grade is reserved for the classical text itself or a
  rule table carrying its நூற்பா. These are named-author/compiled twentieth-century lexical works.
  This matches the grade already given to Pavanar's grammar books. “Gold” names the role, not a
  grade-rubric change.
- **Not a grammar authority.** Tholkappiyam-first and D-031's Pavanar tie-break role are unchanged.
- **Not current-usage evidence.** These are prescriptive தனித்தமிழ் works. Candidates are attested
  alternatives from these editions, not statements that a form is the only correct modern word.
- **Membership is not etymology.** The lists show that a headword has a listed alternative; they
  do not by themselves tell us the source language. The classifier must not set
  `borrowed_from` or a source-language confidence from membership alone.

## How it replaces S2PT

D-032 retires S2PT for staleness and makes this combined source its replacement. The implementation
must:

1. remove S2PT from the active source set and every path, including its current origin signal;
2. remove the S2PT fallback from the origin classifier and native-equivalent merge;
3. add one source-registry entry (anchor, grade B, CC0/redistribute, supersedes S2PT) and one adapter
   over the two artifacts;
4. return every candidate with its artifact and leaf/page citation; preserve both artifacts when they
   disagree; and
5. update the alpha API's `native_equivalent` output (restored by D-032) while keeping per-sense
   `tamil_alternatives` from Wiktionary out of the alpha.

## Pinning requirements (code task, pending)

- Record both archive ids, ARKs, file names and SHA-256 hashes in the code repo's `data/PINS.md`,
  with a builder and a `--verify` mode as for Tholkappiyam/Nannūl and the Pavanar grammar books.
  The derived lexicon ships in the code repo; keep the raw files out of git if their size warrants
  it, as with the Pavanar scans.
- Both items have automated page-number confidence 0, and both OCR layers contain errors. The
  **page image is the authority**; OCR is a finding aid. Build a manual leaf map and check each entry
  used as gold against the page. Do not promote raw OCR to a verified entry.
- The first item is a compilation without per-entry source references. A Pavanar attribution should
  not be strengthened to a claim about his original wording unless the original work is checked.
- After the swap, rerun tests and the quality sweep; report coverage and accuracy deltas. Expect the
  origin and equivalent numbers to move.

## Open questions

1. Confirm the working label `Pavanar–Neelambikai` (or choose another); the artifact attributions
   above are the scan facts.
2. Confirm whether the combined source should be recorded at grade B or whether this requires a
   grade-rubric change.
3. Confirm whether the CC0 item metadata is the accepted rights basis, or whether a further
   chain-of-title check is wanted before redistribution.
4. Decide whether the 1938 *abridgement* is the intended edition, or whether the larger work should
   also be sought.
