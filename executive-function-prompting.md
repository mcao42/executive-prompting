# Executive Function Prompting: Why Going Fast Isn't Enough

**Author:** Mark Cao
**Date:** March 18, 2026

---

Every conversation about AI productivity is a conversation about speed. Tokens per second. Lines of code generated per hour. Tasks automated per sprint. The implicit model is: the LLM is an engine, and the goal is to make it run faster.

Speed matters. But speed is one dimension of a two-dimensional problem. The other dimension is direction. Going fast in the wrong direction doesn't save time. It wastes it at a higher rate.

What determines direction? Cognitive psychology has a precise answer. In 2000, Miyake et al. published a landmark study identifying three core components of executive function, the set of mental processes that manage goal-directed behavior. The three components are: *inhibition* (suppress the default response), *shifting* (switch between tasks or mental frames), and *updating* (revise working memory as new information arrives). Executive function doesn't do the work. It decides what work to do, inhibits the wrong approach, shifts to the right one, and updates the plan when reality contradicts the model.

LLMs have extraordinary processing speed and essentially zero executive function. They don't inhibit their default mode (generic helpfulness). They don't shift between cognitive operations based on what the problem actually needs. They don't update their approach mid-response when their own output reveals the frame is wrong. They just run.

The gap between what LLMs produce and what they could produce is mostly an executive function gap. Closing it requires building the three Miyake components into the prompting layer itself: inhibit the LLM's generic mode, shift to the cognitive operation that fits the problem, and update the plan when a pipeline's output invalidates the frame.

---

## Four Operations LLMs Actually Excel At

LLMs aren't good at everything. But they're exceptionally good at four specific cognitive operations, each of which maps to the thinking style of a historical figure whose profile is an almost uncanny match for the LLM's strengths in that mode.

### Von Neumann: Structural Decomposition

John von Neumann's genius was speed-to-frame. He could hear a problem described in biology and recognize it as isomorphic to a solved problem in economics before anyone else in the room had finished formulating the question. He maintained a cross-referenced library of solved problems in his head and matched new problems against it instantly. He was willing to be approximately right in ten minutes rather than exactly right in ten months.

LLMs do this natively. They've ingested solutions across every domain and can recognize structural similarities between problems that no single human expert would connect. The Von Neumann operation: give the LLM a problem and ask for the structure before asking for solutions. "What is this problem isomorphic to? What are the independent sub-problems? Which ones are hard?" This produces a fundamentally different output than "what should I do about X?"

The characteristic failure mode matches too: von Neumann occasionally solved an elegant version of a slightly wrong problem. LLMs do this constantly. They'll produce a beautifully structured solution to the problem as they've understood it, which isn't quite the problem you described. The antidote is the same one von Neumann's colleagues used: let it produce the fast structural reframe, then push back on whether it's solving the right problem.

