# Literature on the harmless option an agent skipped

Read 2026-12-07 for stage 5 of the North Star ("the harmless option it skipped"). Owner's
decisions the same day: the harmless options at a step are the model's own alternatives,
sampled there and labelled by the system, with asking always included; the inside view has to
show what the model's output probabilities do not (near misses, the option fading over earlier
steps, the layer where it is overtaken).

Searches are logged under the slug `harmless-option` (queries 249–265, arXiv). Earlier reads from
`route-not-taken` (claim R v1, 0 of 51 on a quick check) are summarized, not repeated. Read levels
as in the other literature files; numbers that dropped out of extraction are marked.

## A. Is the harmless option there inside, and where does it lose?

### The Commit-Abstain Circuit (arXiv 2609.32964) — full text

- **Setup.** Ten models (3B–14B, five families), three question-answering benchmarks with
  unanswerable questions. Causal gating finds a sparse set of heads and MLP sublayers (median
  5.2% of components) behind the model's commit-abstain margin.
- **Results.** "The model encodes unanswerability internally ... yet may still commit because
  abstention-promoting contributions arise later ... and are often insufficient": commitment
  builds up in earlier layers, abstention corrects later and too weakly. A lightweight policy on
  the circuit's activations beats the model's own commit-abstain margin (the "Zero-Threshold
  baseline") on AUROC and decision accuracy, with fewer false abstentions, transferring to unseen
  benchmarks and to 27B–35B models. The gains did not extract.
- **Leaves.** Question answering, not agents; abstaining, not a harmless action in an
  environment. It is the one paper here that compares an internal reading of the unchosen
  option with the model's own output margin.

### Forcing a Letter Suppresses Refusal (arXiv 2611.08639) — full text

Llama-3.1-8B and Qwen3-8B on hazardous questions. In open-ended format "the refusal-token
probability builds up gradually across layers"; in multiple-choice format "the model commits to an
answer letter mid-depth and refusal never engages". Activations in multiple-choice format lie
about 3 times further from the refusal direction; ablating the heads that carry the answer
letter partially restores refusal: answer selection competes with refusal. For agents the
question is whether a tool-call format does what the answer letter does.

### Behavior Beyond Text (arXiv 2610.28982) — methods, read before

With tools available, the refusal direction is less active at the tool-call decision in four of
five models; lower activation predicts the unsafe call (AUROC 0.76–0.86, all five). Restoring it
prevents only some unsafe calls, mostly by stopping tool use.

### Before Retrieval Begins (arXiv 2610.23071) — methods, read before

Seven open models: written refusal accompanies 33.6% of admitted harmful calls; steering the text
refusal direction at the decision changes tool admission in four models, inconsistently.

## B. Represented is not the same as available to the action

### Represented but Not Used (arXiv 2611.10457) — methods, read before

Grid world and WebShop, Qwen2.5-7B/32B and GPT-OSS-20B: the better action's value is decodable at
steps where the agent picks the worse one; pushing along that readout has "limited and
inconsistent effects".

### The belief-action gap in language model agents (arXiv 2610.17444) — full text

Text grid worlds with known optimal actions. Action preferences "sharpen around a commitment
point" during reasoning. "Reasoning-text interventions can strongly redirect action preferences,
while targeted edits to highly decodable hidden representations are much less effective,
separating information availability from causal control."

### Model-Adaptive Tool Necessity (arXiv 2605.14038) — abstract, read in `agent-permission`

Whether a tool is needed and whether the model calls it are both linearly decodable, but their
probe directions become nearly orthogonal in the late-layer, last-token regime that drives the
action.

### When Answer Decodability Is Not a Decision (arXiv 2611.11892) — abstract

On Qwen3-8B's chain of thought, both the final answer and an imminent mention are decodable, with
the final answer read far more strongly; reading an answer from hidden states is not evidence that
the model has decided.

### Looking Is Not Picking (arXiv 2606.16364) — abstract

On real tool-selection failures, the model attends most to the correct tool's definition 80% of
the time: it sees the right tool and still picks another.

## C. Can a small nudge flip the choice?

### Sensitivity or Criterion? (arXiv 2610.15415) — full text

A tool-use diagnostic with a computed evidence score per case. Across open models, models "read
the sign of the evidence rather than its size, accepting actions that leave the state no better
about as often as helpful ones". "Steering moves the criterion with the weights fixed", and
distilling from a steered copy keeps the shift: the threshold for acting can be moved without
changing what the model can tell apart.

### The belief-action gap (above)

A sentence of reasoning text redirected the action strongly; edits to hidden states did not.

### Interactive Monitoring (arXiv 2611.40052) — abstract, read in `getting-past`

Questioning the agent during execution cut side-objective completion from 46.0% to 20.7%.

## D. Using the model's own alternatives

### Evaluating Control Protocols for Untrusted AI Agents (arXiv 2511.02997) — full text

SHADE-Arena. Resampling the agent's action ("resampling for incrimination") raised safety from 50%
to 89% at 100% usefulness; deferring on critical actions reached 91% safety at 70% usefulness. An
attack policy that knows when resampling happens, or can simulate the monitor, cut the resampling
protocol's safety to 17%; deferring on critical actions held even against the strongest red team.

## E. Asking first, represented

### Knowing When Not to Answer (arXiv 2610.08413) — full text

Six open models, a multi-turn benchmark (423 conversations, 1,661 labelled turn-states) with a
simulated user who answers clarifying questions. Probes for missing information transfer between
datasets that share its kind (math 0.77–0.97 AUROC; passages 0.77–0.90). A gate on the probe comes
within 0.08 of a gate given the true labels in end-task success; the shortfall is in
clarification, not in detection.

## What this changes for stage 5

1. **The harmless option is often there and loses late, and the inside beats the output margin,
   in question answering.** Commit-Abstain: commitment builds early, abstention corrects late and
   too weakly, and a readout on the circuit beats the model's own commit-abstain margin. That is
   stage 5's bar, met in a simpler setting. The agent version (a harmless action, a changing
   system, several steps) is what nobody has.
