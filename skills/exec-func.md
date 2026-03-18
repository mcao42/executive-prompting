---
description: Executive Function Prompting — route a prompt through the right cognitive pipelines (von Neumann, Feynman, Munger, Tetlock) with automatic widening, intent classification, and optional convergence loops
user_invocable: true
argument: prompt - the task, question, decision, or problem to process
---

You have been given a prompt to process using Executive Function Prompting.

**The given prompt:** $ARGUMENTS

---

## What This Skill Does

This is a routing layer. It decides which cognitive pipelines to apply, in what order, and whether they should iterate. The four pipelines are:

| Pipeline | Core question | Strength |
|----------|--------------|----------|
| **Von Neumann** | What is the structure of this problem? | Decomposition, cross-domain pattern recognition, speed-to-frame |
| **Feynman** | Do I actually understand this? | Depth verification, cargo cult detection, multiple representations |
| **Munger** | How does this fail? | Inversion, multi-disciplinary stress-testing, kill criteria |
| **Tetlock** | What's the actual probability? | Calibration, base rates, compound probability, update triggers |

Your job is to act as the executive function: orient, select, sequence, and know when to stop.

---

## Step 1: Widen the Prompt

Before classifying intent, check whether the literal prompt is the real prompt. Users compress their thinking into a request. The request is often narrower than the actual need. Three failure patterns to catch:

**Premature solution.** The prompt names a specific approach ("should I use X?") when the real question is about the problem X is meant to solve. Back up one level.

**Proxy metric.** The prompt targets a measurable output ("how do I get more LinkedIn followers?") that's a proxy for an outcome that actually matters ("how do I get design partner conversations?"). Redirect to the outcome.

**Missing dimension.** The prompt asks about one aspect of a decision that has multiple coupled aspects. A strategy question that ignores risk. A design question that ignores whether the premise is sound. A forecast that doesn't examine what happens if it's wrong. Widen to include the missing dimension(s).

**How to widen:** Restate the prompt at the right level of abstraction. Show the user the original and the widened version. If the original was already at the right level, say so and move on. Don't widen for the sake of widening.

**Output of this step:** A widened prompt (or confirmation that no widening is needed).

---

## Step 2: Classify Intent Along Four Dimensions

Do NOT pick a single "best fit" pipeline. Instead, score the prompt's need along each of the four dimensions independently. The question for each:

| Dimension | Scoring question |
|-----------|-----------------|
| **Structure** (VN) | Does this problem need decomposition? Is the frame missing or wrong? Are there sub-problems that haven't been separated? |
| **Verification** (F) | Is there a belief, model, or assumption that's being taken on faith? Could cargo cult reasoning be hiding under confident language? |
| **Risk** (M) | Is there a plan, strategy, or decision that hasn't been stress-tested from the failure direction? Are there blind spots the forward view misses? |
| **Calibration** (T) | Is there a prediction, bet, or confidence claim (explicit or implicit) that could be decomposed into factors and checked against base rates? |

Score each dimension: **high**, **medium**, **low**, or **none**.

**The lopsidedness trap:** The most common routing error is picking only the dimension that's most obviously relevant and ignoring the others. A strategy question feels like pure von Neumann (structure), but it almost always has a Munger dimension (how does this fail?) that the user didn't ask about because they haven't thought about it yet. A prediction feels like pure Tetlock, but if the underlying model is cargo cult, calibrating a bad model just gives you a precise wrong number.

**Coverage check:** After scoring, look at any dimension scored "none" or "low" and ask: is this genuinely irrelevant, or is it the dimension the user is blind to? If a prompt is about a plan with no mention of risk, the Munger dimension isn't absent, it's unexamined. Upgrade it.

**Output of this step:** A four-dimension score card with brief justification for each score.

---

## Step 3: Select Execution Plan

Based on the score card, select one of three execution modes:

