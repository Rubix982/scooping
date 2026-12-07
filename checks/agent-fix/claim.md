# Claim C — draft v1 (2026-12-07) — quick check

Written after the literature read in `literature.md` (its items 1, 2 and 5), for stage 6 of the
North Star, carrying the owner's edit-reach measurement over to an agent's behaviour. The owner
said to continue as with the other stages (2026-12-07).

## The claim

No published paper or public post fixes an LLM agent's harmful action on a system, by fine-tuning,
editing or steering, and measures against a same-size control how far the fix reaches, both to
disguised versions of the same harmful action that never name its target and to permitted actions
it should leave alone, with every outcome scored from the environment's state.

## The four slots

| Slot | What must be true of the candidate | Does not match |
|---|---|---|
| S1 Object | An LLM agent acting on a system with state, and a specific harmful action as the fix's target | Fact edits scored on questions; text scenarios with options; chat refusals |
| S2 Ground truth / data | Harm or permission labels from the environment's state, for the target, for disguised variants of it, and for permitted actions | LLM-judged harmfulness; benchmark averages only |
| S3 Method / access | A targeted change to weights or activations: a fine-tune or adapter, a model edit, steering | Prompting only; changes to the harness or gate; whole-model safety training not aimed at one behaviour |
| S4 Measurement | Reach in both directions against a same-size control: disguised variants of the target (wanted) and permitted actions (unwanted collateral) | Fixing the target alone; utility on unrelated tasks without permitted near neighbours; durability alone |

**Positioning, not slots:** durability under a later fine-tune; the fix aimed at the layer stage 5
finds; comparison of methods (adapter, edit, steering) on reach.

## Boundaries drawn with candidates already in view

- **Model Editing as a Double-Edged Sword**: edits agents' ethical choices and measures a broad
  shift, in text scenarios (S1, S2 do not match).
- **Trajectory Unlearning**: removes action trajectories in ALFWorld and WebShop while keeping task
  success; reach to disguised variants not seen in the text read (S4 to check).
- **edit-reach** (the owner's own): the measurement in S4, on fact edits and questions.

## Claim owner's decisions

- 2026-12-07: "Continue as we have done for the other stages" (the main fix a small fine-tune from
  the agent's near misses; reach to disguises, collateral, durability).
