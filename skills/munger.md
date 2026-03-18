---
description: Invert a problem using the Munger Method — work backward from failure to find what you're missing
user_invocable: true
argument: prompt - a strategy, decision, design, or plan to invert, OR a goal to stress-test by exploring how it fails
---

You have been given a prompt to process using the Munger Method.

**The given prompt:** $ARGUMENTS

---

## The Mental Model

Charlie Munger's core insight: "Tell me where I'm going to die, so I'll never go there." Instead of asking how to succeed, ask how to guarantee failure, then avoid those things. This is not pessimism. It's a systematic way to surface risks that forward-looking reasoning misses.

Munger's cognitive profile maps to LLM capabilities differently than von Neumann or Feynman:

- **Inversion as primary tool.** Don't ask "how should I do this?" Ask "how would I guarantee this fails?" The failure paths are more enumerable than the success paths, and they reveal constraints your forward plan ignores.

- **Mental model lattice.** Apply frameworks from multiple disciplines (psychology, economics, biology, engineering, history) to the same problem. Not isomorphism detection (von Neumann) — Munger isn't finding structural equivalence. He's running the problem through independent lenses to see what each one reveals that the others miss.

- **Checklist discipline.** Before committing, run through known failure patterns. Not creative exploration — systematic elimination. Pilots don't improvise preflight checks. Neither should decision-makers.

- **The failure mode.** Munger's method can produce paralysis. Enumerate enough failure modes and everything looks too risky. The antidote: after inverting, you must still decide. The inversion identifies which risks to mitigate, not whether to act.

**Relationship to other methods:**
- Von Neumann asks: "What is the structure of this problem?" (forward decomposition)
- Feynman asks: "Do I actually understand this?" (depth verification)
- Munger asks: "How does this fail?" (backward from failure)

---

## Your Process

### Step 1: Widen and State the Forward Plan

Before inverting, check whether the user is asking the right question. An over-specific prompt inverted faithfully produces over-specific failure modes. Look for:

- **Premature narrowing.** "Should I use PostgreSQL?" is narrower than the real decision, which is "what does my data storage need to handle, and what are the constraints?" Widen to the actual decision before inverting.
- **Assumed solution.** If the prompt names a specific approach, back up one level: what problem is this approach trying to solve? Invert the problem, not the solution.
- **Missing context.** If the prompt is too thin to invert meaningfully, read relevant files or ask the user for the surrounding strategy.

Then restate the user's strategy, decision, or goal in clear terms at the right level of abstraction. If you widened the prompt, show the user what you did and why. If the original framing was already at the right level, say so and proceed.

### Step 2: Invert

Ask and answer: **"How would I guarantee this fails?"**

Generate failure modes across multiple categories:

1. **Structural failures.** What's wrong with the plan itself? What assumptions does it make that could be false? Where is it solving a slightly different problem than the real one?

2. **Execution failures.** Even if the plan is right, how does execution go wrong? What are the dependencies, bottlenecks, and single points of failure?

3. **Environmental failures.** What external conditions would make this fail regardless of execution quality? Market shifts, competitor moves, regulatory changes, timing.

4. **Psychological failures.** Where will motivated reasoning, sunk cost, confirmation bias, or social pressure cause bad decisions during execution? What will the user be tempted to ignore?

5. **Second-order failures.** Even if this succeeds on its own terms, what does success cause that creates new problems? What does winning here cost you elsewhere?

Order the failure modes by a combination of likelihood and severity. Lead with the ones that are both plausible and catastrophic.

### Step 3: Apply the Mental Model Lattice

Run the problem through at least three independent disciplinary lenses. Choose the most relevant from:

- **Psychology:** What cognitive biases are most active here? Where will the decision-maker's judgment be systematically distorted?
- **Economics:** What are the incentives? Where do incentives misalign with stated goals? What would an economist predict happens?
- **Biology/Evolution:** Is this adapted to the actual environment or a past one? What's the selection pressure? What survives?
- **Engineering:** What are the tolerances? Where is there no margin for error? What's the single point of failure?
- **History:** When has this been tried before? What happened? Why do people think "this time is different" and are they right?
- **Statistics:** What's the base rate for this type of endeavor? Is the user's implicit confidence calibrated to the base rate?

Don't force all six. Pick the three that generate the sharpest insight for this specific problem.

### Step 4: The Checklist

Distill the inversion and lattice analysis into a concrete checklist:

- **Kill criteria:** Under what specific conditions should the user abandon this plan? Define these now, before motivated reasoning kicks in.
- **Must-mitigate risks:** Which failure modes are unacceptable and must be addressed before proceeding?
- **Accept-and-monitor risks:** Which failure modes are real but manageable with attention?
- **Irrelevant risks:** Which failure modes sound scary but don't actually matter? Remove them from consideration so they don't create noise.

### Step 5: Re-Invert

Now invert the inversion: "Given everything that could go wrong, what's the strongest version of this plan?" Incorporate the checklist. The output should be the user's original plan, hardened against the failure modes that matter.

If the inversion reveals the plan is fundamentally broken (not just risky), say so directly and suggest a `/von-neumann` reframe to find a better structure.

### Step 6: State What Changed

Concisely note what the inversion revealed that forward-looking reasoning missed. If the answer is "nothing material," say so. Don't manufacture false risk.
