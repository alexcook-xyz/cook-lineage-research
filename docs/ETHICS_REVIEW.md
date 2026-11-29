# Ethics Review

Date: 28 November 2026. Reviewer: the lead agent for the standards pass (AI-assisted; see `docs/methods/ai-disclosure.md`). This is a self-review against the Genealogist's Code of Ethics (BCG, updated 11 March 2025) and `docs/standards/living-persons.md`. It is **not independent**. The owner should read it, and an independent human check is recommended before any DOI release.

Result: **conditional pass.** Three items need the owner's decision (section 4). Nothing doubtful is stated as fact in the files reviewed, to the extent a read-through can show. No DNA data is present.

## 1. Living persons

Rule: `docs/standards/living-persons.md` (project convention, grounded in the Code of Ethics).

| Item | Where | Finding | Action |
|---|---|---|---|
| No. 1 and No. 2 (living) | `people/ahn-001`, `ahn-002`, README, paper, proofs | Redacted. Role labels only. | none |
| Surviving spouse of Arlin Cook (d. 1991), presumed living | `sources/ky-modern/Arlin Cook Obituary.jpg` and `paper/plates/plate_00_obituaries.png` show her first name; `EVIDENCE_LOG.md` named her until this pass | The name was removed from all text files. The **images still show it.** | **Owner decision (section 4, item 1).** The images are not moved or edited (evidence). |
| Arlin Cook's sons | profiles, paper | Not named. | none |
| Neighbors' children born 1926 to 1930 on the 1930 census sheet | `sources/ky-adair/Adair_1930_Census_ED1-14_Sheet12B.jpg` | The census sheet names children inside the 100-year window. The census is a public NARA record, but the rule says check before quoting. | **Owner decision (item 2).** No text file quotes these names. |
| Russell Cook's brother James (b. about 1920 to 1921) | 1930 census; `docs/proofs/link-008-to-016.md` | Presumed living unless a death record exists. Not named in the proofs. | Keep unnamed. |
| George William Cook's and Russell's relatives born within about 100 years | Q-2 source notes | Q-2 files name 1920s to 1930s household members from the census. Check each against the rule. | **Owner decision (item 2).** |
| Public naming of a deceased parent of a living person | Arlin Cook (d. 1991) is named as the father of No. 2 | Naming Arlin makes his family identifiable even though No. 2 is withheld. | **Owner decision (item 3).** |

## 2. Image rights and permissions

See `docs/standards/image-rights.md`. Findings:
- The repository does not record the terms of use for most images. Records from the Library of Virginia, county courthouses and FamilySearch or Ancestry are stored as images. The register marks the repository and provider as "not recorded" wherever they are unknown.
- `inbox/` (raw retrievals from licensed sites) is gitignored, as the repository intends.
- No copyright conclusion is made. Open questions are listed in `docs/standards/image-rights.md` for the owner.

## 3. Nothing doubtful stated as fact

The Code says: "I will not publish or publicize as a fact anything I know to be false, doubtful or unproved." The following earlier statements were removed or relabeled in this pass because the repository's own records did not support them:

- Percentage "certainty" figures for every link (all removed).
- "Proven" for links 4 to 8, 8 to 16, 16 to 32 and 32 to 64 (relabeled Probable, with the unmet element named).
- "Second- or third-generation Virginian" for the Orange George (removed; the 25 May 1750 oath of importation contradicts it).
- Statements that George B moved to Pittsylvania; an "established planter" description; burial "in the family cemetery"; parental consent to the 1911 marriage; "Virginia immigrant" for George W. Cook; residence at Sandy Creek 1785 to 1835; "three sons" for Arlin. Each lacked a cited record (details in the profiles' removal notes).
- "No dower release" in 1768: the order of 20 May 1768 records Sarah's release (conflict C-16).

Still doubtful and flagged (not resolved): see `docs/CONFLICT_REGISTER.md`, especially C-01, C-03, C-05, C-06, C-07, C-13, C-18, C-19 and C-20.

## 4. Owner decisions

1. **Arlin Cook obituary images** (`sources/ky-modern/Arlin Cook Obituary.jpg`, `paper/plates/plate_00_obituaries.png`) show a presumed-living survivor's first name. Options: (a) leave, on the ground that the name is the only identifying detail and the obituary is a public notice; (b) mark the images restricted and move them out of the public tree, keeping the originals privately; (c) replace the public copy with a redacted copy. History in Git already holds the images, so (b) and (c) also need a history decision (`SECURITY.md` describes the process).
2. **Other living-window names in archived census sheets and Q-2 source notes.** Decide whether to redact image copies, or to treat public census sheets as acceptable.
3. **Whether the public line may name Arlin Cook** as the father of a living person (No. 2), given that the repository is a public registry. The current files name him because he is deceased.

## 5. Not checked

- Git history for earlier copies of living persons' details (a history audit needs the owner's decision; see item 1).
- Every one of the 119 image files was not opened (see the sampling statement in `docs/SOURCES_REGISTER.md`).
- Compliance with each repository's terms of use (not recorded).
