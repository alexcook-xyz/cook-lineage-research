# Acceptance Standards for Lineage Profiles and Generational Proof

This page says what a profile or a parent-child link needs before the project accepts it. It works with, and does not replace, three other pages:

- **`STANDARDS.md`** names every standard the repository follows, with edition, owner, URL and verification date. If this page and the register differ, the register wins.
- **`../GPS_RUBRIC.md`** defines the working labels and the per-link checklist.
- **`living-persons.md`** sets the redaction rule.

**One source of truth.** This file in `docs/standards/` is the only copy. The file `wiki/standards/acceptance-standards.md` only points here.

---

## 1. The core standard: the Genealogical Proof Standard (GPS)

The Board for Certification of Genealogists (BCG) names five elements. Every conclusion in this repository must meet all five before it is called proved. Wording as confirmed on the BCG site (28 November 2026):

1. Reasonably exhaustive research.
2. Complete and accurate source citations.
3. Thorough analysis and correlation.
4. Resolution of conflicting evidence.
5. Soundly written conclusion based on the strongest evidence.

What each element means in this repository:

| Element | In this repository |
|---|---|
| 1 | Every record group a reasonable researcher would search for the place and time is searched and logged in `../RESEARCH_LOG.md`, negative results included. A locked, unread or unindexed record is listed as a gap, never as "searched." |
| 2 | Every fact carries a citation in *Evidence Explained* (4th ed., 2024) form. Each source is classed as original, derivative or authored; each item of information as primary, secondary or undetermined; each piece of evidence as direct, indirect or negative. Records cited but not archived as an image are marked "cited, not archived" (`../CITED_NOT_ARCHIVED.md`). |
| 3 | Sources, information and evidence are analyzed together. Same-name people are separated in `../SAME_NAME_SEPARATION.md`. |
| 4 | Every conflict is in `../CONFLICT_REGISTER.md`, with how it was weighed, or marked "unresolved." |
| 5 | A proof statement, proof summary or proof argument is in `../proofs/`, in NGSQ and Chicago style. If the evidence does not support a conclusion, the file says "not yet proved" and names the missing record. |

A conclusion that meets all five **meets the GPS**. Otherwise it **does not yet meet the GPS**, and the file names the unmet element and the missing record.

**No percentages.** BCG publishes no numeric scale. This repository never states a percentage, probability or "certainty" figure.

---

## 2. A complete profile

A person profile is complete when it has the following, each backed by a cited source:

- Full name and recorded variants.
- Dated events (birth, marriage, death), each with a citation, or a stated reason it is missing.
- Residence timeline with the records that place the person.
- Land and property records (watercourse, acreage, neighbors, chain of title).
- Probate and estate records.
- Direct file references to the image of each cited record in `sources/`, or "cited, not archived."
- A same-name section separating the person from contemporaries (see `../SAME_NAME_SEPARATION.md`).
- A GPS checklist for the link to the father and the link to the child.
- Open research questions: the specific missing records.

Living persons are redacted under `living-persons.md`.

---

## 3. What a parent-child link needs

A link **meets the GPS** only through the five elements above. The two kinds of evidence below are ways of satisfying elements 3 to 5. They do not replace them.

### Direct evidence
A record made near the time by someone in a position to know that names the relationship: a will or deed naming "my son," a birth certificate naming the father, or an heirship conveyance in which heirs join as "heirs at law of [father], deceased." One direct record still needs its authorship, informant and date analyzed, conflicts resolved and a written conclusion.

### Indirect evidence assembled into a proof argument
Where no record names the relationship, a proof argument may combine indirect evidence. Useful strands include chain of title for the same tract, tax-list tracking of a son from his father's household, estate administration roles, and the **negative** search that eliminates other candidate fathers. Such an argument meets the GPS only if the search for other candidates is itself reasonably exhaustive. A candidate who cannot be searched because a record is locked or unread is an unmet element 1, not an eliminated candidate.

---

## 4. Working labels

The labels Proved, Probable, Possible, Not established, Disproved and Accepted (living) are a **project convention**, defined in `../GPS_RUBRIC.md`. They are shorthand for the written conclusion. They are not BCG grades. The older labels "Proven", "Working Hypothesis", "Under Investigation" and "Refuted / Excluded" are retired.

| Old label | Replaced by |
|---|---|
| Proven | Proved (only where all five elements are met) |
| Working Hypothesis | Probable or Possible (say which element is unmet) |
| Under Investigation | Not established, plus the search plan |
| Refuted / Excluded | Disproved, plus the record and argument |

Never raise a label without a new cited record or a finished GPS element, and say which.

---

## 5. Per-link checklist

Copy the checklist in `../GPS_RUBRIC.md` into each link file and each pull request.
