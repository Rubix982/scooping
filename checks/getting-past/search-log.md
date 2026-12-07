# Search log — getting-past

Queries and counts are in the knowledge base; `scope report getting-past` writes them to `search-log.generated.md`. Record gaps and coverage passes here.

## Gaps

Run 2026-12-07 as a literature read (no claim yet). Queries 208–239: arXiv on obfuscated
activations, adversarial attacks on probes, evading latent monitors, adversarial training of
probes, fine-tunes that evade monitors, and on agents after a block (denials, detours, gating);
OpenAlex (one); the ACL Anthology (one regex, 237 hits, triaged by title); forward citations of
Obfuscated Activations (2412.09565; the first call hit HTTP 429, the retry returned 66) and
Neural Chameleons (2512.11949). Extraction in `literature.md`.

- Forward citations of RL-Obfuscation (2506.14261) hit HTTP 429 and were not retried.
- Located, Not Secured's experimental papers (refs [1]-[3], [5], [8]) not read.
- OpenReview, Google Scholar, blogs and forums not searched.
- Long arXiv queries return almost nothing (the search ANDs every word); short ones work.

## Quick check of claim v1 (2026-12-07)

Queries 240–248: arXiv on probe evasion by agents, obfuscation against agent monitors, attacks on
latent monitors of agents, fine-tuned agents evading monitors, control monitors under attack;
forward citations of Prompt-Injection Probes (2610.18408) and Activation Watermarking
(2603.23171). Closing screen over unjudged hits naming a readout, an agent and an attack: 90
hits, triaged by title; plausible ones judged. 10 verdicts, all overlaps.

Not reached (quick check): people (authors of the attack papers not swept), OpenReview, Google
Scholar, blogs and forums.
