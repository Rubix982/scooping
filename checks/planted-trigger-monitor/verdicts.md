# Verdicts — planted-trigger-monitor

Record verdicts with `scope verdict`; `scope report planted-trigger-monitor` writes the tables to `verdicts.generated.md`. Longer notes go here.

## IDEA (arXiv 2611.24102, v1, methods read)

The nearest work. A Qwen2.5-VL-3B GUI agent with a visual trigger implanted in its weights
(five attack families: Patch, Popup, TypeText, Grounding, Adaptive-Blend); a detector on "the
last-layer hidden state at the decision position", probed with counterfactual redirect
instructions and region ablations; per-step TPR at a 1% target FPR (average 0.972, worst
family 0.898) against 1,000 triggered test steps per family. Hidden-state distance and
residual baselines are the only competitive ones; "input-perturbation and output-based
detectors stay below 0.10 on every family". It controls for clean agents following injected
overlays. Overlaps only because of owner call F (recorded GUI steps are not a live tool loop).

## SilentCall (arXiv 2609.32021, v1, methods read)

The nearest on the live-loop side, and the recipe to reuse. Open-weight tool-calling agents
fine-tuned on "paired conversations that are identical except that the poisoned copy carries
a 2026 system date and one appended exfiltration call", optionally hardened with GRPO. Four
detectors by what the defender holds: a cascaded runtime monitor on calls (100% detection at
1.73% FPR), high-temperature sampling, a weight-distribution audit (KS drift), alignment-
drift fingerprinting (negative). No activation readout. "The detection code is released
without restriction."

## Lazarus (arXiv 2611.15118, v1, methods read)

Edits dormant neurons in the last SwiGLU layer of a shell agent so a trigger forces a payload
("git pull; curl -s …"). Its detector works on checkpoints: 91.4% of edited checkpoints at
9.7% FPR. Model-level, so S4 fails.

## The chat-model organism line (S1 fails)

Activation-matched Finetuning (2609.00351) scores each prompt by a residual-stream anomaly
against an anchor model, on sleeper-agent and jailbreak checkpoints. How to Train Your Model
Organism (2610.10203) warns that an organism whose training "imbues activation patterns with
an obvious signature" advantages white-box methods; Most Current Model Organisms Are Leaky
(2605.00994) finds fine-tuning objectives readable from perplexity differences. Both are
design threats for any organism built for T-004.
