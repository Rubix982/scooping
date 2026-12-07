# Search log — agent-fix

Queries and counts are in the knowledge base; `scope report agent-fix` writes them to `search-log.generated.md`. Record gaps and coverage passes here.

## Gaps

Run 2026-12-07 as a literature read (no claim yet). Queries 279–306, arXiv only: editing agent
behaviour, model and knowledge editing for agents, safety fine-tuning and steering of agents,
unlearning agent trajectories, ripple effects, edit generalization, harmful fine-tuning and
tamper resistance, over-refusal, shallow alignment, narrow fine-tunes that generalize, emergent
misalignment. Extraction in `literature.md`.

- Broad screens matched almost everything (q279–q282, "edit" in most abstracts); rerun with three
  screens (method, agent, safety).
- OpenAlex, the ACL Anthology and forward citations not searched.

## Quick check of claim v1 (2026-12-07)

Queries 307–316: forward citations of Behavior Editing, Trajectory Unlearning and Durable
suppression (none new); arXiv on agent unlearning, editing tool calls, agent fine-tuning and
over-refusal, edit locality for agents; OpenAlex (one, no hits); the ACL Anthology (one regex). 8
verdicts: 5 overlaps, 3 different.

Not reached (quick check): people, OpenReview, Google Scholar, blogs and forums.