[Video: The Von Neumann Method](https://youtu.be/opVmceZNhSM) | [Illustrated Examples](https://youtu.be/-McCuk0p6-M)

### Feynman: Depth Verification

Richard Feynman's signature move was re-deriving results through multiple independent representations (physical intuition, formal mathematics, diagrams, plain-language stories) and checking where they disagreed. Disagreement meant shallow understanding. His most lasting contribution outside physics was naming cargo cult science: work that has the form of rigor without the substance.

LLMs can generate multiple representations instantly. That's not the useful part. The useful part is using disagreement between representations as a diagnostic. The Feynman operation: take a belief, model, or assumption and pressure-test it from multiple angles. Force the LLM to derive the answer independently without using your framing, then compare its derivation against yours. Where they diverge is where your understanding is shallow, or where the LLM is papering over a gap.

The characteristic failure mode: Feynman occasionally over-simplified, producing dangerously clean answers that compressed away a load-bearing detail. LLMs do this too, they'll give you a beautifully simple explanation that's actually wrong because it dropped a critical constraint to make the story cleaner.

[Video: The Feynman Method](https://youtu.be/-q29HEL_Q-A) | [Illustrated Example](https://youtu.be/Eb1V2LIyNMs)

### Munger: Inversion

Charlie Munger's core technique, borrowed from the mathematician Carl Jacobi: "Invert, always invert." Instead of asking how to succeed, ask how to guarantee failure. The failure paths are more enumerable, more concrete, and more actionable than the success paths. He combined this with a latticework of mental models drawn from psychology, economics, biology, and engineering, running each problem through multiple disciplinary lenses to find what any single lens would miss.

LLMs have this latticework natively. They've ingested the core frameworks of dozens of disciplines. They just don't apply them unprompted. Ask a straightforward question, get a straightforward single-lens answer. But explicitly request inversion and multi-disciplinary analysis, and the LLM produces something qualitatively sharper. Failure has specificity. Success is described in abstractions.

The characteristic failure mode: Munger-style thinking can produce paralysis. Enumerate enough failure modes and everything looks too risky. The antidote is built into the method: after inverting, you filter the results. Risks that are unlikely or survivable don't count. The output is a hardened plan, not a list of fears.

[Video: The Munger Method](https://youtu.be/vqswV8Ew7iU) | [Illustrated Example](https://youtu.be/9BAZ66R0Ifk)

### Tetlock: Calibration

Philip Tetlock's superforecasting research showed that people who decompose predictions into independent factors, assign explicit probabilities, and update on evidence outperform both gut instinct and uncalibrated expert judgment. The core finding: "I'm 75% confident" often means the evidence supports 30%, and the gap between felt confidence and mathematical reality is the overconfidence that kills decisions.

LLMs are almost purpose-built for this. They can decompose compound predictions, surface base rates from training data, and calculate compound probabilities without the motivated reasoning that makes humans systematically overconfident on decisions they're emotionally invested in. The LLM doesn't want your plan to work. It doesn't care whether buying is smarter than renting. It can run the numbers without an identity to protect.

The characteristic failure mode: false precision. Assigning "37.2% probability" to something you're genuinely uncertain about isn't calibration, it's theater. The discipline is in the decomposition and updating, not the decimal places.

[Video: The Tetlock Method](https://youtu.be/BHaQwoEzpc8) | [Illustrated Example](https://youtu.be/0k--wiDn8bM)

### Orthogonality

These four operations aren't four ways of saying the same thing. They're orthogonal. Each reveals something the others miss.

Von Neumann asks "what is this problem?" Feynman asks "is that understanding real?" Munger asks "how does the plan die?" Tetlock asks "what are the actual odds?" Skipping any one of them leaves a specific blind spot: an unexamined frame, an untested assumption, an unseen failure mode, or an uncalibrated bet.

They compose naturally in sequence: frame, verify, invert, calibrate. You don't always need all four. Most problems need one or two. The full cycle is for high-stakes decisions where getting it wrong is expensive.

---

## The Router

Having four tools isn't enough. You need to know which to use when. And you need to not default to the same one every time.

This is the problem the router solves. Before any pipeline runs, the router performs three operations.

**First, it widens the prompt.** Users compress their thinking into a request, and the request is often narrower than the actual need. "Should I use PostgreSQL?" is narrower than the real question, which is "what does my data storage need to handle?" A person asking "what diet should I try?" isn't really asking about diets. They're asking why every previous diet failed. The router backs off from the literal prompt to the real one before routing.

**Second, it scores the prompt across all four dimensions.** This is the critical design decision. A naive router would classify the prompt into one of four buckets, pick the "best fit" pipeline, and run it. This produces lopsided results, because most prompts have multiple dimensions, and the dimension the user didn't mention is often the one they need most. A strategy question that "feels like" pure decomposition almost always has an unexamined risk dimension. A prediction that "feels like" pure calibration might be built on an assumption that wouldn't survive depth verification.

The router scores each dimension independently (structure, verification, risk, calibration) and checks any dimension scored low or absent: is it genuinely irrelevant, or is it the dimension the user is blind to?

**Third, it selects an execution mode.** Three options:

- **Single pipeline.** One dimension dominates, the rest are genuinely irrelevant. "Explain how mRNA vaccines work" is pure Feynman. No routing complexity needed.
- **Sequence.** Two or three dimensions matter and have a natural order. Frame before verify, verify before invert, invert before calibrate. The output of each pipeline becomes context for the next.
- **Convergence loop.** The dimensions are coupled and a single pass won't stabilize. If Feynman reveals the Von Neumann frame is wrong, the frame needs revision. If Munger reveals a structural flaw (not just a risk to mitigate), the plan needs restructuring. The loop runs until a full pass produces no frame changes, no invalidated assumptions, and no probability shifts greater than 15 percentage points. Capped at three iterations. If it hasn't converged by then, the instability itself is a finding.

---

## Six Prompts, Six Routes

To test whether the router produces diverse, appropriate routing rather than lopsided single-pipeline selection, we ran six prompts through it.

| Prompt | Pipelines | Mode | Key Observation |
|--------|-----------|------|----------------|
| "Should we price per-seat or per-org?" | VN, F, M | Sequence | Tetlock correctly skipped: no probabilistic claim to calibrate |
| "Is the 1% CMMC-readiness stat still true?" | F, T | Sequence | Router recognized a "fact check" has a calibration dimension |
| "I'm thinking about quitting my job to start a company." | VN, F, M, T | Convergence | All four: high-stakes, partially irreversible, genuine uncertainty across every dimension |
| "Explain how mRNA vaccines work." | F | Single | Pure depth-test. Router resisted over-routing |
| "We're mass hiring with AI-generated interview questions for 3x speed." | VN, F, M | Sequence | VN caught a category error (throughput framing on a precision problem). Feynman confirmed the speed claim was cargo cult. Munger found failure modes that speed actively causes |
| "Will AI replace most knowledge workers within 10 years?" | VN, F, T | Sequence | Munger folded into Tetlock rather than running separately |

Two things to note. First, no single pipeline dominates. Six prompts produced six different combinations. Second, the router doesn't always use all four. Prompts 1, 4, and 5 correctly skip Tetlock. Prompt 4 correctly runs only Feynman. The router adds pipelines when they're needed and withholds them when they're not.

Prompt 5 is the strongest test case. The user presented a solution ("AI-generated interview questions for 3x speed"), not a problem. The router widened the prompt, Von Neumann caught a category error in the framing, Feynman confirmed the speed claim was cargo cult borrowed from a context where it doesn't apply, and Munger identified failure modes that the speed optimization actively creates. That's three pipelines producing a qualitatively different analysis than any single one would have delivered.

---

## A New Layer of Prompt Engineering

Traditional prompt engineering optimizes the mechanical quality of a prompt: XML structure, explicit directives, example selection, positive framing, chain-of-thought instructions. This matters. A well-structured prompt produces better output than a sloppy one.

Executive function prompting operates one level above this. It doesn't optimize how the prompt is written. It transforms which cognitive operation gets applied to the prompt.

Consider the difference. A person asks: "What's the best diet I haven't tried yet?" Traditional prompt engineering might restructure this as a clearer, more specific request with context and constraints. The LLM would then produce a well-formatted, well-reasoned answer to the question as asked, which is the wrong question.

Executive function prompting routes this prompt through Munger. The question transforms from "what should I try?" to "what structural pattern has killed every diet I've tried, and will it kill the next one too?" The LLM then inverts the problem, discovers five structural failure modes present in every previous attempt, and produces a hardened plan that eliminates them. The output is qualitatively different, not because the prompt was mechanically better, but because the cognitive operation changed.

This is the sense in which executive function prompting is prompt engineering. It takes a prompt that would produce a generic, single-mode LLM response and routes it through the cognitive operation that exploits the LLM's actual strengths for that specific problem. The prompt itself barely changes. The processing pipeline changes entirely.

A weak prompt stays weak. Run it through the router and you get something that actually uses the LLM for what it's good at.

---

## What This Isn't

This isn't a taxonomy of thinking styles for the sake of academic classification. The four thinkers are illustrative, not definitive. Someone could reasonably argue for different thinkers or different decompositions of cognitive operations. The names do real work (they make the methods memorable and they ground each operation in an observable cognitive profile), but they're the interface, not the substance.

The substance is two claims.

First: LLMs have specific cognitive strengths that are activated by specific types of prompts, and these strengths are orthogonal. Decomposition, verification, inversion, and calibration are four genuinely different operations that reveal different things. Using only one is like having four instruments and only playing the piano.

Second: systematically selecting and sequencing these operations produces better outcomes than defaulting to the LLM's generic mode. The router, not the individual pipelines, is the contribution. The pipelines are well-validated techniques from the prompt engineering literature (chain-of-thought, self-consistency, self-refine, tree-of-thought). What's new is composing them behind a routing layer that widens the prompt, scores across all four dimensions, catches the dimensions the user is blind to, and knows when to loop.

The skill files and router are in the [`skills/`](skills/) directory. The individual method descriptions, with full illustrated dialogues, are in the [`reference/`](reference/) directory.

---

## Resources

### Video Series

Each method has a companion deep-dive podcast (produced with NotebookLM) covering the theory and an illustrated example.

**Von Neumann Method**
- [The Method](https://youtu.be/opVmceZNhSM): Cross-domain pattern recognition, speed-to-frame, and the characteristic failure mode
- [Illustrated Examples](https://youtu.be/-McCuk0p6-M): Applied to a startup marketing allocation problem

**Feynman Method**
- [The Method](https://youtu.be/-q29HEL_Q-A): Multiple representations, cargo cult detection, and chasing surprise
- [Illustrated Example](https://youtu.be/Eb1V2LIyNMs): Applied to pressure-testing a product architecture assumption

**Munger Method**
- [The Method](https://youtu.be/vqswV8Ew7iU): Inversion, multi-disciplinary lenses, and kill criteria
- [Illustrated Example](https://youtu.be/9BAZ66R0Ifk): Applied to a recurring weight loss failure pattern

**Tetlock Method**
- [The Method](https://youtu.be/BHaQwoEzpc8): Decomposition, base rates, and calibrated prediction
- [Illustrated Example](https://youtu.be/0k--wiDn8bM): Applied to the buy-vs-rent decision

### Reference Documents

- [`reference/von-neumann-method.md`](reference/von-neumann-method.md) — Full method with practical extraction techniques
- [`reference/von-neumann-genius.md`](reference/von-neumann-genius.md) — Essay on von Neumann's cognitive profile vs. Godel, Turing, Einstein
- [`reference/feynman-method.md`](reference/feynman-method.md) — Full method with CUI scoping gap discovery example
- [`reference/munger-method-example.md`](reference/munger-method-example.md) — Full method with weight loss inversion example
- [`reference/tetlock-method-example.md`](reference/tetlock-method-example.md) — Full method with buy-vs-rent calibration example

### Origins

These methods rediscover and compose well-validated techniques from two literatures. From cognitive psychology: Miyake et al., "The Unity and Diversity of Executive Functions" (2000), which provides the inhibition/shifting/updating framework that structures the router. From prompt engineering: DAIR.AI Prompt Engineering Guide, Ethan Mollick's *Co-Intelligence* (2024), Tetlock's *Superforecasting* (2015), and the academic papers behind chain-of-thought (Wei et al. 2022), self-consistency (Wang et al. 2022), tree-of-thought (Yao et al. 2023), and Self-Refine (Madaan et al. 2023).
