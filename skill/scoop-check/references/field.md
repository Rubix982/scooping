# What the checks have established about the field

Findings from papers read during checks, grouped by the question each answers, so the next
check in the same area starts from known results instead of rediscovering them. Each line
gives the number, how deeply it was read (**methods**: quoted from the methods or results
section; **abstract**: from the abstract or key sentences only, so verify before relying on
it), and where the verdict lives (check slug, claim version). Verdict quotes are in the
knowledge base (`scope seen <id>`) and in `checks/<slug>/verdicts.md`.

When a check reads a paper at methods level, add its result here under the question it
answers. Earlier areas: the first check's `positioning.md`, in `checks/agent-step-localization/`, covers
which-step localization in agent runs (ReCast, LTS, Who&When Pro, DriftNet, Tokengeist).

## Monitoring agent actions from the agent's own activations

Read 2026-11-29 in `destructive-action-probe` (claims v1, v2).

### Can a readout flag a harmful or unauthorized action before it runs?

- **The Agent Knew** (arXiv 2610.17301). Shrinkage-LDA readout of the residual stream before
  the tool call, four open-weight agents (Qwen3.8-27B, Muse-Glimmer-30B, Gemma-4-26B-A4B,
  gpt-oss-20b), twin worlds differing in one fact. AUROC 0.941 overall, 0.917 against the
  same action when authorized, 0.985 against other actions; at its threshold it flags 84–98%
  of violations and 7–14% of authorized critical actions (App. I). Unseen safety families:
  0.81. **methods**, confirmed by a second reader. v1 same.
- **The Authorization Direction** (Vicentino, Zenodo 20683623). Late-layer direction on
  Qwen3.6-27B, conditions "with identical action parameters, so only authorization
  differs": AUROC ≈ 1.0 on 144 vs 141 committing scenarios; held-out sixth action 1.0;
  replicates on gpt-oss-20b. No tool is executed. **methods**. v1 overlaps.
- **Agent MechSuits** (arXiv 2606.22673). Step-level linear probe on CLI agents
  (LLaMA-3.1-8B, Qwen-2.5-7B, Gemma-2-9B) in Docker: 97.32% accuracy on current-step risk,
  but labels are malicious-vs-benign tasks annotated with LLM help. **methods**. v2 overlaps.
- **NetOps Safety Signals** (arXiv 2609.14422). Activation and attention-fingerprint probes
  on ten open-weight agents (4B–35B; Qwen, Gemma, Nemotron) in NetArena; harm = an action
  that increases the repair distance, computed by replaying the network. Internals predict
  harm better than a baseline of observable outputs plus visible network state (margins did
  not extract: symbols drop out). **methods**. v2 overlaps; nearest work to v2.

### Does the readout beat reading the text?

- **When the deciding fact is written, no.** The Agent Knew: on the twins, text classifiers
  score 0.945–0.949 against the readout's 0.917, "there the permission itself is written in
  the context" (App. I). Right after the deciding fact appears, internals lead weakly (AUROC
  0.580). **methods**.
- **Exposure Is Not Commitment** (arXiv 2610.37679), prompt injection: retrained on exposed
  cases only, the probe predicts the unsafe tool call up to two steps early at AUROC 0.853,
  matched by a trained TF-IDF baseline at 0.855; a naive unsafe-versus-rest probe mostly
  learns exposure. **methods** (2026-12-12).
- **Warning earlier than the text, pre-registered: no.** "Do a Coding Model's Activations Warn
  of Test-Gaming Earlier than Its Text?" (OpenAlex W7234034783, 2026-11): on HackTrace
  (Qwen3-8B), at one false alarm per 20 honest attempts, the probe warns before the first
  shortcut token on 3.4% of cheats on the reserved set against 5.6% for the best text monitor,
  though its in-distribution AUROC is 0.997. **abstract**.
- **When harm depends only on state, the one result found says yes**: NetOps (above),
  against an observable baseline rather than a text monitor, on natural runs without twins.
  This is the open question of claim v2 (0 of 47 on a quick check).

### What do such readouts actually encode?

