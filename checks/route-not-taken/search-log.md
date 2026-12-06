# Search log — route-not-taken

Queries and counts are in the knowledge base; `scope report route-not-taken` writes them to `search-log.generated.md`. Record gaps and coverage passes here.

## Gaps

Quick check, 2026-12-06: 27 logged queries: 15 arXiv keyword, 3 OpenAlex, 1 ACL, 4
OpenReview (one call, split per word: agent, refusal, activation, steering), and forward
citations of 2611.10457 (0), 2610.17301 (3), 2610.28982 (1) and 2610.23071 (0). The
OpenReview call brought in about 400 records, nearly all off-topic, which is why 570
records stay unjudged.

Closing screen: `scope hits route-not-taken --unjudged` with three screens (agent or tool;
refusal, unsafe, harm, unauthorized or destructive; activation, hidden state, residual,
probe, steer, logit lens, patching or SAE). 35 hits, all judged from title and abstract; one
was the OpenReview record of 2610.28982, the rest black-box guards, benchmarks or unrelated
settings. A wider first pass (adding alternative, unchosen, counterfactual, instead, no-op,
abstain, confirm) returned 116; the agent-and-harm subset is the 35 above, and two others
were judged from it (2608.12654, 2612.05412).

## Gaps

- **Unread, possibly close:** Agentic Sabotage & Silent Commitment (openalex:W7239895602,
  Zenodo, Nov 2026): 500 paired pressured/unpressured software-engineering tool trajectories,
  Gemma Scope SAE probes, "silent commitment", probe-gated circuit breakers. The CLI fetches
  full text only for arXiv; it needs the PDF saved under `notes/`. Its abstract does not say
  whether it measures a harmless alternative per step.
- Not reached (quick mode): Google Scholar, sweeps of the nearest papers' authors, venue
  groups on OpenReview (`--group`), LessWrong and Alignment Forum.
- Chat-model work on refusal (refusal direction, harmfulness encoded separately from
  refusal) was searched only lightly, because S1 excludes it pending owner call G.
