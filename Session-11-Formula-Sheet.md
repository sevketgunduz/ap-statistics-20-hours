# Session 11 — Definitions and Formula Sheet

**AP Statistics · Twenty-Hour Course · CED Topics 2.8–2.10 · one page to print and keep**

*The examples use the café's 400 morning orders of one to five drinks, St Mary's twelve booked patients with p = 0.100, and the library's eight telephoned members with p = 0.400.*

## Recalled from Sessions 8 to 10

| Term | Definition | Formula |
|---|---|---|
| Sample space | all possible **nonoverlapping** outcomes of a random process | — |
| Complement | E does not occur; how "at least one" is computed | P(E′) = 1 − P(E) |
| Independence | knowing about A does not change the probability of B | then P(A ∩ B) = P(A) × P(B) |
| Without replacement | the second draw comes from *n* − 1 individuals, so its probability depends on the first | — |
| Estimating by simulation | model the chance device, define a trial and the event, run many trials | estimate = trials with the event ÷ trials |

## The eight definitions

- **Random variable (2.8.A.1).** A variable whose values are **numerical outcomes** of a random phenomenon. X is the variable, x a particular value; "X = x" is an event. A **discrete** random variable takes values you can list.
- **Probability distribution (2.8.A.2).** Shows the probability of **every possible value** of a discrete random variable; the probabilities total **1**.
- **Where it comes from, and how it is shown (2.8.A.3–A.4).** Found **exactly** by the rules of probability, or **estimated** by a simulation. Shown as a **table**, a **graph** (separate bars, probability on the vertical axis) or a **function**.
- **Cumulative probability distribution (2.8.A.5).** The probability of being **less than or equal to** each value: a running total that never goes down and finishes at 1.
- **Parameter (2.9.A.1).** A numerical value describing a probability distribution of a random variable, or a population. It is a **single, fixed value** — and usually not a value X can take.
- **Expected value (2.9.A.2).** E(X) or μ: the probability-weighted average of the values, the **long-run average outcome**.
- **Standard deviation and variance (2.9.A.3).** SD(X) or σ: the **typical deviation of the values from the mean, over the long run**. Its square is the variance V(X), in units squared.
- **Binomial random variable (2.10.A.1).** Counts the **number of successes** in *n* repeated **independent** trials with **only two possible outcomes**, success with probability *p* and failure with probability 1 − *p*.

## The formulas

| Rule | Formula | Code |
|---|---|---|
| A probability distribution | Σ P(X = x) = 1, every P(X = x) between 0 and 1 | 2.8.A.2 |
| Cumulative | P(X ≤ x) = the sum of P(X = v) for every value v at most x | 2.8.A.5 |
| "More than" | P(X > x) = 1 − P(X ≤ x) | 2.8.A.5 |
| "At least", whole-number variable | P(X ≥ x) = 1 − P(X ≤ x − 1) | 2.8.A.5 |
| Expected value, any discrete X | μ = E(X) = Σ xᵢ · P(xᵢ) | 2.9.A.2 |
| Standard deviation, any discrete X | σ = SD(X) = √[ Σ (xᵢ − μ)² · P(xᵢ) ], V(X) = σ² | 2.9.A.3 |
| Binomial probability, **only** once the four conditions are justified | P(X = x) = C(*n*, x) · *p*ˣ · (1 − *p*)ⁿ⁻ˣ, x = 0, 1, …, *n* | 2.10.E.1 |
| Binomial mean and SD, **only** if binomial | μ = *np*, σ = √(*np*(1 − *p*)), V(X) = *np*(1 − *p*) | 2.10.B.1 |
| "At least one" | 1 − P(X = 0), never a sum of terms | 2.4.A.4 |
| Estimate from a simulation | observations in which the event occurred ÷ observations run | 2.10.D.1 |

Keep μ unrounded while computing σ. Neither σ nor V(X) divides by *n* − 1: that was Session 3's statistic from data, and these are parameters from probabilities. On a TI-84, C(*n*, x) is `nCr`; binompdf and binomcdf are keys, never an answer on their own.

The exam's own formula sheet (CED appendix) prints the discrete μ and σ, the binomial probability function, *np* and √(*np*(1 − *p*)). It does not print the four-condition checklist.

## The café's order size, end to end

One order is chosen at random from the 400; X = the number of drinks in it.

| x | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Orders | 168 | 132 | 60 | 28 | 12 |
| P(X = x) | 0.420 | 0.330 | 0.150 | 0.070 | 0.030 |
| P(X ≤ x) | 0.420 | 0.750 | 0.900 | 0.970 | 1.000 |

**The check.** 0.420 + 0.330 + 0.150 + 0.070 + 0.030 = 1.

| The question says | The calculation | Café, x = 2 |
|---|---|---|
| "at most two", "two or fewer" | P(X ≤ 2), from the cumulative row | **0.750** |
| "fewer than two" | P(X ≤ 1), one whole bar less | **0.420** |
| "more than two" | 1 − P(X ≤ 2) | **0.250** |
| "at least two" | 1 − P(X ≤ 1) | **0.580** |

**Expected value.** μ = 1(0.420) + 2(0.330) + 3(0.150) + 4(0.070) + 5(0.030) = **1.96 drinks**, so 400 orders need about 400 × 1.96 = **784 drinks**.

**Standard deviation.** The last of the four columns: 0.387 + 0.001 + 0.162 + 0.291 + 0.277, so V(X) = **1.12 drinks squared** and σ = √1.1184 = **1.06 drinks**.

**The two sentences.** *"Over very many morning orders at this café, the mean order is 1.96 drinks."* *"An individual order typically differs from 1.96 by about 1.06 drinks."*