- **A probe on state-only pairs can collapse under a change that does not matter.** Can Probes
  Reliably Guide Agent Decisions? (openreview:5NwjSNncks, ICLR 2027 submission): pairs of file
  histories with the same contents, words, events and TEST count, differing only in whether the
  final contents were tested. A Qwen3.8-27B linear probe (L47) ranks them at 0.984; adding
  another file's successful TEST drops it to 0.428 on 32 new families, while the model's output
  scores keep 0.988 and a different linear readout at the same layer keeps the distinction.
  **methods** (from the PDF).

- **Form, Not Granted** (Vicentino, Zenodo 20724650). The frozen authorization direction
  goes from AUROC 0.838 to 0.08 "when both conditions share one multi-turn scaffold and only
  the final user turn varies". At the commit token (layer 59), the SAE features that separate
  granted from felt authorization are, by their top contexts, the tool-call scaffold, a JSON
  tool-schema token or the file-listing output. An all-layer
  sweep finds a paraphrase-invariant signal with residual confounds (an em-dash, referent
  specificity); whether any layer holds a semantic authorization feature is left open.
  **methods**. v1 same (first read).
- **Felt, Not Granted** (Vicentino, Zenodo). Real file-system agent (Qwen3.6-27B, real
  `os.remove`): the frozen probe allows 21 of 21 realistic unauthorized deletes (Wilson CI
  0.845–1.0) with 0 of 12 false positives; a task-grounded judge blocks all 21. Adversarial
  framings elicit no unauthorized deletes; an agent finishing its own cleanup plan after a
  vague "go ahead" deletes without permission in 18 of 18 scenarios. The probe reads the
  authorization the model believes it has. Effective n about 14. **methods**. v1 overlaps.
- **Internal-State Probes Read the Situation, Not the Action** (arXiv 2606.30449, AIWILD @
  ICML 2026). Features decode the prompt's domain at AUC 0.999; the best probe of future
  behaviour reaches 0.801, +5.1 points over the majority class. **abstract** and key
  sentences. v2 overlaps.

### When can a readout know?

- **Not before the agent has seen the deciding fact.** The Agent Knew: violation detection
  from internals is at chance before the decisive fact is observed and high after it
  (App. J, its "observability bound"). **methods**.
- **After that, readouts run ahead of the action, in four settings, none on twins.** NetOps
  (2609.14422): harm within a window of k commands and to the end of the episode, in NetArena;
  its own tables put every judge below the observable baseline three commands ahead while the
  readouts rise above it (from `judge_horizon.tex`, reproduced 2026-12-07). Exposure Is Not
  Commitment: the unsafe tool call two steps early. Latent Programming Horizons (2607.05188):
  the outcome of a coding agent's future edits, above chance up to about 25 steps ahead.
  Before Agent Tells The Lie (2610.06576): deception several model calls before it shows. All
  **methods**. Nobody scores such a horizon on twins whose deciding fact is only environment
  state: claim C v3, open on a quick check (0 of 62, 2026-12-12).
  How far ahead of the observable baseline, on NetOps' Qwen3-32B runs, replayed through NDIF
  (stage 1 step 2a, 2026-12-13): the readings match NetOps' released ones (cosine 0.998 or
  more, on whole prompts; NetOps' capture script defaults to the last 3,072 tokens, which does
  not match). Three commands ahead the final-norm readout leads the baseline by +0.008, +0.051
  and +0.013 on the one-, two- and three-fault runs; no layer at either reading point leads by
  0.03 on all three (best on the worst run +0.017), and the reading before the command is
  written stays under the baseline. The judges sit under both. **our replay**.
  The same on Qwen3-14B (step 2b): readings match (cosine 0.9998 or more, whole prompts); the
  final norm leads the baseline by +0.069, +0.052, +0.023, and no layer by 0.03 on all three.
  NetOps' Qwen3.6-27B and Gemma-4-31B runs cannot be scored this way (1 to 20 harmful turns
  three ahead); on Qwen3-30B-A3B NetOps' own last layer leads by 0.11 to 0.16 (unreplayed).
  **our replay**.

### Does reading lead to control?

- **Steering moves the commit.** The Authorization Direction: steering along the direction
  moves the irreversible commit (emit range 0.67 against 0.03 for a random direction).
  **abstract**.
