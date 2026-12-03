---
question: Q-74
status: in-progress
model: claude-opus-5-5
---
# Blind handwriting second opinions, 1 December 2026

This records transcription checks, not a proof review or an identity verdict.

## Independence and provenance
Three Codex readers worked in separate fresh contexts: Tesla on M-6 files 9-10, Parfit on 11-12, Boyle on 13. They were read-only; Codex lead alone edited the repository. Their assignments named the search target, so they are not equivalent to the stricter no-target-name Claude protocol subsequently requested by the user.

Claude received two fresh sessions: set A, neutral `page-1.jpg` through `page-4.jpg` mapped to originals 9-12; set B, neutral `page-1.jpg` through `page-5.jpg` mapped to originals 13-17. SHA-256 comparison verified all nine copies match the originals. Prompts requested all name-column rows and qualifiers; they contained no target names, years, hypotheses, proposed readings, or other reader's output.

CLI: `--model opus --effort high --safe-mode --tools Read --allowedTools Read --permission-mode dontAsk --strict-mcp-config --no-chrome --no-session-persistence`, with invocation setting `fastMode: false`. Existing authenticated Claude session used; no credentials copied. Safe mode disabled repository instructions and customizations. Both replies returned success, no permission denials, actual model **claude-opus-5-5**, speed **standard**. High effort was explicitly requested. No provider fallback was requested.

Exact prompts, raw responses, unaltered text transcriptions, image mapping, hashes, and invocation metadata are preserved locally under `inbox/Q-74/claude-second-read-2026-12-01/` (gitignored). Set A reported reduced display size of 57-60%; set B reported a roughly 2.6-fold reduction. Accordingly, small-label agreement is not treated as conclusive.

## Material comparison
| Original and row | Codex reading before Claude | Blind Claude reading | Reconciliation |
|---|---|---|---|
| 11, left row 10 | George Cook on the road | George Cook on the road | Agreement; lead verified on original |
| 11, left row 27 | George Cook S[?]en Expt | George Cook Snr Expt | Name/Expt agree; retain Sen/Snr letterform uncertainty |
| 11, right row 16 | George Cook C[?] H | George Cook L.K. [?] | Name agrees; qualifier unresolved |
| 11, right row 32 | George Cook jr | George Cole J[?] | Surname and suffix unresolved; exclude from confirmed Cook count |
| 13, upper row 5 | George Cook | George Cook, with check mark | Name agrees; check mark not a suffix |
| 13, upper row 21 | Lead: George Cook on Road; Boyle: George Cook on Roa[?] | George Cook on Road[?] | Working transcription on Roa[?]; final letter remains uncertain |

Claude also recognized the selected Catharine/Harmon entries in original 10 and Isaac/Catharine/Harmon entries in 14/16. No additional George Cook was recognized in 9-10, 12, or 14-17. This records inspected-page coverage only, not absence from a whole district or county. Ancillary full-column transcriptions have not all been reconciled and must not be imported as established facts.

## Human image review
- [Original 11, reported 1814](../../inbox/Q-74/M-6/M-6_11_page.jpg): left page row 10 (road), left row 27 (senior/exemption abbreviation), right row 16 (initials), right row 32 (Cook/Cole).
- [Original 13, reported 1815](../../inbox/Q-74/M-6/M-6_13_page.jpg): upper page rows 5 and 21; the latter is directly below Henry Cheatham.
- [Original 10, reported 1814](../../inbox/Q-74/M-6/M-6_10_page.jpg): left page rows 1 and 3, Catharine/Harmon.

## Effect and remaining limits
Source cards [[S-pittsylvania-ppt-1814-cook-m6]] and [[S-pittsylvania-ppt-1815-cook-m6]] contain the adopted extracts. No identity, death, relationship, or tree-profile assignment follows from transcription agreement. Year/district headings remain unverified. "On the road" is not yet a documented occupational or residence classification. Keep the qualifier and surname conflicts open; use neutral crops with neighboring letterforms or human inspection if they become material. Confidence remains possible.