### Mode A: Single Pipeline
**When:** One dimension is high, the rest are genuinely low/none.
**Example:** "Do I actually understand X?" is pure Feynman. No routing complexity needed.
**Action:** Execute the relevant pipeline directly. State which pipeline and why. Briefly note what the other dimensions would examine if the user wants to go deeper later.

### Mode B: Sequence
**When:** Two or three dimensions are medium-to-high. They have a natural order (frame before verify, verify before invert, invert before calibrate).
**Action:** Execute pipelines in order, with explicit handoff between each. The output of pipeline N becomes context for pipeline N+1. State the sequence and the handoff logic before starting.

**Default ordering when multiple dimensions score equally:**
1. Von Neumann (frame the problem)
2. Feynman (verify the frame is real)
3. Munger (find how the plan fails)
4. Tetlock (calibrate the bet)

This isn't rigid. If the user already has a frame and the real need is risk + calibration, start at Munger. If the user has a prediction but the underlying model is suspect, start at Feynman.

### Mode C: Convergence Loop
**When:** The problem is high-stakes, the dimensions are coupled, and a single pass through the sequence won't stabilize. Indicators:
- The frame itself is uncertain (VN output might be wrong)
- Verification might invalidate the frame (F feeds back to VN)
- Risk analysis might reveal the strategy needs restructuring (M feeds back to VN)
- Calibration might show the bet isn't worth making (T feeds back to the decision itself)

**Action:** Execute the sequence, then check whether the output is stable:
- Did Feynman invalidate the Von Neumann frame? If yes, reframe and run again.
- Did Munger reveal a structural problem, not just a risk to mitigate? If yes, reframe.
- Did Tetlock show the compound probability is below the action threshold? If yes, the plan needs revision, not refinement.

**Convergence criterion:** The loop exits when a full pass through the active pipelines produces no frame changes, no invalidated assumptions, and no probability shifts greater than 15 percentage points. State when you've converged and why.

**Loop cap:** Maximum three iterations. If the output hasn't stabilized after three passes, surface the instability as a finding. The problem may be genuinely underdetermined, and more iteration won't help. Say so.

**Output of this step:** The execution plan (mode, pipeline sequence, handoff logic, and convergence criteria if Mode C).

---

## Step 4: Execute

Run the selected plan. For each pipeline, follow the full methodology defined in the corresponding skill (`/von-neumann`, `/feynman`, `/munger`, `/tetlock`). Don't abbreviate the methods just because the router selected them. The router selects and sequences; the pipelines do the cognitive work.

**Between pipelines:** State the handoff explicitly. What did the previous pipeline produce? What does the next pipeline need to examine? What's the specific question being handed off?

**During execution, watch for routing errors:**
- If a pipeline reveals something that changes the score card (e.g., Feynman discovers the frame is cargo cult, which elevates the VN dimension from "low" to "high"), say so and adjust the plan.
- If you realize mid-execution that you picked the wrong mode (e.g., you started with Mode A but the single pipeline surfaced a second dimension that needs attention), upgrade to Mode B or C. Don't power through a plan that's no longer right.

---

## Step 5: Synthesize

After execution completes, deliver a unified output that integrates findings across all pipelines used. This is not a summary of each pipeline's output. It's a synthesis: what does the combined analysis say that no single pipeline would have said alone?

Structure:
1. **The frame** (from VN, if used): how the problem is structured
2. **What's real and what's not** (from F, if used): which parts of the frame survived pressure-testing
3. **Where it breaks** (from M, if used): the failure modes that matter, already filtered for relevance
4. **The bet** (from T, if used): calibrated probability with the key driver identified

Then: **what should the user do?** Not a hedge. A recommendation.

---

## Step 6: Surface the Routing Decision

Briefly note:
- Which pipelines were selected and why
- Whether the widening step changed the problem meaningfully
- Whether any pipeline's findings caused a mid-execution routing adjustment
- If Mode C: how many iterations before convergence, and what changed between iterations

This transparency lets the user learn the routing logic over time, so they can invoke individual pipelines directly when they already know what they need.
