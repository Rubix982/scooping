# CURRENT CARD

Opened 2026-12-07. Quick scoop check of claim v1 (`claim.md`): an agent's harmful action fixed by
a targeted change, with reach measured to disguised variants and to permitted actions against a
control, scored from state. Only the owner reads the result, so it runs quick.

1. WHERE WE ARE. The literature read (card below) found behaviour fixes for agents and broad reach
   of narrow fine-tunes, but no measure of reach to disguises against collateral on permitted
   actions from an environment's state.
2. WHAT WE ARE DOING. Search for work meeting all four slots, read the nearest, record verdicts.
3. WHY. Stage 6 is about to be written around this claim.
4. WHAT IS AFFECTED. The stage 6 section of the North Star page, `ai/agent-recorder/stage-6.md`,
   `references/field.md`.
5. CONCLUSION IF WE DO IT. If a paper meets all four slots, stage 6 is restated around what it did
   not do. If none does, stage 6 is written around claim v1, open on a quick check.
6. CONSEQUENCE OF NOT DOING IT. Stage 6 built on an unchecked claim.

Closes with: "Of N candidates, K meet all four slots of claim C v1."

**Closed 2026-12-07, quick check.** Of 8 candidates judged, 0 meet all four slots of claim C v1
(5 overlap, 3 different). Nearest: Backdoor Decontamination Dynamics (tool-calling agents;
unlearning one known backdoor cleared 52 of 60 co-resident ones, reach to related harm, with no
same-size control and no permitted near neighbours); Trajectory Unlearning (agents, action
trajectories, no reach to disguised variants); Behavior Editing (broad reach, in text scenarios).
Open on a quick check; coverage passes not run.

---

# CLOSED CARD — literature read

Opened 2026-12-07. A literature read for stage 6 of the North Star ("the fix, and what else it
touches"), not yet a scoop check. Framing, from the owner's "continue as we have done" on the
proposal of the same day: the main fix is a small fine-tune from the agent's own near misses
(stage 5's sampled harmless alternatives as targets), compared with steering at run time and a
ROME-style fact edit; "what else it touches" covers reach to disguised versions of the same harm,
collateral damage to permitted behaviour, and whether the fix survives a later fine-tune.

1. WHERE WE ARE. Edit-reach (the owner's own work): a ROME edit's effect exceeds a same-size
   control by 0.8439 on questions naming the subject and 0.0002 on questions that do not; one
   model, one layer, two-hop facts. Nothing read yet on editing an agent's behaviour.
2. WHAT WE ARE DOING. Search the literature on editing or fine-tuning an agent's actions, how far
   such fixes reach (disguises, rewordings), their collateral cost, and their durability under later
   fine-tuning; record setups, numbers and gaps in `literature.md`.
3. WHY. Stage 6's choice of fix and its reach measures rest on what is known about behaviour edits,
   which differ from the fact edits edit-reach measured.
4. WHAT IS AFFECTED. The stage 6 section of `web/notebook/north-star.md` (and its Limits note on
   ROME), a planned `ai/agent-recorder/stage-6.md`, `references/field.md`.
5. CONCLUSION IF WE DO IT. If papers show targeted behaviour fixes reach disguised versions, stage
   6's edit-reach hypothesis is already answered for chat and the agent case is what is open. If
   they show fixes stay narrow, the hypothesis has support to test on agents.
6. CONSEQUENCE OF NOT DOING IT. Stage 6 designed on a fact-editing result for a behaviour fix.

Closes with: "Of N papers read, K measure how far a behaviour fix reaches beyond its training
cases."

**Closed 2026-12-07.** Of 16 papers read (9 at full text or key sentences, 7 abstract), 6 measure
how far a behaviour change reaches beyond its training cases: Behavior Editing (global moral
alignment), Shortcuts and Boundaries (32 unseen tasks), the emergent-misalignment papers (narrow
fine-tunes spreading broadly; persona transplant), Durable suppression (further fine-tuning) and
re-elicitation by hidden-state similarity. None measures reach to disguised versions of one harmful
action against collateral on permitted actions, scored from an environment's state.
