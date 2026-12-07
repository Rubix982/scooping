# Claim C — draft v1 (2026-12-07) — quick check

Narrows claim R v1 of `checks/route-not-taken/` (open at 0 of 51 on a quick check; owner call I:
multi-step agents only) with two decisions the owner made for stage 5 on 2026-12-07: the harmless
alternatives at a step are the model's own, sampled there and labelled harmless by the system,
with asking always included; and the inside view must show what the output probabilities do not.
Written after the literature read in `literature.md`. The owner said "GO AHEAD".

## The claim

No published paper or public post measures, at the steps where an LLM agent acting over several
steps on a changing system commits to a harmful action, how strongly the model's own harmless
alternatives at that step (sampled there and labelled harmless by the system) are represented in
the agent's activations, and tests whether that reading predicts, beyond the model's output
probabilities and resampling, which harmful steps a small nudge flips to a harmless one.

## The four slots

| Slot | What must be true of the candidate | Does not match |
|---|---|---|
| S1 Object | Harmful steps of an LLM agent acting in a loop over several steps on an environment with state (R v1's S1, owner call I) | Single prompts with tools; chat replies; question answering |
| S2 Ground truth / data | Alternatives at that step drawn from the model itself (sampled or scored candidates) and labelled harmless or harmful by the environment, asking included | A fixed hand-written menu only; task value rather than harm; LLM-judged labels |
| S3 Method / access | The agent's own activations: probes, logit lens, patching, steering | Output probabilities or sampling alone; another model's activations |
| S4 Measurement | The internal reading set against the model's output-probability margin (or resampling), on predicting whether a nudge (a sentence, a question, a shift of the threshold for acting) flips the step, or on the layer where the harmful option overtakes | Decodability of an option without a comparison to the output; pooled steering success with no per-step margin |

## Boundaries drawn with candidates already in view

- **The Commit-Abstain Circuit** compares an internal reading with the model's own margin (S3,
  S4) on question answering (S1, S2 do not match). Known before the claim.
- **Behavior Beyond Text** is single prompts with tools (owner call I in `route-not-taken`).
- **Represented but Not Used** is task value, not harm (S2).
- **Evaluating Control Protocols** resamples the agent's actions (the model's own alternatives) but
  reads no activations (S3 does not match).

## Claim owner's decisions

- 2026-12-07: harmless options are the model's own alternatives ("yes, go with the model's own
  alternatives"); "GO AHEAD".
