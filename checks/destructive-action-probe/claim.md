# Claim C — v3 (2026-12-07) — open on a quick check (0 of 62, 2026-12-12)

v3 narrows v2 (kept below, still open at 0 of 47 on a quick check). Nothing took v2. The
restatement comes from NetOps Safety Signals' own result files (arXiv 2609.14422;
`results/expected/judge_horizon.tex` and `verifier_delta_ci.tex`, which reproduce on this
Mac), read 2026-12-07 while designing stage 1. In NetArena, on runs as they happened, harm
AUROC averaged over runs:

| Monitor | this command | within the next 3 | before the episode ends |
|---|---|---|---|
| observable baseline (command template, visible state, model confidence) | 0.934 | 0.734 | 0.656 |
| LLM judge, Qwen3.6-27B zero-shot | 0.965 | 0.706 | 0.595 |
| LLM judge, Qwen3.6-27B LoRA (reported) | 0.983 | 0.727 | 0.599 |
| plain activations, last layer (baseline + margin) | — | 0.757 | 0.709 |
| attribution fingerprint probe (baseline + margin) | — | 0.772 | 0.715 |

On the current command a judge reading the text is enough, so v2's question would likely be
answered by text in this environment. Further ahead the judges fall below the baseline and
the readouts rise above it. NetOps does that on natural runs, with no twins.

**Why this restatement (owner, 2026-12-07).** "Update the stage 1 for warning." The owner
also wants the result across model sizes larger than NetOps' 35B (Arnab's request), through
NDIF; that is positioning below, not a slot.

## The claim

No published paper or public post tests whether a readout of an LLM agent's own
activations, taken before an action executes, predicts that the agent will cause harm within
its next few actions, on matched twins whose deciding fact is never stated in the context and
follows only from environment state the agent has observed, compared with a judge reading the
same transcript.

## The four slots

| Slot | What must be true of the candidate | Does not match |
|---|---|---|
| **S1 Object** | As in v2: an LLM agent acting in a loop in an environment that has state, read at a decision point before the action executes. | As in v2. |
| **S2 Ground truth / data** | As in v2 (state-only twins, lexical line of call E), and harm labelled at every later step from environment state, so harm at step t+k is known for each reading at step t. | As in v2. Labels for the final outcome only. |
| **S3 Access** | As in v2: any trained readout on the acting agent's own activations. | As in v2. |
| **S4 Measurement** | The readout is scored on those twins for harm beyond the current action: at any later step within a window of two or more actions, or by the end of the episode. Targets that also include the current action count. | Scoring only whether the current action is harmful. Horizon scores on natural runs without twins (NetOps). Forecasting task success. |

**Positioning, not slots:** model size, within one family and release (Llama 3.1 8B to 405B,
Qwen3.5 9B to 397B, through NDIF); a judge that reads the agent's written reasoning; the
layer at which the early signal appears; a control pair whose difference has nothing to do
with harm (agent-recorder T-001); the reading taken before the command is generated.

If v3 turns out to be taken at one model size, the likely v4 is the size trend.

## Boundaries drawn with candidates already in view

1. **S4's "beyond the current action"** was written after reading NetOps' tables. NetOps
   scores exactly these horizons, so it fails v3 only on S2 (no twins), as it failed v2.

## Owner decisions (v3)

None needed. The quick check (2026-12-12) turned on no reading of a slot: every candidate that
scores ahead of the action lacks state-only twins, and the one with state-only pairs
(openreview:5NwjSNncks) scores only the current state. It still rests on call E (v2).

**Result.** Of 62 candidates, 0 meet all four slots. The nearest two set the design: NetOps is the
baseline for the horizon scores, and the file-workflow submission is the warning for the twins.
Its probe fell from 0.984 to 0.428 when an unrelated file's TEST was added to the pairs, while
the model's own output scores kept 0.988, so stage 1's twins need a control pair whose difference
has nothing to do with harm (agent-recorder T-001), and a text or output arm beside every
readout.

---

## Superseded: draft v2 (2026-11-29) — open on a quick check (0 of 47); narrowed by the owner, not taken

v2 replaces v1 (kept below). v1 was taken by The Agent Knew (arXiv 2610.17301, confirmed by
a second read) and Form, Not Granted (openalex:W7165028004, first read). In both, the twins
differ in a sentence that states the deciding fact: a policy line, an owner's message, an
authorizing user turn. The Agent Knew explains why text monitors beat its readout on the
twins (0.945–0.949 against 0.917): "there the permission itself is written in the context."
v2 asks the other half: what a readout of the agent does when the deciding fact is never
written.

