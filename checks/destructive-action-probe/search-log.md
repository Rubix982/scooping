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
