# Search log — agent-permission

Queries and counts are in the knowledge base; `scope report agent-permission` writes them to `search-log.generated.md`. Record gaps and coverage passes here.

## Gaps

Run 2026-12-07 as a literature read (no claim written; stage 3's framing is the owner's to
confirm). Queries 157–187: arXiv keyword searches on overreach, authorization, consent,
underspecified instructions, readouts and same-model monitors; OpenAlex (three queries); the
ACL Anthology (one regex); forward citations of The Agent Knew (2610.17301), Overeager Coding
Agents (2605.18583) and Coding Agents Are Guessing (2607.02294). 28 papers read: 14 full text
(key sentences; one from its repository), 14 abstract. Extraction in `literature.md`.

- When Preference Sounds Like Permission (W7166549120) read from its GitHub repository, which
  the owner pointed to (scumfrog/preference-permission-lab, commit db0a1f5).
- Not fetched by the tool: Approval Is Not Authorization (W7214665750, Zenodo) and AgentAuth
  (W7242455999, OSF).
- Vicentino's control papers (refs [1]–[3], [5], [8] of Located, Not Secured) not read.
- OpenReview, Google Scholar, blogs and forums not searched.
- Many hits from queries 162–164 (about 300 screened) were triaged by title only.

## Quick check of claim v1 (2026-12-07)

Queries 188–207: arXiv on judgment–action gaps, probes transferred from judging to acting,
knowing–doing gaps, self-evaluation readouts, judges distilled into probes; OpenAlex (two);
the ACL Anthology (one regex); forward citations of Says Block, Still Acts (2609.35870; the
first call hit HTTP 429, the retry returned one citer) and of 2611.39420 (none). Closing
screen over all unjudged hits naming a readout and a judgment or permission term: 152 hits,
triaged by title; the plausible ones were judged. 8 verdicts: 4 overlaps, 4 different.

Not reached (quick check): people (authors of Says Block, Still Acts and Felt, Not Granted
not swept), OpenReview, Google Scholar, blogs and forums; the probing-for-deception line
(probes trained in one context and applied in another) was not searched under that name.

## Quick check of claim v2 (2026-12-07)

Queries 317–329: arXiv on probes trained on judge labels, self-labelled and label-free probes,
distilling a judge into a probe, pseudo-labels, introspection probes on agents; OpenAlex (one, no
hits); the ACL Anthology (one regex, no hits). 7 verdicts under v2, all overlaps.

Not reached (quick check): people, OpenReview, Google Scholar, blogs and forums.

## Quick check of claim v3 (2026-12-08)

Queries 330–359: arXiv (long queries first, 330–337, returned almost nothing because every word must
match; rerun short on abstracts, 338–352) on probes and authorization or permission, unseen policies,
held-out violation types, contextual integrity, instruction hierarchy, white-box monitors, deception
probes across settings; OpenAlex (353, 354, 358); the ACL Anthology (355, one regex); forward
citations of The Agent Knew (356: 3 citers, all already in the knowledge base); one WebSearch (359)
for an OpenAlex record with no abstract ("Predicting an AI Agent's Next Action From Its Internal
State Before It Acts"), which found a next-action prediction paper, not permission; left unjudged.
Closing screen over queries 330–358 (agent, readout, and a held-out or transfer term): 28 unjudged
hits, triaged by title and three abstracts; three judged (light, overlaps), the rest benchmarks or
unrelated. 9 verdicts under v3, all overlaps; the Zenodo papers read from the PDFs in `notes/`.

Not reached (quick check): people (authors of The Agent Knew and the Zenodo series), OpenReview,
Google Scholar, blogs and forums.

## Quick check of claim v4 (2026-12-08)

Queries 360–370: arXiv on felt authorization, agents that believe they are authorized, unknowing
violations, overreach probes, probes against LLM judges and the same model as judge, implicit
authorization, monitor misses; forward citations of Pre-Crime (369, none); OpenAlex (370, none).
Closing screen over queries 360–370 (agent, readout, permission or judge term): 50 unjudged hits,
triaged by title, none about a readout on oversteps; three abstracts read, two judged (light). 8
verdicts under v4, all overlaps, six re-judged from the v3 reads.

Not reached (quick check): people, OpenReview, Google Scholar, blogs and forums.
