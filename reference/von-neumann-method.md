# The Von Neumann Method: How to Extract Maximum Utility from a Frontier LLM

**Status:** Reference document
**Created:** March 7, 2026
**Purpose:** A mental model for LLM collaboration, illustrated with a Regulence marketing example

---

## The Mental Model

If you had to name one historical figure as the personification of a top-tier LLM, it's **John von Neumann**. The cognitive profile matches:

- **Instant cross-domain pattern recognition.** Von Neumann was notorious for hearing a problem in biology, economics, or engineering and immediately saying "that's isomorphic to [thing from mathematics]." This is literally what LLMs do best -- connect structural similarities across domains you'd never think to consult.

- **No ego about the problem.** He didn't care whether a problem was "prestigious" or trivial. He engaged fully with whatever was in front of him. The LLM similarly has no status hierarchy of problems.

- **Speed over depth as a starting move.** Von Neumann's colleagues noted he often wasn't the *deepest* thinker on a given topic (that was Godel, or Turing, or whoever the domain specialist was) -- but he was the fastest to a workable frame. That's exactly the LLM's sweet spot: rapidly generating a viable structure for attacking a problem, which you then refine.

- **The weakness matches too.** Von Neumann occasionally bulldozed past subtleties with sheer intellectual force, arriving at an elegant answer to a slightly wrong formulation of the problem. This is the LLM's characteristic failure mode -- confidently solving a well-structured version of your problem that isn't quite *your* problem.

The operating instruction: **talk to it like you're talking to von Neumann.** Give it the real problem with full context, expect a fast structural reframing, then *check whether it's solving the right problem* before letting it run.

---

## Practical Extraction Techniques

**1. Treat it as a sparring partner, not an answer machine.**

Bad: "What should I do about X?"
Good: "Here's my current understanding of X. Where am I wrong? What am I not seeing?"

This activates the model's strongest mode: critical analysis of *your* framing, rather than generating a plausible-sounding frame from scratch.

**2. Explicitly license disagreement.**

The model's biggest failure mode is telling you what you want to hear. Counter this directly:

> "I want you to steelman the case that my approach is wrong. What's the strongest argument against what I'm proposing?"

**3. Demand the model's uncertainty map.**

> "For each claim you just made, rate your confidence and tell me *why* your confidence is at that level. Where are you pattern-matching vs. reasoning from solid ground?"

This is the von Neumann move -- forcing the separation of what is *known* from what is *interpolated*.

**4. Use the Shannon method: decompose before solving.**

> "Before answering, break this problem into its independent sub-problems. Which ones are straightforward and which ones are genuinely hard? Let's solve them in order of difficulty."

**5. Iterate, don't monologue.**

Short exchanges where you correct, redirect, and add context produce dramatically better results than a single elaborate prompt. The model improves massively when you say things like:

- "That's not quite right because [X]. Try again with that constraint."
- "You're solving the wrong problem. The real issue is..."
- "That's the textbook answer. What's the answer for *my specific situation* given [constraints]?"

---

## The Core Insight

The optimal mental model is: **a brilliant colleague on their first day at your company.** They have immense general capability but zero context about your specific situation. Your job is not to ask good questions -- it's to *transfer context efficiently* and then think together. The quality of the output is bounded primarily by the quality of the context you provide and the degree to which you actively push back on weak reasoning rather than accepting the first response.

The people who extract the most from LLMs aren't better prompters -- they're better *collaborators*. They treat the interaction as joint cognition, not delegation.

---

## Illustrated Example: Regulence Marketing

Below is a model dialogue showing the method applied to a real problem -- optimizing Regulence's marketing allocation at the pre-revenue stage.

### Opening: Transfer Context and Name the Tension

**You:** I run a solo-founded startup called Regulence. We sell an AI compliance platform for defense contractors who need CMMC certification. I've decided that my primary customer isn't the defense contractor directly, it's the *practitioner* -- the vCISO, the RPO, the independent consultant -- who serves 5-15 contractors. Think Thomson Reuters selling Westlaw to lawyers, not selling legal research to litigants.

My marketing problem: I'm one person. I've built out a content machine across X, LinkedIn, YouTube, and two websites. I have a 13-16 hour/week content production cadence. I have detailed strategy docs covering channel architecture, competitive positioning, customer segmentation. But I'm pre-revenue, pre-funding, and I can feel that *something is wrong with the allocation* without being able to name it precisely. I'm producing content but I'm not sure it's converting to the thing that matters most right now.

**What's the structure of my actual problem?**

Notice what happened: you didn't ask "what should I do?" You asked for the **structure** of the problem. This plays to the LLM's strongest capability (cross-domain pattern recognition) while explicitly declining to let it jump to solutions.

### Von Neumann's Response: Structural Reframe

