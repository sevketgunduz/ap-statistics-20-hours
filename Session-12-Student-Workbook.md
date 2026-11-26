# Session 12 — The Normal Distribution, Sampling Distributions and the Central Limit Theorem

**AP Statistics · Twenty-Hour Course · Student edition, to work through on your own**
**CED Topics 2.11, 2.12 · About 344 minutes, plus homework**

---

## How to use this

Session 11 attached a number to every outcome of a random process: a **discrete** random variable, whose values you could list, each with a probability. Today the variable stops being listable. A fill of coffee can be 349.6 ml or 349.61 ml; a wait can be any length of time. A **continuous random variable** gives probabilities to **intervals**, and the most important model for one is the **normal distribution**, a symmetric bell fixed by its mean μ and standard deviation σ. Probabilities are **areas** under it, and you will work in both directions: from a boundary to an area, and from an area back to a boundary (2.11).

The second half is the hinge of the course. Every statistic from a random sample would have come out differently from a different sample. The distribution of a statistic over every possible sample of one size is its **sampling distribution** (2.12), and you will see it by **simulation**: draw many random samples, record the statistic, look at the result. The means centre near the population mean, grow less variable as the samples grow, and — the **central limit theorem** — take an approximately normal shape even when the population does not. You will also meet the **randomization distribution**, built by reallocating an experiment's responses to its treatment groups: it is what Session 7's *statistically significant* was pointing at.

:::note amber Write first, then reveal
Every **Your turn** box asks you to do something before the text shows you the answer. **Do it on paper first.** Every sketch, every probability, every boundary and every description on these pages is hidden behind a reveal so that you cannot read it before you commit. A wrong answer you wrote and then corrected stays with you; a right one you read does not.
:::

