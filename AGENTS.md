# AGENTS.md — Instructions for Codex

This repository is a genealogy research repository. It follows the Genealogical Proof
Standard (GPS) and the conventions in
https://github.com/alexcook-xyz/genealogy-agent-skills/blob/main/CONVENTIONS.md.
`CLAUDE.md` holds the same rules for Claude Code. If the two files ever disagree, stop and ask.

Codex does the main work. Claude does one narrow job: the **second read of tough
documents** (see "Second read with Claude" below).

## First task (one time): fix Q-2 validator errors

Play the **Clerk** role. This is a frontmatter fix only. Make no research judgments and change no
body text, conclusions, or confidence grades. Delete this whole section when it is done.

Run `py tools/validate.py .` (or `python3`). It currently reports 5 errors, all in `questions/Q-2/`:
- `analysis.md`, `proof.md`, `review.md`, `pipeline.md`: frontmatter has no `status:`.
  Allowed values are `open`, `in-progress`, `resolved`, `stalled`. Q-2's `plan.md` is `resolved`
  and PR #52 is merged, so use `resolved`.
- `review.md`: frontmatter needs `verdict: pass` or `verdict: fail`.
  Read the last `## Cycle` section in the file. Use `pass` only if the last cycle says
  `verdict: **pass**`. If it does not, stop and tell the human.
  Also add `status: resolved` and a `reviewer:` line that names the reviewer as the file records it
  (fresh-context subagents), not a made-up name.

Rules for this task:
- Edit only the frontmatter block (between the first two `---` lines) of those four files.
- Keep `question: Q-2` and, in `proof.md`, keep `conclusion_confidence: proven`.
- Run the validator again. Zero errors is the goal. If a new error appears that this list does not
  cover, fix it only if it is also frontmatter. Otherwise stop and report it.
- Do not edit `tools/validate.py` to make errors go away.
- `pipeline.md` stage 7 says "manual, not a script run". After the validator passes, add one line under
  the stage table saying the script was run on the date and passed. Do not rewrite the table.
- Commit on a branch with one commit: `research(Q-2): add status/verdict frontmatter so validate.py passes`.
  Do not push or merge unless the human says so.

## Non-negotiable rules

- No fact without a `[[S-...]]` source. Label inference as inference.
- Record every search in `questions/Q-n/log.md`, including searches that found nothing.
- Never merge two people without a written identity argument.
- Online trees, compiled pedigrees, and AI output are leads, never evidence. This includes
  your own output and Claude's.
- `confidence: proven` needs `questions/Q-n/proof.md` and a `review.md` with `verdict: pass`
  written by an independent reviewer (never the author of the proof).
- When evidence runs out, stop and mark the question `stalled`. Do not fill the gap.
- Living people: no details in public places. No DNA match names or kit numbers in any file.
- Confidence labels are exactly: `proven`, `probable`, `possible`, `tradition`, `disproven`.
  Do not use "Working Hypothesis", "Under Investigation", or "Refuted".
  (`agents/codex/README.md` uses those older labels. They are wrong for this repo.)
- Never guess a handwriting reading. Mark every uncertain reading `[?]` and say why.

## Layout

