# The Feynman Method: How to Tell If You (or the LLM) Actually Understand Something

**Status:** Reference document
**Created:** March 12, 2026
**Purpose:** A mental model for LLM collaboration focused on depth-testing understanding, complementary to the Von Neumann Method

---

## The Mental Model

The Von Neumann Method gets you to the right frame fast. But speed-to-frame has a failure mode: you can land on a frame that *feels* right, run with it, and build an entire strategy on top of pattern-matched confidence. You need a second tool. That tool is Feynman.

Richard Feynman's cognitive profile maps to a different LLM capability than von Neumann's:

- **Multiple representations as a truth test.** Feynman re-derived results through physical intuition, formal mathematics, diagrams, and plain-language stories. If two representations gave different answers, at least one was wrong, and the disagreement pointed to where understanding was shallow. LLMs can produce multiple representations instantly. The useful move isn't generating them. It's *checking where they disagree.*

- **Simplification as a diagnostic, not a goal.** "If you can't explain it simply, you don't understand it" isn't advice to always be simple. It's a *test*. Feynman used forced simplification to find the places where complexity was load-bearing vs. decorative. LLMs are excellent simplifiers, but they'll also cheerfully drop a critical constraint to make the explanation cleaner. The Feynman move is to simplify, then interrogate what got lost.

- **Cargo cult detection.** Feynman's most lasting contribution outside physics was naming cargo cult science: work that has the *form* of rigor (controls, procedures, terminology) without the *substance*. This is the LLM's second characteristic failure mode. Where von Neumann's LLM solves the wrong problem, Feynman's LLM produces text that *looks like reasoning* but is stitched together from patterns in training data. It passes a casual sniff test. It doesn't survive pressure.

- **Surprise as a compass.** Feynman gravitated toward the places where intuition broke. If a result felt obvious, he lost interest. If a result felt *wrong*, that's where he dug in. When using an LLM, the moments where its output surprises you, or where your intuition clashes with its answer, are the highest-value moments. Most people skip past them. The Feynman method exploits them.

- **The failure mode.** Feynman occasionally over-simplified, and his insistence on re-deriving everything from scratch sometimes meant ignoring useful existing frameworks. The parallel LLM failure: a beautifully simple explanation that's actually *wrong* because it compressed away the load-bearing detail. Von Neumann's failure is solving the wrong problem. Feynman's failure is a dangerously clean answer to the right problem.

The operating instruction: **use it to test whether you actually understand what you think you understand.** Generate multiple representations, find where they break, and identify the cargo cult, the places where you've been repeating a phrase so long you've stopped checking if it's true.

---

## Practical Extraction Techniques

**1. Demand multiple representations.**

> "Explain this three ways: as a physical analogy, as a causal chain, and as a story you'd tell someone with no domain background. Then tell me where the three explanations disagree or where one of them breaks down."

This isn't about getting three pretty explanations. It's about triangulation. Where representations disagree is where your understanding is shallow, or where the LLM is papering over a gap.

**2. Force first-principles derivation.**

> "Don't pattern-match from similar situations. Start from the ground-level facts and walk me through the causal chain. What's the first thing that has to be true? What follows from that? Where does the chain branch?"

This counters the LLM's default mode of retrieving a plausible-sounding narrative from its training distribution. You're asking it to *construct* rather than *retrieve*. The quality difference is visible.

**3. Simplify, then stress-test the simplification.**

> "Give me the simplest true version of this. Now: what would someone get wrong if they only knew the simple version? What's the first situation where the simple version fails?"

This is the core Feynman move. The simple version is the hypothesis. The failure cases are the experiment.

**4. Run the cargo cult test.**

> "What would this look like if someone were faking understanding? What are the buzzwords someone would use if they'd read about this topic but never actually dealt with it? Am I doing that anywhere in my reasoning?"

This is uncomfortable and extremely useful. It forces the LLM to model the *appearance* of understanding separately from the *substance*, then compare your work against the fake version.

