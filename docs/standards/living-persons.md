# Living-Persons Rule

**Status: project convention.** No external standard gives a fixed age or year count for "living." The rule below is this project's own. Its grounding is the Genealogist's Code of Ethics (BCG, updated 11 March 2025), which says the researcher will "not publish any personal, genealogical, or genetic information disclosed to me unless I have informed consent or omit personally identifying detail," will "treat publicly available information about living people with sensitivity," and will "not publish any information with foreseeable potential for harm." The NGS *Guidelines for Sharing Information with Others* point the same way. (Verified 28 November 2026; see `STANDARDS.md`.)

## The rule

1. **Presumption of living.** Treat any person born within about 100 years of today as living unless a death record exists (death certificate, obituary, burial record, or a death date in a source in the repository). "About 100 years" is a project convention.
2. **Redaction.** For a person presumed living, no public file may give a name, birth date, birthplace, residence, marriage, military record, occupation, health detail, photograph or relationship that could identify them. Use a role label such as "living subject (Ahnentafel No. 1)" or "living line member (No. 2)."
3. **Evidence is held privately.** The basis for a living link (family knowledge, private records) is kept outside the repository. The public file says only: "Accepted on personal knowledge; basis held privately."
4. **Spouses, siblings and children** of a presumed-living person are also presumed living and redacted. Their names do not appear in public files.
5. **Deceased people** who are named in a source image or text may be named, but their living relatives named in the same source may not. If a source image names a living person, either mark the image "restricted" and move it out of the public tree (do not delete it), or redact the image copy and keep the original private. The owner decides which.
6. **Pairs of records.** A death date or burial for a person who died within the last 100 years is public record, but still check the record for living survivors' names before quoting it.
7. **No DNA data, ever** (see `dna-position.md`).
8. **AI tools.** Never give a living person's details to an AI tool (AI principle: Privacy; see `STANDARDS.md`).

## Handling when a deceased person's record names a living person

Quote only the deceased person's facts. Replace the living person's name with "[spouse, living]" or similar. Note the redaction in the source note.

## Review

Run this check before every commit and PR (it is on the PR template). The annual review rechecks the "about 100 years" window, because people move into it each year.

## Current findings

See `docs/ETHICS_REVIEW.md` for the file-by-file result of applying this rule on 28 November 2026.
