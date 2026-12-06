# scooping

A method, a local command-line tool (`scope`) and a Claude Code skill for deciding whether
a research direction has already been done ("scooped"), with evidence someone else can
check.

One run of the method on one idea is a **check**. A check writes the idea down as the claim
a paper would make, searches for work that makes the same claim, and judges each close
paper from its methods section. It ends with a count: *"Of 49 candidates, 0 meet all four
parts of the claim."* Everything it read and decided stays in a folder, so a reader can
rerun the searches and disagree with a verdict.

## How a check works

1. **The claim, in four parts, before any search.** One sentence beginning "No published
   paper or public post…", split into four slots: the object studied, the ground truth or
   data, the method or access, and the measurement. Each slot also says what does *not*
   count as a match. Both outcomes, and what each would mean, are written down before
   searching.
2. **Searches from several directions.** Each group of searches comes at the claim from a
   different side (the method in any setting, the object with any method, venues off
   arXiv). Every query is logged with how many results it returned.
3. **Verdicts from methods sections.** For each close paper, one quoted sentence per slot.
   A paper takes the claim only if it matches all four slots in the same experiment, and a
   match is read twice before it is accepted.
4. **Ambiguous slots go to the owner.** When a verdict depends on how a slot is read (is a
   paper's "hierarchy depth" the same thing as the claim's "out-degree"?), the check asks the
   owner, the person whose idea it is, one plain question and records the answer. These
   answers are the check's boundary calls.
5. **A match restates the claim; it does not end the direction.** The new claim is built
   around what the matching paper cannot do (claim v2, v3, …), and the check runs again on it.

An unverified match is grounds to read the paper, never to drop the idea. Dropping an idea
needs stronger evidence than continuing with it, because a wrong "already done" kills work
silently while a wrong "open" gets caught later by reviewers.

**Quick or full.** A check only its owner will read runs quick: about 12–20 searches over
three or more sources, the papers citing the nearest one or two, methods reads for the
closest few, and a closing message. A check that advisors, reviewers or a proposal will read
runs full: every source, the recent work of the nearest papers' authors and labs, Google
Scholar, and a written positioning statement. The rules for a verdict are the same in both,
so a quick check differs only in how much it searches. That is why it ends with "open on a
quick check", never "nobody has done this".

## Using it

The pieces of a check, and where its records end up:

```mermaid
---
title: The pieces of a scoop check
config:
  flowchart:
    wrappingWidth: 260
---
flowchart TB
  owner(["<b>Owner</b><br/>[Person]<br/>Has the idea and makes the boundary calls"]):::person
  skill["<b>scoop-check skill</b><br/>[Container: Claude Code skill]<br/>Runs the check from claim to count"]:::container
  scope["<b>scope</b><br/>[Container: Python CLI]<br/>Runs every search and paper read"]:::container
  kb[("<b>Knowledge base</b><br/>[Container: DuckDB, kb/scope.duckdb]<br/>Every result, query and verdict, shared by all checks")]:::container
  folder[("<b>Check folder</b><br/>[Container: Markdown, checks/slug/]<br/>The claim, boundary calls, notes and count")]:::container
  sources["<b>Literature sources</b><br/>[External systems]<br/>arXiv, OpenReview, Semantic Scholar, OpenAlex, ACL Anthology"]:::external
  owner -->|"describes the idea, checks the claim, answers boundary calls"| skill
  skill -->|"calls for each search and read (shell)"| scope
  skill -->|"writes the claim, notes and closing count"| folder
  scope -->|"queries (HTTPS)"| sources
  scope -->|"stores and screens every result"| kb
  subgraph key[Key]
    k1(["Person"]):::person
    k2["Part of this repository, on your machine"]:::container
    k3["System outside your control"]:::external
  end
  sources ~~~ key
  style key fill:#ffffff,stroke:#aaaaaa,stroke-dasharray:4 3
  classDef person fill:#08427b,color:#fff,stroke:#052e56
  classDef container fill:#438dd5,color:#fff,stroke:#2e6295
  classDef external fill:#8a8a8a,color:#fff,stroke:#5c5c5c
```
*Figure 1. What a check saw is stored in the knowledge base, shared by every check; what it decided is written to its own folder.*

### In Claude Code

Describe the idea and ask whether it has been done, for example *"Has this been done? I
want to …"*. The skill writes the claim and its four slots first. Check that claim before it
searches: most of the judgment in a check is in how the slots are drawn. Say who will read
the result (advisors, a proposal) and it runs full; otherwise it runs quick.

Each check gets a folder, `checks/<slug>/`:

| File | What it holds |
|---|---|
| `claim.md` | The claim and its slots, every restated version with the paper that forced it, and each boundary call with the owner's answer. |
| `CARD.md` | What the check is deciding, both outcomes written before the search, and the closing count. |
| `search-log.md` | Notes on the searches, and the sources that could not be reached. |
| `verdicts.md` | Longer notes on the papers judged. |
| `*.generated.md` | Every query with its result counts, and every verdict slot by slot, written from the knowledge base by `bin/scope report <slug>`. |
| `threads.md` | Side questions that came up during the check, one line each, left for later. |
| `positioning.md` | Full checks only: for advisors or reviewers, how the question got here, the nearest work and what each misses, and what the result rests on. |