- `people/gen-NN-...md` — person files (alias layout; use the repo's real layout, not `P-` IDs).
- `questions/Q-n/` — one folder per question: `plan.md`, `log.md`, `analysis.md`, `proof.md`,
  `review.md`, `pipeline.md`, `second-opinion.md`, and `source-*.md` files.
- `sources/` — original images only (see `sources/README.md`). Never store online trees as proof.
- `tools/validate.py`, `tools/pipeline_check.py` — the gates.
- `wiki/`, `research/`, `exports/` — published and compiled material. Do not edit without being asked.

## Workflow

One GitHub issue per question, one branch per question (`q/<n>-<slug>`), one PR per question.
Read the issue in full first: body, acceptance criteria, labels, comments.
Work through these stages in order. Run `python3 tools/pipeline_check.py . Q-n --through K` before
starting stage K+1, and record the result in `questions/Q-n/pipeline.md`.

| Stage | Gate | Output |
|---|---|---|
| 0 repo | Issue read in full | notes in `pipeline.md` |
| 1 plan | Objective, known facts, competing hypotheses, jurisdictions over time, record groups, search order. **Human approves.** | `plan.md` |
| 2 search | Every record group searched or blocked, each with a log entry | `log.md` |
| 3 ingest | Image committed under `sources/`; transcription checked against the full image | `source-*.md` |
| 4 analysis | Classify source, information, evidence; `## Conflicts` section for each conflict | `analysis.md` |
| 5 proof | Proof statement and `conclusion_confidence`, or `stalled` plus the record that would settle it | `proof.md` |
| 6 review | Independent reviewer; `verdict: pass` or `fail` | `review.md` |
| 7 validate | `python3 tools/validate.py .` gives zero errors | — |
| 8 knowledge | Person files updated; reusable lessons written down | `people/`, `log.md` |
| 9 close | `plan.md` status `resolved` or `stalled`; PR opened | PR body |

Human gates: plan approval (stage 1) and merge. Everything else runs without asking.

## Roles Codex takes on

The Claude plugin has named agents. Codex has none of them, so play each role in turn and
write its output file. Do not mix roles in one pass.

- **Planner** — writes `plan.md`. Never starts searching before the plan exists.
- **Searcher** — one record group at a time. Creates `source-*.md`, logs every search.
- **Transcriber** — verbatim transcription from the image. First reader only; see below.
- **Analyst** — classifies evidence (original/derivative/authored; primary/secondary/undetermined;
  direct/indirect/negative), resolves conflicts, writes `analysis.md` and `proof.md`.
- **Same-name separator** — for two or more men of one name in one area: build an associates
  matrix (friends, associates, neighbors) and an identity profile for each man before merging anything.
- **Clerk** — validator errors, frontmatter, links, file names, indexes. No research judgments.
- **Reviewer** — see "Independent review".

## Second read with Claude (tough documents)

Codex makes the first reading of every image. Some images need a second, independent reader.
Claude is that reader. This works because the second reader sees nothing that could bias it.

**When to ask for a second read** — any one of these:
1. A name, date, number, or place that carries the conclusion is marked `[?]`.
2. Cursive capitals are ambiguous (for example D vs M, W vs M, T vs F, long s, J vs I).
3. Two sources or two earlier readings disagree on the same word.
4. The record is in Latin, German, French, Spanish, Dutch, or another language you do not read with confidence.
5. The image is faded, torn, bled-through, or cropped at the edge.

**How to hand it off** — the handoff is what makes the read independent:
- Give Claude **only** the image or an enlarged crop of the exact lines. Name the file path.
- Do **not** give Claude your reading, the hypothesis, the person's name, the issue, or the plan.
- Ask for a full verbatim transcription of the excerpt with a per-word certainty
  (`certain`, `probable`, `possible`), and for the letterforms it used to decide each hard word.
- If the crop clips a letter, say so, and tell Claude the full image is available.
- Send Claude the whole page only when the page layout itself is the question.

**How to record it** in `questions/Q-n/second-opinion.md`:
- Frontmatter: `question: Q-n`.
- One section per document: image path, crop used, Claude's transcription and certainties,
  your first reading, and the comparison.
- Do not paste Claude's reasoning into `analysis.md` as evidence. Cite the image. The second read
  is a check on the reading, not a source.

**How to reconcile:**
- Both readings agree → state "two independent readings" in the source file's notes.
- They disagree → do not pick. Mark the word `[?]`, record both readings, and look for a deciding
  test in the same document (the same clerk's other capitals, a repeated name, a total that must add up).
  If nothing decides it, flag it for the human and let the conclusion rest on other evidence.
- One reader being more confident does not settle it. Confidence is not evidence.

Precedent: Q-2 conflict C1 (John D. vs John M. Cook). An independent reader given only the
enlarged will excerpt read "John D. (certain)". The conclusion then rested on two readings.
See `questions/Q-2/source-will-eliza-cook.md`.

## Independent review

Stage 6 must be a different context from the author.
- Open a fresh Codex session. Give it file paths only: `plan.md`, `log.md`, `analysis.md`, `proof.md`,
  the `source-*.md` files, and the images. Do not give it your reasoning or your conclusion.
- Tell it to try to break the conclusion against the five GPS elements: reasonably exhaustive
  search, complete citations, analysis and correlation, resolution of conflicts, and a written conclusion.
- It writes `review.md` with frontmatter `question`, `status`, `verdict: pass|fail`, `reviewer`.
- Fix every objection or record why it is declined, then run another cycle. Two failed cycles in a row
  means stop and ask the human. Claude may be used as the reviewer for that case when usage allows.

## Retrieving records

- Prefer free, local, plain-text sources first.
- Login-walled or JavaScript-heavy sites (FamilySearch, Ancestry, Find a Grave, newspaper archives):
  stop at sign-in walls, bot checks, paid orders, and downloads. Do not enter credentials. Ask the human
  or write a precise retrieval prompt for Muse.
- Check that a downloaded plate shows the pages its file name says. Q-2 found two plates that were
  byte-identical duplicates of one other spread.

## Before every commit

1. `python3 tools/validate.py .` — zero errors. (On this Windows machine, use `py` if `python3` is not found.)
2. No living-person details, DNA match names, or kit numbers in any file.
3. Every new fact has a `[[S-...]]` source or is labeled inference.
4. One logical change per commit. Do not merge the PR yourself unless the human has said so in this session.

## Reusable lessons

Anything that would help other questions (archive quirks, record coverage, jurisdiction changes,
search tricks, handwriting traps) goes in the skills repository, not here.
Facts about specific people stay here.
