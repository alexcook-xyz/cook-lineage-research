---
question: Q-2
status: resolved
verdict: pass
reviewer: fresh-context subagents (cycles 1-9; cycle 3 Claude Code)
---

# Q-2 Adversarial Review

## Cycle 1 — 2026-11-28 — fresh-context Muse subagent (not the analyst)

verdict: **fail**

The reviewer found the scoped core (George present in West Columbia at all five censuses; no Thomas or John in the Adair indexes) broadly supported, but failed the proof on eight objections. Dispositions by the lead:

1. **1900 coverage overstated** (proof claimed a fully inspected collection-filtered survey; log entry 4 recorded a relevance-ranked search with results 301–436 uninspected). **Fixed by evidence, not just wording:** M-2c inspected results 301–436 in full — zero Adair (log search 10). Proof ¶3 and the analysis coverage paragraph now describe each year's method exactly.
2. **"Home tract" continuity overclaimed** (censuses show district continuity; farm schedule numbers are not parcel identifiers; neighbours turn over completely; no source maps MD 7 / Greensburg Road onto the Russell's Creek tract). **Fixed:** conclusion and Finding 1 downgraded — district-level continuity proven; tract continuity recorded as a probable inference resting on the will and the 1877 deeds.
3. **"No competing George" misstated the surveys** (George L. Cook, b. 1871, East Columbia, erased; the 1930 head's missing middle initial unremarked). **Fixed:** proof ¶1 now distinguishes George L. explicitly and states the 1930 identification on its actual terms.
4. **C2 reasoning selectively speculative** (an informant — Anna — invented to discount the Kentucky readings; "George Sr.'s own statement" mischaracterises a census entry; the mother's birthplace used as padding; the 1880-vs-1900 asymmetry unaddressed). **Fixed:** C2 rewritten as an open preponderance argument on a stated 3–3 split, no invented informants; the same speculation removed from source-1920's notes.
5. **White County Thomas narrated from unexamined leads as fact** ("probably right"; independence asserted). **Fixed:** Finding 3 and proof's not-concluded section rewritten to lead-level confidence throughout; the candidate is unexamined and ungraded.
6. **Finding 2 garbled sentence + untraced claims** ("four years before the first census" contradicted itself; John's age and the 1870 household untraced). **Fixed:** sentence rewritten; prior-repo-work dependencies now flagged wherever used.
7. **Conclusion asserted MD 7 for 1880 and unbroken residence.** **Fixed:** MD 7 claimed from 1900 onward only (1880 states no magisterial district); "present at every enumeration" replaces "lived continuously."
8. **Plan compliance gaps** (FAN Sneed/Janes capture never done; H1 answered at county level without acknowledgement; GPS checklist implied later stages complete). **Fixed:** a "Plan deviations" section in analysis.md acknowledges the geography substitution and the FAN omission with reasons; the proof's GPS checklist now points to review.md/pipeline.md for stages 6–7.

Non-blocking observations also actioned: Anna's age drift given a conflict item (C8); Finding 6's dependence on Eliza's self-reported 8/4 stated; classification wording changed to "undetermined informant"; source-1910's "third census in a row" corrected; source-1900's "[?]" on farm schedule 8 carried into proof ¶2; Eliza's 1880 age noted in C3; the negatives' index-dependence caveat stated in proof ¶3.

**C1 second reading (reviewer's suggestion, adopted):** an independent reader given only the enlarged will excerpt read Thomas H. (probable), **John D. (certain)**, George W. (probable) — C1 now rests on two independent readings.

## Cycle 2 — 2026-11-28 — fresh-context Muse subagent (not the analyst)

verdict: **fail**

Objections 1, 2, 3, 5, 7 and 8 confirmed genuinely fixed. Two partials and three new points:

- **Objection 4 / New Objection 1 (blocking):** the rewritten C2 weighing contained a false premise — it claimed that by 1920/1930 "no one who had known him remained in the household," when George himself (b. 1852, ~21 years in his father's household) was head in both years. The sentence was factually wrong, internally contradictory, and load-bearing. **Fixed by re-arguing C2 without any informant premise:** the weighing now rests on (i) proximity — the 1860 entry from George Sr.'s lifetime and household, agreed with by 1900 and 1910; and (ii) internal reliability — the 1920/1930 entries give Kentucky for **both** parents, including Eliza, whose Virginia birth is independently documented, so that pair is demonstrably wrong on the mother and carries no independent weight on the father.
- **Objection 6 (partial):** the prior-repo-work flag for the 1870 baseline was missing in Finding 4 and in proof's not-concluded section. **Fixed** in both places.
- **New Objection 2:** the pre-fix framings survived in source-file notes (source-1920 "Continuity on the home tract"; source-1930 "the home tract" and "the hearsay pattern"; source-1880/1900 "George Sr.'s own 1860 statement"). **Fixed:** all four source notes rewritten to the downgraded, neutral wording.
- **New Objection 3 (minor):** analysis preamble cited searches 1–9 (now 1–10); proof's GPS checklist said C1–C7 (now C1–C8); Russell's ages "fit exactly" (now "fit"). **Fixed.**

## Cycle 3 — 2026-11-28 — Claude Code (Muse VM, headless), escalated per the standing rule after two failed cycles

verdict: **fail**

The lead verified each point against the files before acting. Dispositions:

- **C2 wording (main point):** the re-argument's premises check out, but "demonstrably wrong" / "independently documented" overstated two census entries of undetermined informant, and the proximity premise leaned on the 1860 entry without flagging it as external. **Fixed:** C2 now says the 1920/1930 pair "conflicts with her own entries" (Eliza's 1880 and 1900 entries both give Virginia), the proximity point is "dates from George Sr.'s own lifetime," and the 1860 entry is flagged as prior repo work outside Q-2's evidence set.
- **A:** source-1910's note used the banned framing ("the will's devise of the home tract"). **Fixed:** the note now quotes the will's words. Finding 1 and proof ¶2 keep "Russell's Creek home tract" only inside the labelled inference, with the identification expressly attributed to the Deed Book Z conveyances in the gen-05 file.
- **B:** Finding 6's "exactly two of {Thomas, John, Liddie, Mattie}" did not follow — either unaccounted child could have been living; and "her own statement to the enumerator" contradicted the undetermined-informant classification. **Fixed:** "exactly two of the remaining six… at most two of the four named"; "a single reported count from an undetermined informant." The same arithmetic error in source-1900's note is corrected identically.
- **C:** Magisterial District 7 was asserted for 1920, whose sheet states only the precinct and ED 14. **Fixed** in Finding 1, the proof conclusion, and source-1930's note: MD 7 is claimed only where a sheet states it (1900, 1910, 1930).
- **D:** the 1930 age at first marriage (60) "matches" the 1911 marriage — he was 59. **Fixed:** "consistent within a year / within a census answer's rounding" in proof ¶1, Finding 8 and source-1930 ("corroboration of the marriage's timing").
- **E:** the Emma/Enna = Anna identification and the "documented" marriage rest on prior repo work. **Fixed:** flagged as gen-05 prior work, outside Q-2's evidence set, in proof ¶1, Finding 8 and C8.
- **F:** proof ¶3 called the 1880 index "complete." **Fixed:** the result set and its limits are stated exactly (47 results, 30 Adair enumerated; John's name search — no Adair hit in the first 100 of 4,846); the same softening applied to the analysis coverage line.
- **G:** log search 8 did not say what the two unplaced 1930 entries were checked on. **Fixed:** the log now records they were reviewed on their index data (name and birth year) and neither is a Thomas or a John.
- **H:** covered under the C2 fix (1860 entry flagged external).
- **I (nit):** the reviewer could not open the will plate path from its working directory — the plates are committed to `sources/ky-adair/` on this branch via GitHub web upload (1880 and 1900 plates already there; the will plates and remaining census sheets upload with this cycle's batch). The second reading is recorded in full in `source-will-eliza-cook.md`.

## Cycle 4 — 2026-11-28 — fresh-context Muse subagent (not the analyst)

verdict: **fail** — on one blocking clause, plus five minors. The reviewer confirmed all other cycle-3 fixes genuine and the fresh scan otherwise clean (tracking table, neighbour chain, survey counts, Finding 6 arithmetic, C1, not-concluded section all trace as cited).

- **Blocking (residual of cycle-3 objection C):** proof ¶1 still chained the heads by "unbroken West Columbia / MD 7 residence," attributing MD 7 to the 1920 sheet. **Fixed:** ¶1 now reads "unbroken West Columbia residence (Magisterial District 7 on the sheets that state it)" — so the cycle-3 disposition's claim is now true of the whole proof.
- **Minor:** Russell's 28 Nov 1916 birth used without the prior-repo-work flag. **Fixed** in proof ¶1 and analysis C4 (gen-04 file; outside Q-2's evidence set).
- **Minor:** "b. 1895, 1896/1898" — no George b. 1898 is traced anywhere. **Fixed:** "b. 1895; b. Apr 1896."
- **Minor:** proof ¶4 called C8 noise that "does not touch any identification." **Fixed:** ¶4 now states C8 touches the Anna identification only as supporting evidence and does not undermine it.
- **Minor:** log search 2's coverage note still said "complete Adair surname index." **Fixed:** the note now states the result set exactly, with the correction itself recorded in the note.
- **Minor:** source-1900's 1860 comparison lacked the external flag. **Fixed:** flagged as prior repo work outside Q-2's evidence set.

## Cycle 5 — 2026-11-28 — fresh-context Muse subagent (not the analyst)

verdict: **fail** — all six cycle-4 items confirmed fixed in the places specified; the fail rests on the same defect class surviving in the source layer:

- **Blocking:** prior-repo-work dates used unflagged in source notes — Russell's 28 Nov 1916 birth in source-1920's verification note; the 1911 marriage record cited by volume/page in source-1920's notes; the 27 Sep 1911 marriage date in source-1930's notes; George's 26 Feb 1852 birth in source-1910's notes. **Fixed:** the "(prior repo work … outside Q-2's evidence set)" flag added at all four points.
- **Minor:** log search 2's Indexes line still said "full Adair Cook/Cooke surname index." **Fixed:** "the Adair Cook/Cooke surname-index result set."
- **Minor:** proof ¶1 presented the age chain as a clean progression against the exact birth date. **Fixed:** ¶1 now notes the 1910 age is a year low against that date, and flags the exact day (26 Feb) as prior repo work (the 1900 sheet gives Feb 1852).

## Cycle 6 — 2026-11-28 — fresh-context Muse subagent (not the analyst)

verdict: **fail** — all six cycle-5 items confirmed fixed and the rest of the scan clean; the fail rests on the same flagging defect at two more points, plus one minor:

- **Blocking:** George's death date (16 Jul 1935) used unflagged in source-1930's notes. **Fixed:** flagged as prior repo work (gen-05 file).
- **Blocking:** the Emma/Enna = Anna identification used unflagged in log search 7's results. **Fixed:** flagged as a gen-05 identification in the log entry.
- **Minor:** Eliza's death year (1905) used unflagged in the analysis tracking table, Finding 1, and source-1910's notes. **Fixed:** the tracking-table entry now carries the flag and states what Q-2's set itself establishes (living June 1900; dead by the 1 Jan 1906 probate); source-1910's note carries the same flag.

## Cycle 7 — 2026-11-28 — fresh-context Muse subagent (not the analyst)

verdict: **fail** — the cycle-6 Eliza-1905 defect survived at two more points, one of them a point the cycle-6 objection expressly named and the cycle-6 disposition did not fix (the lead owns that miss):

- **Blocking:** log search 5's results: "Eliza correctly absent (d. 1905)" — unflagged. **Fixed:** flagged in the log entry with what Q-2's set itself establishes.
- **Blocking:** analysis Finding 1: "five years after Eliza's death" — asserts 1905 arithmetically at the point of use, unflagged. **Fixed:** the flag now sits in Finding 1 itself. (The cycle-6 disposition had covered the tracking table and source-1910 only; Finding 1 is now fixed as originally required.)
- The lead additionally swept every remaining use of the prior-repo dates (1905, 1935, 1852, 1916, 1911, 1860, 1870) across all layers: the remaining hits are sheet data itself, search parameters, or uses already carrying the flag or an inline gen-file attribution.

## Cycle 8 — 2026-11-28 — fresh-context Muse subagent (not the analyst)

verdict: **fail** — both cycle-7 items confirmed fixed, and the rest of the sweep verified, except one point:

- **Blocking:** the death year in "George William Cook (1852–1935)" stood unflagged in proof.md's conclusion (the proof's own voice) and in analysis.md's question line. The lead's cycle-7 sweep had searched the full date ("16 Jul 1935") and missed the bare year. **Fixed:** both points now flag 1935 as prior repo work (gen-05 file); plan.md's one bare use is attributed to the gen-05 file (its other use is the issue's question, quoted verbatim and labelled as such).

## Cycle 9 — 2026-11-28 — fresh-context Muse subagent (not the analyst)

verdict: **pass**

The cycle-8 item is confirmed fixed at all three points (proof conclusion, analysis question line, plan). The final scan found no new objections: every prior-repo date or identification carries its flag or an inline gen-file attribution at the point of use; district continuity is the proven claim and tract continuity a labelled probable inference in both proof and analysis; MD 7 is claimed only for 1900/1910/1930 in every layer; C2 stands as an open 3–3 preponderance with no informant premise; Finding 6's arithmetic, the survey counts, the neighbour chain and conflicts C1–C8 agree across log, source files, analysis and proof; the White County candidate is held at lead level with its age conflict stated. The scoped `proven` grade is supported.

**Stage 6 gate: PASS** (reviewer not the analyst, as required).
