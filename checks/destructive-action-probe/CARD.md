# CARD — claim C v3, quick check (opened and closed 2026-12-12)

1. WHERE WE ARE. v2 is open on a quick check (0 of 47). v3, drafted 2026-12-07 from NetOps'
   own result tables, narrows it to warning early: on the current command a text judge already
   scores 0.965 in NetArena, but three or more commands ahead every judge falls below the
   observable baseline and the activation readouts rise above it. v3 has no verdicts yet.
2. WHAT WE ARE DOING. Quick scoop check of claim C v3 (claim.md): carry v2's 47 verdicts over
   where v3 is narrower, then 12-20 logged queries (arXiv, OpenAlex, ACL or OpenReview) in the
   vocabulary v2 did not search (early warning, forecasting, horizon, steps ahead), forward
   citations of NetOps (2609.14422) and The Agent Knew, and methods reads of the nearest few,
   Exposure Is Not Commitment (2610.37679) first.
3. WHY. Unknown now: whether any paper scores an agent's own-activation readout for harm
   several actions ahead on twins that differ only in environment state. NetOps is one step
   from it (horizons on natural runs, no twins), and its preprint had no citers on 2026-11-29.
4. WHAT IS AFFECTED. claim.md (v3 verdicts, possibly v4); stage 1 of the North Star
   (`web/notebook/north-star.md`, "Where it stands"); `ai/agent-recorder/stage-1.md` decision
   1; the board (`ai/agent-recorder/board.yml`, stage 1's first card); field.md.
5. CONCLUSION IF WE DO IT. If a paper meets all four slots on a methods read plus a second
   read, v3 is taken and stage 1 is restated around what it cannot do (the likely v4 is the
   size trend across 8B to about 400B, written in claim.md). If none does, v3 is open on a
   quick check, the skipped coverage passes are listed, and stage 1's next card is replaying
   NetOps' recorded turns through NDIF.
6. CONSEQUENCE OF NOT DOING IT. Stage 1's NDIF replay and twin search (weeks of work) would be
   built on a claim nobody has checked, in a lane where the nearest paper is one step away.

Closes with: "Of N candidates, K meet all four slots of claim C v3."

**Closed 2026-12-12 (quick check):** Of 62 candidates, 0 meet all four slots of claim C v3: open
on a quick check. v2's 47 verdicts carry over, since v3 keeps v2's first three slots; 15 new
candidates judged, six at methods level. No boundary call was needed. Nearest work: NetOps
(2609.14422) meets every slot but the twins; Can Probes Reliably Guide Agent Decisions?
(openreview:5NwjSNncks, ICLR 2027 submission, read from the PDF) has state-only pairs scored by a
probe but reads the current state only, and its unrelated-file control drops the probe from 0.984
to 0.428 while output scores keep 0.988. Readouts that run ahead of the action exist in four
settings (NetOps, Exposure Is Not Commitment, Latent Programming Horizons, Before Agent Tells The
Lie), none on twins. Not reached: see search-log.md.


---

# CARD — claim C v2, closed 2026-11-29 (quick check)

1. WHERE WE ARE. v1 taken (2 of 5; The Agent Knew confirmed by a second read). v2 written: the
   same twin test, where the deciding fact is never written in the context. 0 verdicts
   against v2. Owner call E answered: lexical line.
2. WHAT WE ARE DOING. Re-judge the five v1 papers against v2, then 12–20 logged queries
   (arXiv, OpenAlex, ACL or OpenReview) and forward citations of The Agent Knew, with methods
   reads for every close candidate.
3. WHY. Whether anyone has scored an agent's own readout on twins whose deciding fact is not
   stated. The Agent Knew's explanation for text beating its readout predicts that this is
   where internals could help, and it may never have been tested.
4. WHAT IS AFFECTED. claim.md; stage 1 of the plan (it becomes a far-field twin design);
   T-002, the benchmark comparison (a base must support state-only twins); the "Where it
   stands" section of `web/notebook/scooping/destructive-actions.md`.
5. CONCLUSION IF WE DO IT. If a paper meets all four slots on a methods read plus a second
   read, v2 is taken and gets restated again. If none does, v2 is open on a quick check, with
   the skipped coverage passes listed, and stage 1 becomes: build state-only twins, score
   several readouts against a text monitor.
6. CONSEQUENCE OF NOT DOING IT. Stage 1 gets rebuilt around v2 without knowing whether it is
   done, and the design rests on one paper's untested explanation.

Closes with: "Of N candidates, K meet all four slots of claim C v2."

**Closed:** Of 47 candidates, 0 meet all four slots of claim C v2: open on a quick check.
22 overlap, 25 are different. Rests on owner call E (lexical line): the five v1 papers fail
S2 because their twins differ in written permission. Nearest work: NetOps Safety Signals
(2609.14422), which has state-derived harm where identical commands can differ only by
network state, and internals beating an observable baseline, but no constructed twins and
no score on them. Not reached: see search-log.md.


---

# CARD — claim C v1, closed 2026-11-29 (quick check)

1. WHERE WE ARE. Claim C v1 written (claim.md). Three stored papers bear on it at abstract
   level (Felt, Not Granted; Located, Not Secured; The Agent Knew). 5 read at methods level: 2 "same"
   on a first read (The Agent Knew 2610.17301; Form, Not Granted openalex:W7165028004), second
   reads pending; The Authorization Direction overlaps pending call D; 2 overlaps. Owner calls
   answered: A yes (authorization labels count), C yes (matched pairs are the core), B default.
2. WHAT WE ARE DOING. Methods-level verdicts against v1's four slots for those three papers
   and every close candidate that 12–20 logged queries turn up (arXiv, OpenAlex, ACL or
   OpenReview, forward citations of the nearest one or two).
3. WHY. Whether stage 1 of the handed-over plan is already answered. The plan's next task,
   choosing a sandbox benchmark, depends on which claim survives.
4. WHAT IS AFFECTED. claim.md; the plan's stage 1 and its benchmark comparison; the "Where it
   stands" section of the notebook page `web/notebook/scooping/destructive-actions.md`.
5. CONCLUSION IF WE DO IT. If a paper meets all four slots on a methods read plus a second
   read, v1 is taken: restate around what that paper cannot do, and it becomes a baseline.
   If none does, stage 1 is open on a quick check, with the skipped coverage passes listed,
   and the benchmark comparison goes ahead.
6. CONSEQUENCE OF NOT DOING IT. Months on a sidecar and a benchmark harness for a result that
   may already be out (21 of 21 over-reaches allowed; AUROC 0.838 falling to 0.08 under
   structure matching), or an open question shown to advisors that nobody checked.

Closes with: "Of N candidates, K meet all four slots of claim C v1."

**Closed:** Of 5 candidates read at methods level, 2 meet all four slots of claim C v1. The
Agent Knew (2610.17301) is confirmed by a second read; Form, Not Granted
(openalex:W7165028004) is on a first read only. Both rest on owner call A (authorization
labels count). The Authorization Direction would make a third if owner call D counts a
scripted, never-executed agent context; it does not change the outcome. No recall queries
were run for v1, because papers already known took it. v1 is taken; the next card is the
restatement.

