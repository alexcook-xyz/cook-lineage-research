# AI Disclosure

This file states, as far as the repository itself records it, where AI tools were used in this project. It meets the Disclosure principle of the *Guiding Principles for Responsible AI in Genealogy* (see `docs/standards/STANDARDS.md`, row 13). Every statement below cites the file that says it. Where the repository does not say, this file says "not recorded". Nothing here is guessed.

Last updated 28 November 2026.

## 1. What the repository does and does not record

- Git history does not separate human and AI work: all 63 commits on this branch carry one author name (the project owner's). Which lines or files an AI tool wrote is therefore **not recorded in history**.
- Only some files name the tool that made them. Those are listed below. For all other files, the tool is **not recorded**.
- The repository's rules, which every agent must follow, are in `CLAUDE.md` and `docs/standards/STANDARDS.md` ("How the repository meets the AI principles"): AI output is a lead and never a source; every AI-assisted finding is checked against the original image or record; no living person's details go to an AI tool.

## 2. Tools named in the repository

| Tool | Where the repository names it | What the file says it did |
|---|---|---|
| **Muse** (browser agent; also called Muse Code) | `questions/Q-2/muse/M-1.request.md` to `M-6.request.md`; `questions/Q-2/log.md` ("Muse's account"); `questions/Q-2/source-*.md` ("Retrieved by Muse browser pass M-n"); `sources/muse-checkpoints/v4/Findings_So_Far.md`; `sources/muse-checkpoints/pittsylvania-db6-db7/Pittsylvania_DB6_DB7_Findings.md`; `research/pre1780-sweeps/Muse_*.md`; `agents/muse/README.md` | Browser retrieval of record images and index results from FamilySearch (on the agent's own account) and, for leads only, from the owner's Ancestry session; first readings (transcriptions) of the images; search logs. The Q-2 requests set limits: read-only, 2 to 3 agents in separate tabs, 25 page views in total (`M-1.request.md`). |
| **Muse subagents (fresh context)** | `questions/Q-2/review.md` cycles 1, 2 and 4 to 9; `questions/Q-2/pipeline.md` stage 6 | Adversarial review of the Q-2 proof (nine cycles; cycles 1 to 8 failed; cycle 9 passed). |
| **Claude Code** | `CLAUDE.md` (the repository is set up for the `genealogy` Claude Code plugin); `questions/Q-2/review.md` cycle 3 ("Claude Code (Muse VM, headless)", escalated after two failed cycles); `agents/claude/README.md` | Cycle 3 of the Q-2 review. The repository's `CLAUDE.md` governs agent behaviour. Which other files Claude Code wrote is **not recorded**. |
| **Antigravity (Google; Gemini)** | `agents/antigravity/README.md`; `scripts/prepare_plates.py` (its output folder path sits under an Antigravity CLI directory) | An installer prompt (README). The plate script that crops and enhances the images in `paper/plates/` writes into that folder; that the script was run or written by Antigravity is **not stated** in any file. |
| **Codex / ChatGPT (OpenAI)** | `agents/codex/README.md`; `README.md` (link to the companion agent-skills repository) | Installer prompts only. No file in this repository records output from Codex or ChatGPT. |
| **Unnamed AI agent sessions** | `research/pre1780-sweeps/` (`lva_sweep.md`, `archive_org_sweep.md`, `parent_county_sweep.md`, `rappahannock_parent_sweep.md`, `bridge_1768_1780_sweep.md`); `paper/sections/*.md`; `people/*.md`; `docs/methods/agent-roles-and-standards.md` | The sweeps describe themselves as run on 27 Nov 2026 with web and archive search tools (for example `search_web`, `advancedsearch.php`) and name no tool or model. The paper sections cite 'quarantined' working papers produced by earlier agent work (`paper/sections/section_ahn001_032.md` nn. 2, 3, 5). Authoring tool: **not recorded**. |

## 3. Uses, by activity

1. **Record retrieval.** Muse browser passes found and downloaded the images listed in `docs/SOURCES_REGISTER.md` that came from FamilySearch, and some Library of Virginia images (`questions/Q-2/log.md`; Findings files). Where the downloads failed, the files say so (`Findings_So_Far.md`: 'download did not reach the workspace').
2. **First-pass transcription.** Muse made the first readings of the Q-2 census sheets and will, of the Prince Edward, Spotsylvania, Orange and Caroline entries, and of Pittsylvania Deed Books 6 and 7. The status of each is in `docs/TRANSCRIPTION_STATUS.md`.
3. **Verification of those readings.** For Q-2, "the lead (Jolly)" verified each transcription from the full image (`source-*.md`); whether the lead is a person or an agent is **not recorded**. One independent reading of three names in the will is recorded (`source-will-eliza-cook.md`).
4. **Search sweeps.** The five sweep reports in `research/pre1780-sweeps/` are agent reports of searches in the Library of Virginia, Internet Archive, HathiTrust and FamilySearch.
5. **Drafting.** The paper sections, person profiles, wiki and docs pages were drafted with AI agents (`docs/methods/agent-roles-and-standards.md` describes the agent roles; it does not say which file each wrote). Documents added to `docs/` on 28 Nov 2026 (the standards register, the GPS rubric, and the registers listed in `docs/index.md` once updated) were also prepared in an AI-assisted pass; the tool is **not recorded** in the files.
6. **Review.** Nine adversarial review cycles of Q-2 by Muse subagents and Claude Code (`questions/Q-2/review.md`).
7. **Image processing.** `scripts/prepare_plates.py` crops, converts to grayscale, auto-contrasts and sharpens the source images to make `paper/plates/*`. The output is a processed derivative, not a source (see `docs/SOURCES_REGISTER.md`).

## 4. AI errors the repository itself records

These are recorded to show why no AI output is accepted as a source.

- A superseded draft invented a will for the chancery George Cook ('17 Sep 1831'), gave a wrong execution date for Eliza E. Cook's will ('1 Oct 1890'), omitted her son John D. Cook, and invented numbered Adair deed books (`research/archived-superseded/README.md`).
- A Muse retrieval summary read the will's second son as 'John M.'; the image and a second reading give 'John D.'. The pass also misread George's initial (`questions/Q-2/source-will-eliza-cook.md`).
- The first Q-2 pass reported the wrong supervisor's district for 1880 and misread two details on the 1920 sheet (`source-1880-census-ed1.md`, `source-1920-census-ed14.md`).
- The Muse v4 notes pasted bounds from the wrong patent into the Patents 29:316-317 note; an errata block in a different file says so (`research/pre1780-sweeps/Muse_Prince_Edward_Checkpoint_2026-11-27.md`). The uncorrected text remains in `sources/muse-checkpoints/v4/Findings_So_Far.md`.
- Page numbers, a book number and a surname spelling were misread in earlier passes ('150-151', 'Deed Book 4', 'Gristram', 'Collawan'), corrected in `Findings_So_Far.md`.
- Earlier working papers contained claims that did not survive checking (a 'First-Pass Fabrication & Contradiction Ledger' is cited in `paper/sections/section_ahn001_032.md` n. 3; the quarantined files are not in the repository).
- Nine review cycles of Q-2 were needed; eight found defects before a pass (`questions/Q-2/review.md`).

## 5. Checks applied to AI output

- Every item an AI agent read from an image is to be checked against the image (`CLAUDE.md`, `STANDARDS.md`). Whether a human second reader has done so is listed per item in `docs/TRANSCRIPTION_STATUS.md`. Many items are marked "needs second reader".
- Ancestry and other trees are leads only (`questions/Q-2/plan.md`, `M-1.request.md`).
- Agents were told not to change anything in an account, to stay read-only, and not to order or pay (`M-1.request.md`, `plan.md`).
- Living persons: the living-persons rule is in `docs/standards/living-persons.md`. Whether any living person's details were ever given to an AI tool during earlier work is **not recorded**; the owner should confirm (the Q-2 requests name only deceased people). The living-person check of the images is in `docs/SOURCES_REGISTER.md`.
- No DNA data is used (`docs/standards/dna-position.md`).

## 6. Compliance (terms of service)

The Muse requests direct the agent to use its own FamilySearch account and the owner's Ancestry account for leads only, and to stop at sign-in walls. The repository does not record the terms of those services or whether automated browsing is permitted under them. See `docs/standards/image-rights.md` for the open questions.

## 7. Owner decisions needed

1. Name the tool and person for each of the unnamed items in section 2 where the owner knows them, so the disclosure can be exact.
2. Confirm in writing that no living person's details were given to an AI tool.
3. Decide whether the 28 Nov 2026 documentation pass should be described by tool name here.
4. Confirm whether "the lead (Jolly)" is a person or an agent, so that the Q-2 verification can be described correctly.
