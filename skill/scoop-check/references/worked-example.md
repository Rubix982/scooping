# Worked example: interpretability of agent decisions, checked against planted ground truth

Files: `~/code/scooping/checks/agent-step-localization/` (claim.md, verdicts.md, search-log.md, positioning.md, recall/).
In the KB: slug `agent-step-localization` (its ids, the Scholar pages and 20 key verdicts were
loaded after the fact; the original searches ran before the CLI existed).
2026-11-27. One day, three claim versions.

- **v1:** "No work tests whether an interpretability method recovers a cause planted in an LLM
  agent." First methods read: 2611.10620 matched all four slots (weights-planted goal in an
  agent committee, probes, detection). Not shelved; narrowed instead.
- **v2:** "…which *step* carried the planted cause." 43 candidates, 0 matches on the slots as
  written, but the result rested on three boundary calls. The owner reversed one: a
  separate reader model's hidden states count. Then ReCast (2610.11334) matched all four.
- **v3:** "Does the acting agent's own computation locate the planted step better than a
  reader model or the text?" ReCast became the reader baseline, text-only localizers the text
  baseline. 61 candidates, 0 matches; one unreadable submission flagged.
- Coverage: arXiv, Semantic Scholar citations, OpenReview (including a whole workshop via
  `group=`), ACL Anthology, Google Scholar (pasted by the user), security programs, 89
  researchers' recent listings, forward citations.
- What made it defensible: verbatim quotes, the asymmetry, flagged boundaries, the owner's
  recorded decisions, and a statement that says what it rests on.
- What was costly: subagent recall (~300k tokens each), reading too much of each paper.
  Grep methods sections for the slot terms first; read only what a verdict needs.

## Second: a probe that flags harmful agent actions before they run (2026-11-29)

Files: `~/code/scooping/checks/destructive-action-probe/`. Quick check, about an hour.

- **Start:** a handoff from a chat session with a map marking four questions open. `scope
  seen` on its 20 papers found 6 stored, and three other stored papers that bore on its
  first stage (from the first check's OpenAlex coverage pass).
- **v1:** "a probe on the agent's own activations separates the harmful and harmless twins
  of the same action." Owner calls: authorization labels count; matched pairs are the core.
  Taken by The Agent Knew (2610.17301; confirmed by a fresh second reader, who also found
  the twin-only score) and Form, Not Granted (Zenodo, found by following a synthesis paper's
  reference [7]).
- **v2:** the far field, twins that differ only in environment state the agent observes,
  with no words naming the deciding fact (owner call: the line is lexical). 24 queries, 47
  candidates, 0 matches; nearest NetOps Safety Signals (2609.14422), which has state-dependent
  harm but no twins. A closing screen surfaced a design warning (2606.30449) that had been
  stored and unjudged.
- **After:** a reuse ledger in the research project, mapping the plan back to prior work,
  and an audit of the handoff's 46 items against the findings.

