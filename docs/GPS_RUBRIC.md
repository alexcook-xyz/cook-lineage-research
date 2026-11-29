# GPS Rubric

Source of the five elements: Board for Certification of Genealogists (BCG), Genealogical Proof Standard, *Genealogy Standards*, 2nd ed. rev. (2021). See `docs/standards/STANDARDS.md`.

## The five elements (verified wording)

1. Reasonably exhaustive research.
2. Complete and accurate source citations.
3. Thorough analysis and correlation.
4. Resolution of conflicting evidence.
5. Soundly written conclusion based on the strongest evidence.

A conclusion **meets the GPS** only when all five are met for that conclusion. If any element is not met, the conclusion **does not yet meet the GPS**, and the file says which element and why.

## No numbers

BCG publishes no numeric scale and does not define "probable" or "possible" as rating levels. **Never write a percentage, probability, odds or "certainty" figure anywhere in this repository.** Say what the records show, what they do not show, and which GPS element is unmet.

## Working labels (a project convention, not a BCG grade)

These labels let a reader scan the line quickly. They are shorthand for the written conclusion. They are not BCG ratings and must not be described as such.

| Label | Use it when | What the evidence must include |
|---|---|---|
| **Proved** | All five GPS elements are met for this one link, and an adversarial review passed | A written proof statement, summary or argument (`docs/proofs/`); every record cited in Evidence Explained form and archived as an image or marked "cited, not archived" with a plan; every conflict resolved in `docs/CONFLICT_REGISTER.md`; a reasonably exhaustive search logged in `docs/RESEARCH_LOG.md` |
| **Probable** | The evidence points one way and no known record contradicts it, but one or more elements is unmet | A named list of what is missing (a record not found, an image not archived, a proof argument not written) |
| **Possible** | The link fits the facts but other explanations are open | A named list of the competing explanations and the records that would separate them |
| **Not established** | No record names the parent, or the search has not begun | The search plan |
| **Disproved** | A cited record rules the link out | The record and the argument |
| **Accepted (living)** | The people are living; details are withheld | A note that the basis is held privately (see `docs/standards/living-persons.md`) |

A chain of links is only as strong as its weakest link. The label for a generation is the label of the weakest link above it on the line.

## Rules for raising or lowering a label

- **Raise** a label only after you add a cited record or finish a missing GPS element, and say which.
- **Lower** a label when a check shows an element is unmet. Say which element and which file shows it.
- Never raise a label by rewording, by repeating the same record, or by citing a compiled tree, an index alone, or AI output.
- Never close a gap by assertion. Write "not yet proved" and name the missing record.

## Per-link checklist (copy into every link file and PR)

For the link ____ to ____ (Ahnentafel Nos. __ and __):

- [ ] **1. Reasonably exhaustive research.** Every record group a reasonable researcher would search for this place and time is logged in `docs/RESEARCH_LOG.md`, including negative results. Locked, unread or unindexed sources are listed as gaps, not as searched.
- [ ] **2. Complete and accurate citations.** Every fact cites a source in *Evidence Explained* form. Each source is classed as original, derivative or authored. Each item of information is classed as primary, secondary or undetermined. Each piece of evidence is classed as direct, indirect or negative. Records cited but not archived are marked "cited, not archived."
- [ ] **3. Thorough analysis and correlation.** Sources, information and evidence are analyzed together, not one at a time. Same-name persons are separated in `docs/SAME_NAME_SEPARATION.md`.
- [ ] **4. Resolution of conflicting evidence.** Each conflict is in `docs/CONFLICT_REGISTER.md` with how it was weighed, or marked "unresolved."
- [ ] **5. Soundly written conclusion.** A proof statement, proof summary or proof argument is in `docs/proofs/`, in NGSQ and Chicago style. If the evidence does not support one, the file says "not yet proved" and names the missing record.
- [ ] **Living persons** are redacted.
- [ ] **No percentage** or probability wording appears.
- [ ] **Numbering** follows `docs/standards/ahnentafel-numbering.md`.

## Conclusion wording

Use one of these two forms, then give the reason in one or two sentences.

- "**Meets the GPS** for this link because all five elements are met: ..."
- "**Does not yet meet the GPS** for this link. Unmet element(s): ... Reason: ... Missing: ..."

## Number citations

Genealogy Standards numbers cited in this repository (37, 47, 48, 49, 59, 60, 51-57) are marked "number per owner, not verified" until checked against the printed book (see STANDARDS.md note 1).
