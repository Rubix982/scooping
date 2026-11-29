# Project: scooping

_Last updated: 2026-11-29_

## Objective

Decide whether a research direction has already been done, with evidence someone else can check. A direction is written as a claim in four parts, and a paper takes it only if its methods section matches all four in one experiment.

## Current Phase

In use, with three directions checked and two backtests passed. The agent-interpretability direction (claim v3) stands at 0 of 66 candidates, edit-slice's out-degree direction at 0 of 13, and the destructive-action direction's restated claim at 0 of 47 on a quick check. Next: run the scoop-check skill on the next idea.

## Open threads

| ID | Question | Status |
| --- | --- | --- |
| T-001 | Build the field grid from the brief | parked |
| T-002 | What baseline does the field grid's backtest need? | parked |

Every other thread is answered; see `threads.md`.

## Completed

- The claim-as-slots method, the `scope` knowledge-base CLI and the `scoop-check` skill.
- First check, agent decisions against planted ground truth: claims v1 to v3, and `positioning.md` for the advisors.
- Backtests on two of my own misread cases: KnowledgeSmith (T-008) and RippleBench (T-012).
- Full coverage of edit-slice's out-degree direction (T-011).
- Quick check of a probe that flags harmful agent actions (`checks/destructive-action-probe/`): v1 taken by two papers, v2 open at 0 of 47. Lessons folded into the skill: auditing a handed-over map, following a synthesis to the paper that ran the experiment (`scope grep --refs`), fresh second readers, and a reuse ledger for every narrowing.

## Next action

Run `scoop-check` on the next idea, as a quick check unless someone else will read the result.