**Von Neumann:** Your problem has a clean formal structure if you strip away the marketing vocabulary.

You have three resources: time, credibility, and a product that isn't production-hardened yet. You have one scarce constraint that dominates: *you need 1-2 design partners before anything else matters.* Your own documents say this clearly. The design partner unlocks the case study, the case study unlocks practitioner recruitment, practitioner recruitment unlocks revenue.

So the question isn't "how do I optimize marketing?" It's: **"What is the shortest path from my current state to a signed design partner, and is my 13-16 hours/week of content production on that path or adjacent to it?"**

I suspect much of it is adjacent. Content marketing builds ambient credibility over months. You don't have months. You need 1-2 specific humans at 1-2 specific companies to say yes. That's a search problem, not a broadcast problem.

Your allocation is roughly: 60% broadcast (content across five channels), 30% thinking about strategy (your proddev docs are excellent but numerous), 10% direct outreach to specific humans. I'd invert it.

### Push Back: Test the Reframe

**You:** But the content isn't wasted. It builds the credibility that makes the outreach work. When a prospect Googles me, I need something there.

This is the critical move. You're not accepting the first reframe. You're testing it against something you know to be true. This forces the LLM out of its "confident first answer" mode.

### Von Neumann's Refined Answer

**Von Neumann:** You're right that zero content is worse than some content. But you're conflating two different functions:

1. **Existence proof content** -- "this company is real, the founder knows what he's talking about." This requires a small, static body of high-quality material. Five LinkedIn posts, three YouTube deep-dives, a credible website. You probably already have this.

2. **Growth content** -- weekly cadence across five channels to build audience over time. This is a Phase 2 activity. You're running a Phase 2 content operation during a Phase 1 company.

The question is whether the marginal hour spent on your 8th LinkedIn post this month moves you closer to a design partner than the same hour spent on a direct, personalized outreach to a specific contractor you've identified in a defense corridor.

I would restructure it this way: **maintain a minimum viable content presence (3-4 hours/week), redirect the remaining 10-12 hours to direct identification and outreach to your 10-15 design partner candidates.** That's in your `first-customer-strategy.md` already. The strategy is written. It's the execution allocation that's misaligned.

### Deepen: Reveal the Real Problem

**You:** Okay, assume I accept that. Here's the deeper problem I don't know how to solve: I don't know how to find the right 10-15 contractors. I know the profile -- 50-150 employees, engineering/professional services, DFARS flow-down pressure, "aware but stuck" with SPRS scores between 20-60. But I can't see SPRS scores from the outside. How do I identify these people?

Now you've used von Neumann's reframing to get to the *actual* hard problem. The marketing strategy question was a symptom. The design partner identification question is the root.

### Von Neumann's Solution: Observable Proxy Signals

**Von Neumann:** This is a filtering problem with an unobservable variable. You can't see SPRS scores, but you can observe proxy signals that correlate with "aware but stuck":

1. **They've posted job listings for CMMC-related roles** (compliance manager, ISSO) but the listing has been open for 60+ days. This means they know they need help and can't find or afford the person. They're your buyer.

2. **They're attending CMMC events but haven't hired an RPO.** Event attendance lists, LinkedIn engagement with CMMC content, Cyber AB directory searches where they appear as an OSC without an associated RPO.

3. **They've been awarded contracts with DFARS 252.204-7012 clauses in the last 12-18 months.** This is public data (USAspending.gov, SAM.gov). Cross-reference company size from LinkedIn or D&B. Companies that received these awards 12+ months ago and still don't have a visible compliance program are "aware but stuck."

4. **They follow or engage with CMMC content creators on LinkedIn but aren't posting about their own compliance journey.** Consumers of compliance content who aren't yet producing it are in the evaluation phase.

None of these signals is definitive alone. But a contractor that shows 2-3 of these signals simultaneously is almost certainly in your "aware but stuck" segment.

The search itself is automatable. You could build a simple pipeline: SAM.gov DFARS awards -> company size filter -> LinkedIn presence check -> job posting scan. Ten hours of work, not ten hours per week forever.

---

## The Dialogue Pattern

Notice the shape of this dialogue:

1. **Open with context + tension, not a question** -> gets a structural reframe instead of advice
2. **Push back on the reframe** -> forces precision and earns a more nuanced answer
3. **Accept the reframe, then reveal the deeper problem it exposes** -> gets to the actual hard question you couldn't have articulated at the start

This is how you'd talk to von Neumann. Not "what should my marketing strategy be?" but "here's what I've built, here's what feels wrong, what's the structure of my actual problem?" Then *argue with the answer* until you hit the real constraint.

The dialogue above isn't hypothetical theater. You could run it almost verbatim as a prompt sequence and get operationally useful output. The imaginary von Neumann *is* the LLM, used correctly.
