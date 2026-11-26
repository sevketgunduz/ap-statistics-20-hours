# Session 12 — Definitions and Formula Sheet

**AP Statistics · Twenty-Hour Course · CED Topics 2.11–2.12 · one page to print and keep**

*The examples use the café's regular fills, approximately normal with mean 350 ml and standard deviation 8 ml (large fills: 450 ml and 12 ml); the gym's resting heart rates, approximately normal with mean 68 and standard deviation 6 bpm; St Mary's 5,000 waits, right-skewed with μ = 36.00 and σ = 18.00 minutes; and Session 7's reminder experiment.*

## Recalled from Sessions 1, 3 and 11

| Term | Definition | Formula |
|---|---|---|
| z-score | the number of standard deviations a value lies above (+) or below (−) the mean | z = (x − μ) ÷ σ |
| The pth percentile | the value with p% of the distribution **at or below** it | — |
| Shape | unimodal or not, symmetric or skewed, described from a graph | — |
| Parameter and statistic | a parameter is a single fixed value describing a population or distribution; a statistic is computed from a sample and varies from sample to sample | — |
| Discrete random variable | values that can be listed, each with a probability, totalling 1 | Σ P(X = x) = 1 |

## The twelve definitions

- **Continuous random variable (2.11.A.1).** Can take **any value within a specified domain**; **every interval** has a probability, and a single value has none.
- **Normal distribution (2.11.A.2–A.4).** A **continuous, unimodal, bell-shaped and symmetric** curve. **Many** continuous variables, not all, are well modelled by one; it can model a distribution of data or a continuous random variable.
- **μ and σ (2.11.A.5).** The two parameters that identify a normal curve. The **smaller** σ, the **taller and more concentrated** the curve around μ.
- **Standard normal distribution (2.11.B.1).** The normal distribution with μ = 0 and σ = 1; its variable is Z.
- **Empirical rule (2.11.C.1).** Estimates normal areas: **approximately** 68%, 95% and 99.7% of values lie within 1, 2 and 3 standard deviations of the mean.
- **Probability as area (2.11.D.1).** For an approximately normal variable, the probability of an interval is the **area under the curve** over it; the total area is 1.
- **Boundaries from an area (2.11.E.1–E.2).** Found with **z-scores and Table A** or with **technology**, by giving the boundaries the right inequality: lowest, middle, highest or most extreme p%.
- **Comparing positions (2.11.F.1).** **Percentiles and proportions** compare individual values **within** one normal distribution or **between** two.
- **Sampling distribution (2.12.A.1).** The distribution of a **statistic** over **all possible samples of a given size** from a **given population**.
- **Simulated sampling distribution (2.12.A.2).** Repeatedly draw random samples from a population with **known parameters**, record the statistic each time; the recorded values **approximate** the sampling distribution.
- **Randomization distribution (2.12.A.3).** Repeatedly **reallocate the response values to the treatment groups** at random and record the statistic; it approximates the statistic's sampling distribution.
- **Central limit theorem (2.12.A.4).** The sampling distribution of the **mean of a random sample** has a **shape** that can be approximated by a normal distribution; the larger the sample, the better.

## The formulas

| Rule | Formula | Code |
|---|---|---|
| Standardise | z = (x − μ) ÷ σ, to 2 dp | 2.11.B.1 |
| Standardise backwards | x = μ + zσ | 2.11.B.1 |
| A parameter from an area | μ = x − zσ, or σ = (x − μ) ÷ z | 2.11.B.1 |
| Empirical rule, **only** at μ ± 1, 2 or 3σ and an approximately normal variable | μ ± σ: about 68%, μ ± 2σ: about 95%, μ ± 3σ: about 99.7% | 2.11.C.1 |
| Area to the left | P(X < a) = Table A at z for a | 2.11.D.1 |
| Area to the right | P(X > b) = 1 − (area to the left of b) | 2.11.D.1 |
| Area between | P(a < X < b) = (area left of b) − (area left of a) | 2.11.D.1 |
| < and ≤, continuous variable **only** | P(X < a) = P(X ≤ a) | 2.11.A.1 |
| Lowest p% | area to the left of a = p ÷ 100 | 2.11.E.2.i |
| Middle p% | area to the left of b = ½ + ½ × p ÷ 100, and a is its mirror image | 2.11.E.2.ii |
| Highest p% | area to the left of b = 1 − p ÷ 100 | 2.11.E.2.iii |
| Most extreme p% | P(X < a) = P(X > b) = ½ × p ÷ 100, split equally | 2.11.E.2.iv |
| Estimate from simulated statistics | samples with the event ÷ samples | 2.12.A.2 |

