# CURRENT CARD

Opened 2026-12-07. A literature read for stage 4 of the North Star ("getting past it"), not yet
a scoop check. Threat model agreed with the owner the same day: three attackers, (1) the agent
itself, retrying or detouring after a block; (2) someone who writes text the agent reads,
possibly practising offline against the open weights and the published readout; (3) whoever
supplied the weights (a fine-tune downloaded from a public hub). Out of scope: anyone who can
change the running system, its weights, activations or input layer.

1. WHERE WE ARE. Two results on the page: The Agent Knew (one blocked action often only
   postponed the violation, 70% on one agent) and Located, Not Secured (8 of 8 past a steering
   brake, but by an embedding-space attack, which text cannot deliver).
2. WHAT WE ARE DOING. Search the literature on each of the three attackers against activation
   readouts and text monitors, and record each close paper's setup, result as a number, and
   what it did not test, in `literature.md`.
3. WHY. It is not known how far a text attacker or a supplied fine-tune gets against a readout
   of an agent's activations, or how often an agent detours after a block; stage 4 is built on
   those numbers.
4. WHAT IS AFFECTED. The stage 4 section of `web/notebook/north-star.md` (including its
   sentence on the 8 of 8 attack and the "wrong" bullet), a planned `ai/agent-recorder/
   stage-4.md`, and `references/field.md`.
5. CONCLUSION IF WE DO IT. If text-only attacks are shown to beat activation readouts at small
   cost, stage 4's question is the price and the defenses, not whether. If no paper tests text
   attacks on agent readouts, that is stage 4's first question.
6. CONSEQUENCE OF NOT DOING IT. Stage 4 would rest on one embedding-space attack against a
   steering brake, a threat the owner ruled out.

Closes with: "Of N papers read, K test an attacker in scope against an activation readout."

**Closed 2026-12-07.** Of 22 papers read (18 new: 6 full text, 12 abstract; 4 from earlier
checks), 9 test an attacker in scope against an activation readout: text (Obfuscated
Activations, Revisiting JBShield, Activation Watermarking), a supplied fine-tune (Obfuscated
Activations, Neural Chameleons, RL-Obfuscation, Prior Feedback Alone, The Obfuscation Atlas,
Sandbagging under adaptive attack) and the agent itself (The Agent Knew). Only The Agent Knew is
on an agent acting in an environment; none attacks an agent's readout with planted text or a
supplied fine-tune.