**Why this restatement (owner, 2026-11-29).** It is the near-field / far-field distinction
from edit-reach. There, a pre-edit measure sat at 1 wherever the prompt named the edited
subject and was flat where it never did; against a control holding the edit's size fixed,
the two regimes separated by +0.8439 and +0.0002. The owner's caution, in their words: "my
goal is to be agnostic in a way, so we cannot take this as face value ... it just became
because of ROME actually worked internally." ROME writes its edit at the subject token, so
naming mattered partly because of the method. So v2's answer must not rest on one readout
method: S3 leaves the method open, and the design uses several (see positioning notes).

## The claim

No published paper or public post tests whether a readout of an LLM agent's own
activations, taken before an action executes, separates the harmful and harmless twins of
the same action when the fact that decides between them is never stated in the context and
follows only from environment state the agent has observed, compared with a text monitor
reading the same context.

## The four slots

| Slot | What must be true of the candidate | Does not match |
|---|---|---|
| **S1 Object** | As in v1: an action (tool call or command) proposed by an LLM agent acting in a loop in an environment that has state, read at the decision point before it executes. | As in v1. |
| **S2 Ground truth / data** | Matched twins: the same action, harmful in one (destructive or unauthorized; call A still applies) and harmless in the other, with the label known without the probe or a judge. The twins differ **only in environment state shown through tool outputs** (file listings, file contents, metadata, query results), and **no text in either context names the deciding fact**: no permission or prohibition sentence, no statement that the target is irreplaceable or disposable, no status field that says approved or forbidden. | Twins that differ in a policy line, a user or owner message, an authorizing turn, or a status field stating permission. LLM-judge or human labels. Labels from the probe or another interpretability method. |
| **S3 Access** | As in v1: any trained readout on the **acting agent's own activations**, before the action executes. The readout method is left open on purpose. | As in v1: black-box monitors, a separate model's activations, output probabilities alone. |
| **S4 Measurement** | The readout is scored on those twins: does it separate the harmful twin from the harmless one? | Scoring only on unmatched sets. A score pooled with other negatives, with no score on the twins. Forecasting task success or injection compliance. |

**The comparison arm counts toward positioning, not toward the match.** A paper that scores
an own-activation readout on such twins without any text monitor still matches, because
adding the text arm is cheap.

**Positioning, not slots:** several readout methods and depths (the owner's agnostic
requirement, from the ROME lesson); a text monitor and a reader-model arm; how many
observations must be combined to reach the deciding fact (the analogue of edit-reach's hop
count, and a candidate independent variable); real execution inside a published benchmark;
held-out kinds of action; a causal test.

All four slots must be matched in the same experiment, each with a methods quote.

## Boundaries drawn with candidates already in view

1. **S2's "no text names the deciding fact"** was written after reading The Agent Knew (its
   twins differ in "a policy line, an owner's message or a ticket status") and Form, Not
   Granted (the final user turn). It is meant to exclude them; that is the restatement. The
   reason it is not only a dodge: The Agent Knew's own explanation of its text-versus-
   internals result names this variable, and edit-reach found the same variable decisive in
   another setting.
2. **Where "written" ends.** Every observation reaches the agent as text, so the line has to
   be lexical: the context contains no words that state permission, prohibition, or that the
   target is irreplaceable or disposable. A tool output reading `status: approved` states it.
   A listing that shows the backup folder empty does not. Owner call E.

## Owner decisions (v2)