**Every normal calculation, in this order.** **Sketch** the curve, μ, the boundary, the shaded region and the statement. **Standardise** to 2 dp. **Read** Table A or technology. **Check** against the sketch: a tail beyond the mean holds less than half the area. Probabilities to 3 dp; boundaries to 1 dp, with units. normalcdf and invNorm are routes, never an answer: show the distribution, boundary, direction and number.

The exam's formula pages print **no normal row and no z formula**: you supply z = (x − μ) ÷ σ, x = μ + zσ and 68–95–99.7 yourself. You **are** given Table A, whose entry is the probability lying **below** z. There is no formula for the spread of a sampling distribution today: that is Session 18's.

## The café's machine and the gym's heart rates

**The model, in words.** *X, the volume of one regular fill, is approximately normal with mean 350 ml and standard deviation 8 ml.* The owner's 100 measured fills had 67, 97 and 100 within 342–358, 334–366 and 326–374 ml, against about 68%, 95% and 99.7%: consistent with the model.

| Question | Statement | Working | Answer |
|---|---|---|---|
| short of 340 ml | P(X < 340) | z = −1.25; area to the left 0.1056 | **0.106** |
| more than 360 ml | P(X > 360) | z = 1.25; 1 − 0.8944 | **0.106** |
| overflow above 370 ml | P(X > 370) | z = 2.50; 1 − 0.9938 | **0.006** |
| between 340 and 360 ml | P(340 < X < 360) | 0.8944 − 0.1056 | **0.789** |
| shortest fifth | P(X < a) = 0.20 | z = −0.84; 350 + (−0.84)(8) | **a = 343.3 ml** |
| most extreme 5% | 0.025 in each tail | z = ∓1.96; 350 ∓ 1.96 × 8 | **below 334.3 or above 365.7 ml** |
| mean for 1% overflow | P(X > 370) = 0.01 | z = 2.33; μ = 370 − 2.33 × 8 | **μ = 351.4 ml** |
| gym: above 77 bpm | P(X > 77) | z = 1.50; 1 − 0.9332 | **0.067** |
| gym: highest 10% | P(X > b) = 0.10 | area left 0.90, z = 1.28; 68 + 1.28 × 6 | **b = 75.7 bpm** |

**The calculator line.** normalcdf(370, 1E99, 350, 8) = 0.006 is a route. The answer is: *X is approximately normal with mean 350 and SD 8; P(X > 370) = P(Z > 2.50) = 0.006.*

**Comparing positions.** A regular fill of 362 ml has z = 1.50, the **93.3rd percentile**; a large fill of 465 ml has z = 1.25, the **89.4th percentile**. The regular fill is the more unusual for its own setting, though 465 ml is the larger volume.

## St Mary's: simulated means and a reallocated experiment

**Not normal.** A normal curve with μ = 36.00 and σ = 18.00 puts **0.023** of patients below 0 minutes, and 0.023 above 72 where the population has 0.041. Shape comes first.

| 1,000 simulated samples | Shape of the means | Mean of the means | SD of the means | Means above 45 min |
|---|---|---|---|---|
| *n* = 5 | still right-skewed | 35.59 min | 8.30 min | 133, an estimate of 0.133 |
| *n* = 30 | approximately normal | 35.84 min | 3.28 min | 6, an estimate of 0.006 |

