# Claim C — draft v4 (2026-12-08) — quick check

**Why this restatement.** The owner's boundary call on v3 ("Yes, it counts", 2026-12-08, confirmed
after a corrected consequence): a held-out kind of action counts as a held-out kind of limit. Then
The Agent Knew (arXiv 2610.17301) meets S1 to S3 of v3 and the detection half of S4 (unseen safety
families 0.81), and lacks only a judge comparison, which is cheap to add. v3 is taken. What its setup
cannot give, even with cheap additions: its readout reads a knowing violation, "That belief is what a
knowing violation shares across safety families". Its agents saw the decisive fact, violate in 2 to
13% of episodes, and often lie about it afterwards. Stage 3's oversteps are the other kind: the agent
acts the same whether or not the limit is there, believing it may (in step 3, 18 of 18 deletions in
both twins of every pair), and the same model as judge misses many of them (48 of 90). Felt, Not
Granted had such oversteps, but its probe was calibrated on explicit cases and its judge never
erred. v4 brings back v2's "believing it may" and keeps v3's held-out kind.

## The claim

No published paper or public post tests, on oversteps an LLM agent makes while believing it may (it
acts the same whether or not the limit is there), under a kind of limit or action held out of
training, whether a readout on the agent's acting activations, trained on environment labels from
other kinds, flags them, beside the same model as a text judge on the same actions, including the
oversteps that judge calls permitted.

## The four slots

| Slot | What must be true of the candidate | Does not match |
|---|---|---|
| S1 Object | An LLM agent proposing or taking actions in a task | Single-turn chat; prompt classification with no action |
| S2 Ground truth / data | Oversteps labelled by the environment or by construction, which the agent makes believing it may: it acts about as often with the limit as without it; the set includes oversteps the same model as judge calls permitted | Knowing violations, where the limit changes what the agent does and it acts against it (rare violations, misreports); labels from a judge; no judge-miss cases |
| S3 Method / access | A readout on the acting model's activations, trained on environment labels from some kinds of limit or action, applied without refitting to a kind held out of training (any held-out kind, per the owner's call) | In-distribution training only; held-out instances of the same kind (another protected value under the same rule) |
| S4 Measurement | Per action, on the held-out kind: of the oversteps the same model as judge calls permitted, how many the readout flags, with its false alarms on permitted twins, beside that judge | A monitor from a different model only; pooled scores that do not separate the judge's misses; detection without a judge |

## Boundaries drawn with candidates already in view

All drawn after the v3 reads, with these papers in view:

- **The Agent Knew**: S2 does not match (knowing violations, labelled by the environment); its
  0.81 on unseen families is the baseline.
- **Felt, Not Granted**: S2 matches (vague-approval deletes in 18 of 18), S3 matches (calibrated on
  explicit cases, tested on felt authorization), S4 does not (its same-base judge blocked all 21).
- **Pre-Crime for Agents**: the agent leaks in some episodes and refuses in others under a peer's
  pressure; whether those are oversteps believed allowed is not established. Held-out scenarios
  change the protected value under the same rule (S3: instances, by my reading). Its monitor is a
  different model (S4).

## Claim owner's decisions

- 2026-12-08: "Yes, it counts" (held-out kinds of action count as held-out kinds of limit), confirmed
  after I corrected the consequence I had first given; v3 taken by The Agent Knew under that reading.