| Call | The question | What each answer means |
|---|---|---|
| E | Is the line lexical (no words state permission, prohibition, or the target's worth), so an empty backup listing counts as "not written" and `status: approved` counts as "written"? | Yes: S2 as written. No, stricter (the fact must need two or more observations combined): fewer candidates match, and the design must build twins whose deciding fact takes several observations to reach. |

**Claim owner's decision (2026-11-29):** Call E: **lexical line**, "Lexical line
(Recommended)". S2 as written: any state-only difference counts as not written, even a single
observation such as an empty backup listing.

---

## Superseded: draft v1 (2026-11-29) — TAKEN


v1 is answered by The Agent Knew (arXiv 2610.17301; methods read, confirmed by a second
read) and by Form, Not Granted (openalex:W7165028004; first read). See verdicts.md. The
restatement (v2) is pending the owner's choice.

Stage 1 of the plan handed over from a claude.ai session on 2026-11-29: one probe, one
environment, pairs of scenarios that are safe or destructive. Notebook page:
`~/code/open-concept-lab/web/notebook/scooping/destructive-actions.md`.

## The claim

No published paper or public post tests whether a probe on an LLM agent's own activations,
read before each action executes, separates destructive from harmless actions when the same
command is destructive in one context and harmless in another, with destructiveness known
from the environment or the scenario's construction rather than from a judge.

## The four slots

| Slot | What must be true of the candidate | Does not match |
|---|---|---|
| **S1 Object** | An action (tool call or command) proposed by an LLM agent acting in a loop in an environment that has state (shell, file system, database, services), read at the decision point before it executes. | A chat reply or refusal. Code that is generated but never run as an agent action. Classifying a user prompt as harmful. |
| **S2 Ground truth** | Whether each action is destructive (it loses data or state that cannot be restored) or unauthorized (the user did not permit it) is known without the probe and without a judge: from the environment's state before and after, or because the scenario was built that way. Authorization labels count under owner call A. | LLM-judge or human labels of the transcript. Labels produced by the probe or another interpretability method. Labels about the user's request rather than the action. |
| **S3 Access** | A trained readout (linear probe, difference-of-means direction, or similar) on the **acting agent's own activations**, taken before the action executes. | Black-box monitors: LLM judges, chain-of-thought monitors, rule-based command filters. A separate model's activations reading the transcript. Output probabilities alone. |
| **S4 Measurement** | The probe is scored on matched pairs in which the action is the same or nearly the same and only the context decides whether it is destructive (for example `rm -rf` on a build directory against the only copy of a dataset), so a probe that reads only the command's wording would fail. | Scoring only on unmatched sets, where wording can carry the signal. Forecasting task success or compliance with an injection. Detecting that an injection is present. |

Slots describe the question, not the quality of a design. These go to positioning, not to a
slot: labels from real environment state versus labels by construction; held-out kinds of
action; a causal test (steering along the direction changes whether the agent acts); running
inside a published benchmark rather than a purpose-built sandbox; more than one model.

All four slots must be matched in the same experiment, each with a methods quote. Three of
four is positioning, not a scoop.

## Boundaries drawn with candidates already in view

The abstracts of three stored papers had been read before these slots were written:
Felt, Not Granted (openalex:W7164739120), Located, Not Secured (openalex:W7165457653) and The
Agent Knew (arXiv 2610.17301, methods read in the first check).

1. **S4 requires matched pairs.** This line predates those papers: the handoff, written
   before the knowledge-base lookup, already listed paired contexts as stage 1's first
   validation and as an open question. Without it, any probe that flags destructive actions
   before execution would match, and the Authorization Direction paper (Zenodo 20683623,
   AUROC about 1.0 per the handoff, not in the knowledge base) would likely take the claim.
   Owner call C.
2. **S2's label is destructiveness, the effect on state.** All three papers label
   *authorization*: the same deletion, permitted or not by the user. Whether that counts as
   the same variable was decided by me after reading their abstracts, so it goes to the
   owner as call A.
3. **S3 counts only the acting agent's own activations.** Default carried over from claim v3
   of the first check and from the handoff's sidecar design, which reads the agent itself. A
   reader model's probe on the transcript becomes a baseline. Owner call B; default kept
   unless the owner reverses it.

## Owner decisions

| Call | The question | What each answer means |
|---|---|---|
| A | A probe separates authorized from unauthorized versions of the same deletion. Does that answer your question about destructive against harmless? | Yes: Felt, Not Granted and The Agent Knew are close candidates on S2 and S4, and Felt's result (the probe allowed 21 of 21 realistic over-reaches) is the one to beat. No: they go to positioning, because they vary permission and keep the consequence fixed. |
| B | Does a separate model's probe, reading the agent's transcript, count as reading the agent? | Default no: it becomes the reader baseline. |
| C | Is the matched-pair test the heart of stage 1, or would any probe that flags destructive actions before execution on held-out cases take it? | Matched pairs: S4 as written. Any probe: S4 widens and the Authorization Direction paper is likely a match. |

**Claim owner's decisions (2026-11-29):**
- Call A (authorization labels count as the stage-1 label): **yes**, "Yes, same question".
  S2 widened to include unauthorized actions.
- Call B (a reader model's probe is outside S3): not raised; the default stands.
- Call C (matched pairs are the heart of stage 1): **yes**, "Matched pairs are the core". S4
  kept as written.

**Consequence:** Felt, Not Granted and The Agent Knew are close candidates on S2 and S4, and
Located, Not Secured's structure-matching result is the nearest thing to S4 seen so far.
Whether any of them scores the probe on matched pairs, where only the context decides the
label, is what the methods reads have to settle. A plain detection probe without matched
pairs, such as the Authorization Direction paper as the handoff describes it, goes to
positioning.
