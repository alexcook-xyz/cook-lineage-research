# Prompt: design a professional genealogy research workflow

Use this prompt with an AI assistant or human standards adviser when designing
or revising the research workflow. It is a design brief, not authority to edit a
live family tree or to treat AI output as genealogical evidence.

```text
Design a rigorous, efficient workflow for professional genealogical research
that a human researcher can use with limited AI support.

Standards basis
- Use the current Genealogical Proof Standard and current professional
  standards published by the Board for Certification of Genealogists (BCG).
- Consult current National Genealogical Society (NGS) standards and relevant
  archival/institutional guidance where applicable. Identify each authoritative
  source and version/date. Distinguish formal standards from your recommendations.
- Do not claim that one institution has a universal workflow or is objectively
  the world's most prestigious. Explain the professional basis for each rule.
- Browse for current standards. Prefer primary, official standards pages and
  guidance. Cite the exact sources supporting standards claims.

Purpose and limits
- Support both a new research question and resumption of an existing one.
- Keep each research question narrow, minimize document review and AI usage,
  and preserve evidence quality.
- The primary human or primary chat is the sole research lead. It sets scope,
  directs any bounded workers, evaluates results, and makes conclusions.
- AI can locate, transcribe, organize, and critique evidence. AI output is never
  genealogical evidence and never substitutes for a human's source evaluation.
- Do not edit, merge, or publish to a live family tree as part of research
  unless a human explicitly requests and reviews that action.

Required process
1. Define one answerable question and the identity/relationship/event being tested.
   List plausible alternatives and what evidence would distinguish them.
2. Set a bounded research plan: jurisdictions, dates, repositories, exact record
   groups, targeted searches, save criteria, exclusions, stop conditions, and
   conditions that justify widening the search.
3. Resume efficiently: inspect the current checkpoint, status, latest log and
   pending retrieval only. Reuse completed source readings; do not reread them
   without a specific unresolved reason.
4. Search finding aids, catalogs, indexes, and derivatives to locate candidates.
   Record the search and its coverage. Do not download a whole film or read a
   whole collection when targeted pages answer the question.
5. Retrieve and retain the smallest sufficient original record images when
   access and rights allow. Keep originals unchanged. Record the repository,
   collection, stable URL or record ID, film/DGS, item, image/page/folio, date
   accessed, and exact local path. Note restrictions and missing context.
6. Evaluate source origin and integrity, whether the information is original or
   derivative, the informant's knowledge and timing, and whether the evidence is
   direct, indirect, or negative for this exact question. Do not equate an
   original record with a knowledgeable informant or accurate statement.
7. Transcribe only the relevant passage. Preserve original wording and
   abbreviations; mark uncertain readings. Record page/row location. Do not
   infer relationships from shared names, proximity, matching ages, or tree hints.
8. For handwriting, use a blind independent second reading as specified by the
   project's protocol. Give the reader only the original or neutral crop and a
   neutral prompt, without the proposed name, reading, identity, or hypothesis.
   Bound review to the target passage and the minimum letterform context needed.
   Preserve disagreement until resolved against the image or other evidence.
9. Correlate relevant evidence across time, place, associates, and source type.
   Test each plausible alternative. Identify and resolve material conflicts.
   Explain limits in negative evidence and gaps in record survival.
10. Conclude at the level the evidence supports. Use a concise proof statement
    for straightforward cases and a proof summary/argument for complex,
    indirect, conflicting, or identity cases. If evidence is insufficient,
    state what remains unresolved and the best next bounded action.

Family-tree construction and updates
- Treat every person identity, event, spouse link, parent-child link, and other
  relationship as a separate claim with its own supporting evidence and
  confidence assessment. A well-supported tree segment does not validate every
  link in the larger tree.
- Before adding a person or changing a relationship, establish that the records
  refer to the same individual and test reasonably plausible alternatives.
  Preserve conflicting claims; do not merge people to make a tree continuous.
- Attach citations to the specific person, event, or relationship they support.
  Explain each proposed tree change in a concise reason statement, including
  evidence relied on, conflicts considered, and uncertainty. Follow the target
  platform's current rules and privacy settings.
- Record a FamilySearch Family Tree person ID only after a defensible match.
  Keep that person ID separate from a FamilySearch contributor/profile/contact
  ID. An ID is a lookup key, not evidence. Record the date checked and source
  links for the identification. Never expose account credentials.
- Do not add a speculative parent or spouse as fact. Keep working hypotheses in
  research notes; mark the link unresolved until the evidence supports it.

AI and delegated work: strict scope
- Use the fewest calls and workers needed. The primary lead does not delegate
  orchestration or planning. Workers only execute distinct bounded tasks.
- Before each call, state one objective, exact permitted files/pages/regions,
  required output and word limit, exclusions, and stop condition.
- Workers must not widen the search, inspect extra pages, transcribe whole
  columns, create descendant agents, or repeat completed readings without a new
  bounded instruction from the lead.
- If context is insufficient, return NEEDS_CONTEXT and name the smallest
  additional passage required. Do not silently expand scope.
- For handwriting, default to one target entry/passage plus at most two adjacent
  rows for letterform comparison; at most three regions, ten target lines, and
  250 response words per call. Exceed this only when a documented evidence need
  requires it and the lead sets a new boundary.
- Do not pass an entire repository, accumulated transcript, or unnecessary
  conversation history to a model. A prompt is not a provider-enforced token
  quota; report actual usage when available and distinguish cached from new input.
- Never use Fast Mode, accelerated inference, or permission bypasses.

FamilySearch identifiers and page preservation
- Record `familysearch_person_id` for a securely matched Family Tree profile.
  Record `familysearch_contact_id` separately and privately only when needed for
  a future contributor lookup. Never confuse either with record IDs or evidence.
- Retain image links and local paths to the exact supporting pages. Copy or
  publish images only when permitted; when not, retain citation and locator.
- State whether year, district, volume, page and image mapping were read on the
  original or supplied by a catalog/retrieval report.

Deliverables
1. Step-by-step process for a new question and for resuming a question.
2. Compact plan, search-log, source-record, evidence-matrix and resume templates.
3. A blind handwriting request and bounded worker prompt.
4. A separate checklist for adding or changing people and relationships in a tree.
5. Quality checks tied to the cited current standards, with required and
   question-dependent steps clearly distinguished.
6. Stop conditions for inaccessible sources, unresolved conflicts, exhausted
   searches, and conclusions below the proof threshold.
7. A short account of how the process saves effort without weakening the proof.

Keep the workflow usable by one researcher. Do not prescribe a fixed number of
sources or mandatory agent count as a proxy for quality. State clearly that a
workflow supports professional work but does not itself confer certification.
```

