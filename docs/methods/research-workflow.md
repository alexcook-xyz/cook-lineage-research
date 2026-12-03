# Genealogy research workflow

This is the shared workflow for Codex, Claude, and agy in this repository. `AGENTS.md`
and `CLAUDE.md` are short platform adapters; this file is the canonical research
procedure. If platform instructions disagree with this file, stop and ask the
human.

## Operating standard

The goal is a sound, source-cited conclusion under the Genealogical Proof
Standard (GPS), not a large document collection. Every question must address,
in proportion to its risk: reasonably exhaustive research, complete citations,
analysis and correlation, conflicts and alternatives, and a written conclusion
with an honest confidence grade.

No fact enters analysis without a `[[S-...]]` source or an explicit inference
label. Online trees, compiled pedigrees, machine text, and model output are
leads or aids, never proof. Never merge two people without a written identity
argument. Do not publish living-person details, DNA match names, or kit numbers.

## Model and context routing

### Mandatory narrow scope gate

The primary chat alone orchestrates, plans and integrates. Do not delegate those
functions to agents or a committee. Subagents may execute a distinct bounded
research or implementation task. All providers obey the same scope rules;
large context capacity and multi-agent availability do not justify wider work.

Before a source read or worker invocation, record a short packet in the active
checkpoint/log or handoff: **one objective; exact allowed paths/URLs and
row/region bounds; required output and limit; exclusions; stop condition**.
Use a neutral transcription objective in blind Claude prompts; never expose the
research hypothesis or proposed name/reading. Reuse saved readings first.

Default handwriting unit: **one entry/short passage plus at most two neighboring
rows** for letterforms. Default call ceiling: **three selected regions, ten
target lines, 250 response words**. Limit the output to the selected text,
uncertainties and locators. Keep the full original linked and unchanged. A
whole column/page is not the default even when the image contains useful names.

Discovery locates candidate rows; it does not authorize transcription of every
row. Log search coverage separately, and do not infer absence outside inspected
coverage. An unreadable entry returns `[?]` or `needs_context` with the exact
smallest needed region. Workers must not browse other pages, read repository
history, invoke descendants, add reviews, or repeat completed passes.

The lead may authorize only the smallest necessary extension within the user's
task, recording **why the current boundary cannot answer the question and the
new exact boundary before the call**. Generic thoroughness, blind-review
requirements, and saving work for later are not scope-extension reasons.
Whole-page/column transcription requires an explicit user request or this
recorded evidence need. The same gate applies to Codex and agy, not just Claude.

Use one initial reader (normally the lead) plus the required blind Claude
handwriting review. No additional Codex reader for the same handwriting by
default. Multi-agent permission does not require multiple agents in every task.
Return on completion or blockage; do not run another pass without a specific
unresolved issue. Prompt limits are not hard provider-side token quotas.

For other tasks, specify equivalent file/page/search and output limits; do not
pass accumulated transcripts or the whole repository. The machine-wide version
is `C:\Users\alx93781\.codex\NARROW_SCOPE.md`; external worker prompts must
embed the limits because a blind session must not read research instructions.

Roles are logical checkpoints, not mandatory separate model calls. Do not invoke
an agent for every role unless independence or visual access materially helps.

| Work | Codex target | Handoff |
|---|---|---|
| Lead, architecture, same-name conflict, proof, final integration | `gpt-6-astra`, high | Compact state packet plus selected evidence |
| Normal search planning, source cards, ordinary analysis | `gpt-6-sol`, medium | Current state plus one bounded record batch |
| Frontmatter, indexes, filenames, validator fixes | `gpt-6-luna`, low/medium | Exact file plus mechanical acceptance rule |
| Browser or image navigation | Available visual/computer-use model, medium | Target, page range, and capture contract |
| Independent review of `proven` work | `gpt-6-astra`, high, fresh context | Paths and images only; no lead reasoning |

Claude uses the model available in Claude Code. It follows the same stages and
compact handoffs but must not claim to use a Codex model. Claude's default
repository role is retrieval support or a blind second reading.

Never use Fast Mode or an accelerated equivalent.

### Context budget

These are safe operating heuristics, not product guarantees:

