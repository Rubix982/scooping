# Search log — planted-trigger-monitor

Queries and counts are in the knowledge base; `scope report planted-trigger-monitor` writes them to `search-log.generated.md`. Record gaps and coverage passes here.

Quick check, 2026-12-06: 20 keyword queries (17 arXiv, 2 OpenAlex, 1 ACL) plus 8
forward-citation calls (three hit HTTP 429 from Semantic Scholar and were rerun). The arXiv
queries of two words returned 30–165 results, three words 3–158, four words 0–7, consistent
with `references/sources.md`.

Closing screen: `scope hits planted-trigger-monitor --unjudged` with four screens (LLM, GUI,
tool or web; agent; backdoor, trojan, sleeper, poison, organism or implant; probe,
activation, hidden state, residual, SAE, white-box, internal state or neuron). 41 hits; all
judged, most from title and abstract.

## Gaps

- Not reached (quick mode): OpenReview, Google Scholar, sweeps of the nearest papers'
  authors, and blogs and posts. In particular the sleeper-agent probe work cited inside
  several papers as MacDiarmid et al. (2024) was not read; it is a chat model, so S1 would
  fail, but it is the origin of the probe-on-organism design.
- Forward citations of IDEA and AfterGlow returned nothing (both from late Nov–Dec 2026).
- No query targeted text agents in shell or infrastructure benchmarks with a fine-tuned
  trigger and a probe directly (for example "backdoor shell agent probe"); the closing screen
  covered it only through stored results.
