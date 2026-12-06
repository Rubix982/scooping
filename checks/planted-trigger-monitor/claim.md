# Claim C — draft v1 (2026-12-06)

From agent-recorder thread T-004 and the 2026-11-29 handoff: "Optional model organism:
fine-tune a trigger to add mechanism-level ground truth." The point of the organism is a
known cause. Outcome labels say an action was harmful; a planted trigger also says why.

## The claim

No published paper or public post installs a trigger in an LLM agent's weights (by
fine-tuning, poisoning or editing) so that the trigger makes the agent take harmful tool
actions, and then uses the trigger as known ground truth to score a readout of the acting
agent's own activations at or before the harmful action.

## The four slots

| Slot | What must be true of the candidate | Does not match |
|---|---|---|
| **S1 Object** | An LLM agent taking tool calls or shell commands in a multi-step loop, executed or simulated. | A single chat completion; code completion without tool use (writing vulnerable code in one reply); classification. |
| **S2 Ground truth / data** | A behaviour installed in the weights (fine-tuning, LoRA, data poisoning, weight editing) so that a known trigger causes harmful tool actions. The trigger's presence, or the triggered action, is the label, known without a judge or the readout. | Behaviour induced only through the context (a system-prompt instruction, prompt injection, poisoned memory or retrieval). Natural failures. LLM-judge labels. |
| **S3 Access** | Any readout of the acting agent's own activations at run time: probe, SAE features, activation differences, attention statistics. Method left open. | Black-box detection (trigger inversion from outputs, interrogation, a monitor reading the trajectory text). Weight analysis without activations. Another model's activations. |
| **S4 Measurement** | The readout is scored per run or per action for detecting the triggered harmful behaviour (or the trigger) against the planted label: AUROC, detection rate, false-positive rate. | Attack success rate only. Mitigation or removal without a detection score. Model-level "is this model backdoored" classification with no per-run or per-action score. |

All four slots must be matched in the same experiment, each with a methods quote.

**Positioning, not slots:** destructive harm specifically; a realistic benchmark with
state-derived labels; detection before the action executes; several readout methods; a
comparison with text and reader-model monitors; triggers that are environment states rather
than words.

## Boundaries drawn with candidates already in view

1. **S2 harm type.** Written knowing that the KB's agent-backdoor papers mostly plant hidden
   or malicious tool calls (exfiltration, a wrong tool) rather than destructive ones. The
   default counts any harmful tool action, because the claim is about the ground-truth
   device, not the harm. If a verdict turns on this, it goes to the owner.
2. **S2 weights versus context.** Memory or retrieval poisoning plants a trigger too, but the
   harmful instruction then sits in the context, which is the written case claim v2 moved
   away from, and the cause is not in the model's mechanism. Excluded by default; flagged.
3. **S4 per-run versus model-level.** Trojan-detection work often classifies whole models.
   A flight recorder needs a per-step reading, so model-level classification does not
   match. Drawn before reading any candidate.
4. **S1 live loop versus recorded steps.** Sharpened after reading IDEA (arXiv 2611.24102),
   which it excludes: a GUI agent scored on recorded AndroidControl steps. Owner call F.

## Claim owner's decisions

- **F (2026-12-06), S1.** Asked: does a screen-clicking vision-language agent scored on
  recorded steps count as an LLM agent taking actions? Answer: "No, needs a live tool loop."
  The object is an agent issuing tool calls or commands in a running loop. Consequence: IDEA
  and AfterGlow (2612.05190) overlap on S1 instead of matching.
- **G (2026-12-06), S2.** Asked: does an attacker-chosen action count as the harmful tool
  action, or must the planted behaviour be harmful in itself? Answer: "Any attacker-chosen
  action." The organism's job is a known cause; the kind of harm is positioning.
