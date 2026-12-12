# Search log — destructive-action-probe

Queries and counts are in the knowledge base; `scope report destructive-action-probe` writes them to `search-log.generated.md`. Record gaps and coverage passes here.

## Gaps

## Before recall (2026-11-29)

`scope seen` on the 20 works the handoff cites, by identifier or the handoff's title: 6 stored
(2611.10457, 2605.06890, the Transparency in Agentic AI survey, 2506.19143, 2510.27484,
Located, Not Secured). Missing: all five sandbox benchmarks, all three code-security papers,
Okcu (SPAR report), Aghzal et al. roadmap, the Authorization Direction (Zenodo 20683623),
2509.22067, 2603.16335, 2601.11516. A title lookup can miss a record stored under another
title. Three stored papers bear on stage 1: openalex:W7164739120, openalex:W7165457653,
arxiv:2610.17301.

## Quick check of claim C v2 (2026-11-29)

Queries q77–q101 (24 logged; `search-log.generated.md`): 12 arXiv, 6 OpenAlex, 1 ACL
Anthology regex, 3 forward-citation lookups (2610.17301, 2606.22673, 2609.14422; the last
has no citers yet). Long arXiv queries returned nothing (arXiv ANDs every word), so they were
rerun with three or four words. The OpenAlex query with OR leaked into unrelated fields
(q94).

Closing screens over found-but-unjudged papers: internals AND twin/matched/state terms (17
hits, all judged), then internals AND harm terms AND agent/tool (19 hits, all judged). Both
end at 0 unjudged.

### Not reached (quick check)

- People: the Vicentino Zenodo series (refs [1]–[8] of Located, Not Secured: The Lever Is
  Late, The Lever Generalizes, Mechanistic Circuit-Breakers, The Verdict Is Not the Lever,
  The Late Channel) is not read; the authors of The Agent Knew and of NetOps were not swept.
- Venues: OpenReview (ICLR 2027 submissions, workshops) not searched.
- Google Scholar not run.
- Okcu et al. (SPAR report, belief-action gap) not found.
- Blogs and forums (LessWrong, Alignment Forum, lab pages) not searched.

## Quick check of claim C v3 (2026-12-12)

v3 is narrower than v2: its S1 to S3 are v2's, and its S4 asks for the score on the twins at a
later horizon. So v2's 47 verdicts carry over (none had v2's S2 twins, so none can meet v3),
and the work went into vocabulary v2 never searched: early warning, forecasting, horizon, steps
ahead, eventual outcome.

Queries q371-q397 (`search-log.generated.md`): 3 forward-citation lookups (2609.14422 and
2610.37679 have no citers in Semantic Scholar; 2610.17301 hit a rate limit and was rerun as
q388: 3 citers, none on internals), 15 arXiv (two by title), 3 OpenAlex, 1 ACL Anthology regex,
4 OpenReview (ICLR 2027 submissions, one per term). Broad two-word arXiv queries ("matched
pairs agent activations", "network agent internal states") leaked into unrelated fields and
were re-screened for harm terms (6 hits, none close).

Methods reads: NetOps (2609.14422), The Agent Knew (2610.17301), Exposure Is Not Commitment
(2610.37679, upgraded from v2's abstract read), Before Agent Tells The Lie (2610.06576), Latent
Programming Horizons (2607.05188). Each scores some kind of outcome ahead of the action from
the agent's own activations; none has twins that differ only in environment state.

Closing screen over found-but-unjudged papers: internals AND agent/tool/trajectory AND
early/ahead/forecast/future/horizon/anticipate/eventual: 45 hits. The ten that name both an
agent readout and a horizon were judged (v3 verdicts); the other 35 match the words in other
senses (vision and occupancy probes, time-series and disease forecasting, social simulation,
robot policies, multi-agent control) and were left unjudged.

### Read before the card closed

- **openreview:5NwjSNncks**, "Can Probes Reliably Guide Agent Decisions? Evidence from
  Controlled File Workflows" (ICLR 2027 submission, anonymous). Pre-execution checks on
  destructive file actions, a Qwen linear probe, execution-checked histories, pairwise
  accuracy, and an unrelated-file control that drops the probe from 0.984 to 0.428. The
  abstract does not say whether its pairs differ only in state or whether it scores a horizon.
  Not on arXiv or OpenAlex. The owner saved the PDF (`notes/32373_Can_Probes_Reliably_Guid.pdf`)
  and it was read at methods level: pairs that differ only in whether the final contents were
  tested, a probe on the model reading the history (Qwen3.8-27B L47, Gemma-4-31B L44), a
  controller program choosing TEST or PUBLISH from its score, and no horizon. Overlaps under v3
  (S4 no) and under v2.

### Not reached (quick check)

- People: authors of NetOps and The Agent Knew not swept; the anonymous OpenReview authors
  cannot be.
- Venues: OpenReview searched only for ICLR 2027 main-track submissions; workshops not
  searched. Google Scholar not run.
- openalex:W7203536155 ("Predicting an AI Agent's Next Action From Its Internal State Before It
  Acts") has no abstract or reachable text; judged from its title.
- Blogs and forums (LessWrong, Alignment Forum, lab pages) not searched.
