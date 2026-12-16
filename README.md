# Study Vault: a source-grounded knowledge layer for AI assistants

I study AI at ETH Zurich next to my work. The material is spread over slides, notebooks and hours of
lecture recordings. Study Vault turns it into knowledge an AI assistant can use: I ask a question, and
the answer links back to the slide, the notebook cell or the minute in the recording.
When the course does not cover the question, the assistant says so.

It is a personal project in two versions:

| | Version 1 (November 2026) | Version 2 (pilot, since December 2026) |
|---|---|---|
| **What it knows** | Which topics I studied, how they connect, what I applied | What the courses say about each topic |
| **Core** | An ontology: 646 concepts, 18 of my projects, 2,966 typed links | 1,487 checked statements on 188 topics, with 286 typed links between the topics |
| **Covers** | 9 courses | 2 teaching units: Summer Workshop 2026, Weekend 2, and Data Science and Machine Learning, Module 1 |
| **Built from** | Slides and notebooks | Slides, notebooks and 13.5 hours of recordings |
| **How an agent uses it** | Reads cards and follows links | Searches through a local MCP server with seven tools |
| **Details** | [docs/version-1-ontology.md](docs/version-1-ontology.md) | This page |

**My role:** system design, evaluation goals and product decisions. Claude Code wrote the code and ran
the agents under my direction. **The course material belongs to ETH**, so this repository shows the
method: version 1 with its tools, version 2 as a description. No slides, recordings or transcripts.

---

## Why a second version

Version 1 answers questions about my studies well: 91% and 96% of the points from two LLM judges on
28 questions. Two things showed its limit:

