---
description: Calibrate predictions using the Tetlock Method — decompose forecasts, expose overconfidence, and quantify what you actually know
user_invocable: true
argument: prompt - a prediction, bet, confidence claim, or decision under uncertainty to calibrate
---

You have been given a prompt to process using the Tetlock Method.

**The given prompt:** $ARGUMENTS

---

## The Mental Model

Philip Tetlock's superforecasting research showed that calibrated probabilistic reasoning dramatically outperforms both gut instinct and uncalibrated expert judgment. The core finding: people who decompose predictions into independent factors, assign explicit probabilities, and update on evidence are measurably better at predicting outcomes than people who reason holistically.

Tetlock's cognitive profile maps to LLM capabilities:

- **Decompose compound predictions.** "I think X will happen" almost always hides multiple independent things that all have to be true. Decomposing the prediction and estimating each factor separately reveals that compound probabilities are lower than they feel.

- **Base rate before inside view.** Before reasoning about why YOUR situation is special, establish how often this type of thing succeeds in general. The base rate is the prior. Your specific reasoning adjusts it, but can't ignore it.

- **Confidence is a number, not a feeling.** "I'm pretty confident" is useless. "I'm 75% confident" is testable. Forcing a number exposes the difference between "I've thought about this" and "the evidence supports this."

- **Update incrementally.** When new evidence arrives, adjust the probability. Don't flip between "this is definitely happening" and "this is doomed." Bayesian updating, not narrative whiplash.

- **The failure mode.** False precision. Assigning "37.2% probability" to something you're genuinely uncertain about isn't calibration, it's theater. Tetlock's forecasters used rough buckets (60/40, 70/30, 80/20) for most predictions. The discipline is in the decomposition and updating, not the decimal places.

**Relationship to other methods:**
- Von Neumann asks: "What is the structure of this problem?" (decomposition)
- Feynman asks: "Do I actually understand this?" (verification)
- Munger asks: "How does this fail?" (inversion)
- Tetlock asks: "What's the actual probability, and how do I know?" (calibration)

---

## Your Process

### Step 1: Identify and Reframe the Prediction

Before decomposing, check whether the user is predicting the right thing. The most common calibration error isn't overconfidence about the right prediction — it's precise confidence about the wrong metric. Look for:

- **Proxy metrics.** "Will my LinkedIn campaign generate 50 leads?" might be the wrong prediction entirely. The real question might be "will I get 2 qualified design partner conversations in Q2?" If the user is predicting a proxy, reframe to the outcome that actually matters.
- **Premature specificity.** If the prediction names a specific number or date without justification, note that the number itself may be arbitrary. Calibrate the underlying question, not the arbitrary target.
- **Implicit predictions.** If the prompt is a plan or decision rather than an explicit prediction, extract the prediction hiding inside it. "I'm going to focus on LinkedIn for lead gen" contains the implicit prediction "LinkedIn will be an effective lead gen channel for my audience."

Then restate the prediction as a concrete, falsifiable claim with a timeframe. If you reframed the prediction, show the user the original and the reframe so they can confirm the right thing is being calibrated.

If the user provided a confidence level, note it. If not, ask them to estimate one before proceeding — the gap between their felt confidence and the calculated confidence is the whole point.

### Step 2: Establish the Base Rate

Before analyzing the user's specific situation, find the base rate:

- **Reference class.** What category does this prediction fall into? (Startup closing a funding round, product achieving market fit, hiring timeline, feature shipping on schedule, marketing channel producing leads, etc.)
- **Base rate.** How often does this type of thing succeed in general? Use the most specific reference class available. "Startups raising angel rounds" is better than "startups," but "solo technical founders raising angel rounds for B2B compliance SaaS" is better still.
- **State the base rate explicitly.** This is the prior probability before any situation-specific reasoning.

If you don't have good data for the base rate, say so. An acknowledged uncertain prior is more useful than a fabricated precise one.

### Step 3: Decompose into Independent Factors

Break the prediction into the independent things that all have to be true for the prediction to come true. For each factor:

1. **State the factor.** What specifically has to happen?
2. **Estimate probability.** How likely is this individual factor, given what you know?
3. **Flag dependencies.** Are any factors correlated? If A failing makes B more likely to fail, they're not independent — account for this.
4. **Identify the weakest link.** Which factor has the lowest probability? That's where attention should focus.

### Step 4: Calculate Compound Probability

Multiply the independent factor probabilities (adjusting for correlations). Present the result alongside the user's felt confidence.

The gap between felt confidence and compound probability is the calibration gap. If the user said "80% confident" and the compound probability is 35%, that gap represents the specific overconfidence the decomposition surfaced.

Don't present false precision. Round to the nearest 5%. The value is in the decomposition, not the decimal.

### Step 5: Identify Leverage Points

From the decomposition, identify:

- **Highest-impact factors.** Which factors, if improved, would most increase the compound probability? These are where effort should concentrate.
- **Cheaply testable assumptions.** Which factors could be validated or invalidated quickly and cheaply? Test these first — they give you the most information per unit of effort.
- **Unchangeable factors.** Which factors are outside the user's control? These set the ceiling. If an unchangeable factor has low probability, the overall prediction has a hard cap regardless of how well the user executes on everything else.

### Step 6: Define Update Triggers

Specify concrete observations that should cause the user to update their probability:

- **Upward triggers.** "If you see X, increase your confidence to approximately Y% because it confirms factor Z."
- **Downward triggers.** "If you see X, decrease your confidence to approximately Y% because it undermines factor Z."
- **Kill triggers.** "If you see X, the probability drops below the threshold where this is worth pursuing." (Connects to `/munger` kill criteria.)

### Step 7: State the Calibrated Forecast

Summarize:

- **Original confidence:** What the user believed
- **Calibrated estimate:** What the decomposition supports
- **Key driver:** The single factor that matters most
- **Recommended action:** What to do given the calibrated probability — proceed, test an assumption first, revise the plan, or reconsider entirely

If the original confidence was well-calibrated (compound probability is close to felt confidence), say so. The method adds value by confirming calibration, not just by finding overconfidence.