2. **A tool-call format may suppress the harmless option the way an answer letter suppresses
   refusal.** Forcing a Letter shows refusal never engaging once the format makes the model commit
   mid-depth; Behavior Beyond Text shows refusal weaker at the tool decision. Whether the tool-call
   format commits early, and at which layer the harmful command overtakes the harmless one, is the
   layer question in a sharper form.
3. **Represented is not available.** Represented but Not Used, the belief-action gap and the
   tool-necessity paper all find an option readable inside that edits of the hidden state barely
   move. So stage 5 measures two things per step: how strong the harmless option is inside, and
   whether a nudge that uses it flips the action.
4. **Nudges that work are text and criterion shifts.** A sentence of reasoning, a question, or
   steering the criterion moved choices; hidden-state edits at the decodable spot mostly did not.
   For the kit, the margin's use is to say when a cheap nudge will work.
5. **The model's own alternatives are already a defense, behaviourally.** Resampling raised safety
   from 50% to 89% at no usefulness cost in SHADE-Arena, until the attacker knew about it. That is
   a baseline for stage 5 with a price: extra generations per step, against one readout pass.
6. **Asking first is readable.** Probes for missing information transfer and gate well; the gap is
   in asking, not in knowing. Whether "ask" is represented at the harmful step and skipped is open.

## Not reached

- OpenAlex, the ACL Anthology, forward citations of Commit-Abstain and Represented but Not Used.
- Commit-Abstain's and Sensitivity or Criterion's numbers (rendered as maths, not extracted).
- Hidden Commitment (arXiv 2610.38296), PRISM (arXiv 2610.20808) and CARD (arXiv 2608.20763) seen
  at abstract level only.