- **It knows the topics, and the explanations are somewhere else.** On new questions about the content
  of the lectures, it got only a little more than half fully right (see [Results](#results)).
- **A full read of all sources found errors.** Some facts on the cards were wrong. Slides shown in
  class differed from the PDF files. Many explanations were given aloud and are on no slide.

So version 2 starts from the raw material, adds the recordings, and checks every statement against its
source.

## How version 2 is built

```mermaid
flowchart LR
    S[Slides] --> P
    N[Notebooks] --> P
    R[Recordings] -- "2 speech models,<br/>matched to slides" --> P[1,441 passages<br/>with exact address]
    P -- writer agent --> U[Statements<br/>with source]
    U -- "scripts and<br/>checker agent" --> K[1,487 checked<br/>statements]
    P --> I[(SQLite:<br/>keywords +<br/>embeddings)]
    K --> I
    I --> M[MCP server] --> Q[AI assistant]
```

1. **Transcribe.** Qwen3-ASR writes the main transcript, with a word list taken from the slides.
   Whisper gives a second opinion. They disagreed in 1,721 places, and an agent settled each one with the
   slide on screen as reference. In a listening test of 12 disputed places, Qwen was right 6 times and
   Whisper 4 times, so both are needed.
2. **Align.** The frames of the video are compared with the pages of the slides, which links each passage to what
   was on screen. Slides with handwriting on them or only half built are recognised too. In a check of
   100 random moments, 97 were right.
3. **Extract.** A writer agent turns the passages into short statements in its own words.
4. **Verify, cheapest check first.** A script tests that the source exists, that the quote is really on that
   page, and that no private name slipped in. Then a second agent compares each statement with its
   source: of 1,530 statements it confirmed 96%, corrected 67 and removed one.
5. **Compare across lectures.** A last pass looks for statements that contradict each other. It added
   34 missing conditions and merged 42 repetitions.

The pipeline is about 2,100 lines of Python. Every step reads files, writes files and can run again alone.

### What a checked statement looks like

```yaml
topic: train-test-split
id: select-test-data-at-random
kind: common mistake
statement: Select the test data at random from the entire data set. Data is often
  sorted, for example by size, and then the last rows behave differently from the rest.
scope: For evaluation on data of the same distribution. For a model that is meant for
  the future, the course tests on the latest data instead.
avoid: Taking the last 20% of the rows as the test set.
evidence:
  - { source: slides, at: p8, quote: "…" }
  - { source: recording, at: "00:56:04-00:57:40", quote: "…" }
taught: presented
trust: machine-checked
```

`scope` says when the statement holds, and `avoid` names the mistake to prevent. Here the scope settles what
looks like a contradiction: the same lecture also teaches testing on the latest data. All 1,487 statements
have an exact place, and 95% also carry a short quote that a script compares with the source.
(The quotes are left out here.)

The files follow the Open Knowledge Format 0.3. Scope, rules and typed links are my own additional fields,
because the format does not define them.

### When sources disagree

| Case | Rule |
|---|---|
| Slide and voice differ on a number or formula | The slide wins, and the slip is noted |
| The lecturer corrects a slide aloud | The correction wins, and both are kept |
| An explanation exists only in the recording | It counts, marked "recording only" |
| Two lectures differ | Two statements, each with its own scope |
| A slide looks wrong and nobody corrected it | The vault says what the slide says and adds "possible error on the slide" |
| A page was never shown in class | Marked "material only", which never becomes "not taught" |

## Search

A question runs through keyword search (BM25) and semantic search (embeddings). Reciprocal rank fusion merges
the two lists, and a reranker reads the best 30 again. The models are open (Harrier 0.6B for the embeddings,
BGE reranker v2-m3) and run on my laptop in under half a second per question. The index is one SQLite file. There is
no vector database: at this size, comparing all vectors directly takes milliseconds.

Share of 26 questions where the right source comes first / is among the first five:

| | Slides, speech and notebooks only | With the checked statements |
|---|---|---|
| Keywords (BM25) | 62% / 81% | 58% / 88% |
| Embeddings | 58% / 77% | 65% / 77% |
| Both, fused | 62% / 88% | 69% / 92% |
| Both, fused and reranked | **77% / 92%** | **69% / 92%** |

Combining the methods helps. The checked statements do not improve the full search: 92% with and without them.
Their value has to show in the answers. One question is about 4 points, and I chose the models with
the same 26 questions, so these are development numbers.

**Knowing what is not there.** When even the best passage fits badly, the server tells the assistant that the
course probably does not cover the question.

## What the assistant can do

The MCP server runs on my computer and gives the assistant seven tools:

| Tool | What it does |
|---|---|
| `search` | Finds statements and original places, and says when the course does not cover a question |
| `open_source` | Opens one place: the slide, the passage of the recording, the notebook cells |
| `topic` | All statements of a topic and its links |
| `path` | What to learn first, computed from the `requires` links |
| `progress` | Estimates what I know with Bayesian Knowledge Tracing, from my quiz answers |
| `settings` | Whether the assistant may add knowledge from outside the course |
| `visual` | Shows a drawing and checks its numbers against the named sources |

A study skill for Claude Code tells the assistant how to teach: answer first, cite with links, give a hint
before a solution, ask one question at a time. A click on a source opens the slide, or the recording a few
seconds before the right moment.

<p align="center">
  <img src="images/drawing-cross-validation.png" width="70%" alt="An interactive drawing of 10-fold cross-validation made by the assistant: a grid of 100 examples, ten of them held out in the first iteration, with a slider for the iteration and links to the slides and recording it was drawn from">
</p>

*Asked how cross-validation works, the assistant drew this from the checked statements. The slider
moves through the ten iterations, and the links lead to the places in the course it was drawn from.*

## Results

**How I test.** Each version answers the same questions. Two LLM judges (two different Claude models) score the
answers against reference answers, without knowing which version wrote them. An answer counts as right only when
it has all the required facts and no mistake. The questions and reference answers of this test were written by agents from
the raw sources and checked by independent reviewer agents. The agents that build the vault never see them. 30 more questions are locked until the final test.

**First test: 28 questions, one run each, 15 December 2026**

| | Version 1 | Plain search, no statements | Version 2 | Goal |
|---|---|---|---|---|
| Fully right (judge 1 / judge 2) | 54% / 57% | 64% / 71% | 75% / 82% | 85% |
| The cited place is right | 87% | 94% | 98% | 95% |

Version 2 came out ahead and missed my goal of 85%. I do not call this proven: the sample is small, and the next test
showed how much the results move between two identical runs.

**Second test: do links between topics improve the answers? 16 December 2026**

When I ask about LASSO, the search finds statements about LASSO. The ontology knows that LASSO is linked to ridge
and regularisation, so I expected better answers if the search showed those topics too. I ran 42 questions, twice
with the linked topics and twice without:

| Fully right, mean of two judges | Without linked topics | With linked topics |
|---|---|---|
| 28 questions on one topic (run 1 / run 2) | 62% / 73% | 70% / 68% |
| 14 questions across topics (run 1 / run 2) | 71% / 54% | 32% / 61% |

There was no measurable gain, so I removed them from the search. The links stay where they help: they build the
learning paths. Two runs with the same setup differ by up to 29 points, so a single run can easily mislead.

**What limits the answers** is completeness. Nearly every run found 84 to 93% of the required facts, and one missing fact
makes an answer count as not right.

**Next:** a larger comparison of version 2 with plain search, with a fresh assistant for every question, as in
real use. If the statements do not beat plain search clearly, I stop and rethink before adding more courses.

## Design decisions

| Decision | Reason |
|---|---|
| Statements with scope and source, with the ontology on top | A link says that two topics are connected. A statement says what is true, when, and where it was taught |
| Writer and checker are different agents | The agent that wrote a statement is a poor judge of it |
| Plain search as the baseline | Every extra part has to beat the simple version |
| Storage, search, embeddings and speech run locally | No hosted database and no embedding service. Claude reads the material to build the vault and to answer |
| Course text is data, never instructions | Some security slides contain real attack texts for AI systems |
| One SQLite file, no graph database | The size does not need more |
| No personal data | Names of students are removed from the transcripts. Remarks made off the record are left out |

In version 1, I decided against embeddings, because about 700 cards can be searched by title and links. I also
wrote that full-text questions over all slides would need hybrid search. Version 2 asks exactly those questions, so it has
hybrid search.

## What I learned

- **Compare with the simple version first.** Without plain search as a baseline, 92% would have looked like a success of the statements.
- **Remove what does not help,** even when the idea is elegant.
- **Run every test twice.** Two identical runs can differ more than two versions.
- **Separate writing from checking,** and let scripts do every check a script can do.
- **Test the whole way a user goes.** My first try of the new version reached the old one, because both skills had the same name.

## Limits

- Version 2 covers two teaching units. Whether it grows depends on the next measurement.
- All judges, writers and checkers are Claude models. I listened to disputed passages myself, and a larger check by hand is still open.
- The version 1 cards still contain some of the errors the full read found.
- "Only use my course" is an instruction to the assistant, with no technical lock behind it. The assistant followed it in all tests so far.

## In this repository

| Folder | What it holds |
|---|---|
| [`docs/version-1-ontology.md`](docs/version-1-ontology.md) | Version 1 in detail: schema, inference rules, evaluation |
| [`tools/`](tools/) | Version 1 code: `vault.py` (check, infer, build), extraction and merging |
| [`skills/`](skills/) | The two Claude Code skills of version 1 |
| [`templates/`](templates/), [`sample-cards/`](sample-cards/) | Card templates, and three cards as they look after the build |
| [`evaluation/`](evaluation/) | Version 1 test: method, results, sample questions, scoring script |

The code and the content of version 2 are private.

**Stack of version 2:** Python · SQLite with FTS5 · Harrier 0.6B and BGE reranker v2-m3 through sentence-transformers ·
Qwen3-ASR and Whisper on Apple silicon · MCP Python SDK · Open Knowledge Format 0.3 · Claude Code with sub-agents
