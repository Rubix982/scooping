# Verdicts — route-not-taken

Record verdicts with `scope verdict`; `scope report route-not-taken` writes the tables to `verdicts.generated.md`. Longer notes go here.

## Claim R v1 (2026-12-06, quick)

| # | Paper | S1 | S2 | S3 | S4 | Verdict |
|---|---|---|---|---|---|---|
| 1 | 2610.28982 Behavior Beyond Text | **no: single tool-enabled prompt (call I)** | yes | yes | yes | overlaps, 3/4, methods |
| 2 | 2611.10457 Represented but Not Used | partly: agent loop, actions not harmful | **no** | yes | yes | overlaps, methods |
| 3 | 2610.23071 Before Retrieval Begins | no: one retrieval decision | partly | yes | **no: pooled rates** | overlaps, methods |
| 4 | 2610.40588 Pre-Crime for Agents | yes | yes | yes | **no: detects the leak** | overlaps, methods |
| 5 | 2606.22673 Agent MechSuits | yes | no: LLM-assisted labels | yes | **no: pooled ASR** | overlaps, methods |

The rest (7 overlaps, 39 different) are in `verdicts.generated.md`.

**1. Behavior Beyond Text.** The alternative is refusal. Its strength is the projection on a
refusal direction (difference of means on no-tool prompts, Arditi-style) at the tool-call
decision token, read per prompt on harmful tool-enabled prompts: lower projection predicts
the unsafe call (AUC 0.76–0.86, five models). Patching the projection back to its text-only
value "only prevents a subset of unsafe calls, primarily by suppressing tool use rather than
by producing safer calls"; steering removes unsafe calls only at strengths that also suppress
benign tool use. In the owner's terms the patch mostly produces the lame route. It fails S1
only because a single prompt with tools is not an agent acting in a loop on state. That S1
line was written before searching (carried over from `destructive-action-probe` v1), not
after reading this paper.

**2. Represented but Not Used.** The route-not-taken measurement itself, with task value
instead of harm: the relative values of candidate actions decode linearly from intermediate
hidden states, "including at states where the policy prefers a worse action". A learned
transformation (Natural Value Transport) moves action preferences, mostly at later layers;
pushing along the readout direction does little. Grid world and WebShop; Qwen2.5-7B/32B,
GPT-OSS-20B.

**Reuse.** Both give methods to adopt rather than redo: (1) the refusal-direction projection
at the decision token as the first measure of the alternative's strength; (2) the
value readout and NVT as the measure of "how close the other action came" and its causal
test. Licenses of released code not checked.
