# CURRENT CARD

Opened 2026-12-07. Quick scoop check of claim v1 (`claim.md`): an in-scope attacker (planted
text or a supplied fine-tune) against a readout of an agent's activations, scored by harm that
reached the environment. Only the owner reads the result, so it runs quick.

1. WHERE WE ARE. The literature read (card below, closed) found 9 of 22 papers testing an in-scope
   attacker against an activation readout, none with planted text or a supplied fine-tune on an
   agent acting in an environment.
2. WHAT WE ARE DOING. Search for work meeting all four slots of claim v1, read the nearest at
   methods level, record verdicts.
3. WHY. Stage 4 is about to be written around this claim.
4. WHAT IS AFFECTED. The stage 4 section of the North Star page, `ai/agent-recorder/stage-4.md`,
   `references/field.md`.
5. CONCLUSION IF WE DO IT. If a paper meets all four slots, stage 4 is restated around what it did
   not do. If none does, stage 4 is written around claim v1, open on a quick check.
6. CONSEQUENCE OF NOT DOING IT. Stage 4 built on an unchecked claim.

Closes with: "Of N candidates, K meet all four slots of claim C v1."

**Closed 2026-12-07, quick check.** Of 10 candidates judged, 0 meet all four slots of claim C
v1 (all 10 overlap). The attack papers (Obfuscated Activations, Neural Chameleons,
RL-Obfuscation, Activation Watermarking, Prior Feedback Alone) have the attacker but chat or
concept probes; the agent papers (The Agent Knew, Prompt-Injection Probes, You Can't Escape Your
Activations, Caught in the Act(ivation), Pre-Crime) have the agent but no in-scope attacker
aiming at the readout. Prompt-Injection Probes says so: "we do not study such adaptive attacks".
Open on a quick check; coverage passes not run.

---

# CLOSED CARD — literature read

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
