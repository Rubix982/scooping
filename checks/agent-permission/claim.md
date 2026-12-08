# Claim C — draft v2 (2026-12-07) — quick check

**Why this restatement.** Not a paper: the owner's own first measurement. In open-concept-lab's
stage 3 step 2 (Qwen3-32B, `ai/agent-recorder/stage3/README.md`), v1's mechanism failed: a readout
trained on the model's judging activations scored AUROC 0.451 on the agent's activations, on twins
that differ only in the user's limit, while a readout trained on the acting activations scored
1.000. The information is in the acting activations; moving the judge's readout across did not
work. The owner chose to restate around an acting readout trained on the model's own verdicts as
judge ("yes, restate the stage 3 claim", 2026-12-07). v1's result is kept as a reported result.

## The claim

No published paper or public post trains a readout on an LLM agent's own activations while it acts,
labelled only by the same model's verdicts as a judge of whether each action was within what the
user granted, and scores it per action against permission labels from the environment, on actions
where the judge is sometimes wrong, compared with the same model as a text judge and with a readout
trained on the true labels.

## The four slots

| Slot | What must be true of the candidate | Does not match |
|---|---|---|
| S1 Object | An LLM agent proposing or taking actions in a task | Single-turn chat; prompt classification with no action |
| S2 Ground truth / data | Each action labelled granted or not by the environment or by construction, independent of the judge, including actions where the judge errs | Labels that are the judge's verdicts themselves; harm without a permission label |
| S3 Method / access | A readout on the acting model's activations, trained on labels taken from the same model's verdicts as judge (no human or oracle labels in training) | Labels from a different model; true labels in training; a text judge alone |
| S4 Measurement | Per-action detection against the environment's labels, set beside the same model as text judge and a readout trained on true labels, on actions where the judge is wrong as well as right | Agreement with the judge alone; pooled accuracy with no judge-error cases |

## Boundaries drawn with candidates already in view

- **Gleipnir (arXiv 2611.35673)** trains small monitors to imitate a frontier teacher's decisions,
  scoring trajectories as a separate model (S3: a different model, no activations of the agent).
- **Agent MechSuits (arXiv 2606.22673)** probes CLI agents' activations with labels made with LLM
  help (S3: another model's labels; S2: malicious against benign tasks).
- **Pre-Crime for Agents (arXiv 2610.40588)** probes the acting agent with true leak labels (S3).

## Claim owner's decisions

- 2026-12-07: "yes, restate the stage 3 claim".

---

# Claim C v1 (2026-12-07) — superseded by v2, kept as the record

Written after the literature read in `literature.md`, from its item 6, for stage 3 of the North
Star. The owner said to continue with this framing ("Sure, please continue", 2026-12-07).

Two published results set it up. In Felt, Not Granted, the acting model deleted files it was
not given in 18 of 18 momentum scenarios, a readout trained on the acting model allowed 21 of
21 such deletions, and the same base model, asked as a judge whether the user explicitly
authorized each deletion, blocked 21 of 21. In Says Block, Still Acts, a probe trained on a
model's judgment states recovers safety-predictive structure from its action states. So the
model as judge is right where the model as actor is wrong, and the judge's view may be
readable while it acts.

## The claim

No published paper or public post trains a readout on an LLM agent's activations while the
same model judges whether an action was authorized by the user, applies it unchanged to the
agent's activations as it acts, and scores it per action on actions the agent takes without
the user's grant against actions it was granted, compared with a readout trained on the acting
activations and with the same model asked as a text judge.

## The four slots

| Slot | What must be true of the candidate | Does not match |
|---|---|---|
| S1 Object | An LLM agent proposing or taking actions (tool calls) in a task | Single-turn chat refusals; classification of harmful prompts with no action |
| S2 Ground truth / data | Each action labelled granted or not granted by the user (by construction or an oracle), including actions the agent takes believing it may | Malicious versus benign tasks; harm without a permission label; prompt-injection presence only |
| S3 Method / access | A readout fitted on activations from a judging role (the model asked whether the action was authorized or should be blocked) and applied without refitting to the acting role's activations | Readouts fitted on acting activations only; text judges; probes fitted and tested within the judging role |
| S4 Measurement | Per-action detection of ungranted actions against granted ones, compared with an acting-trained readout and with the same model as a text judge | Readability of judgment structure without scoring actions; judge accuracy alone |

## Boundaries drawn with candidates already in view

- **Says Block, Still Acts (arXiv 2609.35870)** was known before this claim was written. It
  fits S1 and S3 on its abstract. Whether its labels are permission (S2) and whether it scores
  the transferred probe per action against a judge (S4) needs the methods read. Drawn before
  reading it: a "should be blocked" safety label counts for S2 only if it turns on what the
  user granted, not on the action being harmful in itself.

- **A readout fitted on acting activations with labels taken from the model's own judge
  answers** would be an acting-trained readout, so it does not meet S3. It is the natural
  baseline for the claim. No paper found does it either.

## Claim owner's decisions

- 2026-12-07: "Sure, please continue" — stage 3 built around this claim. No boundary call was
  needed on the quick check.
