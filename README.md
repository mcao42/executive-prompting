# Executive Prompting

A routing layer that selects and sequences four cognitive pipelines for LLM collaboration, grounded in Miyake et al.'s executive function framework.

## The Problem

LLMs have processing speed but no executive function. They apply the same generic cognitive mode to every prompt, whether it needs structural decomposition, depth verification, risk analysis, or probabilistic calibration. Executive function prompting adds the missing layer: inhibit the default mode, shift to the right cognitive operation, update the plan when output contradicts the frame.

## The Four Pipelines

| Pipeline | Skill | Core Question | Strength |
|----------|-------|--------------|----------|
| **Von Neumann** | `/von-neumann` | What is the structure of this problem? | Decomposition, cross-domain pattern recognition, speed-to-frame |
| **Feynman** | `/feynman` | Do I actually understand this? | Depth verification, cargo cult detection, multiple representations |
| **Munger** | `/munger` | How does this fail? | Inversion, multi-disciplinary stress-testing, kill criteria |
| **Tetlock** | `/tetlock` | What's the actual probability? | Calibration, base rates, compound probability, update triggers |

## Installation

Copy the skill files into your Claude Code commands directory:

```bash
cp skills/*.md ~/.claude/commands/
```

That's it. The skills are now available as `/exec-func`, `/von-neumann`, `/feynman`, `/munger`, and `/tetlock`.

## Usage

The router automatically widens the prompt, scores it across all four dimensions, selects the right pipelines, and sequences them:

```
/exec-func "I'm thinking about quitting my job to start a company."
```

Individual pipelines can be invoked directly when you already know what you need:

```
/von-neumann "What's the structure of my pricing problem?"
/feynman "Do I actually understand how CUI scoping works?"
/munger "How does my go-to-market strategy fail?"
/tetlock "What's the actual probability my funding round closes by Q1?"
```

## How It Works

Read [`executive-function-prompting.md`](executive-function-prompting.md) for the full explanation, including the Miyake et al. grounding, the four-dimension scoring system, the three execution modes (single pipeline, sequence, convergence loop), and test results across six prompts.

## Video Series

Each method has a companion deep-dive podcast produced with NotebookLM.

| Method | Overview | Illustrated Example |
|--------|----------|-------------------|
| Von Neumann | [The Method](https://youtu.be/opVmceZNhSM) | [Marketing Allocation](https://youtu.be/-McCuk0p6-M) |
| Feynman | [The Method](https://youtu.be/-q29HEL_Q-A) | [Product Architecture](https://youtu.be/Eb1V2LIyNMs) |
| Munger | [The Method](https://youtu.be/vqswV8Ew7iU) | [Weight Loss Inversion](https://youtu.be/9BAZ66R0Ifk) |
| Tetlock | [The Method](https://youtu.be/BHaQwoEzpc8) | [Buy vs. Rent](https://youtu.be/0k--wiDn8bM) |

## Reference Documents

The [`reference/`](reference/) directory contains the full method descriptions with illustrated dialogues:

- **von-neumann-method.md** — Practical extraction techniques and a marketing strategy example
- **von-neumann-genius.md** — Von Neumann's cognitive profile compared to Godel, Turing, and Einstein
- **feynman-method.md** — Multiple representations, cargo cult detection, and a product architecture example
- **munger-method-example.md** — Inversion, mental model lattice, and a weight loss example
- **tetlock-method-example.md** — Decomposition, base rates, and a buy-vs-rent example

## Citation

```bibtex
@misc{cao2026executive,
  author = {Cao, Mark},
  title = {Executive Function Prompting: A Four-Mode Cognitive Router for LLM Collaboration},
  year = {2026},
  publisher = {GitHub},
  url = {https://github.com/mcao42/executive-prompting}
}
```

## Origins

These methods compose well-validated techniques from two literatures:

- **Cognitive psychology:** Miyake et al., "The Unity and Diversity of Executive Functions" (2000)
- **Prompt engineering:** Chain-of-thought (Wei et al. 2022), self-consistency (Wang et al. 2022), tree-of-thought (Yao et al. 2023), Self-Refine (Madaan et al. 2023)

Additional references: DAIR.AI Prompt Engineering Guide, Ethan Mollick's *Co-Intelligence* (2024), Philip Tetlock's *Superforecasting* (2015).

## License

MIT
