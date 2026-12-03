# Genealogy Research Repository

Read `docs/methods/research-workflow.md` before starting or resuming a question.
It is the shared Codex/Claude workflow and GPS evidence standard. If this file
and `AGENTS.md` ever disagree, stop and ask the human.

The primary chat is the sole orchestrator; do not create orchestration/planning
agents. Follow the shared workflow's narrow scope gate. Worker tasks must name
exact allowed inputs/regions, a small output limit and a stop condition. Return
`needs_context` instead of expanding scope or launching more workers. Older
skill chains do not override this user's explicit scope instruction.

Claude's default repository role is retrieval support and mandatory blind second
reading of every handwriting extraction, using Opus at high effort with Fast
Mode disabled. Begin the reading in a fresh context with only the images and a
neutral transcription request, without Codex's guess, target name, or hypothesis.
Include clickable local original-image paths for human inspection. Report what
the page shows; do not decide which
person is correct, fill gaps, or treat Claude output as evidence. Use compact
resume packets and selected source cards rather than loading the whole
repository or every retrieval image.

Claude's underlying model is selected in Claude Code, not by this repository.
Follow the shared context budget, FamilySearch metadata, privacy rules, and
human gates.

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
