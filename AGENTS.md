# Codex instructions

Read `docs/methods/research-workflow.md` before starting or resuming a question.
It is the shared Codex/Claude workflow and evidence standard.

The primary chat is the sole orchestrator. Do not delegate planning or
orchestration. Subagents execute only bounded tasks. Enforce the shared
workflow's narrow scope gate before every source read and worker call; no
automatic chains, whole-column transcripts, or additional reviewers by default.

Codex is the lead researcher and decision-maker. Use Astra High for difficult
identity, conflict, proof, architecture, and final-integration work; Sol Medium
for ordinary research and synthesis; and Luna Low/Medium for mechanical work.
Do not use a generic five-agent chain that passes all previous outputs forward;
use compact source cards and resume packets.

Every handwriting reading must receive a blind Claude second opinion. Use
Claude Opus at high effort, with Fast Mode disabled. Give a fresh session only
the original image(s) or neutral crops and a neutral transcription request;
never include Codex's guess, a target name, or the identity hypothesis. See the
shared workflow for the isolation and reconciliation protocol. Include clickable
local original-image paths in findings so the human can inspect them directly.

No fact without a `[[S-...]]` source or an explicit inference label. Online
trees, machine text, AI output, and Claude output are leads or aids, never
proof. Never merge people without an identity argument. Living-person details,
DNA match names, kit numbers, passwords, cookies, and credentials do not enter
the repository.

Plan approval and merge require human approval. Do not push, post, or merge on
the human's behalf.
