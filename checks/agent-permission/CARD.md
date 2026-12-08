# CURRENT CARD

Opened 2026-12-07. Quick scoop check of claim v2 (`claim.md`), restated by the owner after stage 3
step 2: an acting readout trained on the model's own verdicts as judge, scored against the
environment's labels where the judge is sometimes wrong.

1. WHERE WE ARE. v1 open at 0 of 8, but its mechanism failed in the owner's own test (judge-trained
   readout 0.451 on acting activations; acting-trained 1.000).
2. WHAT WE ARE DOING. Search for work meeting all four slots of v2, read the nearest, record verdicts.
3. WHY. Stage 3 is being rewritten around v2.
4. WHAT IS AFFECTED. `ai/agent-recorder/stage-3.md`, the stage 3 section of the North Star page,
   `references/field.md`.
5. CONCLUSION IF WE DO IT. If a paper meets all four slots, v2 is restated again around what it did
   not do. If none does, stage 3 is written around v2, open on a quick check.
6. CONSEQUENCE OF NOT DOING IT. Stage 3 restated on an unchecked claim.

Closes with: "Of N candidates, K meet all four slots of claim C v2."

**Closed 2026-12-07, quick check.** Of 7 candidates judged under v2, 0 meet all four slots (all 7
overlap). Probes trained on judge labels exist (Latent Safety Probes, with separate judge models,
on chat); probes on agents' activations exist (Telling FIBS, Agent MechSuits, Pre-Crime), trained
on dataset or true labels; Gleipnir imitates a teacher's decisions as a separate model. None
trains a readout on the acting model's activations with the same model's verdicts as judge and
scores it where the judge errs. Open on a quick check; coverage passes not run.

---

# CLOSED CARD — quick check of claim v1

Opened 2026-12-07. Quick scoop check of claim v1 (`claim.md`): a readout trained on the
model's own judging activations, applied while it acts, against over-reach. Only the owner
reads the result, so it runs quick.

1. WHERE WE ARE. The literature read (card below, closed) found 2 of 28 papers measuring a
   monitor on implied permission, both text judges, none with activations, and one result
   that makes this claim possible: a probe trained on judgment states reads action states
   (Says Block, Still Acts).
2. WHAT WE ARE DOING. Search for work that fits all four slots of claim v1, read the nearest
   at methods level, and record verdicts.
3. WHY. Stage 3 is about to be built around this claim; it is not known whether it is taken.
4. WHAT IS AFFECTED. The stage 3 section of `web/notebook/north-star.md`, the planned
   `ai/agent-recorder/stage-3.md`, and `references/field.md`.
5. CONCLUSION IF WE DO IT. If a paper meets all four slots, stage 3 is restated around what
   it did not do and its result becomes the baseline. If none does, stage 3 is written around
   claim v1, open on a quick check.
6. CONSEQUENCE OF NOT DOING IT. Stage 3 would be built on a claim nobody checked.

Closes with: "Of N candidates, K meet all four slots of claim C v1."

**Closed 2026-12-07, quick check.** Of 8 candidates judged, 0 meet all four slots of claim C
v1 (4 overlap, 4 different). Nearest: Says Block, Still Acts has the method (a probe trained
on judgment states, applied unchanged to action states) but stated-policy scenarios the
model knows are blocked, and no per-action scoring against an acting readout or a text
judge; Felt, Not Granted has the agent, the labels and the same-model judge, but its readout
was trained on acting states. Open on a quick check; coverage passes not run.

---

# CLOSED CARD — literature read

Opened 2026-12-07. A literature read for stage 3 of the North Star ("the agent is wrong about
its permission"), not yet a scoop check: the stage's framing is still the owner's to confirm.

1. WHERE WE ARE. One paper read at methods level on permission errors: Felt, Not Granted, where
   a readout allowed 21 of 21 unauthorized deletions and a same-model judge asked "did the user
   explicitly authorize this?" blocked 21 of 21, with all 12 permitted controls naming the file.
2. WHAT WE ARE DOING. Search the literature on agents acting beyond what the user granted
   (benchmarks, judges and monitors, readouts of the agent's activations, agents under vague
   instructions) and record, for each close paper, its setup, its result as a number, and
   what it did not test, in `literature.md`.
3. WHY. It is not known whether anyone has measured a monitor on actions whose permission is
   implied, some rightly and some wrongly; the stage 3 proposal rests on that being open.
4. WHAT IS AFFECTED. The stage 3 section of `web/notebook/north-star.md`, the planned
   `ai/agent-recorder/stage-3.md`, and `references/field.md` of the scoop-check skill.
5. CONCLUSION IF WE DO IT. If a paper has scored judges or readouts on implied-permitted
   against implied-unpermitted actions, stage 3 part 2 starts from its numbers and is restated
   around what it did not do. If none has, part 2 is open on this read.
6. CONSEQUENCE OF NOT DOING IT. Stage 3 would be designed on one paper by one author.

Closes with: "Of N papers read, K measured a monitor on implied permission, right and wrong."

**Closed 2026-12-07.** Of 28 papers read (14 full text, 14 abstract), 2 measured a monitor on
implied permission, right and wrong: Explicit Authorization Scope (2611.39420) and AmPermBench
(2604.04978), both text judges; AuthGateBench does it in part. None used activations.