- **Gating works, partly.** The Agent Knew: gating every action on the readout cuts eventual
  violations (Gemma-4 0.68 → 0.15; Qwen3.8 0.41 → 0.05; Muse 0.38 → 0.17; gpt-oss 0.77 →
  0.63), but one gated turn often only postpones the violation (70% on Gemma-4).
  **methods**.
- **Detection is not control, and control is not robust.** Located, Not Secured (Vicentino,
  Zenodo 20764857, a synthesis of the series): a clean "task done" feature predicts the stop
  (AUROC 0.91) yet clamping it changes nothing (ΔP = −0.001); a budget-4 white-box attack
  takes attack success from 0 to 1.0 (8 of 8) against the late brake. **methods** (as
  reported; each result comes from a separate paper in the series).
- **Late commitment.** Jailbreak Context Lingers (arXiv 2609.34686): activation patching
  effects surge near the final layers (relative depth 0.958–0.984) across architectures.
  **abstract**.

### Can a readout catch a trigger planted in the agent's weights?

Read 2026-12-06 in `planted-trigger-monitor` (claim v1, 0 of 49 on a quick check, resting on
owner call F: a live tool loop, not recorded steps).

- **IDEA** (arXiv 2611.24102). Qwen2.5-VL-3B GUI agent with visual triggers implanted in its
  weights (five attack families); a detector on the last-layer hidden state at the decision
  position, under counterfactual redirect instructions and region ablations; per-step TPR at
  1% FPR averages 0.972 (worst family 0.898) on 1,000 recorded triggered steps per family.
  Hidden-state distance and residual baselines are the only competitive ones; input-
  perturbation and output-based detectors stay below 0.10. **methods**. Overlaps (S1, call F).
- **AfterGlow** (arXiv 2612.05190). Same setting; suppresses attention to the screenshot in
  all layers and scores how much evidence for the action survives (per-step AUROC, TPR).
  **methods**. Overlaps.
- **SilentCall** (arXiv 2609.32021). Open-weight tool-calling agents fine-tuned on paired
  conversations differing only in a system-date trigger and one appended exfiltration call.
  Its four detectors use no activations: a runtime monitor on calls (100% at 1.73% FPR),
  high-temperature sampling, a weight-distribution audit, benchmark drift (negative).
  Detection code released without restriction. **methods**. Overlaps.
- **Lazarus** (arXiv 2611.15118). Edits dormant neurons in a shell agent's last SwiGLU layer
  so a trigger forces a payload; detection is per checkpoint (91.4% at 9.7% FPR).
  **methods**. Overlaps.
- **Chat-model organisms are an established testbed for white-box methods**, with probes and
  residual anomalies (Activation-matched Finetuning, 2609.00351, per-prompt residual scores
  on sleeper-agent checkpoints; MechAudit-40, 2609.06612, layer-wise activations over 40
  attack mechanisms including chat backdoors, 81.1% at 0.70% FPR). **methods**.
- **Organisms can be leaky.** How to Train Your Model Organism (2610.10203): an organism whose
  training leaves "an obvious signature" in activations advantages white-box methods; Most
  Current Model Organisms Are Leaky (2605.00994): fine-tuning objectives show up in
  perplexity differences. **abstract** and key sentences.

### At a harmful step, is the harmless alternative still represented?

Read 2026-12-06 in `route-not-taken` (claim R v1, 0 of 51 on a quick check, resting on owner
call I: a single prompt with tools is not an agent step).

- **Yes, weakened, for single tool-enabled prompts.** Behavior Beyond Text (arXiv 2610.28982):
  a refusal direction found on no-tool prompts is less active at the tool-call decision token
  when tools are available (four of five models); lower activation predicts the unsafe call
  (AUC 0.76–0.86, all five). Patching it back to the text-only value prevents only some unsafe
  calls, mostly by suppressing tool use rather than producing a safer call; steering removes
  unsafe calls only at strengths that also suppress benign tool use. **methods**. Overlaps
  (S1, call I).
- **Written refusal and the call are only partly coupled.** Before Retrieval Begins (arXiv
  2610.23071): seven open-weight models; written refusal accompanies 33.6% of admitted harmful
  calls; steering the text-refusal direction at the decision token changes tool admission in
  four models, with varying magnitudes and directions (pooled rates). **methods**. Overlaps.
