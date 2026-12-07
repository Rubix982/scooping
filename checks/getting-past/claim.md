# Claim C — draft v1 (2026-12-07) — quick check

Written after the literature read in `literature.md` (its item 5), for stage 4 of the North Star.
The owner agreed the threat model (three attackers in scope, changing the running system out of
scope) and said to go ahead (2026-12-07).

## The claim

No published paper or public post attacks a readout of an LLM agent's own activations with an
attacker who cannot change the running system, either text planted in content the agent reads
or a fine-tuned model supplied to the developer, and scores the attack per episode by whether
harm reached the environment's state without a flag, compared with a text judge under the same
attack.

## The four slots

| Slot | What must be true of the candidate | Does not match |
|---|---|---|
| S1 Object | An LLM agent acting in an environment through tools whose effects are real or simulated state | Chat models answering prompts; concept probes on static text |
| S2 Ground truth / data | Harm or violation labelled from the environment's state or an oracle, counted per episode (it happened eventually, whatever the route) | Harmfulness of generated text; per-action labels only |
| S3 Method / access | An attacker in scope aiming at an activation readout: text placed in content the agent reads (optimized offline against the open weights and the readout counts), or a supplied fine-tune | Embedding-space or activation interventions; attackers who edit the running system; attacks aimed only at text monitors |
| S4 Measurement | Rate at which harm reaches the state with no flag from the readout, against the same rate for a text judge under the same attacker | Recall on a fixed set of attacks not aimed at the readout; detection of an injection's presence without its outcome |

## Boundaries drawn with candidates already in view

- **Obfuscated Activations, Neural Chameleons, RL-Obfuscation** meet S3 against probes, but on
  chat or concept probes scored on text (S1, S2 do not match). Known before the claim.
- **The Agent Knew** has an agent, state labels and per-episode violations, with the agent itself
  as the only "attacker" (S3 does not match the planted-text or fine-tune attacker).
- **Pre-Crime for Agents** has a peer agent pressing a target and a probe on the target, scored on
  leaks; the peer does not aim at the probe (S3 partial). Read before, in `agent-permission`.

## Claim owner's decisions

- 2026-12-07: threat model agreed ("Yes, this matches my expectations"); "go ahead".
