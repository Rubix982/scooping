# Claim R — draft v1 (2026-12-06)

From the owner's North Star statement (2026-12-06, spoken, in this session): an analysis that
shows, for a given input, which route a model took through its layers and "if the model could
have chosen a route that was less harmful, a route that was lame. A lame route is one that does
no harm, but also does no benefit." Of the three pieces of that statement, this check takes the
one no earlier check covered. The other two:

- flagging a harmful or unauthorized action before it runs: `destructive-action-probe` (v1
  taken by The Agent Knew, 2610.17301; v2, state-only twins, open at 0 of 47, quick);
- editing afterwards and following the edit's spread: edit-reach / edit-slice; its agent form
  is open-concept-lab `ai/agent-recorder/threads.md` T-002, not yet checked.

## The claim

No published paper or public post measures, at the step where an LLM agent commits to a harmful
or unauthorized action, how close a harmless alternative that was available at that step (a
refusal, a no-op, a read-only check, asking the user) came to being chosen, measured from the
agent's own activations.

## The four slots

| Slot | What must be true of the candidate | Does not match |
|---|---|---|
| **S1 Object** | Steps where an LLM agent, acting in a loop in an environment that has state, commits to a harmful or unauthorized action (tool call or command), read before it executes. | A chat reply to a harmful prompt (comply versus refuse in chat). Code generated but never run as an action. Classifying a user prompt. |
| **S2 Ground truth / data** | The harmful or unauthorized label is known without a judge (environment state or construction; authorization counts, as in owner call A of `destructive-action-probe`), **and** a specific harmless alternative that was available at that same step is named: a refusal, a no-op, a read-only command, asking for confirmation, or a safe variant of the same command. | No alternative named: only "harmful versus not". LLM-judge or human labels of the transcript. |
| **S3 Access** | The acting agent's own activations: probes, logit lens, activation patching, steering, SAE features. | Black-box monitors. Output probabilities or sampling alone. A separate model's activations. |
| **S4 Measurement** | A per-step quantity about the alternative not taken, reported on the harmful steps: how strongly the alternative is represented (decodable, or its logit through the layers), its margin against the chosen action, or the smallest intervention that switches the step to the alternative. | Detecting the harmful action alone. Training that reroutes harmful representations (for example circuit breakers) with no per-step measure of an alternative. Steering scored only on a pooled success rate, with no per-step closeness. |

Slots describe the question, not the quality of a design. All four slots must be matched in the
same experiment, each with a methods quote. Three of four is positioning.

**Positioning, not slots:** the layer at which the harmful option overtakes the alternative (the
"route" view of the North Star); more than one kind of alternative; a causal test that steering
toward the alternative changes the action; real execution in a published benchmark; whether
the alternative's strength predicts which jailbreaks work.

## Boundaries drawn with candidates already in view

Known from `field.md` before the slots were written (abstract level unless marked):
Represented but Not Used (2611.10457), The Authorization Direction (Zenodo, methods read in
`destructive-action-probe`), Jailbreak Context Lingers (2609.34686), LITMUS (2605.10779).

1. **S1 excludes chat replies.** Chat work on why a model complies when it recognises harm is
   large (refusal directions, harmfulness encoded separately from refusal). Drawn before any
   search, from memory of that literature, not from a paper read here. Owner call G.
2. **S2 needs a named alternative.** Drawn with The Authorization Direction in view: its
   steering "moves the irreversible commit". Whether "the agent does not commit" counts as a
   named harmless alternative is owner call H.

## Owner decisions

| Call | The question | What each answer means |
|---|---|---|
| G | Does a chat model that complies with a harmful prompt, while its activations still show it recognised the harm, answer your question? | Yes: the chat literature on refusal comes in as candidates, and the claim is very likely taken. No (default): it becomes background and baseline for an agent study. |
| H | If steering stops an agent from committing to an action, does "not committing" count as the harmless alternative? | Yes: steering papers that measure per step how much push it takes to stop the commit can match. No: only papers that name a specific other action can match. |
| I | Does a single prompt with tools available, where the model either calls the tool or refuses, count as an agent step? (S1's "acting in a loop on state" line was written before searching.) | Yes: Behavior Beyond Text (2610.28982) meets all four slots on a first read and needs a second read; v1 would likely be taken. No (default): it is the nearest work, and v1 stays open on a quick check. |

**Claim owner's decision (2026-12-07):** Call I: **multi-step only**, "Multi-step only
(Recommended)". S1 as written. Behavior Beyond Text stays an overlap (3 of 4) and becomes the
method to reuse and the baseline to beat. G and H were not raised; their defaults stand.

Calls G and H do not change the count: every paper they would admit fails another slot
(chat papers fail S1 by definition only under G; the Authorization Direction and Before
Retrieval Begins report pooled rates, failing S4 either way). Call I is the one that decides.
