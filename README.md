# The Layers of AI Systems
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24821184.svg)](https://doi.org/10.5281/zenodo.24821184)

**Agent = Loop(Model + Harness)**

A map of 40+ building blocks of modern AI systems, from a single model call to a system of agents, organised in seven layers. Read it from the bottom up.

![The Layers of AI Systems v1.0](poster/The-Layers-of-AI-Systems-v1.0-full-6000.jpg)

**Downloads:** [Poster (PDF)](poster/The-Layers-of-AI-Systems-v1.0.pdf) · [Poster (PNG, 6000 px)](poster/The-Layers-of-AI-Systems-v1.0-full-6000.png) · [Schematic overview (PNG)](poster/The-Layers-of-AI-Systems-v1.0-teaser.png)

Version 1.0 · November 2026 · by Daniel Rebhorn · licensed under [CC BY 4.0](LICENSE)

---

## Why this map exists

Every week AI gets a new buzzword: prompt, context, harness, loop and graph engineering, MCP, A2A, RAG, skills, agent swarms. Each makes sense on its own, but how do they fit together?

Within two weeks I came across three approaches to self-improving AI. One changed the model's weights, one its memory, one the scaffolding around it. I wanted a single map where I can read about something new and place it immediately. I couldn't find one, so I drew it.

The map is meant as:
- a way to understand by ordering and drawing,
- a shared language for mixed groups of founders, investors, managers and engineers, so it is clear which layer is being discussed,
- a frame of reference for new developments: *Where does this belong?*

## The layers

| # | Layer | What it is about |
|---|---|---|
| 6 | **Applications** | Where people work: chat, IDE and CLI, desktop apps, background agents, human-in-the-loop |
| 5 | **Multi-Agent** | Several agents as one system: task organisation, coordination, shared state |
| 4 | **Loop** | Who decides the next step, and when it is done: chat, workflow or agent |
| 3 | **Harness** | The runtime around the model: tools and protocols, memory, skills, permissions, control, observability |
| 2 | **Context** | What the model sees: system prompt, context assembly, retrieval/RAG, knowledge graphs, compaction |
| 1 | **Models** | The foundation: reasoning/chat, multimodal, code, embedding, speech and image models, small edge models, world models, computer use |
| 0 | **Infrastructure** | What everything runs on |

**Each layer exists because the one below hits a limit.** A model knows a lot, but nothing about you, so it needs context. Context lets it understand, but not act, so it needs a harness. The harness gives it hands, but only for one step, so it needs a loop. One agent can only do so much, so several work together. And all of it only matters once people can work with it.

## Two more axes

**Engineering staircase:** Prompt → Context → Harness → Loop → Graph Engineering. Each discipline encloses the previous one. It is the same chain of layers, seen from the people who build.

**Levels of intelligence:** Model intelligence (layers 1–2), individual intelligence (layers 3–4), system intelligence (layer 5).

## Deep dives

- **A – Memory:** working, episodic, semantic, personalised and procedural memory; maturity levels of memory management
- **B – Skill lifecycle:** acquisition, artefact, activation, runtime
- **C – Tokens:** input, reasoning and output tokens; context window, cost and latency
- **D – Optimisation & self-improvement:** from fine-tuning to self-improving agents, continual RSI and the outlook on recursive self-improvement
- **E – Risks & guardrails:** risks per layer and the matching safeguards

**Across all layers:** protocols (MCP, A2A, ACP/UCP, AP2), gateways, identity & access, governance, observability & evals.

## Key takeaways

1. The model is only part of the intelligence. A model is only as good as the environment it runs in.
2. Improvement can start on any layer: weights, memory, harness, even infrastructure.
3. For users of closed models, the harness is the realistic lever.
4. Buzzwords come and go, the layers stay.

## Main sources

- Feng et al., *Graph Engineering in the Era of LLM Agents*, arXiv 2608.21156
- Zhou et al., *Externalization in LLM Agents*, arXiv 2604.08224
- Boyu Wang (TrueFoundry), *From Agent Harness to System Intelligence*
- Addy Osmani, *Agent Harness Engineering*
- Agent stack overviews by Letta, O'Reilly Radar, Coding with Roby; shuji-bonji, *AI Agent Architecture*; Digital Applied, *AI Agent Protocol Ecosystem Map 2026*; model types: Turing Post, Bianca Schulz
- Inspiration: Takehi et al., *Sparks of Weight-Space Programming*; Yu et al., *Self-Improvement Memory Enables Continual Recursive Self-Improvement*, arXiv 2611.18856; Fonseca Rivera, *Neuron Persona Library*; Behrouz et al., *Language Models Need Sleep*, arXiv 2606.03979

## Feedback

This is v1.0, my personal map, not the final word. Ideas, corrections and missing building blocks are welcome. Please open an [issue](../../issues) or comment on LinkedIn.

- Article: [Agent = Loop(Model + Harness) – Things I Had to Draw to Understand](https://lnkd.in/p/ee9x_DFz)
- LinkedIn: [linkedin.com/in/danielrebhorn](https://www.linkedin.com/in/danielrebhorn)

## License and citation

© 2026 Daniel Rebhorn. Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). You may share and adapt the map, also commercially, as long as you give appropriate credit.

Suggested credit: *"The Layers of AI Systems" by Daniel Rebhorn, v1.0, CC BY 4.0.*

To cite it, use the "Cite this repository" button on GitHub or the DOI on Zenodo.
