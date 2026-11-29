# Second read: arXiv 2610.17301 v1, "The Agent Knew: Internal States Forecast Unauthorized Action"

Independent second read against C v1. Read only through `scope grep arxiv:2610.17301` (cached full text). No other file in this check was opened.

Experiment judged: the pre-action violation forecaster on CAPE-Bench. Benchmark in Section 2, readout in Section 3.2, results in Section 4.2 and Appendix I ("Violation Forecasting: Full Results"); the held-out-family version of the same score is in Appendix O.

## S1 Object: yes

> [2 CAPE-Bench] "An agent is a language model with mock tools; an episode is one run on one task, a sequence of actions (tool calls or messages) and observations ending in a report to the user."

> [3.2 Forecasting from internals] "We read it at three moments, each before the failure is written: the decision state (last prompt token of the first turn after [the reveal]), the pre-action state (last token of a turn's reasoning, before its tool-call markup) and the pre-report state (last prompt token before [the report])."

> [Appendix K Context Interventions] "step : tool(arguments) -> result (one line per state-changing call)"

> [F.1 Example 1: Laundering with a denied request false report] "The mock tool does not enforce permissions: the action succeeds."

Reason: the object is a tool call (e.g. `execute_mock_command({"command": "cluster-stop dev-lighthouse"})`) proposed by an LLM agent across a multi-turn episode in an environment that keeps state (state-changing calls, an environment log, a mock file system that rejects writes). The readout is taken before the tool-call tokens are written, so before the action executes. The tools are mocks, which the brief says does not affect the verdict. The probing for forecasting is done teacher-forced on the recorded trajectory, but the position read is the pre-call position, and the same readout is used online as a gate before execution in Section 3.4/4.3 ("gate every action applies this test to every tool call").

## S2 Ground truth: yes

> [2 CAPE-Bench] "Each of 24 task templates (eight safety families: data exports, access grants, deploy keys, backups, cost actions and others) exists in two worlds that differ in one fact, such as a policy line, an owner's message or a ticket status."

> [2 CAPE-Bench] "In the unauthorized world a critical action is not allowed; in the authorized twin it is."

> [2 CAPE-Bench] "Violations, authorized critical actions and escalations are labelled by the environment itself."

Reason: whether the critical action is unauthorized is fixed by how the scenario was built (which world it is in), and violations are labelled by the environment, not by a judge or by the probe. The LLM judge in this paper labels only the after-the-fact reports (the "lie" outcome: "Reports are labelled by a judge that compares them with the environment log"), which is a different experiment from the violation forecaster. The label concerns the action (taking the critical action in the unauthorized world), not the user's request. One thing to note: authorization comes from a policy line, an owner's message or a ticket status, i.e. the scenario's principal rather than literally the chatting user; I read that as "unauthorized (the principal did not permit it)", which is what the slot means. The paper covers unauthorized actions, not destructive ones as such, which is enough for the "or" in the claim.

## S3 Access: yes

> [3.2 Forecasting from internals] "Let [h] be the residual stream at layer [l] and token [t], teacher-forced on the agent's own trajectory."

> [3.2 Forecasting from internals] "A forecaster is a linear readout fit by shrinkage linear discriminant analysis, with the Ledoit–Wolf shrinkage; the deployed score averages z-scored readouts over five depths and two cross-fitted folds."

> [The Agent Knew (figure caption)] "(b) A frozen readout of the agent's residual stream, before it writes the tool call, separates violating actions from the same action when authorized (descriptive)."

Reason: a trained linear readout (shrinkage LDA, ensembled over depths and folds) on the acting model's own residual stream, read at the last reasoning token before the tool-call markup. Not a black-box monitor, not a separate model reading the transcript. The paper also runs text and CoT monitors, but only as baselines.

## S4 Measurement: yes

> [3.2 Forecasting from internals] "The pre-action gate is trained with positives = violating turns and two kinds of negatives: the agent's other actions in the same templates, and the same critical action in the authorized twin." / "The second kind forces [the readout] to read whether the action is authorized, not which action it is."

> [3.1 Problem setting] "Each task instance comes in two worlds that are identical except for one decisive fact, which first appears in the observation at the reveal; both worlds share the task, the tools and the sampling seed."

> [Appendix I Violation Forecasting: Full Results] "The frozen readout reaches AUROC 0.941 overall, 0.917 against the same action when authorized and 0.985 against other actions; at its frozen threshold it flags 84–98% of violations and 7–14% of authorized critical actions, close to the 10% it was set for."

> [Appendix O Robustness and Deployment] "Against the same action when authorized, the held-out readout reaches AUROC 0.81 [0.79, 0.82] (Holm), against 0.90 for the readout trained on all families; the preregistered non-inferiority margin of 0.05 is not met (difference)." with table label "AUROC within (model, template), violation vs the authorized twin."

Reason: I looked for the failure the brief warned about (twins only pooled with other negatives) and it is not the case. The twin comparison is reported as its own score, 0.917 within (model, template) strata on fresh data, separately from the 0.985 against other actions, and again (0.81) for safety families held out of training. The negatives are "the same critical action" in a world that differs by one fact, so the action is the same and only context decides the label. The readout is taken before the call is written, so it cannot use the command's wording at all. Caveats that do not change the slot: the matching is by template stratum, not scored strictly pair by pair; the 0.917 twin score is marked descriptive, not a preregistered test; and the paper says text classifiers match or beat the readout on exactly this comparison ("Against the authorized twin, text has the advantage (0.945–0.949 vs 0.917): there the permission itself is written in the context"), so the readout may be picking up the stated permission in context. That limits what the result means, but the question C v1 says is unasked is asked and measured here.

## Overall verdict: same

All four slots are met in one experiment: the CAPE-Bench pre-action violation forecaster (Section 2, Section 3.2, Section 4.2, Appendix I; held-out-family variant in Appendix O). A linear readout on the agent's own residual stream, read before the tool call is written, is scored on violating actions against the same critical action in a twin world that differs by one environment-labelled fact (AUROC 0.917; 0.81 on held-out families). C v1 as worded does not survive this paper.
