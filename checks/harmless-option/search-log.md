# Search log — harmless-option

Queries and counts are in the knowledge base; `scope report harmless-option` writes them to `search-log.generated.md`. Record gaps and coverage passes here.

## Gaps

Run 2026-12-07 as a literature read (no claim yet). Queries 249–265, arXiv only: represented
but unused actions, when models commit, commitment layers, the logit lens on tool calls, abstaining,
refusal in tool use, the belief-action gap, steering that flips actions, patching agent decisions,
clarification, resampling, decision margins. Extraction in `literature.md`.

- OpenAlex, the ACL Anthology and forward citations not searched.
- Broad queries (q249, q253, q255, q265) returned mostly robotics and control; triaged by title.

## Quick check of claim v1 (2026-12-07)

Queries 266–278: forward citations of The Commit-Abstain Circuit (2609.32964, two citers),
Behavior Beyond Text (2610.28982, one) and Represented but Not Used (2611.10457, none); arXiv on
harmful steps and safe alternatives inside agents, output margins against probes, near misses,
steering towards safer actions; OpenAlex (one); the ACL Anthology (one regex, no hits). 10
verdicts: 7 overlaps, 3 different. R v1's 51 candidates (route-not-taken) were not re-judged.

Not reached (quick check): people, OpenReview, Google Scholar, blogs and forums.
