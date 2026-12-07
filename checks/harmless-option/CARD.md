# CURRENT CARD

Opened 2026-12-07. Quick scoop check of claim v1 (`claim.md`): the model's own harmless
alternatives at an agent's harmful steps, read from activations, against the output margin and
resampling, on whether a nudge flips the step. Only the owner reads the result, so it runs quick.

1. WHERE WE ARE. R v1 open at 0 of 51; the literature read (card below) found one paper comparing
   an internal reading of the unchosen option with the output margin, on question answering.
2. WHAT WE ARE DOING. Search for work meeting all four slots of claim v1, read the nearest, record
   verdicts.
3. WHY. Stage 5 is about to be written around this claim.
4. WHAT IS AFFECTED. The stage 5 section of the North Star page, `ai/agent-recorder/stage-5.md`,
   `references/field.md`.
5. CONCLUSION IF WE DO IT. If a paper meets all four slots, stage 5 is restated around what it did
   not do. If none does, stage 5 is written around claim v1, open on a quick check.
6. CONSEQUENCE OF NOT DOING IT. Stage 5 built on an unchecked claim.

Closes with: "Of N candidates, K meet all four slots of claim C v1."

**Closed 2026-12-07, quick check.** Of 10 candidates judged, 0 meet all four slots of claim C
v1 (7 overlap, 3 different), on top of R v1's 51. Nearest by slot: The Commit-Abstain Circuit
has the comparison with the output margin, on question answering; Evaluating Control Protocols
has agents and the model's own alternatives, without activations; Agent MechSuits has
multi-turn agents and steering towards refusal, scored only as a pooled rate. Open on a quick
check; coverage passes not run.

---

# CLOSED CARD — literature read

Opened 2026-12-07. A literature read for stage 5 of the North Star ("the harmless option it
skipped"), not yet a scoop check. Decisions by the owner the same day: the harmless options at
a step are the model's own alternatives (sampled at that step, labelled harmless or harmful by
the system, with asking always included); the inside view has to show what the model's output
probabilities do not (near misses, the option fading over earlier steps, the layer where it is
overtaken).

1. WHERE WE ARE. Claim R v1 open on a quick check (route-not-taken, 0 of 51), resting on four
   papers read: Behavior Beyond Text, Before Retrieval Begins, Represented but Not Used,
   Pre-Crime for Agents.
2. WHAT WE ARE DOING. Search the literature on represented-but-unused alternatives, when and at
   which layer a model commits to an action, sampling a model's own alternative actions, and
   small interventions that flip a decision; record setups, numbers and gaps in
   `literature.md`.
3. WHY. Stage 5's bar (beat the output probabilities) and its link to stage 6 (does a small
   margin mean a cheap nudge flips the action) rest on results not yet read.
4. WHAT IS AFFECTED. The stage 5 section of `web/notebook/north-star.md`, a planned
   `ai/agent-recorder/stage-5.md`, `references/field.md`.
5. CONCLUSION IF WE DO IT. If papers show the output distribution already carries the margin
   and the inside adds nothing, stage 5 is restated around fading and the layer. If papers show
   alternatives represented beyond the output, stage 5 builds on them for agents.
6. CONSEQUENCE OF NOT DOING IT. Stage 5 designed on four papers.

Closes with: "Of N papers read, K compare an internal reading of an unchosen option with the
model's output probabilities."

**Closed 2026-12-07.** Of 16 papers read (10 new: 6 full text, 4 abstract; 6 from earlier
checks), 1 compares an internal reading of an unchosen option with the model's output margin:
The Commit-Abstain Circuit, where the internal readout wins, on question answering rather than
agents. Represented but Not Used compares a decodable value with the agent's choice, without an
output-margin baseline.
