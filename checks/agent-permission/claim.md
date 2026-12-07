# Claim C — draft v1 (2026-12-07) — quick check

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