**What you need:** paper, a pen, a calculator (normalcdf and invNorm on a TI-84, or Table A from the exam's formula pages), and the **Central Limit Theorem Explorer**, which is embedded in Part 5 and is also on the course's Interactive page. Part 5 is best done with it; a recorded run is in the reveals if it is unavailable.

### How this maps to your tutor's document

Working alone with a pen is slower than working with a tutor, so each part is given about a quarter longer than the tutor's segment. Take the time: Part 5 is the idea the whole of the rest of the course stands on.

| Your section | Tutor's section | Minutes |
|---|---|---|
| Part 1 — Your Session 11 homework, and a warm-up | 0–16 Homework debrief and diagnostic | 20 |
| Part 2 — Theory: the normal distribution, sampling distributions and the central limit theorem | 16–100 Theory | 105 |
| Part 3 — The café's coffee machine: short fills, full cups and overflow | 100–152 Scenario A | 65 |
| Part 4 — Reversing Interpretations with four shaded curves from the gym | 152–178 Activity | 33 |
| Part 5 — St Mary's waiting times: samples, means and the central limit theorem | 178–234 Scenario B | 70 |
| Part 6 — On your own: the library's hours in the building, and members' ages | 234–260 Solo case | 33 |
| Part 7 — Explain it back | 260–274 Teach it back | 18 |
| **Total** | **274 minutes** | **344** |

If your tutor has not yet set the **Session 10 test**, take it before Part 1: 18 questions, 35 minutes, timed, answer key closed.

### The conventions you will use all session

| Convention | What to do |
|---|---|
| A normal model | write it in words: *"X is approximately normal with mean … and standard deviation …"*, with units |
| The sketch | before every normal calculation: the curve, μ, the boundary, the shaded region, and the statement, such as P(X > 360) |
| Rounding | z to 2 decimal places; probabilities to 3; boundaries to 1, with units |
| Calculator keys | normalcdf and invNorm are routes, never an answer on their own: show the distribution, boundary, direction and number |
| The empirical rule | percentages with **about**, and only for boundaries 1, 2 or 3 standard deviations from the mean |
| < and ≤ | the same for a continuous variable: a single value has no area |
| The most extreme p% | split equally, p ÷ 2 in each tail |
| Three distributions | the **population** distribution, the distribution of the **sample data**, the **sampling distribution** of the statistic |

:::note red Content and names the course description does not have
**Normal probability plots** (Barron's pdf 312–313, and the Princeton Review) have **zero occurrences** in the course description. Whether a normal model fits is judged from the **shape** of a graph and by comparing **proportions** with the model's; no special plot is examinable.

**The normal approximation to the binomial** and the **continuity correction** (5 Steps pdf 191–195 and 274; Barron's pdf 322 and 324) are also absent. A binomial probability in this course is computed with the binomial probability function from Session 11. **Inflection points** at μ ± σ (5 Steps pdf 92, Barron's pdf 142) are absent too.

Three names you may meet that the framework does not use. **N(μ, σ)** and **N(0, 1)** (5 Steps pdf 92): write the model in words instead. A **density curve**: the framework says **normal curve** for today's curve, and uses "density curves" only once, for chi-square, in a later unit. **normalcdf** and **invNorm** are calculator keys: allowed, and never an answer on their own.
:::

:::note teal What the exam gives you, and what it does not
Checked against the course description's copy of the formula pages, pdf 233–238. There is **no row for the normal distribution and no z formula**: you supply z = (x − μ) ÷ σ, x = μ + zσ and 68–95–99.7 yourself. You **are** given **Table A: Standard Normal Probabilities**, headed *"Table entry for z is the probability lying below z"* — the area to the **left**. The formula pages also print the mean and standard deviation of a sample mean (pdf 234); that is Session 18's, and nothing today uses it.
:::

---

## Part 1 — Your Session 11 homework, and a warm-up

Get out your marked Session 11 homework and make two lists: the questions you got **wrong**, and the questions you marked with a **?**, including the ones that turned out right.

**Two specific things to check.** Both come back today.

- **Part C3: did you read "at least eleven" in the right direction?** It wanted P(X ≥ 11) = P(X = 11) + P(X = 12) = 0.275. If you wrote 1 − P(X ≤ 11) or P(X ≤ 11), spend real time here, because **every normal question today is a direction question**: Table A gives the area to the **left**, and a "more than" question wants the area to the right. One thing gets easier: for a continuous variable, "at least" and "more than" give the same area, because a single value has none.
- **Part D: did you treat a simulation's estimate as the truth?** D3's "the simulation proves the probability is 0.100" was the error. Today's sampling distributions are **simulated**, and 1,000 simulated sample means **approximate** the sampling distribution; they are not it.

Worth a minute each if they were wrong: **B5**, stopping at the variance — σ, not σ², is the parameter that sizes a normal curve — and **E2**, the reading group's ten members drawn without replacement from forty. Today's random samples are drawn without replacement too, and that is fine, because nothing today claims a binomial model.

### Warm-up: four questions on position, shape and repeated samples

:::yourturn
Answer all four on paper before revealing.

1. A distribution has mean 50 and standard deviation 10. What is the z-score of 65? What value has a z-score of −2?
2. A pupil's mark is at the 90th percentile of her year. What does that tell you, and what does it not tell you?
3. 400 mock marks make a histogram that is unimodal and symmetric, with mean 62 and standard deviation 12. Without calculating, roughly what share of the marks lie between 50 and 74?
4. In Session 1, a random sample of 25 Lincoln High students had a mean journey of 21.4 minutes. If a second random sample of 25 were taken, would its mean be 21.4? Is 21.4 a parameter or a statistic?
:::

:::reveal Reveal — the four warm-up answers
1. z = (65 − 50) ÷ 10 = **1.50**; the value with z = −2 is 50 + (−2)(10) = **30**. Write x = μ + zσ under the formula now: it is the second half of every boundary question today.
2. **90% of the year's marks are at or below hers** (1.7.A.6, Session 3). It does **not** say she scored 90%, and it does not tell you her mark. If you wrote "she got 90%", read *Percentiles and proportions for comparing positions* in Part 2 slowly.
3. **About two thirds** — the empirical rule in Part 2 says about **68%**, because 50 and 74 are one standard deviation either side of 62.
4. **No**, almost certainly not: a different 25 students give a different mean. 21.4 is a **statistic** — computed from a sample, and it varies from sample to sample. The distribution of all the means you could have got is the **sampling distribution**, and it is Part 2's second half.
:::

---

## Part 2 — Theory: the normal distribution, sampling distributions and the central limit theorem

Read this part in full before you do anything else. It states every rule the rest of the session uses, in the order the course description states them, each with its formula, what it does **not** say, a bare illustration and a real study. Read the bare one first — it shows the structure with nothing to distract you. Then read the study, which shows the rule doing something.

The bare case is one made-up normal model with **mean 50 and standard deviation 10**, used for every normal rule, and two tiny made-up data sets for the sampling half: the population **{2, 4, 6, 8}**, and **six units** split three and three between two treatments. The café, the gym and St Mary's come afterwards and apply these rules.

The real studies continue the strand from Sessions 6 to 11: the **district** — its 400 Year 11 pupils, now with their marks on the maths and English mock papers, and Session 11's distribution of how many mock papers each pupil passed — and the district's **phonics trial** from Session 7, whose 60 Year 1 classes were assigned to the new or the existing programme by random number.

### What Sessions 1, 3 and 11 established, and what today adds (recalled)

Say all six of these back before you read on. If one has gone, reread that part of the earlier session now, because everything below is phrased in them.

| From earlier sessions | In one line | Code |
|---|---|---|
| The z-score | z = (x − μ) ÷ σ, the number of standard deviations a value lies above (+) or below (−) the mean | 1.9.D.2 |
| Comparing positions | z-scores compare the relative position of values within or between distributions | 1.9.E.1 |
| The pth percentile | the value with p% of the data **at or below** it | 1.7.A.6 |
| Shape | unimodal or not, symmetric or skewed, described from a graph (Session 2) | 1.6.A |
| Parameter and statistic | a parameter is a single fixed value describing a population or distribution; a statistic is computed from a sample and varies from sample to sample | 2.9.A.1 |
| A discrete random variable | values that can be listed, each with a probability, the probabilities totalling 1 | 2.8.A.1–A.2 |

What those sessions could not do. Session 11's distributions put a probability on **each value**, which works only when the values can be listed. A wait, a fill or a mark measured finely enough has no list. And Session 1's statistic was known to vary from sample to sample, but nothing described **how** it varies: what values it takes over all the samples one could draw, how often each, and with what shape. Those two gaps are topics 2.11 and 2.12.

*Illustration:* for the made-up normal model with μ = 50 and σ = 10, Session 3 could already say that 65 has z = 1.5. What it could not say is what share of all values lie above 65 — that needs the area under a curve.

*Education example:* Session 11's governors described X = the number of mock papers a pupil passed, with values 0 to 4 and a probability for each. Their next question — *what share of pupils scored above 80 on the maths paper?* — is about a mark out of 100, and needs the whole of today's first half; and the improvement team's sample of 40 pupils, whose mean of 3.15 papers Session 11 called a statistic, raises the second half's question: how far could a sample of 40 have landed from 3.07 by chance alone?

### Continuous random variables (2.11.A.1)

A **continuous random variable** is a variable that can take on **any value within a specified domain**. **Every interval** within the domain has a probability associated with it.

The word doing the work is *interval*. A discrete random variable gives a probability to each value; a continuous one gives a probability to each stretch of values — between 340 and 360 ml, more than 45 minutes — and a single exact value carries no probability of its own, because a single point has no width. That is why, for a continuous variable, P(X < a) and P(X ≤ a) are equal.

What it does not say. It does not say the values must be measured with infinite precision: a fill recorded to the nearest millilitre is still modelled as continuous, because its possible values are so many and so close together. It does not say every interval has the **same** probability. And it does not say probabilities stop totalling 1 — they still do, as an area rather than a sum (2.11.D.1).

*Illustration:* a variable that can take any value from 0 to 10: 3, 3.1, 3.14 and every value between. You cannot list them. "X lies between 2 and 5" has a probability; "X equals 3.14 exactly" has none.

*Education example:* let **T = the time a randomly chosen Year 11 pupil takes to finish the district's 60-minute online mock**. T can be any value from 0 to 60 minutes — continuous. Session 11's X, the number of papers passed, could only be 0, 1, 2, 3 or 4 — discrete. A mock **mark** out of 100 is strictly whole numbers, but with a hundred values packed close together it is modelled as continuous, which is how the district treats it below.

### The normal distribution: its shape, and what it can model (2.11.A.2–A.4)

**Many** continuous random variables are well modelled by a **normal distribution** (2.11.A.2). A normal distribution can be described as a **continuous, unimodal, bell-shaped and symmetric** curve (2.11.A.3). A normal curve can be used to model **a distribution of data** and **a continuous random variable** (2.11.A.4).

Four words describe it, and each is checkable: one peak; mirror-image halves; a bell, with most of the area near the centre and thin tails on both sides; no gaps. Because it is symmetric and unimodal, its mean, its median and its peak are all at the centre. It can model a variable — the volume of the **next** fill — or a set of data already collected — the **100 fills the owner measured** — and in the second case it is a description of the data's shape, to be checked against them.

What it does not say. It does not say *every* continuous variable is normal: 2.11.A.2 says **many**, and waiting times, incomes and journey times are routinely right-skewed. It does not say data are ever exactly normal — real data are at best **approximately** normal, which is the word the course description uses in 2.11.D.1. And it does not say that a symmetric data set is normal: symmetric with two peaks, or symmetric and flat, is not bell-shaped.

*Illustration:* the curve with μ = 50 and σ = 10 has a single peak at 50, the half above 50 mirrors the half below, the mean and median are both 50, and the curve thins out in both directions without ever reaching zero.

*Education example:* the district's **400 maths mock marks** have mean **62.00**, standard deviation **11.97** and median **62**; their histogram is unimodal and symmetric. 277 of the 400 marks (69.3%) lie within 12 marks of 62, 386 (96.5%) within 24 marks, and all 400 within 36 marks. The district models the marks with a **normal curve with mean 62 and standard deviation 12** (2.11.A.4). The same district's Session 11 variable, the number of papers passed, is **left-skewed** — 0.450 of pupils passed all four — and no normal curve describes it (2.11.A.2: many, not all).

### μ and σ, and what σ does to the curve (2.11.A.5)

The normal distribution, or normal curve, is identified by **two parameters**, the mean **μ** and the standard deviation **σ**. The **smaller** the standard deviation, the **taller and more concentrated** the curve is around its mean; the **larger** the standard deviation, the **shorter and less concentrated**.

μ places the curve: it is the centre, the line of symmetry. σ sizes it: how far the bulk of the curve spreads either side of the centre. Two numbers fix everything — every area, every percentile — which is why a normal model is written with both.

![Two normal curves with mean 50, one with standard deviation 5 and one with standard deviation 10](figures/s12-theory-sigma.svg)

*Same mean, different spread. The σ = 5 curve is exactly twice as tall as the σ = 10 curve, because both must enclose an area of 1.*

What it does not say. It does not say a taller curve has more area: every normal curve encloses exactly 1, so concentrating it must make it taller. It does not say μ and σ are statistics — for a model they are parameters, single fixed values (2.9.A.1), even when they were estimated from data. And changing μ does not change the shape, only the position.

*Illustration:* the figure above. Halving σ from 10 to 5 doubles the height of the peak and halves the width at every height.

*Education example:* the district's **English** mock has the same mean as the maths mock, **62**, but a standard deviation of **8** against maths' **12**. The English curve is the taller and narrower one. That is why 18 marks above the mean — a mark of 80 — is **1.50** standard deviations up on the maths paper and **2.25** on the English: the same distance in marks is further out on the narrower curve.

### The standard normal distribution, and standardising (2.11.B.1)

A **standard normal distribution** is a normal distribution with **mean μ = 0 and standard deviation σ = 1**. Its variable is written **Z**.

:::formula
z = (x − μ) ÷ σ        and backwards        x = μ + zσ

x — a value of the normal variable X   ·   μ, σ — its mean and standard deviation   ·   z — the same position on the standard normal
:::

Session 3's z-score is the bridge: subtracting μ and dividing by σ turns **any** normal variable into the standard normal, so one table — Table A — serves every normal model in the world. The backwards form, x = μ + zσ, turns a position on the standard normal into a value of X, and is the second half of every boundary question. Rearranged once more, the same line gives **μ = x − zσ** or **σ = (x − μ) ÷ z**: when an area and one parameter are known, the other can be calculated, which is how 2.11.B's *calculate the mean and standard deviation for a normal distribution* is met in practice.

What it does not say. It does not say z has units: (x − μ) and σ share units, which cancel. It does not say standardising makes a variable normal — it shifts and rescales, and a skewed variable standardised is still skewed. And z must be computed with the model's own μ and σ, not with some other distribution's.

*Illustration:* for μ = 50 and σ = 10, the value 65 has z = (65 − 50) ÷ 10 = **1.50**, and z = −0.80 is the value 50 + (−0.80)(10) = **42**. If instead a normal variable has σ = 10 and its lowest 10% lie below 37.2, then z = −1.28 marks that boundary and μ = 37.2 − (−1.28)(10) = **50.0**.

*Education example:* the district's English results report that **10.6%** of pupils scored above **72** and that the mean was **62**, but not the standard deviation. The area to the left of 72 is 1 − 0.106 = 0.894, Table A gives z = **1.25** for it, and σ = (72 − 62) ÷ 1.25 = **8.0** marks — the English standard deviation, recovered from one percentage.

### The empirical rule: 68, 95 and 99.7 (2.11.C.1)

The **empirical rule** can be used to **estimate** the area of a region under the normal curve. For a normal distribution, **approximately 68%** of observations lie within **1** standard deviation of the mean, **approximately 95%** within **2**, and **approximately 99.7%** within **3**. It is also called the **68–95–99.7 rule**.

:::formula
μ ± σ: about 68%        μ ± 2σ: about 95%        μ ± 3σ: about 99.7%
:::

With the curve's symmetry it gives more than three numbers. Half of 68% is **34%** between μ and μ + σ; the 32% outside μ ± σ splits into **16%** in each tail; the 5% outside μ ± 2σ splits into **2.5%** in each tail; (95 − 68) ÷ 2 = **13.5%** lies between 1 and 2 standard deviations on each side.

![A normal curve with mean 50 and standard deviation 10 with the 68, 95 and 99.7 percent intervals bracketed](figures/s12-theory-empirical.svg)

*The rule on μ = 50, σ = 10, with the z-scores under the values. The course description's guide asks for exactly this sketch: the mean labelled and 1, 2 and 3 standard deviations marked off.*

What it does not say. It does not give exact areas: the exact area within μ ± σ is 0.683, and every empirical-rule answer says *about*. It does not help with boundaries that are not whole numbers of standard deviations from the mean — 340 ml with μ = 350 and σ = 8 is 1.25 standard deviations away, and needs Table A. And it does not apply to a distribution that is not approximately normal; Scenario B shows a right-skewed population where using it for one patient goes wrong in both tails.

*Illustration:* for μ = 50 and σ = 10: about 68% between 40 and 60, about 95% between 30 and 70, about 99.7% between 20 and 80; about 16% above 60 and about 2.5% below 30.

*Education example:* the district's maths mock, modelled with μ = 62 and σ = 12: about 68% of marks between 50 and 74, about 95% between 38 and 86, about 99.7% between 26 and 98. The 400 actual marks gave 69.3%, 96.5% and 100% — close, and not equal, which is what *approximately* means. And the governors' quick question, *roughly how many pupils fell below the pass mark of 50?*, is about 16% — 64 of 400 — without a table; the data had 59.

### Probability as area under the normal curve (2.11.D.1)

If the distribution of a random variable is approximately normal, the probability that it takes a value **within a particular interval** is the **area under the normal curve over that interval**. The **total** probability, or area, under the curve is **1**.

:::formula
P(a < X < b) = area under the curve between a and b

with Table A, which gives the area to the LEFT of z:
P(X < a) = table(z_a)        P(X > b) = 1 − table(z_b)        P(a < X < b) = table(z_b) − table(z_a)
:::

Four steps, every time, in this order. **Sketch**: the curve, μ marked, the boundary marked, the region shaded, and the statement written, such as P(X > 65). **Standardise**: z = (x − μ) ÷ σ, to 2 decimal places. **Read**: Table A, or technology (normalcdf with the lower boundary, the upper boundary, μ and σ). **Check** against the sketch: a shaded tail beyond the mean is less than 0.5; a region containing the mean is more than whatever it contains on one side.

What it does not say. It does not say Table A answers the question — it gives the area to the **left**, and a "more than" question wants the area to the right; reading the table's number as the answer is the session's first trap, and the sketch is what catches it. It does not distinguish < from ≤ for a continuous variable. And it does not apply when the variable is not approximately normal: an area under a curve that does not fit the variable is the area under the wrong curve.

*Illustration:* for μ = 50 and σ = 10: P(X > 65) has z = 1.50, Table A gives 0.9332 to the left, so P(X > 65) = 1 − 0.9332 = **0.067**. P(45 < X < 60) has z = −0.50 and 1.00, so 0.8413 − 0.3085 = **0.533**.

*Education example:* for the maths mock (μ = 62, σ = 12), the share of pupils **below the pass mark of 50** is P(X < 50) = P(Z < −1.00) = **0.159**, and the share **above 80**, the distinction line the governors asked about, is P(X > 80) = P(Z > 1.50) = 1 − 0.9332 = **0.067**. The 400 actual marks gave 59 below 50 (0.148) and 24 above 80 (0.060). A governor who reported 0.933 for "above 80" would have said that 93% of pupils earned a distinction.

### From an area back to a boundary: the four interval forms (2.11.E.1–E.2)

The **boundaries** of an interval associated with a **given area** can be determined using **technology** or using **z-scores and a standard normal table** (2.11.E.1). The intervals are found by assigning the right **inequality** to the boundaries; with p a number between 0 and 100, a a lower boundary and b an upper boundary (the course description writes them as x with subscripts a and b) (2.11.E.2):

| Form | Statement | Meaning |
|---|---|---|
| i | P(X < a) = p ÷ 100 | the **lowest** p% of values lie to the left of a |
| ii | P(a < X < b) = p ÷ 100 | p% of values lie **between** a and b |
| iii | P(X > b) = p ÷ 100 | the **highest** p% of values lie to the right of b |
| iv | P(X < a) = ½ × p ÷ 100 and P(X > b) = ½ × p ÷ 100 | the **most extreme** p%, split **equally** into the two tails |

:::formula
find z with the right AREA TO ITS LEFT, then x = μ + zσ

lowest p%: area left = p ÷ 100        highest p%: area left = 1 − p ÷ 100
middle p%: area left of b = ½ + ½ × p ÷ 100, and a is its mirror image
:::

This is the 2.11.D calculation run backwards: the area is given, the boundary is wanted. Table A is used from the inside out — find the entry nearest the area, read off z — or technology's invNorm takes the area to the left with μ and σ. Either way, the **area to the left** is what goes in, which is why the highest p% needs 1 − p ÷ 100.

![Four normal curves with mean 50 and standard deviation 10, one for each interval form](figures/s12-theory-four-intervals.svg)

*The four forms on μ = 50, σ = 10. In iv the 5% is not in one tail: 0.025 sits in each.*

What it does not say. It does not say "the top 5%" and "the most extreme 5%" have the same boundary: the first puts 0.05 above b, the second only 0.025, and the boundary moves from z = 1.645 to z = 1.96. It does not say a boundary is a probability — a is a value of X, with X's units. And it does not let you skip the sketch: the commonest error here is to use the area p ÷ 100 when the area to the left is 1 − p ÷ 100, which puts the boundary on the wrong side of the mean.

*Illustration:* on μ = 50, σ = 10: the **lowest 10%** lie below a = 50 + (−1.28)(10) = **37.2**; the **middle 50%** lie between **43.3** and **56.7** (z = ∓0.67); the **highest 20%** lie above b = 50 + 0.84 × 10 = **58.4**; the **most extreme 5%** lie below **30.4** or above **69.6** (z = ∓1.96).

*Education example:* the district awards a **distinction to the top 10%** on the maths mock. The area to the left of the boundary is 0.90, so z = 1.28 (technology: 1.2816), and b = 62 + 1.28 × 12 = **77.4** marks. Its moderators double-check the **most extreme 5%** of scripts: 0.025 in each tail, z = ∓1.96, so every script below **38.5** or above **85.5** marks.

### Percentiles and proportions for comparing positions (2.11.F.1)

**Percentiles and proportions** may be used to compare the relative positions of individual values **within a normal distribution** or **between normal distributions**.

For a normal model, a value's percentile is the **area to its left**, as a percentage — Session 3's definition (1.7.A.6), with the curve in place of the counted data. Two values from two different normal distributions are compared by their percentiles, or equivalently by the proportion of their own distribution lying above them; the raw values may not be compared at all when the distributions differ in centre or spread.

What it does not say. It does not say the larger value is the more unusual — that depends on each distribution's μ and σ, exactly as Session 3's z-scores showed. It does not say percentile means percentage of marks. And it does not license a normal percentile for a variable that is not approximately normal: for a skewed data set, count the data instead, as the solo case does for Westside.

*Illustration:* 65 on μ = 50, σ = 10 has z = 1.50, the **93.3rd percentile**; 80 on μ = 70, σ = 8 has z = 1.25, the **89.4th percentile**. 65 is the higher position in its own distribution, though 80 is the larger number.

*Education example:* one pupil scored **74** on the maths mock (μ = 62, σ = 12) and **72** on the English (μ = 62, σ = 8). Maths: z = 1.00, the **84.1st percentile**. English: z = 1.25, the **89.4th percentile**. Her lower mark is her relatively better result — 10.6% of the year scored above her in English against 15.9% in maths.

### Sampling distributions: every possible sample of one size (2.12.A.1)

A **sampling distribution** of a statistic is the distribution of values of the **statistic** for **all possible samples of a given size** from a **given population**.

Three things are fixed in that sentence — the statistic, the sample size, the population — and one thing varies: which sample you happened to draw. Each possible sample gives one value of the statistic; the sampling distribution lists them all, with how often each occurs. It is the object Session 1's Sample & Estimate tool was showing, now with a name.

What it does not say. It is **not the distribution of the data in one sample**, and it is **not the population distribution**: the population distribution's values are individuals, the sample data's values are the individuals in one sample, and the sampling distribution's values are **statistics**, one per sample. It does not depend on what sample was actually drawn. And it changes when the sample size changes: the sampling distribution of the mean of 5 is a different distribution from that of the mean of 30.

*Illustration:* the population is the four values **{2, 4, 6, 8}**, with mean 5. Every possible sample of size 2, without replacement, and its mean: {2, 4} → 3, {2, 6} → 4, {2, 8} → 5, {4, 6} → 5, {4, 8} → 6, {6, 8} → 7. The sampling distribution of the sample mean is therefore 3, 4, 5, 6, 7 with probabilities 1/6, 1/6, 2/6, 1/6, 1/6 — centred at 5, the population mean, and narrower than the population: 3 to 7 against 2 to 8.

*Education example:* the district's **400** Year 11 pupils, by the number of mock papers passed — Session 11's distribution, with **μ = 3.07** papers and **σ = 1.07** papers — are now a **population**. The sampling distribution of the mean for samples of **40** is the distribution of x̄ over every one of the possible samples of 40 pupils — a number with more than fifty digits. Session 11's improvement team saw **one** value of it, 3.15. Nobody can list them all; the next subsection is how they are seen anyway.

### Simulating a sampling distribution (2.12.A.2)

The sampling distribution of a statistic can be **simulated** by repeatedly generating a large number of **random samples from the population**, assuming **known value(s) for the parameter(s)**. The value of the statistic is determined and **recorded for each sample**. The resulting distribution of the recorded values **approximates** the sampling distribution.

It is Session 8's simulation method with a new trial: one trial is now *draw a random sample of size n and compute the statistic*. Run it many times and describe the recorded values exactly as Unit 1 described data — **shape, centre, variability**, in context, with n named. Probabilities about the statistic are then estimated as Session 11 estimated them: the number of samples with the event divided by the number of samples.

What it does not say. It does not give the sampling distribution itself, only an approximation to it, which improves with more samples — the law of large numbers again (2.3.A.7). It does not work without a known population: the simulation needs something to draw from. And the number of simulated samples is not the sample size: 1,000 samples of size 30 is n = 30, run 1,000 times.

*Illustration:* a random number generator drew **1,000** random samples of size 2 from {2, 4, 6, 8}. The means came out 3 in 179 samples, 4 in 151, 5 in 355, 6 in 148 and 7 in 167 — relative frequencies 0.179, 0.151, 0.355, 0.148, 0.167 against the exact 0.167, 0.167, 0.333, 0.167, 0.167. Close and not equal: an approximation.

*Education example:* the district simulated **1,000 random samples of 40 pupils** from its 400 records and recorded each sample's mean number of papers passed. The 1,000 means had a mean of **3.07** papers and a standard deviation of **0.16** papers, and ran from 2.50 to 3.50. Two descriptions follow. The improvement team's 3.15 sits well inside them: a sample of 40 landing 0.08 papers above the population mean is ordinary sampling variation, and is not evidence that anything changed. And the means vary far less than individual pupils do — 0.16 papers against σ = 1.07 — which is what averaging 40 pupils buys. With samples of only **4**, the same simulation gave means with standard deviation **0.51** papers, from 1.00 to 4.00.

### Randomization distributions: reallocating the responses (2.12.A.3)

A **randomization distribution** is the distribution of a statistic generated by simulation from **repeatedly randomly reallocating**, or reassigning, the **response values to treatment groups**. The value of the statistic is determined and recorded for **each reallocation**. The resulting distribution **approximates the sampling distribution of the statistic**.

The setting is an **experiment**, not a survey: units were randomly assigned to treatments, and each unit has a response. Keep every response exactly as it was, shuffle which group each response is labelled with — the same group sizes, and within each block if the experiment was blocked — and recompute the statistic. Each reallocation shows a result random assignment **could** have produced if the treatments made no difference to anyone's response. Many reallocations show the whole range of what random assignment alone produces, and the **observed** statistic is then located in it.

What it does not say. It does not change any response: a reallocation moves labels, never values. It does not draw new units from a population — the units are the experiment's own. It is not the distribution of the responses. And locating the observed value in it is a description — "only 4 of 1,000 reallocations gave a difference this large" — not yet a decision rule; how rare is rare enough is Session 15's question (topic 3.7). What it **does** give is the meaning of Session 7's *statistically significant*: a difference too large to be plausibly produced by the random assignment alone.

*Illustration:* six units, three to each treatment. Treatment A's responses are **7, 9, 11** (mean 9) and treatment B's **4, 5, 6** (mean 5): the observed difference A − B is **4**. There are exactly 20 ways to choose which three responses are labelled A, so the randomization distribution can be listed in full.

![Dotplot of the 20 reallocation differences for the six responses](figures/s12-theory-randomization.svg)

*The 20 differences run from −4 to 4, symmetric about 0. The observed 4 is the largest, reached by 1 reallocation in 20 — the one that actually happened.*

*Education example:* the district's **phonics trial** from Session 7. **60** Year 1 classes, **30** assigned to each programme by random number; the response is each class's mean reading score at the end of term. The new-programme classes averaged **103.483** and the existing-programme classes **99.667**: a difference of **3.82** points. The district's analyst reallocated the **60 class scores**, 30 and 30, **1,000** times. The differences centred at **0.0** (−0.02), with standard deviation **1.35** points and a range from −3.98 to 4.57; only **4** of the 1,000 reached 3.82. A gap this large is something random assignment alone rarely produces — which is what Session 7's analyst meant by calling it statistically significant. Note the trap the real setting shows: the units are **classes**, so the 60 class scores are reallocated, not the individual pupils' scores; reallocating pupils would simulate an experiment that never happened.

### The central limit theorem: a statement about shape (2.12.A.4)

The **central limit theorem (CLT)** states that the **sampling distribution of a mean of a random sample** has a **shape** that can be approximated by a **normal distribution**. The **larger the sample**, the better the approximation.

That is the whole statement in the course description, and the word that matters is **shape**. Whatever shape the population has — skewed, two-peaked, lumpy — the means of random samples from it settle into a bell as n grows. The simulations alongside it show two more things, as description: the means centre near the population mean, and they are less variable than individuals, more so the larger n is.

![A right-skewed made-up population and the means of 1,000 samples of size 5 and size 30](figures/s12-theory-clt.svg)

*A made-up, strongly right-skewed population. Means of samples of 5 are still skewed; means of samples of 30 are close to normal. All three are drawn on the same scale.*

What it does not say. It does **not** say the population becomes normal, and it does **not** say the data in one large sample look normal — both keep the population's shape. It is about the **mean**; it says nothing about the median or the largest value. It needs **random** samples. It does not say how large is large enough — the course description's working rule, *n ≥ 30*, is essential knowledge 4.1.B.3 and arrives in Session 18. And it gives no formula for the spread of the means: that is 4.1.A.1, also Session 18.

*Illustration:* the figure. Population: μ = 10.00, σ = 9.99, a long right tail. Means of 1,000 samples of 5: still right-skewed, centred at 10.15, standard deviation 4.57. Means of 1,000 samples of 30: approximately normal, centred at 9.89, standard deviation 1.78.

*Education example:* the district's papers-passed population is **left-skewed** — 45% of pupils at the maximum of 4. Means of 1,000 samples of **4** pupils are still left-skewed, bunched toward the top with a tail down to 1.00. Means of 1,000 samples of **40** are roughly symmetric and approximately normal, centred at 3.07. The population did not change between the two simulations; only n did.

### Ten self-checks before Part 3

:::yourturn
Answer all ten on paper. If one goes wrong, reread that subsection's "what it does not say" paragraph before you start Part 3.

1. Why does P(X < 340) equal P(X ≤ 340) for a fill volume, when Session 11 made so much of the difference?
2. Give the four words that describe a normal curve, and one continuous variable a normal curve would not fit.
3. Two normal curves have the same mean; one is twice as tall as the other. What can you say about their standard deviations?
4. μ = 50, σ = 10. Give the z-score of 42, and the value with z = 1.28.
5. μ = 50, σ = 10. Without a table, about what percentage lie above 70, and about what percentage between 40 and 50?
6. μ = 50, σ = 10. Someone writes P(X > 65) = 0.933. What did they do, and what is the answer?
7. μ = 50, σ = 10. Give the boundaries of the most extreme 5%, and say why the answer is not about 66.4.
8. What is the difference between the distribution of the sample data and the sampling distribution of the sample mean?
9. In a randomization distribution, what is reallocated and what is kept fixed?
10. A population is strongly skewed. What does the central limit theorem say about it, and about the means of random samples of 50 from it?
:::

:::reveal Reveal — the ten self-checks
1. A fill is **continuous**: probabilities belong to intervals, and a single value has no area (2.11.A.1, 2.11.D.1). Session 11's counts were discrete, and there a single value had a whole bar.
2. **Continuous, unimodal, bell-shaped, symmetric** (2.11.A.3). A right-skewed variable such as a waiting time: many, not all, continuous variables are normal (2.11.A.2).
3. The taller one has **half** the standard deviation: both enclose area 1, so the more concentrated curve must be the taller (2.11.A.5).
4. z = (42 − 50) ÷ 10 = **−0.80**; x = 50 + 1.28 × 10 = **62.8** (2.11.B.1).
5. **About 2.5%** above 70 (half of the 5% outside 30–70); **about 34%** between 40 and 50 (half of 68%) (2.11.C.1).
6. They reported Table A's area to the **left** of z = 1.50. The question wants the right tail: 1 − 0.933 = **0.067** (2.11.D.1). A sketch shows a small right tail, which cannot be 93% of the curve.
7. **30.4 and 69.6**, with 0.025 in each tail, z = ∓1.96. About 66.4 is the boundary of the **highest** 5% — all 5% in one tail, z = 1.645 — which is a different question (2.11.E.2).
8. The first has one value for each **individual** in one sample. The second has one value for each **sample** — its mean — over all possible samples of that size (2.12.A.1).
9. The **labels** — which treatment group each response belongs to — are reallocated at random. Every **response value**, and the group sizes, stay exactly as they were (2.12.A.3).
10. **Nothing about the population**, which stays skewed. The sampling distribution of the mean of 50 has a shape that is **approximately normal** (2.12.A.4).
:::

---

## Part 3 — The café's coffee machine: short fills, full cups and overflow

The café from Sessions 2 to 11. The coffee machine whose warm-up Sessions 4 and 5 modelled has a **regular** setting, and the manufacturer says the volume it dispenses is **approximately normal with mean 350 ml and standard deviation 8 ml**. The menu promises **at least 340 ml**, and the regular cup holds **370 ml** before it overflows.

The owner did not take the specification on trust: she measured **100 regular fills** to the nearest millilitre. They have mean **350.12 ml**, standard deviation **8.02 ml** and median **349.5 ml**, and run from 335 to 367 ml. Counted from the 100 values: **67** lie between 342 and 358 ml, **97** between 334 and 366 ml, and all **100** between 326 and 374 ml; **10** are below 340 ml.

![Histogram of the 100 measured regular fills with the normal curve for mean 350 and standard deviation 8 drawn over it](figures/s12-cafe-fills.svg)

*The 100 fills in 4-ml bins, with the manufacturer's curve scaled to 100 fills.*

### The owner's 100 measured fills, and whether a normal curve fits them

:::yourturn
1. Define the random variable for one fill, and say whether it is discrete or continuous.
2. Describe the histogram in the course description's words. Does a normal curve look reasonable?
3. Check it with numbers: the model says about 68%, 95% and 99.7% within 342–358, 334–366 and 326–374 ml. Compare with the counts above and give a verdict.
4. Are 350.12 and 8.02 parameters or statistics? And 350 and 8?
5. Write the model in one sentence, the way you will write it all session.
:::

:::reveal Reveal — a continuous variable, a normal curve that fits, and its two parameters
1. Let **X = the volume dispensed in one randomly chosen regular fill, in ml**. **Continuous**: it can take any value in a range, even though the owner measured to the nearest ml (2.11.A.1).
2. **Unimodal, roughly symmetric, bell-shaped**, with mean 350.12 and median 349.5 almost equal; the curve follows the bars. Reasonable (2.11.A.3–A.4).
3. 67, 97 and 100 of the 100 against about 68, 95 and 99.7: close on all three. The data are **consistent with the model** — not proof, since 100 fills are a sample, but no reason to doubt it. A miss of one fill in a hundred is noise; Part 5 shows you what a real misfit looks like.
4. 350.12 and 8.02 are **statistics**, from 100 measured fills. 350 and 8 are the model's **parameters**, single fixed values (2.9.A.1). The statistics are close to the parameters, as Session 1 would expect.
5. *X is approximately normal with mean 350 ml and standard deviation 8 ml.*
:::

### The empirical rule on the regular setting

:::yourturn
1. Sketch the curve. Mark 350, and 1, 2 and 3 standard deviations either side.
2. About what percentage of fills lie between 342 and 358 ml? Between 334 and 366 ml?
3. About what percentage are above 366 ml? Below 342 ml? Between 350 and 358 ml?
4. Can the empirical rule tell you how many fills fall short of the menu's 340 ml? Why or why not?
:::

:::reveal Reveal — 68, 95 and 99.7 on the café's axis
1. **326, 334, 342, 350, 358, 366, 374** along the axis, with 350 at the peak. The course description's guide asks for exactly this sketch.
2. **About 68%**; **about 95%** (2.11.C.1).
3. **About 2.5%** above 366 — half of the 5% outside 334–366. **About 16%** below 342 — half of the 32% outside 342–358. **About 34%** between 350 and 358 — half of 68%. If you gave 5% above 366, you used both tails for a one-tail question.
4. **No.** 340 is 1.25 standard deviations below 350, not a whole number of standard deviations, so the rule has no number for it. That needs Table A or technology, which is next.
:::

### Short of 340 ml, over 370 ml: areas under the curve

:::yourturn
Sketch, standardise, read, check — in that order, every time.

1. What proportion of regular fills fall short of the 340 ml on the menu? Sketch first and write the probability statement.
2. Check your answer against the sketch and against the data.
3. What proportion of regular cups overflow — more than 370 ml?
4. Write the calculator version of question 3, and say why it is not an answer on its own.
5. What proportion of fills lie between 340 and 360 ml?
6. Interpret your answer to question 1 in a sentence the owner can use.
:::

:::reveal Reveal — four areas, and the sketches that go with them
1. Left tail below 340: P(X < 340). z = (340 − 350) ÷ 8 = **−1.25**; Table A gives **0.1056**; P(X < 340) = **0.106** (2.11.D.1).
2. A left tail below the mean: well under 0.5. The data had 10 of 100 below 340, 0.100 — close.
3. Right tail beyond 370. z = (370 − 350) ÷ 8 = **2.50**; Table A gives 0.9938 to the left; P(X > 370) = 1 − 0.9938 = **0.006**.
4. normalcdf(370, 1E99, 350, 8) = 0.006. It is a **route**: the answer names the distribution, the boundary, the direction and the probability — *X is approximately normal with mean 350 and SD 8; P(X > 370) = P(Z > 2.50) = 0.006.*
5. z = −1.25 and 1.25: 0.8944 − 0.1056 = **0.789**.
6. *About 10.6% of regular fills — roughly one in ten — are short of the 340 ml the menu promises.*

![Four sketches of the regular-fill curve: below 340, above 360, the shortest fifth and the most extreme 5 percent](figures/s12-cafe-areas.svg)

*Every calculation in this part, sketched. Your sketches should look like these: the region shaded, the boundary marked, the area written beside it.*
:::

### The barista's "89.4% of fills are over 360 ml"

Asked how often a regular fill is over 360 ml, the barista writes:

> *"z = (360 − 350) ÷ 8 = 1.25. Table A says 0.8944. So 89.4% of fills are over 360 ml — the machine is overfilling."*

:::yourturn
1. Before calculating: is 89.4% even possible? Use a sketch.
2. So what is 0.8944?
3. Give the right answer.
4. It is the same as the answer for "short of 340". Coincidence?
5. One sentence: what would have stopped the barista?
:::

:::reveal Reveal — the area the table gives and the area the question asks for
1. **No.** 360 is above the mean, so "over 360" is a right tail, and a tail beyond the mean holds less than half the area. 89.4% fails the check before any arithmetic.
2. The area to the **left** of z = 1.25 — the proportion **under** 360 ml. Table A always gives the left area: its own heading says *probability lying below z*.
3. P(X > 360) = 1 − 0.8944 = **0.106**: about 10.6% of fills are over 360 ml.
4. **No — symmetry.** 340 and 360 are each 10 ml, 1.25 standard deviations, from 350, so the two tails are mirror images with equal area.
5. **The sketch.** Shading the region before looking anything up shows which area is wanted, and that a right tail beyond the mean cannot be most of the curve.

**The sentence to write down:** *Table A gives the area to the left. Sketch and shade first; if the shaded region is a right tail, subtract from 1; and check the answer against the picture — a tail beyond the mean is always less than 0.5.*
:::

### The shortest fifth, and the most extreme 5%

:::yourturn
1. The owner wants the volume below which the shortest fifth of fills fall. Sketch it and write the probability statement.
2. Find z, then the boundary.
3. The machine's service engineer flags the most extreme 5% of fills, short or long. Where are the two boundaries?
4. A trainee gives 336.8 and 363.2 ml. What did they do?
5. The empirical rule said about 95% lie between 334 and 366 ml. Why do your exact boundaries differ slightly?
:::

:::reveal Reveal — two boundaries, and the 5% that is split in two
1. A left tail of area 0.20 with an unknown boundary a: **P(X < a) = 0.20** (2.11.E.2.i).
2. The Table A entry nearest 0.2000 is 0.2005 at **z = −0.84** (technology: −0.8416). a = 350 + (−0.84)(8) = 343.28, so **343.3 ml**. If you got 356.7, you used z = +0.84 — the boundary with 20% **above** it; your sketch has the shortest fifth on the left, so z must be negative.
3. Split equally: **0.025 in each tail**, so z = ∓1.96. a = 350 − 1.96 × 8 = **334.3 ml** and b = 350 + 1.96 × 8 = **365.7 ml** (2.11.E.2.iv).
4. They put 5% in **each** tail, using z = ∓1.645 — that is the most extreme **10%**. (The upper value alone, 363.2, is the boundary of the highest 5%.) The 5% is the total of both tails.
5. The empirical rule's 95% goes with **2** standard deviations; exactly 95% goes with **1.96**. The rule is an approximation: 334 and 366 against 334.3 and 365.7.
:::

### Setting the machine so that only 1% of cups overflow

The owner can change the machine's mean setting but not its standard deviation, which is a property of the mechanism. She wants **no more than 1% of regular cups to overflow** the 370 ml cup.

:::yourturn
1. What is fixed, what is unknown, and what is the probability statement?
2. Find z for an area to the left of 0.99, then μ.
3. She is currently at 350 ml. Does she need to change anything to meet her 1% target?
4. If she raises μ to your answer to question 2, what happens to the proportion of fills short of 340 ml — up or down, and roughly to what?
:::

:::reveal Reveal — solving for μ, and what moving μ does
1. σ = 8 ml is fixed; μ is unknown; **P(X > 370) = 0.01**, so the area to the left of 370 is 0.99.
2. Table A: 0.9901 at **z = 2.33** (technology: 2.3263). μ = x − zσ = 370 − 2.33 × 8 = 351.36, so **351.4 ml** — technology gives 351.39, also 351.4 (2.11.B.1).
3. **No.** At 350 ml, P(X > 370) = 0.006, already under 1%. She could raise the mean to 351.4 ml and still overflow no more than 1% of cups.
4. It goes **down**, from 0.106 to **about 0.08**: 340 is now 11.4 ml below the mean instead of 10. Moving μ slides the whole curve; σ keeps its width.
:::

### A regular fill against a large fill: which is the more unusual?

The **large** setting is approximately normal with **mean 450 ml and standard deviation 12 ml**. One regular fill measured **362 ml** and one large fill measured **465 ml**.

:::yourturn
1. Before calculating: which setting's curve is taller, and why?
2. Which fill is more unusual for its own setting? Use percentiles.
3. Say the same thing with proportions instead.
4. Someone says "465 is bigger, so it is more unusual". Reply.
:::

:::reveal Reveal — percentiles compare, raw volumes do not
1. The **regular** one: σ = 8 against 12, and a smaller standard deviation means a taller, more concentrated curve (2.11.A.5).
2. Regular: z = (362 − 350) ÷ 8 = **1.50**, Table A 0.9332, the **93.3rd percentile**. Large: z = (465 − 450) ÷ 12 = **1.25**, 0.8944, the **89.4th percentile**. The 362 ml regular fill is the more unusual (2.11.F.1).
3. **6.7%** of regular fills are above 362 ml; **10.6%** of large fills are above 465 ml. Fewer of its own setting beat the regular fill.
4. Bigger than what? 465 ml would be absurd for the regular setting and is only 15 ml — 1.25 standard deviations — above the large setting's mean. Each fill is compared with its own curve.

![The regular and large settings' normal curves on one axis, with the 362 ml and 465 ml fills marked](figures/s12-cafe-two-settings.svg)

*The larger σ gives the shorter, wider curve. Each fill's percentile is the shaded area to its left under its own curve.*
:::

### What the café may now write about its machine

:::yourturn
1. Write one short paragraph for the owner, using today's rules and your numbers.
2. Name three things that paragraph may **not** claim.
:::

:::reveal Reveal — the paragraph, and its limits
1. Something like: *"Regular fills are approximately normal with mean 350 ml and standard deviation 8 ml, and the owner's 100 measured fills agree with that model. About 10.6% of fills are short of the 340 ml on the menu, and about 0.6% overflow a 370 ml cup. The shortest fifth of fills are below 343.3 ml, and the most extreme 5% are below 334.3 ml or above 365.7 ml. Raising the mean to 351.4 ml would keep overflows to 1% and cut short fills to about 8%."*
2. That any particular fill will be 350 ml. That the large setting follows the same numbers. That the model survives a service or a change of mechanism. Or that 10.6% is exact — it is a model's area, and the data gave 10 of 100.
:::

---

## Part 4 — Reversing Interpretations with four shaded curves from the gym

This is the course description's own Sample Instructional Activity for topic 2.11. In the original, pairs receive **four pictures of normal distributions with different parts shaded** and write the **question that could have produced each picture**: if 15 is labelled and the curve is shaded to the right of 15, the question is *"What is the probability that a value is more than 15?"* Here you write all four, then check each question by answering it.

The context is the gym from Sessions 1, 9 and 11. Its members' **resting heart rates** are approximately normal with **mean 68 and standard deviation 6 beats per minute (bpm)**.

![Four shaded normal curves of the gym members' resting heart rates, cards A to D](figures/s12-gym-cards.svg)

*Cards A and B give boundaries and hide the area; cards C and D give the area and hide the boundaries.*

### Four cards, and the question each one answers

:::yourturn
1. For each of cards A, B, C and D, write the question that produced it, in words, about the gym's members. Write the probability statement under each.
2. Which two cards ask for an area and which two ask for a boundary? How can you tell at a glance?
:::

:::reveal Reveal — four questions, two of each kind
1. **A:** *What proportion of the gym's members have a resting heart rate above 77 bpm?* — P(X > 77). **B:** *What proportion have a resting heart rate between 59 and 71 bpm?* — P(59 < X < 71). **C:** *Below what resting heart rate are the lowest 20% of members?* — P(X < a) = 0.20. **D:** *Which resting heart rates are the most extreme 5% — below what and above what?* Or: *between which two values do the middle 95% lie?* — 0.025 in each tail. If you wrote "What is the probability of 0.025?" for D, ask what the picture is missing: the 0.025 is given, the boundaries are not.
2. **A and B** give the boundary and want the area: 2.11.D. **C and D** give the area and want the boundary: 2.11.E. In the second pair the question mark sits on the axis.
:::

### Answering the four questions, and which the empirical rule could answer

:::yourturn
1. Now answer your own four questions.
2. Which of the four could the empirical rule have answered, and how closely?
3. Write card A's answer in a sentence about the gym.
:::

:::reveal Reveal — four answers, and one the rule could nearly do
1. **A:** z = (77 − 68) ÷ 6 = 1.50; P(X > 77) = 1 − 0.9332 = **0.067**. **B:** z = −1.50 and 0.50; 0.6915 − 0.0668 = **0.625**. **C:** z = −0.84; a = 68 − 0.84 × 6 = **63.0 bpm**. **D:** z = ∓1.96; **56.2 and 79.8 bpm**.
2. **Only D**, approximately: the middle 95% is about μ ± 2σ, 56 to 80 bpm, against the exact 56.2 and 79.8. A, B and C use boundaries or areas that are not whole numbers of standard deviations.
3. *About 6.7% of the gym's members have a resting heart rate above 77 bpm.*
:::

### Drawing the picture for a question written in words

:::yourturn
The reverse of the reverse: draw the card for each question, then answer it.

1. *What proportion of members have a resting heart rate between 62 and 74 bpm?*
2. *Above what resting heart rate are the highest 10% of members?*
3. What did drawing the card do for you that the formula does not?
:::

:::reveal Reveal — two cards drawn from words
1. 62 and 74 marked and the region between them shaded. They are μ ± σ, so **about 68%** — exactly 0.683.
2. A right tail labelled 0.10 with "?" at its boundary. The area to the left is 0.90, z = 1.28, and b = 68 + 1.28 × 6 = **75.7 bpm**. If you used z = −1.28, look at your sketch: the boundary is above 68.
3. It fixes the **direction** before any number is looked up — which side, which area, which inequality — so the table can only be read one way.
:::

---

## Part 5 — St Mary's waiting times: samples, means and the central limit theorem

St Mary's from Sessions 1 to 11. Session 1 surveyed 84 of its patients and Session 3 summarised their waits, which were right-skewed. The department now has the waiting time — arrival to being seen by a doctor — for **every one of the 5,000 patients it saw last year**: a **population**, with **μ = 36.00 minutes** and **σ = 18.00 minutes**. The quality manager plans to audit the department by taking a **random sample of patients each week** and recording their **mean** wait.

![Histogram of St Mary's 5,000 waiting times](figures/s12-stmarys-population.svg)

*Every patient seen last year. Median 33 minutes, minimum 2, maximum 143. Counted from the 5,000: 72.1% lie between 18 and 54 minutes and 95.9% between 0 and 72; 1.6% waited less than 9 minutes and 4.1% more than 72.*

### The department's 5,000 waits: a population a normal curve does not fit

:::yourturn
1. Describe the population distribution: shape, centre and variability, in context.
2. Suppose one patient's wait were modelled as normal with mean 36 and SD 18 minutes. What does the model say about waits below 0 minutes?
3. 72.1% within one standard deviation and 95.9% within two look like 68 and 95. Does that rescue the model? Compare the tails.
:::

:::reveal Reveal — right-skewed, and wrong in both tails
1. **Right-skewed**, with a peak between 20 and 35 minutes and a long tail out to 143 minutes; the mean, 36.00 minutes, is above the median of 33, as right skew requires; **σ = 18.00 minutes**.
2. z = (0 − 36) ÷ 18 = −2.00, so P(wait < 0) = **0.023** — 2.3% of patients seen before they arrive. Impossible: the model is wrong (2.11.A.2: many continuous variables are normal, not all).
3. **No.** The symmetric intervals hide the skew. Look at the tails separately: the model says **0.067** of waits are under 9 minutes and **0.023** over 72; the population has **0.016** and **0.041** — too much on the left, too little on the right. Shape comes first: a histogram that is plainly skewed is not normal however the 68 and 95 come out.

![St Mary's waits with a normal curve of the same mean and standard deviation drawn over them](figures/s12-stmarys-population-model.svg)

*The normal curve with μ = 36 and σ = 18 puts 0.023 of its area below 0 minutes, too much below 9 minutes and too little beyond 72.*
:::

### Samples of five: the first simulated sampling distribution

:::sim clt-explorer | Central Limit Theorem Explorer | 1240
The population chart at the top never changes. Each draw takes a random sample of size n from it, marks the sample's values under the population, and drops the sample's mean into the chart below; both charts share one scale. The tool opens on St Mary's 5,000 waits with n = 5 and nothing drawn, so you predict the shape and centre of the means and lock the prediction before anything is on screen.
:::

:::yourturn
With the tool on St Mary's waits and n = 5, **before drawing anything**:

1. What shape will the means of samples of five make, and where will they centre? Choose a shape, type a centre and press **Lock my prediction**. Write the prediction down too.
2. Press **Draw 1 sample** five times. Write down one sample's five values and its mean each time.
3. Press **Draw 1,000 samples**. Describe the distribution of the means: shape, centre, variability.
4. The population mean is 36.00. If your 1,000 means centre at, say, 35.6, is that wrong?
:::

:::reveal Reveal — means of five: less skewed, centred near 36, much narrower
1. Any reasoned prediction. A good one: centred near 36, because the samples come from a population centred at 36; **less skewed** than the population, because one long wait is averaged with four others; narrower.
2. Five values scattered under the population — usually several between 20 and 40 and sometimes one long one — and a **mean that changes every time**. Each sample gives one value of the statistic (2.12.A.1).
3. **Still right-skewed, but less than the population**; centred near 36 — the recorded run below gave a mean of **35.59** minutes; **much less variable**, standard deviation about **8.30** minutes against σ = 18.00 (2.12.A.2).
4. **No.** 1,000 simulated means approximate the sampling distribution; a second run gives a slightly different centre. A run of 100,000 samples gave 36.07.
:::

### Samples of thirty: the central limit theorem at work

:::yourturn
1. Set n = 30. Predict the shape and centre again, and lock it.
2. Draw 1,000 and describe the result. Tick **Show a normal curve** to judge the shape.
3. Say the central limit theorem in one sentence, as the course description says it, for this hospital.
4. What happened to the spread of the means between n = 5 and n = 30? Describe it; do not explain it with a formula.
5. Switch the population to the café's fills, keep n = 30, and draw. Then the library's ages. What is the same and what is different?
:::

:::reveal Reveal — approximately normal, centred near 36, narrower again
1. Any reasoned prediction; the strongest is approximately normal, centred near 36, narrower than for n = 5.
2. **Approximately normal** — the curve fits the bars; centred near 36 (the recorded run: **35.84** minutes); standard deviation about **3.28** minutes, against 8.30 for n = 5 and 18.00 for individuals.
3. *The sampling distribution of the mean wait of a random sample of patients has a shape that can be approximated by a normal distribution, and the approximation is better for samples of 30 than for samples of 5* (2.12.A.4).
4. It **shrank**, from about 8.30 to about 3.28 minutes — roughly two and a half times smaller. Bigger samples average away more of the variation between patients. (There is a formula for this spread; it is on the exam's formula pages and it is Session 18's. Today the course description asks you to describe what the simulation shows.)
5. The café's population is already normal, so its means look normal at any n. The library's ages have two peaks, yet the means of 30 are approximately normal too. **The populations differ; the shape of the means converges.**

![St Mary's population and the means of 1,000 random samples of 5 and of 30 waits, on one scale](figures/s12-stmarys-sampling.svg)

*One recorded run, for comparison if the tool is unavailable. The dashed line at 45 minutes is used two sections on.*
:::

### The manager's "with samples of 30 the waits are normal"

The manager's draft report reads:

> *"Thanks to the central limit theorem, with samples of 30 our waiting times are normally distributed. So we can use a normal model with mean 36 and SD 18 minutes, and only 2.3% of patients wait more than 72 minutes."*

One week's random sample of 30 patients waited 17, 18, 18, 19, 19, 20, 24, 26, 26, 27, 27, 28, 31, 33, 33, 34, 36, 36, 38, 43, 44, 45, 47, 52, 52, 53, 58, 63, 65 and 66 minutes.

:::yourturn
1. Name the three distributions that are in play here. Which one does the central limit theorem describe?
2. What shape are the 30 values in that one sample?
3. What is wrong with each half of the manager's sentence?
4. Write the sentence the manager should have written.
:::

:::reveal Reveal — three distributions, and the one the theorem is about
1. The **population** distribution of the 5,000 waits; the distribution of the **sample data** — the 30 waits in one week's sample; and the **sampling distribution** of the mean of 30. The central limit theorem is about the **third only** (2.12.A.1, 2.12.A.4).
2. **Right-skewed**, like the population: from 17 to 66 minutes, median 33.5, mean 36.60. A bigger sample gives you more of the population's shape, not less.
3. **The waits are not normal**, with samples of 30 or any other: the population stays right-skewed. And the **2.3%** uses a normal model for **one patient's** wait, which the population contradicts — **4.1%** of patients actually waited more than 72 minutes, almost twice the model's figure. "More than 72 minutes" is about one patient, and one patient's wait comes from the population, not from the sampling distribution of a mean.
4. *Individual waits are right-skewed, and 4.1% of last year's patients waited more than 72 minutes. The mean wait of a random sample of 30 patients has an approximately normal sampling distribution, which is what makes the weekly audit's mean easy to judge.*

![The population, one sample of 30 waits, and the sampling distribution of the mean for samples of 30](figures/s12-stmarys-three-distributions.svg)

*Three distributions on one scale. Only the third is approximately normal.*

**The sentence to write down:** *The population and the data in any one sample keep the population's shape. The central limit theorem is about the sampling distribution of the sample mean, and only that.*
:::

### How often a sample mean tops 45 minutes: estimates from the simulated means

The manager proposes an alert: flag any week whose sample mean wait is **above 45 minutes**. In the tool, type 45 into **Count the sample means above**.

:::yourturn
1. If nothing about the department changes, how often will the alert fire with samples of 5? Use your run, and then the recorded run's count of 133 of 1,000.
2. And with samples of 30, where the recorded run had 6 of 1,000?
3. Why the difference, in one sentence about spread?
4. Are your two answers the probabilities?
5. Which sample size should the audit use, and why?
:::

:::reveal Reveal — one week in eight against one week in 170
1. 133 ÷ 1,000 = **0.133**: about **one week in eight**, with nothing wrong (Session 11's estimate = samples with the event ÷ samples).
2. 6 ÷ 1,000 = **0.006**: about **one week in 170**.
3. Means of 30 vary much less than means of 5, so a mean above 45 — 9 minutes above μ — is common for n = 5 and rare for n = 30.
4. **Estimates** of them. A run of 100,000 samples gave 0.133 and 0.005. 1,000 samples pin the first down well; the second, being rare, is known less precisely — 6 events is a small count.
5. **Samples of 30**: an alert that fires one week in eight by chance alone would be ignored within a month.
:::

### The reminder experiment reallocated: a randomization distribution

Session 7's experiment at the same hospital: **800** outpatients, **blocked by booking method** — 400 who booked themselves online and 400 booked by the hospital — and within each block **200 were randomly assigned a text reminder** and 200 none. The response was whether the patient missed the appointment.

| | Text: missed | No text: missed |
|---|---|---|
| Self-booked online (200 + 200) | 8 | 12 |
| Booked by the hospital (200 + 200) | 30 | 50 |
| **Total (400 + 400)** | **38 (9.5%)** | **62 (15.5%)** |

Session 7's statistician called the difference statistically significant, and you took it on trust. Now you see where it comes from.

:::yourturn
1. Define the statistic, with its order and units, and give its observed value.
2. Describe one reallocation, step by step, as the design requires.
3. What would a reallocation show if the texts made no difference to anyone?
:::

:::reveal Reveal — the statistic, and a reallocation the design could have produced
1. The percentage who missed with **no text** minus the percentage who missed with a **text**: 15.5 − 9.5 = **6.0 percentage points**.
2. Keep all 800 outcomes as they were. Within the **self-booked** block, shuffle its 20 misses and 380 attendances and label 200 "text" and 200 "no text"; do the same within the **hospital-booked** block with its 80 misses and 320 attendances. Recompute the difference. If you shuffled all 800 together, think again: the experiment randomized **within blocks**, so a reallocation has to stay within them too (2.12.A.3).
3. Exactly what the experiment could have shown by chance: each patient's outcome is the same whichever label they carry, so every reallocation is a result **random assignment alone** could produce.
:::

![1,000 within-block reallocations of the reminder experiment, with the observed 6.0-point difference marked](figures/s12-stmarys-randomization.svg)

*1,000 reallocations. Differences run from −7.5 to 7.5 points, centred at −0.06 with standard deviation 2.18 points.*

:::yourturn
1. Describe the randomization distribution in the figure.
2. Locate the observed 6.0. How many reallocations did as well?
3. What does that say about the texts?
4. This distribution and the sample means before it were both simulated. What is different about what was repeated?
:::

:::reveal Reveal — 4 of 1,000, and what statistically significant meant
1. **Roughly symmetric and mound-shaped**, centred at about **0** (−0.06), standard deviation about **2.18** points, from −7.5 to 7.5.
2. **4** of the 1,000 — far out in the right tail.
3. Random assignment alone rarely produces a gap of 6.0 points: about 4 times in 1,000. That is what Session 7's *statistically significant* meant, and since the texts were randomly assigned, it supports the claim that texts reduced missed appointments. (You may know the name *p-value*: it comes in Session 14, and the decision rule in Session 15. Today, describe what you see.)
4. For the sample means, new **random samples** were drawn from a population. Here nobody new is drawn: the same 800 patients, the same outcomes, and only the **treatment labels** are reallocated.
:::

### What St Mary's may now write about its waits and its texts

:::yourturn
1. Write a short note for the board on the audit and on the texts, using your numbers.
2. Name four things the note may not claim.
:::

:::reveal Reveal — the note, and what it may not say
1. Something like: *"Individual waits are right-skewed, with mean 36.00 minutes and standard deviation 18.00 minutes; a normal model does not fit them. The mean wait of a random sample of 30 patients has an approximately normal sampling distribution: in 1,000 simulated samples the means centred at 35.84 minutes with a standard deviation of 3.28 minutes, and only 6 exceeded 45 minutes, so an alert at 45 minutes would rarely fire by chance. In the reminder experiment, only 4 of 1,000 reallocations of the outcomes produced a difference as large as the observed 6.0 points, so the texts very probably reduced missed appointments."*
2. That waits are normal. That the 2.3% from a normal model is right for one patient. That the simulated figures are exact. Or that the text effect would be the same in another hospital — the experiment's patients were one month's outpatients at St Mary's (Session 7's scope).
:::

---

## Part 6 — On your own: the library's hours in the building, and members' ages

Unaided, and with the answers closed until you have finished all seven. The library service from Sessions 3 to 11. Session 3 summarised the hours that random samples of members spent in two branches' buildings last year. **Central** (35 members): mean 40.0 hours, standard deviation 11.0 hours, median 40, Q1 32, Q3 48; counted from the 35 values, **25** lie between 29 and 51 hours, **33** between 18 and 62, and all **35** between 7 and 73. **Westside** (30 members): mean 28.0 hours, standard deviation 17.2 hours, median 24.5, maximum 96 — an outlier; **26** of the 30 lie between 10.8 and 45.2 hours, and **28** of the 30 spent 48 hours or less.

The service also knows the ages of all **6,000** of its members, a population with **μ = 36.30 years** and **σ = 22.43 years**, and its survey team simulated **1,000 random samples of 2 members** and **1,000 of 40**, recording each sample's mean age.

![The 6,000 members' ages and the means of 1,000 random samples of 2 and of 40 members](figures/s12-library-ages.svg)

*Members' ages, and the simulated means. Samples of 2: mean 36.68, SD 15.64 years, 411 means above 40. Samples of 40: mean 36.09, SD 3.60 years, 143 means above 40.*

Sketch before every normal calculation; z to 2 decimal places, probabilities to 3, boundaries to 1 with units.

:::yourturn
1. Which branch's hours can reasonably be modelled by a normal curve? Give evidence for both branches.
2. Using a normal model with mean 40 and standard deviation 11 hours, what proportion of Central members spent more than 62 hours in the building? Compare with the data, in which 1 of the 35 did.
3. The service gives a "regular reader" badge to the top 10% of Central members by hours. Above how many hours does a member earn it?
4. A Central member spent 51 hours and a Westside member 48 hours. Compare their positions in their own branches using percentiles, and say which method is allowed for each branch.
5. Describe the population of members' ages, and then the simulated sampling distributions of the mean age for samples of 2 and of 40.
6. A colleague writes: *"With samples of 40, members' ages are approximately normal."* Correct the sentence.
7. Estimate the probability that a random sample's mean age is above 40 years, for samples of 2 and of 40, and say why the two estimates are so different.
:::

:::reveal Reveal — the seven answers, and what to watch for
1. **Central, yes**: mean = median = 40, and Q1 and Q3 are each 8 hours from the median — symmetric — and 25 of 35 (71.4%) lie within one standard deviation, 33 of 35 (94.3%) within two and all within three, close to 68, 95 and 99.7. **Westside, no**: mean 28.0 well above median 24.5 and an outlier at 96 — right-skewed — and 26 of 30 (86.7%) lie within one standard deviation, far more than 68%; a normal curve with mean 28.0 and SD 17.2 would even put area below μ − 2σ = −6.4 hours.
2. z = (62 − 40) ÷ 11 = **2.00**; P(X > 62) = 1 − 0.9772 = **0.023**. The data give 1 ÷ 35 = **0.029**: close, and with 35 members one member more or less moves the proportion by 0.029.
3. Area to the left 0.90, z = 1.28 (technology 1.2816): b = 40 + 1.28 × 11 = **54.1 hours**.
4. Central, by the normal model: z = (51 − 40) ÷ 11 = 1.00, the **84.1st percentile**. Westside **cannot** use a normal percentile, because its hours are skewed with an outlier; count the data instead: 28 of the 30 spent 48 hours or less, the **93.3rd percentile**. The Westside member is the higher in her own branch, though she spent fewer hours. (The normal model would have put her at the 87.8th percentile — a number from the wrong curve.)
5. **Population**: two peaks, one near 10 years (children; 35% of members are under 18) and a broad one near 50 — bimodal, not normal; μ = 36.30, σ = 22.43 years. **Samples of 2**: means lumpy and not normal, with a separate cluster near 10 (two children) and a broad hump above; centred near 36 (36.68), SD about 15.64 years. **Samples of 40**: approximately normal, centred near 36 (36.09), SD about 3.60 years — far less variable.
6. *"With samples of 40, the **sampling distribution of the mean age** is approximately normal."* The members' ages, and the ages in any one sample of 40, keep the population's two-peaked shape (2.12.A.4).
7. Samples of 2: 411 ÷ 1,000 = **0.411**. Samples of 40: 143 ÷ 1,000 = **0.143**. Means of 40 are much less variable, so a mean more than 3.7 years above μ is far less common; means of 2 swing widely, because one pair of adults easily averages over 40.

**Watch for:** in 1, a verdict from the empirical-rule counts alone, without the shape — the skew is the first evidence and Westside's outlier the second; in 2, 0.977 reported instead of 0.023, the session's first trap; in 3, z = −1.28 or 25.9 hours, the boundary on the wrong side of the mean; in 4, a normal percentile for Westside, or comparing 51 with 48 directly; in 5, describing only one of shape, centre and variability, or giving the population's two peaks as the shape of the means of 40; in 6, leaving "ages" as the subject of the sentence — the whole error is in that word; in 7, 0.411 and 0.143 quoted as exact probabilities rather than estimates.
:::

---

## Part 7 — Explain it back

:::yourturn
Say all of this out loud, from memory, to someone or to the wall. Then check yourself against the reveal.

*"What is a normal distribution, how do its two parameters shape it, and how do I find a probability or a boundary from one — and what goes wrong if I skip the sketch? What is a sampling distribution, how can I see one when I can never list all the samples, and what does the central limit theorem say? And what is a randomization distribution: what is reallocated, what stays fixed, and what did Session 7's 'statistically significant' turn out to mean?"*
:::

:::reveal Reveal — the six things a complete answer contains
A **normal distribution** is a continuous, unimodal, bell-shaped, symmetric curve that models many — not all — continuous variables and data sets, fixed by **μ**, its centre, and **σ**, which makes it taller and narrower when small (2.11.A). **Probabilities are areas** under it, the total area 1, found by sketching, standardising with z = (x − μ) ÷ σ, reading Table A's **left** area and checking against the sketch; the empirical rule gives about 68, 95 and 99.7% within 1, 2 and 3 standard deviations (2.11.B–D). **Boundaries** run the calculation backwards, x = μ + zσ, with the area to the left going in and the most extreme p% split equally between the tails; percentiles compare positions within and between normal distributions (2.11.E–F). A **sampling distribution** is the distribution of a statistic over all possible samples of one size from one population (2.12.A.1), seen by **simulating** many random samples and recording the statistic each time (2.12.A.2) — at St Mary's the means centre near μ and shrink in spread from 8.30 to 3.28 minutes as n goes from 5 to 30. The **central limit theorem** says the sampling distribution of the mean of a random sample has a shape approximately normal, better for larger samples, while the population and the data in any one sample keep their own shape (2.12.A.4). And a **randomization distribution** reallocates an experiment's responses to its treatment groups, keeping every response and the group sizes and blocks, to show what random assignment alone produces (2.12.A.3); the reminder experiment's 6.0 points was reached by 4 of 1,000 reallocations, which is what *statistically significant* was saying.

Three things to check in your own answer. If you said "Table A gives the probability", go back to the barista's 89.4% and say which side it is. If you said the central limit theorem makes the data normal, look again at the one sample of 30 St Mary's patients. And if you described a reallocation as drawing new patients, ask what happened to the 800 outcomes.
:::

---
---

# Homework — Session 12

**40 marks · bring to Session 13, self-marked**

## How to do this homework

1. Do every part **with the answer key closed.** Where you are unsure, answer anyway and put a **?** beside it.
2. Then open the key and **mark your own work honestly.** Write the correct answer beside anything wrong — do not erase what you originally wrote.
3. **Bring the marked sheet.** Your wrong answers and your question marks are what Session 13 opens with.

Everything here was taught in the session; this sheet is practice. **Sketch, shade and label a normal curve before every normal calculation** — the mean, the boundary and the shaded region — and write the probability statement, such as P(X > 121), before you compute it. Give **z-scores to 2 decimal places**, **probabilities to 3 decimal places**, and **boundaries to 1 decimal place with their units**. Empirical-rule answers are **approximate** and are given as percentages with the word *about*. You may use Table A or technology; a calculator command such as normalcdf is a route, not an answer, so show the expression and the numbers in it. Nothing here uses a formula for the standard deviation of a sample mean: describe sampling distributions from the simulations you are given.

---

## Part A — The rules of the normal curve and the sampling distribution (8 marks)

One mark each. Answer in a line or two.

**A1.** What is a continuous random variable, and how does it differ from the discrete random variables of Session 11? (1)

**A2.** Describe the shape of a normal distribution in the course description's four words, and name the two parameters that identify it. (1)

**A3.** Two normal curves have the same mean. One has σ = 4 and the other σ = 9. Which is taller, and why must it be? (1)

**A4.** State the empirical rule. (1)

**A5.** If a random variable is approximately normal, how is the probability that it lies in an interval found from the curve, and what is the total area under the curve? (1)

**A6.** Using a for a lower boundary and b for an upper one, write the probability statement for "the highest 15% of values lie above b", and the two statements for "the most extreme 10% of values". (1)

**A7.** Define the sampling distribution of a statistic. (1)

**A8.** State the central limit theorem, and say what it does **not** say about the population the samples come from. (1)

## Part B — Oakfield's reading test: normal calculations end to end (10 marks)

Oakfield School's Year 7 students sit a reading test whose scores are **approximately normal with mean 100 and standard deviation 15**.

**B1.** Without a calculator, about what percentage of Year 7 students score between 85 and 115, and about what percentage score above 130? (2)

**B2.** Sketch, then find the proportion of students who score above 121. (2)

**B3.** Find the proportion of students who score between 94 and 112. (2)

**B4.** Students in the lowest 10% are offered extra reading support. Below what score is a student offered support? (1)

**B5.** The school double-checks the most extreme 5% of scores. Below and above which scores is a script double-checked? (2)

**B6.** One student scored 124 on the reading test and 60 on the maths test, whose scores are approximately normal with mean 50 and standard deviation 8. Use percentiles to say on which test she did relatively better. (1)

## Part C — Riverside and St Mary's: when a normal model fits and when it does not (6 marks)

Session 3's survey recorded the waits of **71 Riverside patients**: mean 26.0 minutes, standard deviation 7.4 minutes, median 26 minutes. Counted from the 71 values: **49** lie between 18.6 and 33.4 minutes, **67** between 11.2 and 40.8 minutes, and all **71** between 3.8 and 48.2 minutes.

**C1.** Do these counts, together with the mean and the median, support modelling Riverside's waits with a normal curve? Give the evidence. (2)

**C2.** Using a normal model with mean 26.0 and standard deviation 7.4 minutes, what proportion of Riverside patients wait more than 40.8 minutes? Compare it with the data, in which 2 of the 71 did. (2)

**C3.** St Mary's 5,000 waits from Session 12 have μ = 36.00 minutes and σ = 18.00 minutes and are right-skewed. A manager models **one patient's** wait with a normal curve with that mean and standard deviation. What probability does her model give to a wait of less than 0 minutes, and what does that show? Would taking random samples of 30 patients make her model right for one patient? (2)

## Part D — The gym's weekly visits: a sampling distribution from a simulation (8 marks)

The gym's **400 members** from Session 9, by the number of visits each made last week:

| Visits last week | 0 | 1 | 2 | 3 | 4 | 5 | 6 | Total |
|---|---|---|---|---|---|---|---|---|
| Members | 62 | 110 | 88 | 60 | 40 | 26 | 14 | **400** |

For these 400 members, μ = 2.10 visits and σ = 1.61 visits. A random number generator drew **500 random samples of 3 members** and **500 random samples of 25 members**, and recorded each sample's mean number of visits, x̄.

Samples of 3 (500 means; their mean is 2.13 visits and their standard deviation 0.90 visits):

| x̄ | 0.33 | 0.67 | 1.00 | 1.33 | 1.67 | 2.00 | 2.33 | 2.67 | 3.00 | 3.33 | 3.67 | 4.00 | 4.33 | 4.67 | 5.33 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Samples | 8 | 17 | 38 | 65 | 93 | 61 | 55 | 50 | 48 | 26 | 16 | 12 | 6 | 4 | 1 |

Samples of 25 (500 means; their mean is 2.09 visits and their standard deviation 0.31 visits; each interval runs from its first value up to, but not including, its second):

| x̄ | 1.2–1.4 | 1.4–1.6 | 1.6–1.8 | 1.8–2.0 | 2.0–2.2 | 2.2–2.4 | 2.4–2.6 | 2.6–2.8 | 2.8–3.0 |
|---|---|---|---|---|---|---|---|---|---|
| Samples | 3 | 22 | 53 | 104 | 131 | 102 | 51 | 28 | 6 |

**D1.** Describe the shape of the population distribution of visits. (1)

**D2.** Describe the simulated sampling distribution of x̄ for samples of 3: shape, centre and variability, in context. (2)

**D3.** Describe the simulated sampling distribution of x̄ for samples of 25 in the same way, and say what changed. (2)

**D4.** From the simulations, estimate the probability that a random sample's mean is at least 3 visits, for samples of 3 and for samples of 25. Then say why an estimate of 0.000 does not mean the event is impossible. (2)

**D5.** Which of your answers shows the central limit theorem at work, and which sentence about the 400 members would be wrong? (1)

## Part E — The café's pilot fortnight: a randomization distribution by hand (8 marks)

Before Session 7's 40-day experiment, the café's owner ran a **ten-day pilot**. A random number generator chose **five of the ten days** for tables outside; on the other five the tables stayed in. Takings, in pounds:

| Day | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| Tables | out | in | out | in | out | in | out | in | out | in |
| Takings (£) | 412 | 380 | 455 | 402 | 398 | 365 | 470 | 421 | 436 | 392 |

**E1.** Find the observed difference in mean takings, tables out minus tables in. (1)

**E2.** In one reallocation, a random number generator labels days 2, 3, 6, 8 and 9 as "out" and the other five as "in". Find this reallocation's difference, and say what the reallocation kept exactly as it was. (2)

**E3.** There are 252 ways to choose five of ten days. The difference for every one of them is summarised below. Describe this randomization distribution: shape, centre and variability. (2)

| Difference (£) | −60 to −50 | −50 to −40 | −40 to −30 | −30 to −20 | −20 to −10 | −10 to 0 | 0 to 10 | 10 to 20 | 20 to 30 | 30 to 40 | 40 to 50 | 50 to 60 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Reallocations | 1 | 5 | 13 | 28 | 34 | 45 | 45 | 34 | 28 | 13 | 5 | 1 |

The mean of the 252 differences is £0.00 and their standard deviation is £20.86. The eight largest are £38.60, £39.80, £42.20, £43.40, £43.80, £45.80, £47.40 and £51.40.

**E4.** In how many of the 252 reallocations is the difference at least as large as the observed one, and what proportion is that? (1)

**E5.** What does the position of the observed difference in this distribution suggest? Say what the owner may and may not conclude from the pilot alone. (2)

---
---

# Answer key

*For the student to mark their own work, after attempting everything.*

### Part A answers · The rules of the normal curve and the sampling distribution (8 marks, 1 each)

**A1.** (1) A variable that can take **any value within a specified domain**, where **every interval** in the domain has a probability (2.11.A.1). Session 11's discrete random variables took values you could **list** and gave a probability to each value; a continuous one gives probabilities to intervals, not to single values.

**A2.** (1) **Continuous, unimodal, bell-shaped and symmetric** (2.11.A.3). It is identified by its **mean μ** and its **standard deviation σ** (2.11.A.5).

**A3.** (1) The curve with **σ = 4** is taller. Both curves enclose a total area of 1; the smaller standard deviation concentrates that area closer to the mean, so the curve must rise higher there (2.11.A.5, 2.11.D.1).

**A4.** (1) For a normal distribution, **approximately 68%** of observations lie within 1 standard deviation of the mean, **approximately 95%** within 2, and **approximately 99.7%** within 3 (2.11.C.1).

**A5.** (1) It is the **area under the normal curve over that interval**; the **total area is 1** (2.11.D.1).

**A6.** (1) P(X > b) = 0.15. For the most extreme 10%: **P(X < a) = 0.05 and P(X > b) = 0.05** — the 10% is split equally between the two tails (2.11.E.2.iii and iv).

**A7.** (1) The distribution of the values of the statistic over **all possible samples of a given size** from a given population (2.12.A.1).

**A8.** (1) The sampling distribution of the **mean of a random sample** has a shape that can be approximated by a normal distribution, and the **larger the sample, the better** the approximation (2.12.A.4). It says nothing about the population becoming normal: the population's shape is fixed, whatever samples are taken from it.

> A3 and A8 are the two that pay for themselves. A3 is the reason a narrow normal curve has to be a tall one, which is how you read σ off a sketch. A8 is the sentence every later session's conditions rest on, and the phrase *about the population* is where it is most often misquoted.

### Part B answers · Oakfield's reading test: normal calculations end to end (10 marks)

**B1.** (2) 85 and 115 are μ ± σ, so **about 68%** (1). 130 is μ + 2σ; about 95% lie between 70 and 130 and the other 5% is split equally, so **about 2.5%** score above 130 (1).

**B2.** (2) A sketch with 100 at the centre, 121 marked to its right and the **right tail shaded**. z = (121 − 100) ÷ 15 = **1.40**; Table A gives 0.9192 to the left (1), so P(X > 121) = 1 − 0.9192 = **0.081** (1).

**B3.** (2) z = (94 − 100) ÷ 15 = −0.40 and z = (112 − 100) ÷ 15 = 0.80 (1). P(94 < X < 112) = 0.7881 − 0.3446 = **0.444** (1). (Technology, from unrounded areas, also gives 0.444.)

**B4.** (1) P(X < a) = 0.10, so z = −1.28 (technology: −1.2816), and a = 100 + (−1.28)(15) = **80.8**. A student scoring below **80.8** is offered support.

**B5.** (2) The 5% is split: 0.025 in each tail, so z = ±1.96 (1). a = 100 − 1.96 × 15 = **70.6** and b = 100 + 1.96 × 15 = **129.4**: scripts below 70.6 or above 129.4 are double-checked (1).

**B6.** (1) Reading: z = (124 − 100) ÷ 15 = 1.60, the **94.5th percentile**. Maths: z = (60 − 50) ÷ 8 = 1.25, the **89.4th percentile**. She did relatively better on the **reading** test, although 124 and 60 cannot be compared as raw scores.

> B2 is the direction mark. If you wrote 0.919 you reported the area Table A gives — to the **left** of 121 — when the question asked for the area to the right. The sketch catches it: a shaded right tail beyond the mean cannot be more than half the curve. In B5, putting all 5% in one tail (z = 1.645, giving 124.7) is the other error this sheet is built to catch.

### Part C answers · Riverside and St Mary's: when a normal model fits and when it does not (6 marks)

**C1.** (2) **Yes.** 49 ÷ 71 = **69.0%** lie within one standard deviation, 67 ÷ 71 = **94.4%** within two and 100% within three — close to 68%, 95% and 99.7% (1). And the mean equals the median, 26.0 and 26 minutes, which fits a symmetric distribution (1).

**C2.** (2) z = (40.8 − 26.0) ÷ 7.4 = **2.00**, so P(X > 40.8) = 1 − 0.9772 = **0.023** (1). The data give 2 ÷ 71 = **0.028**, close to the model's figure: with 71 patients, one patient more or fewer changes the proportion by 0.014 (1).

**C3.** (2) z = (0 − 36) ÷ 18 = −2.00, so the model gives P(wait < 0) = **0.023** — it says 2.3% of patients are seen before they arrive, which is impossible. The model is wrong for one patient, because the waits are right-skewed (1). **No**: samples of 30 do not change the population, and one patient's wait still comes from it. The central limit theorem is about the **mean** of a sample of 30, whose distribution is approximately normal; it says nothing about one patient's wait (1).

> C3 is the session's second trap on new numbers. A normal model has to be **checked** against the shape of the variable it describes — 2.11.A.2 says *many* continuous variables are well modelled by one, not all of them — and the central limit theorem never rescues a model for one individual.

### Part D answers · The gym's weekly visits: a sampling distribution from a simulation (8 marks)

**D1.** (1) **Right-skewed**: most members made 0, 1 or 2 visits, with a tail out to 6 visits; the peak is at 1 visit.

**D2.** (2) For samples of 3, the 500 means are **still right-skewed** — a peak at 1.67 visits and a tail out to 5.33 visits (1) — centred at about **2.13 visits**, close to μ = 2.10, with a standard deviation of **0.90 visits** (1).

**D3.** (2) For samples of 25, the means are **roughly symmetric and approximately normal**, peaking in 2.0 to 2.2 (1). They centre at about **2.09 visits**, again close to μ = 2.10, and are much **less variable**: a standard deviation of **0.31 visits**, against 0.90 for samples of 3 (1).

**D4.** (2) Samples of 3: (48 + 26 + 16 + 12 + 6 + 4 + 1) ÷ 500 = 113 ÷ 500 = **0.226**. Samples of 25: none of the 500 means reached 3 visits, so the estimate is **0 ÷ 500 = 0.000** (1). A simulation **estimates**; 500 samples can miss an event that happens about 3 or 4 times in 1,000 (a run of 100,000 samples of 25 gives about 0.003), and no finite simulation shows that an event is impossible (1).

**D5.** (1) The change from a right-skewed distribution of means at n = 3 to an approximately normal one at n = 25 is the **central limit theorem**. The wrong sentence is *"with samples of 25, members' visits are normally distributed"*: the 400 members' visits are right-skewed whatever sample is drawn from them.

> D4's second half is the point of Part D. Session 11's homework said it about a 60-class simulation and it is still true: an estimate from simulated data is an estimate, and the rarer the event the more samples it takes to see it at all.

### Part E answers · The café's pilot fortnight: a randomization distribution by hand (8 marks)

**E1.** (1) Out: (412 + 455 + 398 + 470 + 436) ÷ 5 = £434.20. In: (380 + 402 + 365 + 421 + 392) ÷ 5 = £392.00. Difference = 434.20 − 392.00 = **£42.20**.

**E2.** (2) "Out" days 2, 3, 6, 8, 9: (380 + 455 + 365 + 421 + 436) ÷ 5 = £411.40; "in" days 1, 4, 5, 7, 10: (412 + 402 + 398 + 470 + 392) ÷ 5 = £414.80. Difference = 411.40 − 414.80 = **−£3.40** (1). Each day's **takings stayed exactly as recorded**, and the group sizes stayed **five and five**; only the labels moved (1).

**E3.** (2) **Symmetric and roughly mound-shaped**, centred at **£0.00** (1), with differences from −£51.40 to £51.40 and a standard deviation of **£20.86**; 214 of the 252 lie between −£30 and £30 (1).

**E4.** (1) **6** of the 252 differences are £42.20 or more (£42.20, £43.40, £43.80, £45.80, £47.40, £51.40): a proportion of 6 ÷ 252 = **0.024**.

**E5.** (2) The observed £42.20 lies far out in the **right tail**: if tables made no difference to takings, so that each day's takings would have been the same with either label, random allocation alone would produce a gap this large only about 2.4% of the time (1). That suggests the tables did raise takings on these days — the pilot gives a reason to believe it, which is why the owner went on to the 40-day experiment. It does **not** establish how large the effect is, nor that it holds for other seasons: ten spring days are what the pilot covers (1).

> E2 is what a reallocation is, done once by hand: the responses never change, only which group they are labelled with. If you changed any takings figure, or ended with six days in one group, you simulated something else.

### Marks summary

| Part | Marks |
|---|---|
| A — The rules of the normal curve and the sampling distribution | 8 |
| B — Oakfield's reading test: normal calculations end to end | 10 |
| C — Riverside and St Mary's: when a normal model fits and when it does not | 6 |
| D — The gym's weekly visits: a sampling distribution from a simulation | 8 |
| E — The café's pilot fortnight: a randomization distribution by hand | 8 |
| **Total** | **40** |

---
---

# Reference sheet — keep this

*Every term carries an example from this session. The café's regular fills are approximately normal with μ = 350 ml and σ = 8 ml; the gym's resting heart rates with μ = 68 and σ = 6 bpm; St Mary's 5,000 waits are right-skewed with μ = 36.00 and σ = 18.00 minutes.*

### The normal curve: its shape, its two parameters and the standard normal (2.11.A–B)

A **continuous random variable** takes any value in a domain, and every interval has a probability (2.11.A.1). A **normal distribution** is a **continuous, unimodal, bell-shaped, symmetric** curve (2.11.A.3), identified by **μ** and **σ** (2.11.A.5); it can model data or a random variable (2.11.A.4), and many continuous variables — not all — are well modelled by one (2.11.A.2).

| Term | Example |
|---|---|
| normal model, written in words | "X, the volume of one regular fill, is approximately normal with mean 350 ml and standard deviation 8 ml" |
| smaller σ: taller, more concentrated | the regular setting (σ = 8 ml) is taller and narrower than the large setting (σ = 12 ml) |
| standard normal, Z | μ = 0, σ = 1 (2.11.B.1): every normal X becomes Z by z = (x − μ) ÷ σ |
| standardising backwards | x = μ + zσ: the boundary of the shortest fifth is 350 + (−0.84)(8) = 343.3 ml |
| solving for μ | for 1% overflow above 370 ml, μ = 370 − 2.33 × 8 = 351.4 ml |
| not normal | St Mary's waits: right-skewed, and a normal curve with μ = 36.00 and σ = 18.00 puts 0.023 of patients below 0 minutes |

### The empirical rule in numbers (2.11.C)

| Within | Approximately | Café regular fills |
|---|---|---|
| μ ± σ | 68% | 342 to 358 ml |
| μ ± 2σ | 95% | 334 to 366 ml |
| μ ± 3σ | 99.7% | 326 to 374 ml |

Combined with symmetry: about 16% lie below μ − σ (below 342 ml), about 2.5% above μ + 2σ (above 366 ml), about 34% between μ and μ + σ. Every empirical-rule answer says **about** — it is an estimate, and the exact area between 342 and 358 is 0.683.

### Normal areas: sketch, standardise, read, check (2.11.D)

:::formula
z = (x − μ) ÷ σ        Table A gives the area to the LEFT of z        P(X > x) = 1 − (area to the left)
:::

The probability is the **area under the curve over the interval**; the total area is 1 (2.11.D.1). For a continuous variable P(X < a) and P(X ≤ a) are the same.

| Question | Statement | Working | Answer |
|---|---|---|---|
| short of 340 ml | P(X < 340) | z = −1.25; area to the left 0.1056 | **0.106** |
| more than 360 ml | P(X > 360) | z = 1.25; 1 − 0.8944 | **0.106** |
| overflow above 370 ml | P(X > 370) | z = 2.50; 1 − 0.9938 | **0.006** |
| between 340 and 360 ml | P(340 < X < 360) | 0.8944 − 0.1056 | **0.789** |
| gym: above 77 bpm | P(X > 77) | z = 1.50; 1 − 0.9332 | **0.067** |

**The check:** a tail beyond the mean holds less than half the area. The barista's "89.4% of fills are over 360 ml" fails it.

### Boundaries from an area: the four inequality forms (2.11.E)

| What is asked | Statement (2.11.E.2) | Café example | Boundary |
|---|---|---|---|
| the lowest p% | P(X < a) = p ÷ 100 | shortest fifth | a = 343.3 ml |
| p% in the middle | P(a < X < b) = p ÷ 100 | middle 95% | 334.3 to 365.7 ml |
| the highest p% | P(X > b) = p ÷ 100 | gym: highest 10% | b = 75.7 bpm |
| the most extreme p% | P(X < a) = P(X > b) = ½ × p ÷ 100 | most extreme 5% | below 334.3 or above 365.7 ml |

Find z for the **area to the left** of the boundary (Table A or technology), then x = μ + zσ (2.11.E.1). The most extreme p% is **split equally** into the two tails: all 5% in one tail gives 363.2 ml, which answers a different question.

### Comparing positions: percentiles across normal distributions (2.11.F)

The **pth percentile** has p% of the distribution at or below it (Session 3, 1.7.A.6); for a normal model it is the area to the left. Percentiles and proportions compare positions **within** one normal distribution and **between** two (2.11.F.1).

| Value | Its distribution | z | Percentile |
|---|---|---|---|
| a regular fill of 362 ml | μ = 350, σ = 8 | 1.50 | **93.3rd** |
| a large fill of 465 ml | μ = 450, σ = 12 | 1.25 | **89.4th** |

The regular fill is the more unusual for its own setting, though 465 ml is the larger volume. Only use a normal percentile for a variable a normal curve fits: for Westside's skewed hours, count the data.

### Three distributions not to confuse (2.12.A.1)

| Distribution | What one value is | St Mary's, samples of 30 |
|---|---|---|
| the **population** distribution | one individual | 5,000 waits: right-skewed, μ = 36.00, σ = 18.00 min |
| the distribution of the **sample data** | one individual in the sample | one sample's 30 waits: right-skewed, x̄ = 36.60 min |
| the **sampling distribution** of x̄ | one sample's mean | approximately normal; 1,000 simulated means: mean 35.84, SD 3.28 min |

The **sampling distribution** of a statistic is its distribution over **all possible samples of one size** from one population (2.12.A.1).

### Simulated sampling distributions and the central limit theorem, in brief (2.12.A.2, 2.12.A.4)

A **simulation** draws many random samples from a population with known parameters, records the statistic each time, and the recorded values **approximate** the sampling distribution (2.12.A.2). The **central limit theorem**: the sampling distribution of the mean of a random sample has a shape that can be approximated by a normal distribution, and the larger the sample the better (2.12.A.4).

| St Mary's waits, 1,000 simulated samples | Shape of the means | Mean of the means | SD of the means | Means above 45 min |
|---|---|---|---|---|
| n = 5 | still right-skewed | 35.59 min | 8.30 min | 133, an estimate of 0.133 |
| n = 30 | approximately normal | 35.84 min | 3.28 min | 6, an estimate of 0.006 |

The means **centre near μ**, and their **spread shrinks** as n grows. The population never changes. The formula for that spread is not today's (Session 18, CED 4.1.A.1).

### Randomization distributions, in brief (2.12.A.3)

**Reallocate** the response values to the treatment groups at random, keeping every response and the group sizes (and any blocks) as they were; record the statistic; repeat. The distribution of the recorded values is the **randomization distribution**, and it approximates the statistic's sampling distribution (2.12.A.3).

| Experiment | Statistic | Reallocations | Observed | As large or larger |
|---|---|---|---|---|
| St Mary's reminders (800 patients, within 2 blocks) | % missed, no text − text | 1,000 | 6.0 points | 4 of 1,000 |
| the café's pilot (10 days, 5 and 5) | mean takings, out − in | all 252 | £42.20 | 6 of 252 |

A difference far in the tail is one that random allocation alone rarely produces. How rare is rare enough is Session 15's question, not today's.

### Which calculation the question is asking for: the café, the gym and St Mary's side by side

| The question says | What is wanted | Café fills | Gym heart rates | St Mary's waits |
|---|---|---|---|---|
| "about what percentage … within" | the empirical rule | about 95% in 334–366 ml | about 68% in 62–74 bpm | not normal: count the population |
| "what proportion … more than" | area to the right | P(X > 370) = 0.006 | P(X > 77) = 0.067 | 0.041 above 72 min, counted |
| "below what value … lowest p%" | boundary, P(X < a) | shortest fifth: 343.3 ml | lowest 20%: 63.0 bpm | — |
| "most extreme p%" | two boundaries, p ÷ 2 each tail | 334.3 and 365.7 ml | 56.2 and 79.8 bpm | — |
| "which is more unusual" | percentiles | 362 ml: 93.3rd | — | — |
| "describe the distribution of the sample mean" | shape, centre, variability from a simulation | — | — | n = 30: approximately normal, centre 35.84, SD 3.28 min |