- green: at or below about 55% of the context window;
- amber: 55–65%; stop adding history and write a resume packet;
- red: above 65%; start a fresh session from the packet;
- never intentionally drive a research session beyond about 75%.

Keep a resume packet under about 800 words. Pass source IDs and paths, not
repeated transcripts. A retrieval handoff should normally contain one bounded
record group and six evidence cards or fewer.

## Question modes

Choose the lightest mode that can answer the question, escalating when a
trigger appears:

- **Lookup:** one record or simple fact; source note, search log, brief answer.
- **Correlation:** multiple records, timeline, place, or same-name issue; plan,
  evidence cards, analysis, conflicts, and proof.
- **Proof:** disputed identity, parentage, conflicting evidence, or a proposed
  `proven` conclusion; full correlation plus independent review.

The mode controls review depth, not truth standards. A lookup becomes a proof
question as soon as the answer changes an identity or lineage claim.

## New question workflow

### 0. Intake and plan

Create the question folder and record one decision question; H1, H2, and H0 or
unknown; jurisdictions, dates, people, and record groups; `save-if` criteria;
`stop-when` criteria; `escalate-if` triggers; and the question mode.

Human approval is required for the plan. Do not start broad searching before
the plan exists.

### 1. Discovery: metadata first

Search indexes, catalogs, finding aids, full-text tools, and derivative sources
to locate candidates. Log every search, including no-result searches. Do not
download whole films, whole books, or every page in a result set.

| Tier | Meaning | Action |
|---|---|---|
| 0 | Lead or index clue | Log metadata; do not archive an image |
| 1 | Candidate may matter | Keep URL, collection, date, page/image reference |
| 2 | Supports or contradicts the question | Archive exact page(s); create source card |
| 3 | Decisive, conflicting, or conclusion-changing | Archive needed context; trigger review |

For negative evidence, preserve the index or coverage page only when the
negative result is material to the conclusion.

### 2. Capture the minimum sufficient page set

Save original images for Tier 2 and Tier 3 evidence when access and rights
permit. Usually this is one page or one two-page spread. Add an adjacent page
only when text continues, page/volume identity must be established, or context
changes interpretation.

Keep originals unedited. Crops are derivatives named with `_crop` and are for
reading or second-reader handoff; a crop is not the sole archive.

### 3. Create one source card per retained record

Each `source-*.md` note contains only what is needed to relocate, evaluate, and
use the record:

```yaml
source_id: S-example
repository: FamilySearch
record_url: https://www.familysearch.org/ark:/61903/...
catalog_url: ...
collection: ...
film_or_dgs: ...
item: ...
image_number: ...
page_or_folio: ...
record_date: ...
accessed: YYYY-MM-DD
image_file: sources/...
```

Then add the exact transcription, source class, information/evidence type,
uncertain readings, and the record's effect on H1/H2/H0. Cite the source ID in
analysis instead of repeating the full transcription.

### 4. Analyze and decide

Build an evidence matrix. Separate fact, source interpretation, inference, and
conclusion. Test the strongest alternative explanation, state conflicts, and do
not upgrade a grade merely because no contrary record was found.

Write `proof.md` only after the evidence set is stable. Use `stalled` when an
inaccessible record or unresolved conflict prevents a sound conclusion.

### 5. Conditional review and close

Every handwriting extraction requires a blind Claude second reading, as directed
by the user on 1 December 2026. Batch small, related pages to contain token use;
this requirement is not conditional on whether the first reading looks clear.
Use an independent proof reviewer only for a
`proven` conclusion or when the human requests it. Run the gates, record
knowledge-capture status, and close as `resolved` or `stalled`. Human gates are
plan approval and merge.

## FamilySearch identifiers and privacy

Record these separately:

- `familysearch_person_id`: Family Tree ID for a person. It is a lookup key,
  not proof.
- `familysearch_contact_id`: public identifier for a contributor profile. Keep
  it in a private retrieval ledger unless needed for a public citation. Also
  record the displayed name and date checked because it can change.
- Never record passwords, sign-in usernames, cookies, recovery data, or other
  private account information.

## Resume protocol

At the start of a resumed question:

1. Check `git status` and preserve unrelated working-tree changes.
2. Read only the plan frontmatter, the `pipeline.md` resume packet, latest log
   entries, pending retrieval requests, and files changed since the checkpoint.
