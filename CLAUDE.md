# Genealogy Research Repository

This repository follows the Genealogical Proof Standard (GPS) and the conventions in
https://github.com/alexcook-xyz/genealogy-agent-skills/blob/main/CONVENTIONS.md.
The `genealogy` Claude Code plugin supplies the agents and skills.

## Non-negotiable rules
- No fact without a `[[S-...]]` source. Inference is labeled as inference.
- Record every search in `questions/Q-n/log.md`, including searches that found nothing.
- Never merge two people without an identity argument (skill: `person-dedupe`).
- Online trees, compiled pedigrees, and AI output are leads, never evidence.
- `confidence: proven` requires `questions/Q-n/proof.md` and a `review.md` with `verdict: pass`
  written by the `adversarial-reviewer` agent.
- When evidence runs out, stop and mark the question `stalled`. Do not fill the gap.
- Living people: no details in public places. No DNA match names or kit numbers in any file.

## Workflow
One GitHub issue per research question → `/gps-research-question <issue>` →
one branch and one PR per question → `python3 tools/validate.py .` must pass.

## Reusable knowledge
Anything learned that would help *other* questions (archive quirks, record coverage,
jurisdiction changes, search tricks) goes to the skills repo via the `knowledge-capture` skill.
Facts about specific people stay here.

## Standards (read before any change)
The repository follows the standards named in `docs/standards/STANDARDS.md`. The core ones are:
the Genealogical Proof Standard (BCG, five elements), BCG *Genealogy Standards* 2nd ed. rev. (2021),
*Evidence Explained* 4th ed. (2024) for every citation, and the Genealogist's Code of Ethics (BCG, 11 March 2025).
Ratings and conclusions are defined in `docs/GPS_RUBRIC.md`. Numbering is in `docs/standards/ahnentafel-numbering.md` (do not change it).

Every future agent must:
- Follow the register. Do not state a rule from a standard marked "not verified."
- **Never write a percentage**, probability, odds or "certainty" figure. BCG publishes none. Write "Meets the GPS" or "Does not yet meet the GPS" with the reason.
- **Never raise a conclusion without a new cited record.** Never close a gap by assertion. Write "not yet proved" and name the missing record.
- Cite every fact in *Evidence Explained* form; class each source (original / derivative / authored), information (primary / secondary / undetermined) and evidence (direct / indirect / negative); mark records not archived as "cited, not archived."
- Log every search, including negative results and locked or unread records, in `docs/RESEARCH_LOG.md`. A locked or unread index is not "exhaustive."
- Redact living persons (`docs/standards/living-persons.md`). No DNA data.
- Treat AI output as a lead, never a source. Check every AI-assisted finding against the original image or record, and disclose AI use (`docs/methods/ai-disclosure.md`).
- Make no edits to an image or transcription from memory; never delete evidence, move or mark it.
- Re-verify the standards register once a year (next due 28 November 2027; see `docs/RECURRING_REVIEW.md`).
- Add no AI or Claude attribution to commits, pull requests or comments.
