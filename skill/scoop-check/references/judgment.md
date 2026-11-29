# Judgment lessons (each one cost something to learn)

**A description read off a search snippet is not a verified citation.** In an earlier
project three papers were misread from snippets, and one false scoop verdict closed a
question that was open. Verdicts come from methods sections.

**The asymmetry.** Shelving needs stronger evidence than proceeding. An unverified match is
grounds to verify, never to shelve. "Same question" needs all four slots, each with a
methods quote, plus a second read. (Source: research-writing skill, "Positioning claims".)

**A grid cell is coarser than a scoop.** "Nobody works on X" is a field-map claim; a scoop
happens at the level of the specific variable or question. Write the claim at that level.

**Slots describe the question, not design quality.** Counterfactual checks, distractors and
better baselines go in positioning. A weaker version of the same question still matches.

**Same experiment.** Slots matched in different experiments of one paper are overlaps.

**Boundaries drawn with candidates in view must be flagged.** When a line in a slot is
written after reading the paper it excludes, record that next to the line. Twice in the
first case this happened; one of those lines was later reversed by the owner and turned the
verdict from "open" to "taken".

**Boundary calls belong to the owner.** When a verdict turns on how a slot is read, give
the owner one plain question per call, with the consequence of each answer, and record
their words. Do not settle it yourself and report the result.

**A same-reader second read is not independent.** Say so. Options: the owner decides; a
fresh agent given only the claim and the methods sections (not your verdicts); the advisors.

**Restate around what the matching paper cannot do, and check that the restatement is worth
doing, not just narrower.** A narrowing that only dodges a paper fails the owner's own
test ("would it still matter if my vision vanished?"). Good restatements turn the matching
paper into a baseline.

**Comparison claims need a conservative rule.** If the restated claim is "X compared with
Y", a paper that does X alone still counts as a match when adding Y is cheap.

**Light reads can only rule out.** Abstract-level screens never produce a match; anything
that might be one goes to a methods read.

**State the bars the work must beat.** Search often turns up trivial baselines (e.g. "always
name the last step" was right 67–96% of the time on one benchmark family). Put them in the
positioning statement.

**Recall and verdicts are separate jobs.** Subagents may run recall with logged queries and
verbatim abstract quotes, and must not judge scoop. Verdicts are done by one reader at
methods level. Tell recall agents where to write; if a write is blocked, do not route
around the block — ask the user.

**A correction is a claim too, and it has a version.** In the second backtest the
project's own note said RippleBench "advertises no such pluggability". Every version of the
paper names graph path length as a possible distance, and v2 and v3 say so outright. The
note was trusted because it was a correction. Check a note about what a paper says the way
you check the paper: one quoted sentence, and the version it came from. When a verdict
turns on one sentence, grep the first version too (`scope grep <id>v1`); revisions add
and remove claims.

**Found is not judged.** In the same backtest MQuAKE, a benchmark built on the claim's exact
variable (hop count), was in the knowledge base and never judged. Its title did not match
the screen used at the time. Retrieval was not the weak point; screening what was already
stored was. Before closing, screen the unjudged hits again with the object's terms and the
variable's synonyms.

## From the second full use: destructive agent actions (2026-11-29)

**Someone else's map is a set of unchecked claims.** The direction arrived from a chat
session with a map of what was done and open, written from search snippets. Looking up its
papers turned up three stored papers that bore on its first stage, two of them absent from
the map. Audited afterwards, 7 of the map's 46 items were wrong or out of date (mostly
"open" and "done" labels), and 16 had never been checked.

**A synthesis can hide the experiment.** Located, Not Secured reported the matched-pair
result (AUROC 0.838 falling to 0.08 under structure matching), but ran no experiments: the
result was its reference [7], Form, Not Granted. Crediting the synthesis would have put the
verdict on the wrong paper. `scope grep <id> --refs` now finds the cited entry.

**A consequence quoted from an abstract can steer the owner's answer.** A boundary question
said that answering "matched pairs" would send The Authorization Direction to positioning,
on the handoff's description of it as a plain detector. Its methods section then said its
conditions use "identical action parameters, so only authorization differs". The answer
did not change the outcome, but the framing was wrong. Say which consequences rest on
abstracts.

**A fresh second reader found what the first missed.** Given only the slots and the paper,
not the first verdict, a fresh agent reached the same "same" on The Agent Knew and found
the score on the twins alone in an appendix (AUROC 0.917 against 0.945–0.949 for text),
which the first read had not. It cost about 80k tokens and a minute and a half. Check its
quotes against the text before recording them.

**Narrowing leaves a trail.** Each version given up was answered by someone's work. Recorded
in a reuse ledger (what it settled, what it released, license, verdict), those papers became
baselines, a validation checklist, a twin-construction recipe and the near-field numbers the
next version is read against. Three of the released repositories had no license file.
