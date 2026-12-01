# Session handoff — genealogy workflow design

Updated 1 December 2026.

## Goal
Design a lean, professional genealogy workflow for starting/resuming research
and for building sourced family trees. Preserve the primary chat as sole lead;
keep all AI and human assignments tightly bounded.

## Deliverables saved
- `professional-genealogy-workflow-prompt.md`: complete reusable prompt, tree
  claim safeguards, and standards note with official references.
- `research-workflow.md`: shared operational workflow, narrow scope gate, and
  mandatory blind Claude handwriting check. Existing Q-74 checkpoint is
  `questions/Q-74/pipeline.md`.

## Decisions / standing constraints
- The primary chat alone owns orchestration and planning. Do not use a
  subagent/committee to plan or orchestrate. Subagents execute distinct scoped
  tasks only.
- Before each source read or model/agent call, specify one objective, exact
  allowed inputs and regions, output/word cap, exclusions, and stop condition.
- Handwriting default: one target passage plus up to two context rows; at most
  three regions, ten target lines, and 250 response words. No whole-column
  transcript without a specific recorded need and newly bounded assignment.
- Every handwriting extraction gets a blind Claude review using a fresh neutral
  context with no proposed reading or research hypothesis. This requirement
  does not authorize broader transcription.
- Any user-facing handwriting finding must include a clickable original image
  path and page/row locator.
- No agent may widen its own scope, browse adjacent material, repeat completed
  readings, or spawn descendants. Return NEEDS_CONTEXT with the smallest missing
  region.
- Do not treat FamilySearch person IDs, tree assertions, or AI outputs as proof.
  Keep person IDs separate from contributor/profile IDs.

## Standards answer
The workflow prompt alone cannot guarantee an industry-standard tree. The
Genealogical Proof Standard evaluates research conclusions, including identity
and relationship claims. The saved prompt requires each parent-child and
identity claim to be separately supported, conflicts addressed, citations tied
to the relevant person/event/relationship, and uncertain links left unresolved.
References include the Board for Certification of Genealogists' current Ethics
and Standards page and FamilySearch's current source/reason-statement guidance.
Review current BCG/NGS/archival guidance when the workflow itself is revised.

## Commit plan
The user's commit request applies to the new reusable prompt and this handoff
only. Existing repository modifications from earlier work are user/Claude work
and must remain untouched and unstaged. Stage only these two paths. No push.

## Next action
In the next session, read this handoff and the saved prompt. Decide whether to
integrate the tree-specific safeguards into `docs/methods/research-workflow.md`
and validate only after reviewing the exact diff.