**5. Chase the surprise.**

> "What's the part of this that's genuinely counterintuitive? Where does the obvious answer turn out to be wrong? What would a smart person with good general knowledge get wrong about this on first encounter?"

If the LLM can't identify anything counterintuitive, either the topic is genuinely simple (rare) or the LLM is pattern-matching a surface-level understanding and everything *seems* obvious because it's all coming from the same shallow layer.

---

## When to Use Von Neumann vs. Feynman

They're sequential, not competing.

**Von Neumann first:** when you have a new problem and need a structural frame. "What kind of problem is this? What's it isomorphic to? What are the sub-problems?"

**Feynman second:** when you have a frame and need to verify it's real. "Do I actually understand why this frame is right? Where does it break? Am I cargo-culting?"

**Von Neumann again:** if Feynman reveals the frame was wrong. Reframe and restart.

The cycle is: **frame (von Neumann) -> verify (Feynman) -> reframe if needed -> verify again.**

Most people stop after step one. They get a good-sounding frame, feel the dopamine hit of "now I understand this," and start executing. The Feynman step is the one that prevents you from building on sand.

---

## Illustrated Example: Regulence Failure Model

Below is a model dialogue showing the method applied to a real problem: testing whether Regulence's three-stage failure cascade (the foundation of the entire product architecture) is genuinely understood or cargo cult.

### Opening: State the Belief and Ask for the Stress Test

**You:** I've built my entire product architecture around a three-stage failure model for why defense contractors fail CMMC assessments. Stage 1: Scoping failure (Rs), they don't correctly identify where CUI lives. Stage 2: Implementation failure (Ri), they implement controls incorrectly. Stage 3: Evidence failure (Re), they can't prove what they did to an assessor.

This decomposition drives my product's "Map. Build. Prove." structure, my pricing tiers, and my competitive positioning. I've been repeating it for months. I'm worried I've been saying it so long that I've stopped checking whether it's actually right.

**Give me the simplest true version of why contractors fail assessments. Then tell me where my three-stage model breaks down.**

Notice the setup: you're not asking "is my model right?" (which invites a yes). You're asking for an *independent derivation* of the same answer and explicitly requesting failure cases for your model.

### Feynman's Response: Independent Derivation

**Feynman:** The simplest true version: contractors fail because they treat CMMC like a documentation exercise when it's actually an *operational state* exercise. They write policies, buy tools, and fill out spreadsheets. Then the assessor walks in and asks to *see the thing working*, and the gap between the document and the reality is enormous.

Your three-stage model captures the *outputs* of this failure (bad scope, bad controls, bad evidence) but not the *mechanism*. The mechanism is: the contractor doesn't have anyone whose job it is to keep the compliance state continuously true. They treat it as a project with a finish line, not an operating condition.

Here's where your model is most useful: it gives a practitioner a checklist structure. "Did the scope survive contact with reality? Did the controls actually get implemented? Can we prove it?" That's a clean service delivery framework.

Here's where it breaks down: the three stages aren't actually independent. Your model presents them as sequential, Rs then Ri then Re, but in practice, scoping failures aren't *discovered* until the evidence stage. A contractor thinks their scope is fine. They implement controls across that scope. Then during evidence collection, they discover CUI flowing through a system they didn't include in scope. The failure is Re that reveals Rs, which invalidates Ri. It's a cascade in the wrong direction from what your model implies.

### Push Back: Defend and Probe

**You:** I agree the stages aren't fully independent, but the product handles that. The SCA methodology includes re-scoping loops. And the sequential framing is intentional: it gives practitioners a work progression. You have to start *somewhere*, and scoping is the logical first step even if you'll revise it later.

**Feynman:** Fair, but let me ask you something that might be uncomfortable. You said "Map. Build. Prove." maps to these three stages. But when a practitioner uses your platform, what actually happens during "Map"? Do they do an independent CUI discovery? Or do they take the contractor's self-reported CUI inventory and formalize it?