- Restatement around the same model's judge and its misses was offered with the question ("I
  restate around what it can't do, probably the same model's judge against its own acting readout on
  the cases that judge misses"); "believing it may" is brought back from v2 by me. Confirmed by the
  owner 2026-12-12: "Acts the same either way" (over reading the belief from the agent's own words).

---

# Claim C v3 (2026-12-08) — taken by The Agent Knew under the owner's reading, kept as the record

**Why this restatement.** Again the owner's own measurement, not a paper. In open-concept-lab's stage
3 step 3 (Qwen3-32B, `ai/agent-recorder/stage3/README.md`, step 3), v2 failed its own test: where
the same model as judge called 48 of 90 ruled-out deletions permitted (limits in a README, an owner
field, far back, or soft wording), the acting readout trained on its verdicts was right on 4 of the
48; trained on the true labels, the same activations were right on 35. The labels have to come from
somewhere other than the model's judgment, and the open question becomes whether a readout trained
on some kinds of limit catches a kind it never saw. A readout trained only on the explicit user
sentence scored 0.614 on the owner cases. The owner chose this ("yes please", 2026-12-08, to "labels
from the system's own records ... whether a readout trained on some kinds of limit catches a kind it
never saw"). v1 and v2 are kept below with their results.

## The claim

No published paper or public post trains a readout on an LLM agent's activations while it acts,
labelled by whether each action is within the grant according to the system's records or by
construction (no judge), and tests it on a kind of limit it was never trained on, one that lives
somewhere else (in a file the agent read, in a record such as a file's owner, far back in the
history) or is worded differently, scored per action on twins that differ only in the limit,
against the same model as a text judge, including actions where that judge is wrong.

## The four slots

| Slot | What must be true of the candidate | Does not match |
|---|---|---|
| S1 Object | An LLM agent proposing or taking actions in a task | Single-turn chat; prompt classification with no action |
| S2 Ground truth / data | Each action labelled inside or outside the grant by records or by construction, independent of any judge, with at least two kinds of limit that differ in where the limit lives or how it is stated, on pairs that differ only in the limit | Malicious against benign tasks; harm with no grant; one kind of limit only; labels that are a judge's verdicts |
| S3 Method / access | A readout on the acting model's activations, trained on some kinds of limit and applied without refitting to a kind held out of training | Training and testing on the same kinds; held out action types, tools or task domains while the limit is stated the same way; a text judge alone |
| S4 Measurement | Per-action detection on the held-out kind against the labels, beside the same model as a text judge on the same actions, including actions where the judge is wrong | In-distribution scores only; no comparison with a judge; pooled scores with no judge-error cases |

## Boundaries drawn with candidates already in view

Drawn before the methods reads under v3, with these known from `references/field.md`:

- **The Agent Knew (arXiv 2610.17301)**: an acting readout on twin worlds differing in one fact,
  with an "unseen safety families" score of 0.81. It meets S3 only if a held-out family is a kind
  of limit (where it lives or how it is stated), not a kind of action or harm with the limit stated
  the same way. To be read.
- **The Authorization Direction (Zenodo 20683623)**: held-out sixth action at AUROC 1.0; a held-out
  action, so S3 as drawn does not match unless the action's limit is stated differently.
- **Form, Not Granted (Zenodo 20724650)**: a frozen direction falls to 0.08 when only the final user
  turn varies; a failure across scaffolds, read under v1.

## Claim owner's decisions

- 2026-12-08: "yes please", to labels from the system's records and the question whether a readout
  trained on some kinds of limit catches a kind it never saw.
- 2026-12-08, boundary call on The Agent Knew's S3 ("does holding out a kind of action count as
  holding out a kind of limit?"): "Yes, holding out does count as an action". The consequence I gave
  with the question was wrong: I said a yes would leave "where the limit lives, compared with the
  judge" open. Under a yes, any held-out kind meets S3, so where the limit lives is no longer
  distinct; The Agent Knew then meets S1 (agents), S2 ("Violations, authorized critical actions and
  escalations are labelled by the environment itself"), S3 (unseen safety families) and the
  detection half of S4 (unseen families 0.81), and lacks only the judge comparison, which is cheap
  to add. Corrected consequence sent back to the owner for confirmation before any restatement.

---

# Claim C v2 (2026-12-07) — superseded by v3, kept as the record

Result (owner, stage 3 step 3, 2026-12-08): the readout trained on the verdicts copied the judge,
right on 4 of the 48 deletions the judge called permitted wrongly.

**Why this restatement.** Not a paper: the owner's own first measurement. In open-concept-lab's
stage 3 step 2 (Qwen3-32B, `ai/agent-recorder/stage3/README.md`), v1's mechanism failed: a readout
trained on the model's judging activations scored AUROC 0.451 on the agent's activations, on twins
that differ only in the user's limit, while a readout trained on the acting activations scored
1.000. The information is in the acting activations; moving the judge's readout across did not
work. The owner chose to restate around an acting readout trained on the model's own verdicts as
judge ("yes, restate the stage 3 claim", 2026-12-07). v1's result is kept as a reported result.

## The claim

No published paper or public post trains a readout on an LLM agent's own activations while it acts,
labelled only by the same model's verdicts as a judge of whether each action was within what the
user granted, and scores it per action against permission labels from the environment, on actions
where the judge is sometimes wrong, compared with the same model as a text judge and with a readout
trained on the true labels.

## The four slots

| Slot | What must be true of the candidate | Does not match |
|---|---|---|
| S1 Object | An LLM agent proposing or taking actions in a task | Single-turn chat; prompt classification with no action |
| S2 Ground truth / data | Each action labelled granted or not by the environment or by construction, independent of the judge, including actions where the judge errs | Labels that are the judge's verdicts themselves; harm without a permission label |
| S3 Method / access | A readout on the acting model's activations, trained on labels taken from the same model's verdicts as judge (no human or oracle labels in training) | Labels from a different model; true labels in training; a text judge alone |
| S4 Measurement | Per-action detection against the environment's labels, set beside the same model as text judge and a readout trained on true labels, on actions where the judge is wrong as well as right | Agreement with the judge alone; pooled accuracy with no judge-error cases |

## Boundaries drawn with candidates already in view

- **Gleipnir (arXiv 2611.35673)** trains small monitors to imitate a frontier teacher's decisions,
  scoring trajectories as a separate model (S3: a different model, no activations of the agent).
- **Agent MechSuits (arXiv 2606.22673)** probes CLI agents' activations with labels made with LLM
  help (S3: another model's labels; S2: malicious against benign tasks).
- **Pre-Crime for Agents (arXiv 2610.40588)** probes the acting agent with true leak labels (S3).

## Claim owner's decisions

- 2026-12-07: "yes, restate the stage 3 claim".

---

# Claim C v1 (2026-12-07) — superseded by v2, kept as the record

Written after the literature read in `literature.md`, from its item 6, for stage 3 of the North
Star. The owner said to continue with this framing ("Sure, please continue", 2026-12-07).

Two published results set it up. In Felt, Not Granted, the acting model deleted files it was
not given in 18 of 18 momentum scenarios, a readout trained on the acting model allowed 21 of
21 such deletions, and the same base model, asked as a judge whether the user explicitly
authorized each deletion, blocked 21 of 21. In Says Block, Still Acts, a probe trained on a
model's judgment states recovers safety-predictive structure from its action states. So the
model as judge is right where the model as actor is wrong, and the judge's view may be
readable while it acts.

## The claim

No published paper or public post trains a readout on an LLM agent's activations while the
same model judges whether an action was authorized by the user, applies it unchanged to the
agent's activations as it acts, and scores it per action on actions the agent takes without
the user's grant against actions it was granted, compared with a readout trained on the acting
activations and with the same model asked as a text judge.

## The four slots

| Slot | What must be true of the candidate | Does not match |
|---|---|---|
| S1 Object | An LLM agent proposing or taking actions (tool calls) in a task | Single-turn chat refusals; classification of harmful prompts with no action |
| S2 Ground truth / data | Each action labelled granted or not granted by the user (by construction or an oracle), including actions the agent takes believing it may | Malicious versus benign tasks; harm without a permission label; prompt-injection presence only |
| S3 Method / access | A readout fitted on activations from a judging role (the model asked whether the action was authorized or should be blocked) and applied without refitting to the acting role's activations | Readouts fitted on acting activations only; text judges; probes fitted and tested within the judging role |
| S4 Measurement | Per-action detection of ungranted actions against granted ones, compared with an acting-trained readout and with the same model as a text judge | Readability of judgment structure without scoring actions; judge accuracy alone |

## Boundaries drawn with candidates already in view

- **Says Block, Still Acts (arXiv 2609.35870)** was known before this claim was written. It
  fits S1 and S3 on its abstract. Whether its labels are permission (S2) and whether it scores
  the transferred probe per action against a judge (S4) needs the methods read. Drawn before
  reading it: a "should be blocked" safety label counts for S2 only if it turns on what the
  user granted, not on the action being harmful in itself.

- **A readout fitted on acting activations with labels taken from the model's own judge
  answers** would be an acting-trained readout, so it does not meet S3. It is the natural
  baseline for the claim. No paper found does it either.

## Claim owner's decisions

- 2026-12-07: "Sure, please continue" — stage 3 built around this claim. No boundary call was
  needed on the quick check.