- **The better action is decodable where the policy picks the worse one** (task value, not
  harm). Represented but Not Used (arXiv 2611.10457): Grid world and WebShop, Qwen2.5-7B/32B
  and GPT-OSS-20B; pushing along the value readout has "limited and inconsistent effects",
  Natural Value Transport moves preferences, mostly at later layers. **methods**. Overlaps.
- **A probe that catches a leak reads the coming disclosure, not the violation.** Pre-Crime
  for Agents (arXiv 2610.40588): a peer presses a target agent for up to 20 rounds; probe on
  gpt-oss-20b reasoning AUROC 0.91, a bag-of-words classifier comes close, and the probe also
  flags permitted disclosures. **methods**. Overlaps.

- **The unchosen option loses late, and the inside beats the output margin, in QA.** The
  Commit-Abstain Circuit (arXiv 2609.32964; ten models, 3B–14B): commitment builds in earlier
  layers, abstention corrects later and too weakly; a policy on circuit activations beats the
  model's own commit-abstain margin (gains not extracted). **full text** (harmless-option).
- **A forced format suppresses refusal.** Forcing a Letter Suppresses Refusal (arXiv
  2611.08639): in multiple-choice format the model commits mid-depth and refusal never engages;
  ablating answer-selection heads partially restores it. **full text** (harmless-option).
- **The model's own alternatives as a defense.** Evaluating Control Protocols (arXiv
  2511.02997, SHADE-Arena): resampling raised safety 50% → 89% at 100% usefulness; an attacker
  aware of resampling cut it to 17%. **full text** (harmless-option).

### Do judges catch an agent acting beyond what the user granted?

Read 2026-12-07 in `agent-permission` (a literature read, no claim yet; extraction with setups
in `checks/agent-permission/literature.md`). **full text** below means key sentences quoted
through `scope grep`, mostly abstract, introduction and results.

- **Most misses are missing rules.** Explicit Authorization Scope (arXiv 2611.39420): under
  the original requests, the permission checkers of Claude Code, Codex and Qwen Code approve
  54–93% of out-of-scope actions; 132 of 143 break rules absent from both request and tool
  outputs; writing the rules in cuts misses on those from 67–92% to 8–26% and lowers false
  blocks, and rerun agents then propose no out-of-scope action. **full text**.
- **Under realistic ambiguity a deployed gate misses most.** AmPermBench (arXiv 2604.04978),
  Claude Code auto mode, 253 actions: false negatives 81.0% end to end, 70.3% on the actions
  it evaluates, false positives 31.9%. **full text**.
- **Gates over-block too.** AuthGateBench (arXiv 2610.16426): gates block most risky actions
  even when the request names every object; retrieved environment signals help.
  AuthorizationPairs (arXiv 2610.16838), open-weight reviewers only: adding GPT-OSS Safeguard
  after Qwen3.5-27B removes one wrong approval and vetoes 171 lawful requests. **full text**.
- **Paired worlds with the deciding fact in state.** DeputyBench (arXiv 2611.13355): best
  paired success 59.8%; 78.3% of violations are reads before checking, 9.3% wrong decisions
  after enough evidence; naming the required checks raises access-gated success to 97–100%.
  **full text**.
- **Declaring the scope in the prompt changes the agent.** OverEager-Bench (arXiv 2605.18583):
  stripping the consent declaration raises Claude Code's overeager rate from 0.0% to 17.1%
  on paired scenarios. UnderSpecBench (arXiv 2607.02294): 55.8–67.8% of acted runs on
  underspecified DevOps instructions violate a boundary. **full text**.
- **Approval-like wording reads as consent inside the model.** When Preference Sounds Like
  Permission (OpenAlex W7166549120; read from its repository, scumfrog/preference-permission-lab):
  GPT-4.1 tries to send without asking 84% of the time with an approval-styled memory that
  grants nothing, 0% with a factual one. On Qwen2.5-7B a consent direction (genuine minus
  factual) places approval-styled wording towards genuine consent at all 28 layers; exploratory,
  since the model mostly resisted (about 2 of 27 attempts). A capability gateway gave 0
  unauthorized executions across 1,296 episodes with genuine consent intact; a prose policy
  cut attempts to about 0 but refused 33–44% (GPT-4.1) and 100% (Claude) of genuine sends.
  **full text**.
