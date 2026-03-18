# The Tetlock Method: How to Calibrate What You Think You Know

**Status:** Reference document
**Created:** March 14, 2026
**Purpose:** A mental model for LLM collaboration focused on probabilistic decomposition, base rate discipline, and calibrated prediction. Illustrated with a non-domain example (buy vs. rent a home).

---

## Part 1: Why Tetlock

### The Research

Philip Tetlock spent two decades running the longest controlled study of prediction accuracy ever attempted. Starting in the 1980s, he tracked 28,000 predictions from 284 experts across political science, economics, and national security. The results, published in *Expert Political Judgment* (2005), were devastating: the average expert performed roughly as well as a dart-throwing chimpanzee. Worse, the most confident experts were often the least accurate, and none of them updated their methods based on their track record. They just kept being wrong with conviction.

That was the negative result. The positive result came from the follow-up. In the Good Judgment Project (2011-2015), funded by IARPA (the intelligence community's research arm), Tetlock identified a group he called "superforecasters," ordinary people with no special access to classified information who consistently outperformed professional intelligence analysts with access to classified data. They beat the analysts by 30%. Some individual superforecasters performed 70% better than the baseline.

The superforecasters weren't smarter in any general sense. They did three things differently.

### Three Things That Actually Work

**Decomposition over holistic judgment.** When asked "will Russia invade Ukraine by December?" a normal expert reasons narratively. They build a story ("Putin is aggressive, NATO is weak, the domestic situation demands it") and the story produces a feeling of confidence. A superforecaster breaks the prediction into components: What's the probability of a military buildup sufficient for invasion? Given buildup, what's the probability of an actual order? Given an order, what's the probability of following through rather than using the buildup as a bargaining chip? Each component gets a separate estimate. Then they multiply.

This is where the overconfidence dies. A narrative can feel 85% likely. But when three independent things each need to be true, and each is 70% likely, the compound probability is 0.7 x 0.7 x 0.7 = 34%. The felt confidence and the mathematical reality aren't even in the same neighborhood.

**Base rates before stories.** Superforecasters start with the outside view: how often does this type of thing happen in general? Before reasoning about why *this* situation is special, they anchor on the historical frequency. Then they adjust from the base rate based on situation-specific factors, rather than constructing a narrative from scratch and ignoring the base rate entirely.

This matters because humans are wired to overweight vivid, specific information and underweight dry statistical patterns. A compelling story about why this time is different will override a base rate every time, unless you force yourself to start from the base rate. Tetlock's superforecasters built this discipline into their process. They didn't trust their own immunity to narrative bias. They used procedure to compensate for psychology.

**Granular confidence, honest uncertainty.** "I think this will happen" is not a prediction. It's a vibe. Superforecasters assigned numerical probabilities and then tracked whether their 70% predictions came true roughly 70% of the time. This is calibration: the match between confidence and outcomes. Most people are systematically overconfident. Their 90% predictions come true about 70% of the time. Their 70% predictions come true about 50% of the time. Superforecasters closed this gap, not by being more certain, but by being more honest about their uncertainty.

The critical insight: being wrong at 55% confidence is fine. Being wrong at 95% confidence means your model of the world is broken. The discipline isn't about being right. It's about knowing how much you know.

### Why This Maps to LLMs

Tetlock's method is almost purpose-built for LLM collaboration, for three reasons.

First, decomposition is something LLMs do naturally. Ask an LLM to break a prediction into independent factors, and it will produce a thorough list. The hard part for humans (identifying all the things that have to be true) is the easy part for a model that has ingested thousands of analyses across every domain.

Second, base rates are available in training data. An LLM can estimate "how often do first-time homebuyers stay in their home longer than 7 years?" or "what percentage of people who plan to exercise 4x/week are still doing it after 6 months?" with reasonable accuracy, drawing on actuarial data, survey research, and demographic studies that a human would never think to look up. The LLM doesn't get anchored by narrative. It doesn't have a story to protect. It can surface the base rate that a human would instinctively ignore because it contradicts their plans.

Third, the LLM has no emotional stake in the outcome. This is the single biggest advantage. Tetlock's research showed that the primary obstacle to good prediction isn't lack of information. It's motivated reasoning. People predict what they want to happen, or what they've publicly committed to, or what fits the identity they've constructed. The LLM doesn't want your house purchase to work out. It doesn't care whether buying is "smarter" than renting. It can run the numbers without the motivated reasoning that makes humans systematically miscalibrate on decisions they're emotionally invested in.

The combination is powerful: the LLM supplies decomposition, base rates, and emotional neutrality. The human supplies domain-specific context, local knowledge, and the judgment to weight factors appropriately. Neither is sufficient alone. Together, they approximate Tetlock's superforecaster process.

---

## Part 2: Illustrated Example -- "Everyone Says Buying Is Smarter"

A person is trying to decide whether to buy or rent their next home. They earn good income, have enough for a 20% down payment, and live in a mid-tier metro area. Conventional wisdom, from parents, coworkers, and most financial media, says buying is the smart move. "You're building equity. Rent is throwing money away." They're 75% confident that buying is the better financial decision.

This is a Tetlock problem. The person isn't lacking information. They're operating with high confidence on a prediction ("buying will produce better financial outcomes than renting") that they've never actually decomposed. The felt confidence comes from cultural repetition, not from analysis.

### Opening: State the Prediction

**You:** I'm deciding whether to buy or rent. I earn $120K, have $80K saved for a down payment, and I'm looking at homes around $400K in a mid-tier metro area (think Raleigh, Austin, Denver, or similar). Mortgage rates are around 6.5%.

Everyone in my life says buying is the obvious move. "You're building equity, rent is just throwing money away, real estate always goes up." I'm about 75% confident they're right. **Is buying actually the better financial decision for me?**

### Tetlock's First Move: Reframe the Prediction

**Tetlock:** Before I decompose this, let me reframe the prediction you're actually making. "Buying is the better financial decision" isn't a single prediction. It contains at least three implicit predictions bundled together:

1. **I will stay in this home long enough for buying to break even against renting.** (There's a crossover point, and you're predicting you'll be past it.)
2. **Home prices in my area will appreciate at or above the historical average.** (The "real estate always goes up" assumption.)
3. **The opportunity cost of my down payment won't exceed the equity I build.** ($80K invested in an index fund for 7 years vs. $80K locked in a house.)

You're 75% confident about the bundle. Let's price each piece separately.

### Step 1: Base Rates

**Tetlock:** Before looking at your specific situation, let's establish how these things typically play out.

**Tenure.** The median tenure for a homeowner in the US is about 13 years (Census AHS data), but the average for first-time buyers under 40 is closer to 6-7 years (NAR data). Job changes, relationship changes, family size changes, and preference changes all drive earlier-than-expected moves. The base rate for "first-time buyer stays in their home 7+ years" is roughly 45-50%.

**Appreciation.** National home prices have appreciated about 3.5-4% annually in nominal terms over the past century (Case-Shiller). Inflation-adjusted, that drops to roughly 1% real appreciation. Your mid-tier metros (Raleigh, Austin, Denver) have run well above that average over the past decade, which means the base rate for above-average future appreciation may actually be lower than average, because of mean reversion. Markets that have recently outperformed tend to underperform in the following period. The base rate for "mid-tier metro appreciates at or above 4% nominal annually over the next 7 years" is roughly 40-50%.

**Opportunity cost.** The S&P 500 has returned roughly 10% nominal annually over the past century. Your $80K down payment in an index fund at 10% for 7 years grows to roughly $156K. For buying to beat that, your home equity position after 7 years needs to exceed $156K minus whatever you'd have saved from the rent-vs-mortgage payment difference. This is calculable, but it depends heavily on the first two factors.

### Step 2: Decomposition

**Tetlock:** Here are the independent factors that all need to hold for buying to be clearly better than renting in your case.

**Factor 1: Tenure exceeds breakeven point.** At 6.5% interest, your first several years of mortgage payments are overwhelmingly interest, not principal. Add closing costs (typically 2-5% of purchase price on the buy side, 6-8% including agent commission on the sell side), property taxes, maintenance (budget 1-1.5% of home value annually), and insurance. The typical breakeven point, where your total cost of ownership crosses below your total cost of renting, is 5-7 years in most markets at current rates. At 6.5%, it's closer to 7.

Probability you stay 7+ years: **50%** (base rate for first-time buyers under 40, adjusted slightly upward since you seem deliberate about the decision).

**Factor 2: Appreciation meets or exceeds 3.5% nominal annually.** This is the historical average. Your home needs to at least match this for the equity math to work. In markets that have already appreciated significantly (Austin, Denver, Raleigh all saw 30-60% gains from 2019-2023), mean reversion is a real factor.

Probability of 3.5%+ annual appreciation over your holding period: **50%** (historical average, offset by elevated current valuations and higher rate environment suppressing demand).

**Factor 3: Your all-in cost of ownership is manageable.** Monthly mortgage on $320K at 6.5% is about $2,023. Add property tax (~$400/mo), insurance (~$150/mo), and maintenance (~$330/mo). Your all-in monthly cost is roughly $2,900. If equivalent rent is $1,800-2,000, you're paying $900-1,100/month more to own. That delta is real money. If anything disrupts your income, the ownership cost is rigid while renting offers flexibility.

Probability you can comfortably sustain the higher cost for 7+ years without financial stress forcing a sale: **75%** (you earn $120K and have savings, but life is long and 7 years contains a lot of variance).

**Factor 4: Opportunity cost doesn't dominate.** Your $80K down payment, invested at the S&P's historical average, grows to ~$156K in 7 years. For buying to win, your net equity position (home value minus remaining mortgage minus selling costs) plus the cumulative savings from a locked mortgage vs. rising rents needs to exceed ~$156K plus whatever you'd have earned investing the monthly delta ($900-1,100/mo).

Probability the home equity position beats the investment alternative: **40%** (at 6.5% mortgage rates, the math tilts toward investing for moderate-appreciation markets; this factor is highly sensitive to your specific appreciation rate).

### Step 3: Compound Probability

**Tetlock:** For buying to be clearly the better financial decision, all four factors need to break in your favor.

0.50 x 0.50 x 0.75 x 0.40 = **7.5%**

Even being generous on correlations (factors 1 and 3 are correlated, since staying longer is easier if costs are manageable), the adjusted compound probability lands around **15-20%**.

Your felt confidence: **75%**.
Calibrated estimate: **15-20%**.

The calibration gap is enormous. You're nearly 4x more confident than the evidence supports.

### The Counter-Intuitive Result

**You:** Wait. That can't be right. Home prices go up. Rent goes up. Mortgage payments are fixed. Over time, ownership always wins.

**Tetlock:** Let me decompose that "always wins" belief, because it's the source of the miscalibration.

**"Home prices go up."** In nominal terms, usually. In real (inflation-adjusted) terms, barely. The Case-Shiller index shows roughly 1% real appreciation over the long run. That's not zero, but it's not the wealth-building engine people imagine. Most of the "my house tripled in value" stories are comparing nominal prices across 20-30 year windows, during which inflation alone would have roughly doubled the price. People are confusing inflation with appreciation.

**"Rent goes up."** True. But your mortgage payment is only fixed if you have a fixed-rate loan. Your property taxes, insurance, and maintenance costs are not fixed, and they track inflation just like rent does. The "fixed payment" advantage is real but smaller than it appears, because about 30-40% of your housing cost as an owner isn't the mortgage.

**"Over time, ownership always wins."** Over 20-30 years, usually. Over 5-7 years, which is the actual base rate tenure for your demographic, it's roughly a coin flip. The transaction costs of buying and selling (8-10% combined) are so large that they eat several years of appreciation. At 6.5% interest, you're paying roughly $20,800 in interest in year one and only $3,700 in principal. You're not "building equity" in any meaningful sense for the first several years. You're renting money from the bank.

**"Rent is throwing money away."** Mortgage interest is also thrown away. Property taxes are thrown away. Maintenance is thrown away. Insurance is thrown away. When you add up the non-equity portions of homeownership cost, they often exceed equivalent rent, especially in the first 5-7 years at current rates. The "throwing money away" framing compares rent to a mortgage payment while ignoring that most of the mortgage payment is itself thrown away.

### Leverage Points

**Tetlock:** The decomposition reveals where you should focus:

**Highest-impact factor: tenure.** If you're genuinely confident you'll stay 10+ years (not 7), the compound probability improves substantially. Factors 1 and 4 both shift in your favor with longer tenure because the transaction costs amortize over more years and the fixed mortgage payment becomes increasingly advantageous as rents rise. If you'd bet your career and relationship stability on staying put for a decade, buying looks much better. If there's any realistic chance of a move within 5 years, renting almost certainly wins.

**Cheaply testable assumption: the actual rent-vs-buy math for your specific market.** The NYT rent-vs-buy calculator (based on academic research from Beracha and Johnson) lets you plug in your actual numbers and see the crossover point. Run it before making a decision. It takes 10 minutes and replaces felt confidence with arithmetic.

**Unchangeable factor: mortgage rates.** At 3.5%, the buy case is much stronger. At 6.5%, the math shifts dramatically toward renting. You can't control this, and it sets a ceiling on how good buying can look in the current environment.

### Update Triggers

**Tetlock:** Here's how to update your confidence as circumstances change:

- **Upward:** If you get a rate below 5.5%, increase your confidence to ~35-40%. The interest/principal split changes dramatically and breakeven moves much earlier.
- **Upward:** If you're in a market with price-to-rent ratios below 15 (the historical average), increase to ~30-35%. This means buying is cheap relative to renting in your specific area.
- **Downward:** If your price-to-rent ratio is above 20 (common in Austin, Denver), decrease to ~10%. You're paying a large premium to own vs. rent and need substantial appreciation to compensate.
- **Kill trigger:** If there's any realistic chance you'll move within 4 years, buying is almost certainly the wrong financial decision at current rates. Transaction costs alone will consume your equity.

### The Calibrated Forecast

| | |
|---|---|
| **Original confidence** | 75% ("buying is the better financial decision") |
| **Calibrated estimate** | 15-20% for a 7-year hold at 6.5% rates; rises to ~35-40% for a 10+ year hold or rates below 5.5% |
| **Key driver** | Tenure. How long you actually stay determines whether transaction costs and early-year interest domination get amortized enough for ownership to win. |
| **Calibration gap** | 55-60 percentage points. The conventional wisdom ("buying is always smarter") is not supported by the decomposed math at current interest rates and typical tenure patterns. |

### What This Means

**Tetlock:** Let me be clear about what the calibration shows and what it doesn't.

It doesn't say buying is wrong. It says buying is a bet, and the odds are closer to a coin flip than to the slam dunk your friends and family describe. The "rent is throwing money away" framing has survived for decades because it was approximately true when mortgage rates were 3-4%, tenure was long, and home appreciation reliably outpaced inflation in most markets. In 2026, with rates at 6.5%, none of those conditions hold as strongly.

The people who tell you to buy aren't lying. They're reasoning from the inside view: their house went up, their payments felt manageable, they're glad they bought. But they're a self-selected sample. The people who bought, lost money in the first 5 years because they had to move, and rented afterward aren't at your dinner table telling that story.

Tetlock's whole insight is this: the inside view, the vivid story, the confident expert, the "everyone knows" consensus, is almost always overconfident relative to the base rates. Not wrong. Overconfident. The discipline is in closing the gap between what you feel and what the numbers support, and then making the decision with clear eyes rather than inherited conviction.

---

## The Dialogue Pattern

Notice how this differs from Von Neumann, Feynman, and Munger:

1. **Reframe the prediction.** The user asked "is buying better?" which hides three bundled predictions inside one question. Tetlock unbundles them before analyzing any of them.

2. **Base rates before reasoning.** Before touching the user's specific situation, Tetlock establishes how often first-time buyers stay 7+ years, how often markets appreciate above trend, and what the alternative investment returns look like. These base rates are the prior. Everything else adjusts from them.

3. **Decomposition produces a number.** Not a feeling, not a narrative, not "it depends." A compound probability that can be compared directly against felt confidence. The calibration gap (75% felt vs. 15-20% calculated) is the deliverable.

4. **Leverage points focus action.** Instead of "here are ten things to consider," the decomposition reveals that one factor (tenure) dominates everything else. This tells the user exactly where to focus their thinking.

5. **Update triggers make the forecast dynamic.** The answer isn't a static "don't buy." It's a conditional: "at current rates with typical tenure, the odds are unfavorable; here's exactly what changes the math."

Von Neumann decomposes the problem structure. Feynman tests whether you understand the problem. Munger finds how the solution dies. Tetlock asks: given everything you know, what's the actual probability, and is your confidence calibrated to it? The answer is almost always "no, you're overconfident," and the decomposition tells you exactly where the overconfidence lives.