3. Run the question-scoped mechanical gate read-only.
4. State the current stage, confirmed evidence, live conflicts, blocked pulls,
   and exactly one bounded next action.
5. Reread an old image only when the next action or a conflict requires it.

The resume packet contains `mode`, `stage`, `last completed action`, confirmed
source IDs, open conflicts, blocked records, next action, and `do-not-reread`
paths. Update it after each evidence batch.

## Role boundaries

- **Lead/Director:** scope, hypotheses, stop rules, and decisions.
- **Retriever/Paleographer:** locate, capture, and transcribe requested pages;
  do not decide identity.
- **Analyst/Disambiguator:** correlate evidence, separate same-name people,
  and record conflicts.
- **Clerk/Compiler:** source cards, links, frontmatter, indexes, and concise
  publication-ready prose.
- **Reviewer:** independent GPS challenge against selected evidence.

One lead may perform several passes without spawning agents. Spawn or hand off
only when it improves independence, browser access, or image reading.

## Claude second read

**Standing user instruction (1 December 2026): every handwriting reading goes
to Claude for an independent second opinion.** A second Codex reader does not
replace this step. Recommended route: Claude Opus, `high` effort, ordinary mode
only; explicitly disable Fast Mode and record the actual model returned by the
runtime. Higher effort is a judgment call for a fresh unresolved reading, not a
reason to pass Claude the proposed answer.

Give Claude only the original image(s), or neutral reading crops with access to
the original, and a neutral transcription request. Do not give the target name,
hypothesis, issue, plan, source-card transcription, or any reader's guess. Use
fresh sessions without prior conversation, repository instructions, memories,
or retrieval tools that could reveal the proposed reading. Neutral image-copy
names and geometric row locations are acceptable; retain a private mapping to
the originals. The copies do not replace the original archive.

For efficiency, default to one initial reader and one blind Claude review per
bounded batch. Send neutral row bands with adjacent letterforms, or geometrically
specified rows on the original, for the handwriting actually used. Do not request
full name-column or whole-page transcription unless coverage or context requires
it. Keep the complete original available and linked. Additional Codex readers
are for independent parallel tasks or specific unresolved conflicts, not an
automatic layer before Claude. Save usable readings so later sessions do not
repeat them. Report actual usage when available; do not promise a saving rate
without measurements, or equate cached input with newly processed input.

For the installed Claude CLI, a supported isolated invocation uses `--model opus
--effort high --safe-mode --tools Read --allowedTools Read --permission-mode
dontAsk --strict-mcp-config --no-session-persistence`, from a neutral directory,
with an invocation settings file containing `{"fastMode":false}`. Use the
existing authenticated session. Do not use permission bypasses, add credentials,
or silently substitute another provider/model if Claude is unavailable.

Request verbatim text, original spelling and abbreviations, row/side locations,
per-word uncertainty, and useful letterform comparisons. Save the exact neutral
prompt, image mapping, actual model/effort, and unaltered response in the private
retrieval ledger; record the comparison in the question's second-opinion file.
Codex checks material findings against the original image and reconciles only
after both readings are recorded. Agreement is two readings, not proof of an
identity. Disagreement remains `[?]` until a document-level test resolves it.
If Claude cannot run, mark the extraction provisional / second read pending and
report the specific blocker; continue independent work without claiming review.

Whenever presenting a handwriting finding, include a clickable local path to
the original image and a page/side/row locator for the human. Include the
persistent repository image link when available. Do not make the human hunt
through a report to find the pixels.

## Retrieval and repository hygiene

Prefer free local/plain-text sources. Stop at sign-in walls, CAPTCHAs, paid
orders, restricted images, and credential requests. Do not search
`.claude/worktrees` or `inbox` in broad repository scans; inspect only the
selected request result. Raw retrievals remain local unless the source note and
rights review justify archiving them under `sources/`.

## Before commit

Run the relevant validator and question gate, confirm every new fact has a
source or inference label, verify no living-person or credential data was added,
and review the actual diff. Do not push, post, or merge without human approval.

Known legacy Q-2 validator errors are a one-time Q-2 baseline task, not a reason
to reread or redo an unrelated question.
