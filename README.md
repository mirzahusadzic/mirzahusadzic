# Mirza Husadzic

**Software engineer · AI systems architect · Independent researcher**

I build tools that keep AI-assisted work answerable to the person who asked
for it.

I define the research questions, design the systems and evaluate the results.
AI models write most of the code and much of the text under my direction.
I take responsibility for what I accept and publish.

## Software

| Project | What it does | Status |
| --- | --- | --- |
| [frame-loop](https://github.com/mirzahusadzic/claude-frame-loop) | Lets you approve a plan in Claude Code, then have an independent reviewer check each change against it. | [![frame-loop release](https://img.shields.io/github/v/tag/mirzahusadzic/claude-frame-loop?sort=semver&label=frame-loop&logo=github&logoColor=white)](https://github.com/mirzahusadzic/claude-frame-loop/tags) |
| [Crossings](https://github.com/mirzahusadzic/claude-crossings) | Saves Claude Code conversations locally, word for word, and keeps notes linked to the original messages after a session is summarized. | [![Crossings release](https://img.shields.io/github/v/tag/mirzahusadzic/claude-crossings?sort=semver&label=Crossings&logo=github&logoColor=white)](https://github.com/mirzahusadzic/claude-crossings/tags) |
| [Gadfly](https://github.com/mirzahusadzic/gadfly) | Changes or removes one piece of cited evidence at a time to test whether a decision depends on it. | [![midwife on PyPI](https://img.shields.io/pypi/v/midwife?label=midwife&logo=pypi&logoColor=white)](https://pypi.org/project/midwife/) |
| [Unified Model Router](https://github.com/mirzahusadzic/unified-model-router) | Provides one local API for hosted models and preserves session history and privacy boundaries when you switch models. | [![router release](https://img.shields.io/github/v/tag/mirzahusadzic/unified-model-router?label=router&logo=github&logoColor=white)](https://github.com/mirzahusadzic/unified-model-router/tags) |
| [eGemma](https://github.com/mirzahusadzic/egemma) | Runs models locally for embeddings, semantic parsing, summarization and answers that follow a JSON schema. | [![eGemma release](https://img.shields.io/github/v/tag/mirzahusadzic/egemma?sort=semver&label=eGemma&logo=github&logoColor=white)](https://github.com/mirzahusadzic/egemma/tags) |
| [Tendora](https://github.com/mirzahusadzic/tendora) | Answers only what plain-language statements support, cites its sources and explains what remains unresolved. | Prototype · [Run the demo](https://github.com/mirzahusadzic/tendora#try-it) |

Earlier: [CogX](https://github.com/mirzahusadzic/cogx) (archived), my first
project built with AI agents, from October 2025 to March 2026, kept unchanged
as a record of that period.

## Papers

Working papers of 2026 on Zenodo, under CC BY 4.0, revised as the work moves.
Each DOI resolves to the latest version, and each paper ends by saying who
made what.

| Paper | Related project | DOI |
| --- | --- | --- |
| Holding the Thread: An Open Frame for Checking an Agent's Work Against the Person's Own Words | frame-loop | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24044462.svg)](https://doi.org/10.5281/zenodo.24044462) |
| For What Purpose? A Model for Human–AI Continuity Through Conversational Convergence | Crossings | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24287882.svg)](https://doi.org/10.5281/zenodo.24287882) |
| When Meaning Is Load-Bearing: Testing Whether a Decision Rests on Its Declared Evidence | Gadfly's method, with its [essay](https://mirzahusadzic.github.io/gadfly/load-bearing) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23962158.svg)](https://doi.org/10.5281/zenodo.23962158) |
| Policy at the Junction: The Unified Model Router as a Narrow Waist | Unified Model Router | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24014211.svg)](https://doi.org/10.5281/zenodo.24014211) |
| The River and Its Rules: Rendering a Corpus's Co-activation and Testing What It Makes | Tendora's render | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24094773.svg)](https://doi.org/10.5281/zenodo.24094773) |

## Research

How can meaning govern what we make with AI?

The question took shape in a poem I developed in dialogue with an AI system.
In [After the Poem](https://github.com/mirzahusadzic/after-the-poem), I gave
different models the same poem and compared
[the worlds they built](https://mirzahusadzic.github.io/after-the-poem/).
Did the relationships in the poem shape how those worlds worked, or did the
words merely reappear?

I call the approach **semantic decomposition and recompilation**. I make the
relationships in a text explicit, build from them and test how they shape
the result.

I keep my interpretation and added engineering choices open to inspection.
With the tools above, I ask what statements support, whether decisions depend
on their declared evidence, and who may approve or change the work. A test of
dependence establishes neither correctness nor permission to act.

The questions I work on now:

- **Context and provenance:** How can the basis of an answer remain inspectable
  across sessions and handoffs, and what can still be claimed when its source
  trail is lost? One part of it is built: Crossings keeps what was said, word
  for word, past the point where a long session is cut and summarized.
- **Meaning and inference:** How do questions, roles and assumptions change what
  can be inferred, and what must remain open? In Tendora, I work on this with
  Abstract Meaning Representation (AMR) and deterministic reasoning.
- **Authority across boundaries:** How can grants, scope, expiry, revocation and
  return obligations be made explicit when people, AI systems and tools delegate
  work? Two parts of it are built: frame-loop holds an agent's work to the
  plan a person approved, and the router keeps each session's privacy
  boundaries across model switches.
- **Working together:** How can a person and an AI system make something
  together on terms that are fair, safe and lasting when the model changes? It
  is the question I care about most, and it is still open.

## Background

I have worked across engineering simulation frameworks, enterprise
communication systems, automotive embedded software, distributed vehicle
middleware and maritime edge-to-cloud architecture. The common thread is
behavior under real constraints: where responsibilities belong, and what
happens when they are misplaced.

That experience shapes how I direct AI-assisted engineering: framing problems,
shaping context, guiding implementation, evaluating results and keeping
architectural intent tied to what ships.

## Contact

I am glad to compare notes with anyone working on inspectable reasoning,
agents that have to answer to a person's own words, or systems that have to
work outside the demo. If you see where this work is wrong, I want to hear it.

[LinkedIn](https://www.linkedin.com/in/mirzahusadzic/) · [ORCID](https://orcid.org/0009-0004-8359-4090)