## St Mary's and the library: the binomial at work

**The justification first.** X = the number of the 12 booked patients who miss without notice. **Two outcomes**: each misses or does not, and "misses" is the success. **Fixed *n***: 12 booked before the session. **Independent**: booked separately from the general list. **Same *p***: 0.100 for every general outpatient, from 100 of the clinic's 1,000 records. Only then: **X is binomial with *n* = 12 and *p* = 0.100.**

| Wanted | Calculation | Result |
|---|---|---|
| exactly one misses | C(12, 1) × 0.100 × 0.900¹¹ | **0.377** |
| nobody misses | 0.900¹² | **0.282** |
| exactly two miss | 66 × 0.0100 × 0.900¹⁰ | **0.230** |
| at least two miss | 1 − 0.282 − 0.377 | **0.341** |
| μ, σ and V(X) | 12 × 0.100; √(12 × 0.100 × 0.900) = √1.08 | **1.20 patients, 1.04 patients, 1.08 patients squared** |
| Library, exactly three of eight | C(8, 3) × 0.400³ × 0.600⁵ | **0.279** |
| Library, at least one of eight | 1 − 0.600⁸ | **0.983** |
| Library, μ and σ | 8 × 0.400; √(8 × 0.400 × 0.600) | **3.20 members, 1.39 members** |

**Estimated by simulation.** With *n* = 16 and *p* = 0.5, 20 trials gave X ≥ 10 in 2, an estimate of 2 ÷ 20 = **0.100** against the exact **0.227**, while their mean, 7.85, was close to μ = 8.00. Twenty observations find the centre well and a tail badly; 200 simulated batches of twelve scripts gave 24 ÷ 200 = **0.120** against an exact 0.125.

## Any discrete random variable against a binomial one

| | Any discrete random variable | Binomial random variable |
|---|---|---|
| Example | the café's drinks per order | St Mary's patients who miss, of 12 |
| The distribution comes from | a table of probabilities totalling 1 | C(*n*, x) · *p*ˣ · (1 − *p*)ⁿ⁻ˣ |
| μ | Σ xᵢ · P(xᵢ) = 1.96 drinks | *np* = 1.20 patients |
| σ | √[ Σ (xᵢ − μ)² · P(xᵢ) ] = 1.06 drinks | √(*np*(1 − *p*)) = 1.04 patients |
| What must be checked | the probabilities total 1 | all four conditions, in the setting's words |

*np* means nothing for the café: there are no trials and no *p*, so its X is **not binomial**. The Σ formulas work for every discrete random variable, binomial or not.

| Condition | St Mary's, twelve booked | Where it failed this session |
|---|---|---|
| Two outcomes | misses, or does not | — |
| Fixed *n* | 12 booked before the session | the student who answers until she gets one wrong |
| Independent | booked separately from the general list | the household of four who travel together |
| Same *p* | 0.100 for every general outpatient | twelve records drawn without replacement from 100 |
| X counts successes | X = how many miss | total minutes waited is not a count of successes |

A not-binomial answer **names the condition that fails and says what in the setting breaks it**. Unit 2 has no "close enough" rule for drawing without replacement.

:::note amber Over very many sets of n
A binomial mean and a binomial probability are statements about **repetitions of the whole set of *n* trials**. Write *"over very many sessions of twelve, on average 1.20 miss"* and *"in about 23.0% of sessions of twelve, exactly two miss"*. Never *"1.2 patients will miss"*, and never *"each patient has a 23% chance"*.
:::

## Which rule is the question asking for?

| The question says | What is wanted | Rule |
|---|---|---|
| "exactly" | one value of the distribution | P(X = x), from the table or C(*n*, x) · *p*ˣ · (1 − *p*)ⁿ⁻ˣ |
| "at most", "or fewer" | a cumulative value | P(X ≤ x) |
| "fewer than", "less than" | one bar less | P(X ≤ x − 1) |
| "more than" | complement of the cumulative | 1 − P(X ≤ x) |
| "at least" | complement, one bar lower | 1 − P(X ≤ x − 1) |
| "at least one" | complement of none | 1 − P(X = 0) |
| "on average", "expect" | the mean | Σ xᵢ · P(xᵢ), or *np* if binomial |
| "how much do they vary" | the standard deviation | √[ Σ (xᵢ − μ)² · P(xᵢ) ], or √(*np*(1 − *p*)) |
| "is this binomial?" | a justification | the four conditions, each in the setting's own words |
| "estimate from the simulation" | a relative frequency | observations with the event ÷ observations |

## The six traps

1. **Averaging the possible values.** The owner's "one to five drinks, so three" gives 3.00 drinks and 1,200 drinks a morning; the weighted μ is 1.96 drinks and 784. The two agree only when the probabilities are equal.
2. **Reading the inequality wrongly.** "More than two" is 1 − 0.750 = 0.250, not 0.900, which is P(X ≤ 3). "Fewer than two" is 0.420, not 0.750.
3. **Stopping at the variance.** V(X) = 1.12 drinks squared is not the spread; σ = 1.06 drinks is, in the variable's own units.
4. **Asserting "binomial" without the four conditions, or where one fails.** Twelve records drawn without replacement from 100 are **not** binomial: the second is missed with probability 9 ÷ 99 or 10 ÷ 99, not 0.100.
5. **Turning μ into a prediction.** "1.2 patients will miss, so book one extra" ignores the spread: nobody misses in **28.2%** of sessions, and each of those would be overfull.
6. **Treating a simulation's estimate as the probability.** Twenty trials gave 0.100 for P(X ≥ 10); the probability is 0.227. Where an exact value exists, quote it.