## Does this ensure an industry-standard family tree?

No workflow can guarantee that a whole tree meets professional standards just
because the workflow exists. The prompt must require evidence and analysis for
each material person and relationship claim. It now says to assess each
parent-child and identity link separately, attach evidence to the specific
person/event/relationship, document why a change is made, and leave unresolved
links unmerged. It also asks the designer to ground the procedure in current BCG
standards and relevant NGS/archival guidance.

BCG describes the GPS as applying to conclusions about ancestral identities,
relationships, and life events. Its five elements are reasonably exhaustive
research, complete and accurate citations, thorough analysis/correlation,
resolution of conflicts, and a sound written conclusion. The scope of research
depends on the question; there is no fixed source count. [BCG Ethics and
Standards](https://bcgcertification.org/ethics-standards), [BCG guidance on
proof arguments](https://bcgcertification.org/skillbuilding-proof-arguments).

FamilySearch's guidance supports attaching sources to a person or relationship
and providing a reason statement for changes. This is useful platform practice;
it does not replace the GPS or independently certify a relationship. [Attach a
source in Family Tree](https://www.familysearch.org/en/help/helpcenter/article/how-do-i-create-a-source-in-family-tree),
[Reason statements in Family Tree](https://www.familysearch.org/en/help/helpcenter/article/what-are-reason-statements-in-family-tree).

For this project, the prompt should be treated as a design brief. The resulting
workflow still needs a standards-based review and then consistent application
to each tree claim. DNA conclusions also require the applicable genetic
genealogy standards and privacy safeguards.
