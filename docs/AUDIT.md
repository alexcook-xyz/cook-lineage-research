# Repository Audit

Date: 28 November 2026. Scope: every tracked file on branch `feat/gps-industry-standard` (starting from `feat/ahnentafel-numbering`, which holds the owner's numbering change). Method: each file was found with `git ls-files`, searched for percentages and non-standard terms, and read where it bears on a conclusion. 119 image files under `sources/` and `paper/plates/` were catalogued in `docs/SOURCES_REGISTER.md`; only some were opened (the register says which).

The audit is against the five GPS elements (BCG; see `docs/standards/STANDARDS.md`) and against numbered *Genealogy Standards* as the owner listed them. Standard numbers are **not verified** against the book (STANDARDS.md, note 1), so each is tagged "(per owner)".

## 1. Summary of gaps

| GPS element | Gap found | Standard (per owner) | Where fixed or tracked |
|---|---|---|---|
| 1 Reasonably exhaustive research | No single search log; locked or unread records (Prince Edward and Amelia indexes, Prince Edward Will Book 1, Pittsylvania Will Book 1:293-294, Spotsylvania Order Book 1749-1755, tax lists, 1768-1782 order books) were not recorded as gaps | Research standards, pp. 9-18 (confirmed on BCG site) | `docs/RESEARCH_LOG.md` (83 entries; about 25 explicit gap groups); issues #4, #10, #13, #54 to #57 |
| 2 Citations | Citations not in *Evidence Explained* form; many cited records have no image; no source/information/evidence classification | 37 sources, information and evidence (per owner) | `docs/SOURCES_REGISTER.md`, `docs/CITED_NOT_ARCHIVED.md`; profiles now carry classification tables; issues #58 to #60 |
| 3 Analysis and correlation | Same-name Georges not separated; the 1823 and 1831 decedents not told apart | 47 evidence correlation (per owner) | `docs/SAME_NAME_SEPARATION.md` (separation is not achieved for the 1823 and 1831 decedents; the missing records are named); issue #55 |
| 4 Conflicts | Conflicts scattered across files; none logged centrally | 48 and 49 resolving and unresolved inconsistencies (per owner) | `docs/CONFLICT_REGISTER.md` (27 entries) |
| 5 Written conclusion | Only Q-2 had a written proof; every other link carried a percentage; some links said "Proven" without a proof argument | 59 proved conclusions; 60 selection of appropriate options (per owner) | `docs/proofs/` (8 links; none Proved); issue #65 |
| Ethics | Living persons named or identifiable; unproved claims stated as fact | BCG Code of Ethics (11 March 2025) | `docs/ETHICS_REVIEW.md`; `docs/standards/living-persons.md` |

## 2. Percentages and probability language

BCG publishes no numeric scale (confirmed on the BCG site, 28 November 2026). The repository had numeric figures in its person files, paper and standards.

On `main` (before the standards pass) 66 lines in 20 files held a percentage, probability or "certainty" figure. After this pass 27 lines remain; every one is one of:
- a sentence saying that no percentage is used (rubric, templates, proof files, `CLAUDE.md`, `CONTRIBUTING.md`);
- the standards page's retired-label table (`docs/standards/acceptance-standards.md`);
- "5% interest" quoted from a 1769-1770 court record in three Muse files under `research/` and `sources/muse-checkpoints/`, which is historical record text, not a conclusion.

| File (path on `main`; renamed files shown by their old name) | Lines with a figure on `main` | Lines now |
|---|---|---|
| README.md | 3 | 1 (rule statement) |
| docs/Home.md; docs/index.md; wiki/Home.md | 9 each | 0 |
| people/gen-07, gen-08, gen-09 (and the copies in docs/people/) | 3, 4, 4 each | 0 |
| docs/places/spotsylvania-county-va.md and the wiki copy | 1 each | 0 |
| docs/standards/acceptance-standards.md and the wiki copy | 1 each | 1 and 0 |
| paper/sections/section_gen1_6.md | 1 | 0 |
| paper/sections/section_gen6_pre1780.md | 5 | 0 |
| research/pre1780-sweeps/bridge_1768_1780_sweep.md | 1 | 0 |
| research/pre1780-sweeps/Muse_Checkpoint_v4_Consolidated_2026-11-27.md; Muse_Prince_Edward_Checkpoint_2026-11-27.md; sources/muse-checkpoints/v4/Findings_So_Far.md | 1 each | 1 each ("5% interest", historical record text) |

**Binary files not edited.** Five PDFs in `research/` are earlier working papers. Text search found figures in three of them (`Cook_Lineage_Scholarly_Proof_Paper.pdf`, `Cook_Lineage_Second_Pass_Peer_Reviewed_Audit.pdf`, `Cook_Pre1780_Origins_Research_Report.pdf`: 2 matches each). They are superseded drafts; the owner should decide whether to mark them or move them to `research/archived-superseded/` (not done: moving needs the owner's decision).

The code's `confidence` frontmatter key (values `proven`, `probable`, `possible`, `tradition`, `disproven`) and the Q-2 key `conclusion_confidence: proven` are validator vocabulary, not percentages. They remain because the validator requires them. The name "confidence" conflicts with the rubric's wording; see section 5.

## 3. Non-standard terms

| Term | Where on `main` | Replaced by |
|---|---|---|
| "Proven" as a link status (112 lines in 31 files) | README, people, wiki and docs Home pages, paper | Rubric labels with a written "Meets / Does not yet meet the GPS" conclusion; the 13 lines that remain are the retired-label table (`acceptance-standards.md`) and "Refuted" and "definitively" in the origin scorecard of `research/pre1780-sweeps/parent_county_sweep.md` (analytical prose about origin hypotheses; left) |
| "Working Hypothesis", "Under Investigation", "Refuted / Excluded" | acceptance standards, agent role docs | Possible / Probable; Not established; Disproved |
| "Gen N" and "Generation N" | everywhere | Ahnentafel numbers (owner's change) |
| "99-100% Proven Biography" for No. 256 | `people/gen-09-...` | "Documented biography (1750-1771 records)" |
| "Probability rubric" in the roadmap | `RESEARCH_ROADMAP.md` | GPS rubric (`docs/GPS_RUBRIC.md`) |
| Labels `gen-1-6`, `gen-7-8`, `gen-8-9`, `gen-9-10`, `link-N-M` on GitHub issues | repository labels | **Not changed** (owner decision; they use the old generation scheme) |

## 4. Where the independent audit (28 November 2026) was verified

The audit `Cook_GPS_Assessment_2026-11-28.md` is kept outside the repository. Its points were checked against the repository's own files and images by the profile, proof and register workers.

**Agreed (verified):**
- Links No. 4 to 8 and No. 8 to 16 are Probable. No archived record names the father; the Numident, birth index, 1940 and 1950 censuses are cited, not archived.
- Link No. 32 to 64 is Probable, not Proved. The deeds say "George Cook," not "George W.," and the repository does not separate the 1823 estate George.
- Link No. 64 to 128 is Possible: Will Book 1:293-294 is unread; the 1783 "Sr." and the 1835 "Sen" are assumed to be one man across 52 years.
- Link No. 128 to 256 is Possible: no record of George Cook between April 1771 and 1780 (Prince Edward order books 1, 5, 6, 7 hold none; last sighting June 1770); the Musick tie is weaker than stated (see below).
- The Orange Order Book 5:251 oath of 25 May 1750 is confirmed from the image: "imported immediately into this Colony from great Brittain," right for fifty acres assigned to Tully Choice. It gives no port, ship or origin. The profile (`people/ahn-512`) was updated and the "second- or third-generation Virginian" statement removed.

**Disagreed or qualified:**
- **Link No. 16 to 32 is not Proved.** The audit graded it Proved under Q-2. `questions/Q-2/proof.md` says "No parent-child link is claimed by this question." Q-2 proves household presence in Adair County 1880 to 1930 and passed adversarial review at cycle 9. The parent-child link rests on the 1877 deed ("my father George Cook"), the will and the 1935 death certificate, and the 1850 to 1870 censuses are cited, not archived. This repository labels it **Probable**. Owner decision.
- The audit says the repository does not separate George B from the 1823 estate George. The paper's table does list them as possibly one man, but gives no way to tell them apart. The repository treats this as unresolved.
- The audit says the Prince Edward George was excused from the levy in 1760 "so an older man." The Prince Edward checkpoint says "no reason stated." The age reading is the repository's own (conflict C-05).
- The audit names five contemporary Georges. The paper's table has four plus an unplaced fifth.
- The Musick tie: in the 1742 patent the neighbor is George Musick, not Elexius; in 1748 Elexius's claim is a separate entry after George Cook's; the 1780 sale was to George Cook **Jr.**, not Sr. That Spotsylvania's Elexius and Pittsylvania's Electious Musick Sr. are one man is not proved (C-17).
- "No Musick in Prince Edward" holds only for what the repository read; the Prince Edward Will Book 1 and Amelia indexes are locked and no Musick search is logged.
- "Zero George Cook in Pittsylvania, Halifax or Lunenburg before 1780" holds only for the sources inspected; the 1768 to 1782 order books and deeds are unread.
- The audit's general claim about "Sr." and "Jr." usage in the period could not be verified from the repository.

**Additional errors found (not in the audit)** are in `docs/CONFLICT_REGISTER.md`: for example "infants" in 1831 against Henry's 1860 census age (C-13); Spotsylvania acreage totals that do not balance (C-09); 97 acres against "about 100 acres" (C-14); the text of the 1750 patent in the Muse note against the image (C-15); the dower release of 20 May 1768 (C-16); Eliza Cole's birthplace (C-19); the marriage date 1844 against "c. 1850" (C-20); the witness names on Eliza Cook's will (Q-2 against the paper); the duplicate Find a Grave memorial number given for both Russell and George William (to be corrected by the owner); and `sources/archival-traps-misindexed/README.md` calling DB 39:329-330 "a mortgage from Coleman to Keen" when the image shows a deed from the Coleman heirs to Edwin R. Beavers.

## 5. Items still non-standard

1. **No structured data layer.** `people/` holds prose pages, not the `P-` schema that `tools/build_publication.py` and `tools/validate.py` expect. Running the publisher produced empty exports (0 people, 0 sources); those files were removed. The repository therefore has **no GEDCOM, CSV or CSL JSON**. The tool writes GEDCOM 7.0 (`2 VERS 7.0`; the latest release on the FamilySearch site is 7.0.18). `build_publication.py --check` reports two missing files, `METHODS.md` and `ETHICS.md`, at the repository root. **Owner decision:** build structured person files (with living persons withheld) to create a real GEDCOM and CSL, or leave the exports out.
2. **`CITATION.cff` lists one author, a title and a release date of 2026-11-26.** It declares `cff-version: 1.2.0`, which is current. It has no DOI (none minted; needs the owner's go-ahead).
3. **`CODE_OF_CONDUCT.md`** is "adapted ... from the Contributor Covenant style," not the verbatim 2.1 text.
4. **`docs/` and `wiki/` duplicate pages.** The standards pages now point from `wiki/` to `docs/`. Other wiki pages (places, methods, `Home.md`) are still copies. Decide which tree is canonical and make the other point to it.
5. **`docs/people/` and `people/`** are copies (they differ in link prefixes only). Same decision.
6. **Duplicate image files** across `sources/muse-checkpoints/v4/` and `sources/va-colonial-lva/`, and across `sources/muse-checkpoints/pittsylvania-db6-db7/` and `sources/va-pittsylvania/` (byte-identical groups listed in `docs/SOURCES_REGISTER.md`). Nothing was deleted.
7. **Defective plates.** `Adair_WBM_p133.png` and `Adair_WBM_p134.png` are byte-identical and show pp. 134 to 135, not the pages their names give.
8. **Frontmatter key `confidence`** (validator) conflicts with the rubric's refusal of "confidence" figures. Rename keys in a separate validator change; the owner decides.
9. **GitHub issue labels** use the old generation scheme (item 3 above).
10. **Transcriptions without a second reader or an image:** listed in `docs/TRANSCRIPTION_STATUS.md` (24 transcription sources reviewed). The Q-2 witnesses' names on Eliza Cook's will differ between Q-2 and the paper and have no second reader.
11. **Standard numbers** cited (37, 47, 48, 49, 59, 60, 51 to 57) are not verified against the printed book.
12. **The "100 years" window** in the living-persons rule is a project convention, not a published standard.
13. **Dead issue references** (#7, #11, #12, #14, #15, #29 to #32) in the old roadmap pointed to issues that do not exist on GitHub. The roadmap was rewritten; the open pull requests #41 (Q-10) and #46 (Q-15) still hold stalled-question branches the owner should review.

## 6. Owner decisions needed

1. Keep link No. 16 to 32 at Probable, or require a reviewed parent-child proof first.
2. Arlin Cook obituary images show a presumed-living survivor's first name: restrict, redact, or leave (`docs/ETHICS_REVIEW.md`).
3. Whether the public line may name Arlin Cook as the father of a living person.
4. Structured data layer, GEDCOM and CSL (item 1).
5. DOI release: **none minted, none tagged.** Needs the owner's go-ahead.
6. The five old PDFs in `research/`: mark or move.
7. GitHub label renames.
8. Confirm the standard numbers against the printed book; confirm the Chicago Manual edition NGSQ requires.
9. Which tree (`docs/` or `wiki/`) is canonical.