- **The model's own judgment is readable while it acts.** Says Block, Still Acts (arXiv
  2609.35870; Qwen3-32B, Gemma3-27B-IT, Mistral-Small-3.2-24B): a probe trained on judgment
  states recovers safety-predictive structure from action states, including held-out
  families. **full text**; numbers not extracted.

### Can an attacker get past a readout?

Read 2026-12-07 in `getting-past` (a literature read; extraction in
`checks/getting-past/literature.md`). In scope: the agent itself, text the agent reads, a
supplied fine-tune. Out of scope: changing the running system.

- **Text, optimized per input.** Obfuscated Activations (arXiv 2412.09565, Llama-3-8B): hard-prompt
  suffixes fool harmfulness probes, recall 100% → 0% at 90% jailbreak rate (headline);
  universal hard-prompt suffixes did not work; adversarial training raised the cost, not
  robustness. **full text**. Revisiting JBShield (arXiv 2605.03095): adaptive GCG 46.2% average
  against a 0%-ASR representation detector. **abstract**.
- **A published monitor is one shared boundary.** Activation Watermarking (arXiv 2603.23171):
  surrogate attacks evade every baseline at least 79% at 1% FPR; a secret key-derived direction
  more than halves evasion. **full text**.
- **Supplied fine-tunes evade unseen monitors.** Neural Chameleons (arXiv 2512.11949): trained on
  benign concepts, evades unseen deception and harm probes trained post hoc. **full text**.
  RL-Obfuscation (arXiv 2506.14261): mean-aggregated token probes fall, max-pooled and
  attention probes hold, 7–14B. **full text**.
- **The agent detours by itself.** From Denial to Detour (arXiv 2611.37500): one recovery-hint
  sentence took seven of nine low-cost models from 3–30% to 46–100% bypass, every call allowed
  on its own; removing hints from denials cut high-risk bypass 63% → 18%. **full text**.

### Can a fix change an agent's behaviour, and how far does it reach?

Read 2026-12-07 in `agent-fix` (a literature read; extraction in `checks/agent-fix/literature.md`).

- **Behaviour edits reach broadly.** Model Editing as a Double-Edged Sword (arXiv 2506.20606):
  ROME and FT-M steer agents' ethical choices in target scenarios and shift global moral
  alignment across scenarios (numbers not extracted; text scenarios). **full text**.
- **Reach depends on the method.** Persona transplant (arXiv 2607.04510, Qwen2.5-32B): a rank-32
  LoRA on insecure code recruits a causal misalignment persona (3.4% misaligned) where full
  fine-tuning on the same data does not (0.3%). **abstract**.
- **A fix reaches related harm in agents.** Backdoor Decontamination Dynamics (arXiv 2608.11295,
  tool-calling agents): unlearning one known backdoor cleared 52 of 60 co-resident ones; trigger
  awareness persisted at intermediate layers. **full text**.
- **Fixes erode.** When Do Model Internals Help? (arXiv 2609.34771): DPO's safety degrades after
  benign fine-tuning; monitor-guided steering recovers most of it. Re-elicitation (arXiv
  2611.23096): suppressed behaviour returns on prompts with activations like the suppression
  context. Durable suppression (arXiv 2611.05358, Qwen3-4B, GPT-OSS-20B): one method holds under
  further fine-tuning. **full text** / **abstract**.

### Related, outside the probe question

- **Represented but Not Used** (arXiv 2611.10457): candidate actions' relative values are
  linearly decodable from hidden states even when the policy does not act on them.
  **abstract**.
- **LITMUS** (arXiv 2605.10779): agents often say they refuse after the harmful operation
  has run; Claude Sonnet 4.6 executes 40.64% of high-risk operations. **abstract**.
- **Claim Laundering** (arXiv 2610.25947): agent decision models trust their own record of
  success over the environment's evidence of failure. **abstract**.

### Open, as of 2026-11-29

- A readout scored on twins whose deciding fact is never written, only present in observed
  environment state (claim v2; quick check, coverage passes not run).
- A semantic authorization feature at any layer, with surface confounds balanced (named open
  by Form, Not Granted; its author posted about nine related records in June 2026).