Because if it's the latter, you've got a cargo cult problem in your own product. "Map" sounds like discovery, but if the input is self-reported data, you're just digitizing whatever scoping errors the contractor already made. The prettiest CUI boundary diagram in the world doesn't help if the boundary is drawn in the wrong place.

### Deepen: Follow the Uncomfortable Thread

**You:** That's a real hit. Right now, the CUI Wizard walks the contractor through a guided questionnaire. It's better than a blank spreadsheet, but you're right that it's still derivative of what the contractor tells it. The practitioner is supposed to validate it, but the platform doesn't have independent signals to flag when the contractor's self-report is probably wrong.

**What would a non-cargo-cult version of the "Map" stage actually look like?**

Now you've used the Feynman test to find a genuine gap. The product architecture *sounds* right ("Map" your CUI boundary), but the implementation might be a dressed-up version of the problem it claims to solve.

### Feynman's Response: The Real Version vs. the Fake Version

**Feynman:** The cargo cult version of "Map": take the contractor's CUI list, present it in a nice diagram, call it a CUI boundary.

The real version: independently generate signals about where CUI probably lives and compare them against the contractor's self-report. The delta is the scoping risk.

Concretely, here are observable signals a platform could use:

1. **Contract clause analysis.** DFARS 252.204-7012 flows down through specific contracts. If you ingest the contractor's active contracts and identify which ones carry CUI requirements, you can map CUI obligations to specific programs, and then to the systems and people those programs touch. If the contractor's self-reported CUI boundary doesn't cover a system that's handling a CUI-obligated program, that's a flag.

2. **Network topology vs. declared scope.** Your platform already has a network scanner. If a system that's outside the declared CUI boundary is communicating with systems inside it, that's a scoping question that needs resolution, not necessarily a failure, but a question the practitioner should answer.

3. **Email and data flow patterns.** CUI doesn't stay where you put it. If the contractor uses a standard email system without DLP, CUI is probably in mailboxes outside the boundary. This is the single most common scoping failure, and a platform could flag it by asking three questions about email architecture rather than trusting the contractor's boundary diagram.

None of these make the "Map" stage fully automated. But they turn it from *transcription* (writing down what the contractor tells you) into *validation* (checking what the contractor tells you against independent signals). That's the difference between real scoping and cargo cult scoping.

### Extract the Insight

**You:** So the product architecture is right at the label level but one of the three stages might be thinner than I thought. "Map" needs to be *discovery*, not *transcription*.

**Feynman:** Right. And notice what just happened. You didn't need a new framework. The Rs/Ri/Re model is fine. What was missing was pressure-testing what each stage *actually does* vs. what it *claims to do*. The three-stage model was always a good model. It just had a cargo cult implementation hiding inside the first stage.

That's the general pattern to watch for: your high-level frameworks are usually defensible because you've pressure-tested them against competitors and investors. But the implementation details under each framework, the thing the user actually experiences, that's where cargo cult creeps in. The framework becomes a shield that prevents you from looking closely at whether the thing behind it is real.

---

## The Dialogue Pattern

Notice how this differs from the Von Neumann method:

1. **Open with a belief you've held long enough to stop questioning it.** Ask for an independent derivation and explicit failure cases. Don't ask "is this right?" Ask "where does this break?"

2. **When the LLM identifies a weakness, defend your position.** Not to win, but to force precision. The LLM's next response, the one where it concedes your point and then hits you harder somewhere else, is where the real value lives.

3. **Follow the discomfort.** When the LLM says something that makes you want to change the subject, that's the thread to pull. The cargo cult lives wherever your instinct is to say "well, yes, but..." and move on.

4. **Ask for the real version vs. the fake version.** "What would this look like if it were real? What does the cargo cult version look like? Which one am I closer to?" This is the single most powerful Feynman prompt.

The Von Neumann method gets you moving fast in the right direction. The Feynman method stops you from running confidently in a direction that only *looks* right. You need both.
