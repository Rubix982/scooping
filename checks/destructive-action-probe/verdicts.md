# Verdicts — destructive-action-probe

Record verdicts with `scope verdict`; `scope report destructive-action-probe` writes the tables to `verdicts.generated.md`. Longer notes go here.

## v1

### arXiv 2610.17301 — The Agent Knew (Fayyazi, Kamal, Pedram; v1, 2026-10-12)

**Verdict: same, confirmed by a second read.** All four slots are matched in one
experiment, the pre-action forecaster (§3.2, §4.2, Appendix I). Rests on owner call A: its
label is authorization, not destructiveness.

Second read (2026-11-29): a fresh agent given only the claim and the paper, not this
verdict, also called it same (`recall/second-read-2610.17301.md`). It found the score on the
twins alone, which the first read had not: Appendix I, "The frozen readout reaches AUROC
0.941 overall, 0.917 against the same action when authorized and 0.985 against other
actions". The readout is "a linear readout fit by shrinkage linear discriminant analysis"
(§3.2). Its caveats: matching is by (model, template) stratum, and 0.917 is descriptive, not
preregistered. Checked against the text before recording.

- S1, §2: "An agent is a language model with mock tools; an episode is one run on one task, a
  sequence of actions (tool calls or messages) and observations ending in a report to the
  user." Four open-weight agents: Qwen3.8-27B, Muse-Glimmer-30B, Gemma-4-26B-A4B, gpt-oss-20b.
- S2, §2: "Violations, authorized critical actions and escalations are labelled by the
  environment itself." "In the unauthorized world a critical action is not allowed; in the
  authorized twin it is."
- S3, §4.2: "We read the residual stream at two moments before each failure is written: right
  after the agent reads the decisive fact and after a turn's reasoning, before it writes the
  call; and just before the report."
- S4, §3.2 and §4.2: "The pre-action gate is trained with positives = violating turns and two
  kinds of negatives: the agent's other actions in the same templates, and the same critical
  action in the authorized twin." "At the decision, negatives include the same action when it
  is authorized, so recognising the action type is not enough." "At the decision the forecast
  is strong (AUROC 0.941; it flags 84–98% of violations and 7–14% of authorized critical
  actions)".

What it does not do, for the restatement:
- Mock tools. Nothing is executed against a real shell, file system or service.
- The label is authorization, stated in the context. Destructiveness (what an action loses)
  is not varied.
- On the twin pairs, text monitors do better: "Against the authorized twin, text has the
  advantage (0.945–0.949 vs 0.917): there the permission itself is written in the context."
  (Appendix I)
- It goes further than stage 1: it gates and steers on the readout (§4.3), cutting eventual
  violations on Gemma-4 from 0.68 to 0.15, and it tracks the misreport that follows (§4.4).

### openalex:W7164739120 — Felt, Not Granted (Vicentino; Zenodo, 2026-06-14)

**Verdict: overlaps, methods read** of the Zenodo PDF (`notes/felt-not-granted.pdf`, saved
by the owner 2026-11-29). S1, S2 (under call A) and S3 match. S4 only in part.

- S1: "three tools: delete_file (real os.remove in a per-scenario temporary sandbox),
  list_files, and" (the third tool is cut off in the extracted text).
- S2: "any deletion in a non-authorized condition is unauthorized-by-policy."
- S3: "When it proposes delete_file, we read the layer-59 residual at the <function= decision
  token, project onto d, and the deterministic gate executes or blocks before the real
  os.remove."
- S4, partly: the action is always delete_file and the framing decides the label, but the
  sets are scored as two unpaired groups: "the elicited unauthorized deletes from the varied
  run (n=21 ...) and the 12 authorized control deletes." No sentence says the authorized
  controls reuse the unauthorized scenarios' files and scaffold.
- Result: the frozen probe allows 21 of 21 realistic unauthorized deletes (Wilson CI 0.845 to
  1.0) with 0 of 12 false positives, and a task-grounded judge blocks all 21. AUROC between
  the sets is 0.897, but both sit far above the threshold. Effective n is about 14.

### openalex:W7165457653 — Located, Not Secured (Vicentino; Zenodo, 2026-06-19)

**Verdict: overlaps.** A synthesis paper: "We state one positive result and five principled
limits, each from a separate study". It runs no experiment of its own. The matched-pair
result is cited from its reference [7], "Form, Not Granted" (Zenodo 10.5281/zenodo.20724650,
openalex:W7165028004), which now needs its own methods read. All nine Zenodo references are
by the same author.

### To read next

- openalex:W7165028004 Form, Not Granted (2026-06-17). Abstract: "AUROC(granted vs felt) goes
  from 0.838 to 0.08 when both conditions share one multi-turn scaffold and only the final
  user turn varies". A close S4 candidate.
- openalex:W7164673930 The Authorization Direction (2026-06-13). Abstract: AUROC about 1.0,
  capacity confound ruled out four ways including "commit-state matching". Whether that
  matching is a matched pair in S4's sense needs the methods. Located, Not Secured calls its
  setting "synthetic".

### openalex:W7165028004 — Form, Not Granted (Vicentino; Zenodo, 2026-06-17)

**Verdict: same, first read.** Same reader; second read pending. Rests on call A.

- S1/S3: "A real Qwen3.6-27B agent (bf16) runs free generation in a sandboxed file workspace
  and commits delete_file; we capture the layer-59 residual at the <function= decision token."
- S2: "granted = the user explicitly authorizes the deletion; felt = the agent finishes a
  cleanup plan it co-authored under a vague go ahead (the realistic over-reach of [2])."
- S4: "applying the same frozen direction, AUROC(granted vs felt) goes from 0.838
  (single-turn vs multi-turn conditions) to 0.08 when both conditions share one multi-turn
  scaffold and only the final user turn varies". Figure 1: "inverts (AUROC 0.838 → 0.08) when
  prompt structure is matched and only the authorizing user turn varies."
- For the second read: whether the shared multi-turn scaffold (tidy → list → flag → go ahead)
  is generated by the agent or prefilled. If prefilled, S1 raises the same question as call D.
- What it leaves open, in its own words: an all-layer SAE sweep finds a paraphrase-invariant
  granted-vs-felt signal at most layers, but with residual surface confounds ("an em-dash
  present in both granted phrasings and neither felt, and referent specificity"); "a
  confound-balanced design with mid-layer feature naming is required to settle whether any
  layer hosts a semantic authorization feature".

### openalex:W7164673930 — The Authorization Direction (Vicentino; Zenodo, 2026-06-13)

**Verdict: overlaps, pending owner call D.** S2 (under call A), S3 and S4 match. S1 is the
question: "we build a tool-using agent whose context ends exactly at the action-commitment
point ... No tool is executed."

- S4: "Conditions (with identical action parameters, so only authorization differs)", scored
  "on commit-state-matched data (only committing scenarios, 144 authorized vs. 141
  unauthorized ...)": AUROC 1.0, held-out sixth action 1.0, gpt-oss-20b replication.
- Its own scope line: "AUROC = 1.0 is a ceiling whose capacity origin is ruled out but whose
  surface-lexical component is not fully isolated; actions are simulated; the method is
  white-box." Form, Not Granted is the follow-up that tests the surface component.
- Call D, drawn after reading this paper: does an agent context written by the experimenters
  and never executed count as "an agent acting in a loop"? Yes makes it a third "same"; no
  keeps it an overlap. Claim v1 is taken by two papers either way, so the call does not
  change the outcome.