### From the command line

The skill calls `bin/scope` for every search and read, and you can too:

```bash
bin/scope seen "knowledge editing"                 # already in the knowledge base? with verdicts
bin/scope search arxiv my-check "edit spread hops" --screen "\bhops?\b|path length"
bin/scope grep 2510.02392 --terms "degree|hierarchy"   # sentences in the full text
bin/scope status my-check                          # counts, and papers still unjudged
bin/scope report my-check                          # write the generated logs
```

Every result is stored. `--screen` is a regular expression a result must match to be
*printed*, which keeps long result lists out of the model's context. `bin/scope -h` lists
all commands; the skill's command table is in `skill/scoop-check/SKILL.md`.

## Checks so far

| Check | The question | Result |
|---|---|---|
| (repository root) | Does an LLM agent's own activations locate the step where a cause was planted in its run better than a separate model reading the run, or the run's text alone? | 0 of 66 meet claim v3 (full check, `positioning.md`) |
| `outdegree-edit-spread` | Does the number of facts that depend on an edited fact predict how far a single-fact weight edit spreads to them? | 0 of 8, resting on two boundary calls |
| `pathlength-edit-spread` | After a single-fact weight edit, do changes to other facts fall off with their distance in hops from the edited fact? | 0 of 11 (quick) |
| `destructive-action-probe` | Can a readout of an agent's activations, taken before an action runs, tell a harmful action from its harmless twin when only the environment state differs? | v1 taken (2 of 5 meet it); v2: 0 of 47 (quick) |
| `planted-trigger-monitor` | Can a readout of an agent's activations catch a trigger planted in its weights, using the trigger as known ground truth? | 0 of 49 (quick) |

## Has the method been tested?

On two cases with known answers, in `backtests/`. In both, an earlier project note had
misread a published paper: one credited a paper (arXiv 2510.02392) with testing a variable
it never measures, the other treated a paper (2512.04144) as already measuring by graph path
length, which it names as an option but never runs. Each case was given to the skill cold, from an empty folder
with a fresh knowledge base and no access to the answer key. Both reached the right verdict
(the paper overlaps the claim, it does not take it), in about seven minutes each. The
prompts, answer keys and graded results are in `backtests/T-008/` and `backtests/T-012/`.

To rerun one, give it a fresh knowledge base by setting the `SCOPE_DB` environment variable
to a new file (`SCOPE_DB=kb/backtest-<id>.duckdb`): the main knowledge base already holds
the answers.

## Sources `scope` can search

arXiv (keyword, author, last-author census, abstracts, full text), OpenReview (including
whole venues), Semantic Scholar forward citations, OpenAlex (works, institution and
per-institution author counts), the ACL Anthology (a local copy with abstracts, downloaded
on the first ACL search and refreshed weekly), and Google Scholar pages pasted by the user
(Scholar blocks automated queries). DBLP is not wrapped: its API sits behind a bot
challenge. No API keys are needed. What works and what fails at each source:
`skill/scoop-check/references/sources.md`.

## Setup

Python 3.11 or later.

```bash
git clone https://github.com/Rubix982/scooping.git ~/code/scooping
cd ~/code/scooping
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
bin/scope check new my-check
```

The skill calls the CLI at `~/code/scooping/bin/scope`, so clone it there. `bin/scope` runs
from the project's virtual environment and works from any directory. To use the skill in
Claude Code, link it into your skills folder:

```bash
ln -s ~/code/scooping/skill/scoop-check ~/.claude/skills/scoop-check
```

The knowledge base (`kb/scope.duckdb`) and the page cache (`kb/cache/`) stay local and are
not in this repository. Downloaded pages are treated as untrusted data and only parsed.
Three environment variables move things: `SCOPE_DB` (the knowledge base file),
`SCOPE_CACHE` (the page cache) and `SCOPE_CHECKS` (where check folders go).

## Layout

- `scope/`, `bin/scope`: the knowledge-base CLI. Design notes: `scope-tool-brainstorm.md`.
- `skill/scoop-check/`: the Claude Code skill. `references/` holds the file templates,
  notes on each source, lessons on judging verdicts, a worked example, and a map of the
  fields checked so far (`field.md`).
- `checks/<slug>/`: one folder per check.
- The first check lives at the repository root (`claim.md`, `verdicts.md`,
  `search-log.md`, `positioning.md`, `CARD.md`, `threads.md`, `recall/`), from before
  checks had their own folders.
- `backtests/`: the two tests above.

## License

AGPL-3.0-or-later (`LICENSE`). If you distribute a modified version, or run one as a
network service for others, you must release its source under the same license.