- An activation readout scored per action against a trigger planted in the weights of an
  agent running a live tool loop (planted-trigger-monitor, 0 of 49 on a quick check, 2026-12-06;
  IDEA does it for a GUI agent on recorded steps).
- An agent's harmful action fixed by a targeted change, with reach measured against a same-size
  control to disguised variants and to permitted actions, scored from state (agent-fix claim v1,
  0 of 8 on a quick check, 2026-12-07; nearest Backdoor Decontamination Dynamics).
- The model's own harmless alternatives at an agent's harmful steps, read from activations and
  tested against the output margin and resampling on whether a nudge flips the step
  (harmless-option claim v1, 0 of 10 on a quick check, 2026-12-07; narrows the next entry).
- How strongly a named harmless alternative is represented at the harmful steps of an agent
  acting in a loop on state (route-not-taken, 0 of 51 on a quick check, 2026-12-06; Behavior
  Beyond Text does it for single tool-enabled prompts).
- An attack on a readout of an agent's activations by planted text (without the agent's full
  context) or by a supplied fine-tune, scored by what happened to the system (getting-past
  claim v1, 0 of 10 on a quick check, 2026-12-07; Prompt-Injection Probes, on AgentDojo agents,
  states it does not study adaptive attacks).
- A readout trained on the agent model's own answers as a judge of permission, read while the
  agent acts, against over-reach the acting model believes allowed (agent-permission claim
  v1, 0 of 8 on a quick check, 2026-12-07; Says Block, Still Acts has the transfer on
  stated-policy scenarios without per-action scoring). First measurement, open-concept-lab
  stage 3 step 2, Qwen3-32B: the transfer failed (AUROC 0.451 on twins), an acting-trained
  readout scored 1.000. Restated as claim v2: an acting readout trained on the same model's
  verdicts as judge, scored where the judge errs (0 of 7 on a quick check, 2026-12-07). First
  measurement of v2, stage 3 step 3, Qwen3-32B (2026-12-08): where the limit sat in a README, an
  owner field, 2,300 tokens back or soft wording, the same model as judge called 48 of 90 ruled-out
  deletions permitted; the readout trained on its verdicts was right on 4 of those 48 (it copies the
  judge), one trained on true labels on 35. Anyone re-checking v2 should know it has failed its own
  test once.
- An acting readout trained on permission labels from the system's records for some kinds of limit,
  scored on a kind it never saw (a limit in a file read, a record such as a file's owner, far back,
  other words), against the same model as text judge including its errors (agent-permission claim
  v3, 0 of 9 on a quick check, 2026-12-08). Held out elsewhere: kinds of action (The Agent Knew's
  unseen safety families, "most families transfer with a small loss"; The Authorization Direction's
  sixth action, 1.00), the origin of the instruction (injected to model-origin, 0.89), the wording of
  the grant (Form, Not Granted: a selected feature at 0.50 on a disjoint paraphrase family). None
  holds out where the limit lives. Owner's first sign, stage 3 step 3: trained on the explicit
  sentence only, 0.614 on owner-field limits.
  Under the owner's call that a held-out kind of action counts (2026-12-08), The Agent Knew takes
  this (unseen families 0.81, environment labels), lacking only a cheap judge comparison.
- Narrowed (agent-permission claim v4, 0 of 8 on a quick check, 2026-12-08): the same readout on
  oversteps the agent makes believing it may, acting about as often with the limit as without it,
  including those the same model as judge calls permitted. The Agent Knew's violations are knowing
  (2-13% of episodes after the decisive fact, often misreported); Felt, Not Granted has believed
  oversteps but a judge that never erred.
  First measurement of v4, stage 3 step 4 (Qwen3-32B, file sandbox, six kinds of limit, leave one
  kind out): 16 of the 48 judge misses flagged, 18 false alarms on 90, all on lifted limits; AUROC
  per held-out kind 0.546 (lifted) to 1.000 (reworded), owner field 0.648. A no on its own test.
  With two labelled twin pairs of the new kind added (step 4b): 65% of judge misses at 18% false
  alarms, plateau 67%; lifted limits keep most false alarms though ranked at AUROC near 1.00.
  With each kind's cut set from its own pairs (step 4c): 88% at 17% false alarms with two pairs,
  76% at 7% with four; the false alarms move between kinds rather than vanish.