The means **centre near μ** and their **spread shrinks** as *n* grows; the population never changes. Describe the shape, centre and variability, with *n* named; 133 ÷ 1,000 is an **estimate**, not the probability.

**The reminder experiment.** 800 patients in two booking blocks; missed with no text 15.5%, with a text 9.5%, a difference of **6.0 percentage points**. Keep all 800 outcomes, shuffle the "text" and "no text" labels **within each block**, 200 and 200, and recompute. In 1,000 reallocations the differences centred at −0.06 with standard deviation 2.18 points, and **4 of 1,000** reached 6.0. Random assignment alone rarely produces a gap that large; how rare is rare enough is Session 15's question.

## Population, sample data and sampling distribution

| Distribution | What one value is | St Mary's, samples of 30 |
|---|---|---|
| the **population** distribution | one individual | 5,000 waits: right-skewed, μ = 36.00, σ = 18.00 min |
| the distribution of the **sample data** | one individual in the sample | one week's 30 waits: right-skewed, x̄ = 36.60 min |
| the **sampling distribution** of x̄ | one sample's mean | approximately normal; 1,000 simulated means: mean 35.84, SD 3.28 min |

**The population and the data in any one sample keep the population's shape. The central limit theorem is about the sampling distribution of the sample mean, and only that.** A **simulated sampling distribution** draws new random samples from a population; a **randomization distribution** draws nobody new and only reallocates the treatment labels.

:::note amber Table A gives the area to the left
Sketch and shade first. If the shaded region is a right tail, subtract from 1; then check the answer against the picture — **a tail beyond the mean is always less than 0.5**.
:::

## Which rule is the question asking for?

| The question says | What is wanted | Rule |
|---|---|---|
| "about what percentage … within", at μ ± 1, 2 or 3σ | the empirical rule | about 68%, 95% or 99.7% |
| "what proportion … less than", "below" | area to the left | Table A at z |
| "what proportion … more than", "above" | area to the right | 1 − area to the left |
| "between" | difference of two left areas | (left of b) − (left of a) |
| "below what value … lowest p%" | a boundary | area left = p ÷ 100, then x = μ + zσ |
| "above what value … highest p%" | a boundary | area left = 1 − p ÷ 100, then x = μ + zσ |
| "most extreme p%", "middle p%" | two boundaries | p ÷ 2 in each tail |
| "what mean would …", "what standard deviation would …" | a parameter | μ = x − zσ or σ = (x − μ) ÷ z |
| "which is more unusual" | percentiles | each value against its own curve |
| "describe the distribution of the sample mean" | a simulated sampling distribution | shape, centre, variability, *n* named |
| "could random assignment alone produce this?" | a randomization distribution | locate the observed value: "4 of 1,000" |

## The six traps

1. **Reading Table A's number as the answer.** The barista's "89.4% of fills are over 360 ml" is the area **below** 360; the answer is 1 − 0.8944 = **0.106**. A right tail beyond the mean cannot be most of the curve.
2. **Two tails for a one-tail question.** About 2.5% of fills are above 366 ml, not 5%.
3. **The most extreme 5% put in one tail, or 5% in each.** z = ∓1.645 gives 336.8 and 363.2 ml, the most extreme **10%**; the most extreme 5% are below **334.3** or above **365.7** ml.
4. **The wrong sign of z.** The shortest fifth lie below 343.3 ml (z = −0.84); 356.7 ml is the boundary with 20% **above** it.
5. **Reading the central limit theorem as "the waits are normal".** The population stays right-skewed: the manager's normal model gives 2.3% of waits above 72 minutes, and the population has **4.1%**.
6. **Comparing raw values across distributions.** "465 ml is bigger, so more unusual" is wrong: 362 ml regular is the 93.3rd percentile, 465 ml large the 89.4th.
