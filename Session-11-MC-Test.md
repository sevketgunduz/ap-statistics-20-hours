# Session 11 — Multiple-Choice Test

**AP Statistics · Twenty-Hour Course · CED Topics 2.8, 2.9, 2.10**
**22 questions · 40 minutes · calculator and the AP formula sheet permitted, as in the exam**

---

## Before you start

Every question is set in a scenario, and none can be answered by reciting a formula. The formulas are on the sheet; what the test checks is whether you choose the right one, use it on the right numbers, and say what the result means.

**Why twenty-two questions.** Topics 2.8, 2.9 and 2.10 carry **eight learning objectives** between them — more than any earlier session — so twenty-two questions test every one of them at least twice. The binomial justification (2.10.A) is tested four times, because it is the one objective in the session that is marked on what you write rather than what you calculate.

**The habit this test is built to catch.** Most wrong answers below are errors the session named: averaging the possible values instead of weighting them, stopping at the variance and calling it σ, reading a cumulative table for "more than", leaving C(n, x) out of the binomial formula, asserting a binomial model instead of justifying it, and treating a simulated estimate as the probability itself.

**What is not here.** Combining or transforming random variables — the rules for the mean and variance of a sum — is not in the course description, and no question needs it. Neither is the geometric distribution; one question describes a setting the prep books call geometric, and asks only why it is not binomial.

### What is being tested

| Q | CED objective | Bloom level |
|---|---|---|
| 1 | 2.8.A.2 The probabilities of a distribution sum to 1 | Application |
| 2 | 2.8.A.5 Reading a cumulative probability | Application |
| 3 | 2.8.A.5 "More than" from a cumulative distribution | Analysis |
| 4 | 2.9.A.2 Expected value of a discrete random variable | Application |
| 5 | 2.9.B.1 Interpreting the mean in context | Analysis |
| 6 | 2.9.A.3 Standard deviation of a discrete random variable | Application |
| 7 | 2.9.B.1, 2.9.A.1 Interpreting σ, and σ as a parameter | **Synthesis** |
| 8 | 2.10.A.1 A complete binomial justification | Analysis |
| 9 | 2.10.E.1 The binomial probability function | Application |
| 10 | 2.10.E.1, 2.8.A.5 "At least" from two binomial terms | **Synthesis** |
| 11 | 2.10.E.1 "At least one" through the complement | Application |
| 12 | 2.10.B.1 Binomial mean and standard deviation | Application |
| 13 | 2.10.C.1, 2.10.B.1 What a binomial mean does not promise | Analysis |
| 14 | 2.10.C.1 Interpreting a binomial probability | Analysis |
| 15 | 2.10.A.1 Drawing without replacement from a small group | Analysis |
| 16 | 2.10.A.1 Which of five settings is binomial | Analysis |
| 17 | 2.10.A.1 Naming the condition that fails | **Synthesis** |
| 18 | 2.10.D.1 Estimating a probability from simulated data | Application |
| 19 | 2.10.D.1 An estimate is not the probability | Analysis |
| 20 | 2.10.D.1, 2.8.A.3 Planning a simulation correctly | **Synthesis** |
| 21 | 2.9.A.1 A parameter against a statistic | **Synthesis** |
| 22 | 2.8.A.4, 2.9.A.3 Comparing spread from two graphs | **Synthesis** |

Six questions at synthesis, eight at analysis, eight at application. Every learning objective is tested at least twice.

---
---

# The test

## Questions 1–7 · The post office's parcels

> A post office recorded the number of parcels posted by each of **500 customers** at its counter. Let X be the number of parcels posted by a randomly chosen customer. Its probability distribution is
>
> | x | 1 | 2 | 3 | 4 |
> |---|---|---|---|---|
> | P(X = x) | 0.500 | 0.300 | 0.150 | ? |
>
> The probability for x = 4 has not been printed.

**1.** The missing probability, P(X = 4), is

- **(A)** 0.950
- **(B)** 0.250
- **(C)** 0.050
- **(D)** 0.150
- **(E)** 0.200

**2.** Using the completed distribution, the probability that a randomly chosen customer posts **at most 2** parcels is

- **(A)** 0.800
- **(B)** 0.300
- **(C)** 0.500
- **(D)** 0.200
- **(E)** 0.950

**3.** The post office plans a separate counter for customers posting **more than two** parcels. A clerk reads 0.800 from the cumulative distribution and reports that figure. The probability that a customer posts more than two parcels is

- **(A)** 0.800
- **(B)** 0.500
- **(C)** 0.150
- **(D)** 0.200
- **(E)** 0.050

**4.** The expected value of X is

- **(A)** 0.25 parcels
- **(B)** 1.75 parcels
- **(C)** 2.50 parcels
- **(D)** 0.44 parcels
- **(E)** 1.00 parcel

**5.** Which sentence correctly interprets the expected value of X?

- **(A)** Most customers post 1.75 parcels.
- **(B)** A typical customer posts 2 parcels, because 1.75 rounds to 2.
- **(C)** 1.75 is the most likely number of parcels for a single customer to post.
- **(D)** Every group of four customers posts 7 parcels between them.
- **(E)** Over very many customers at this post office, the mean number of parcels per customer is 1.75 parcels.

**6.** The standard deviation of X is

- **(A)** 0.00 parcels
- **(B)** 0.79 parcels
- **(C)** 0.89 parcels
- **(D)** 1.12 parcels
- **(E)** 1.16 parcels

**7.** Which statement about the standard deviation found in question 6 is correct?

- **(A)** Individual customers' numbers of parcels typically differ from the mean of 1.75 by about 0.89 parcels; and 0.89 is a parameter, a single fixed value of this distribution.
- **(B)** Every customer posts between 0.86 and 2.64 parcels.
- **(C)** About 89% of customers post within one parcel of the mean.
- **(D)** The standard deviation will change each time the post office records another 500 customers.
- **(E)** The mean number of parcels per customer changes by about 0.89 from one day to the next.

---

## Questions 8–14 · The garden centre's seed packets

> A garden centre sells packets of **10 seeds**. The supplier states that each seed germinates with probability **0.9**, independently of the other seeds. Let X be the number of seeds in a packet that germinate.

**8.** Which response is a complete justification that X is a binomial random variable?

- **(A)** X is binomial: two outcomes, fixed n, independent trials, same p.
- **(B)** X is binomial because it counts something and there are 10 seeds.
- **(C)** X is binomial because 0.9 is close to 1, so almost every seed germinates.
- **(D)** Each seed either germinates (a success) or does not; there is a fixed number of seeds, n = 10, in every packet; the supplier states the seeds germinate independently; and every seed has the same probability of germinating, p = 0.9. So X is binomial with n = 10 and p = 0.9.
- **(E)** X is binomial because its mean, np = 9, is a whole number.

**9.** The probability that **exactly 9** of the 10 seeds germinate is

- **(A)** 0.039
- **(B)** 0.387
- **(C)** 0.349
- **(D)** 0.736
- **(E)** 0.000

**10.** The probability that **at least 9** of the 10 seeds germinate is

- **(A)** 0.387
- **(B)** 0.264
- **(C)** 0.651
- **(D)** 0.613
- **(E)** 0.736

**11.** The probability that **at least one** of the 10 seeds fails to germinate is

- **(A)** 0.100
- **(B)** 1.000
- **(C)** 0.651
- **(D)** 0.349
- **(E)** 0.387

**12.** The mean and standard deviation of X are

- **(A)** μ = 9.00 seeds, σ = 0.90 seeds
- **(B)** μ = 9.00 seeds, σ = 0.95 seeds
- **(C)** μ = 0.90 seeds, σ = 0.95 seeds
- **(D)** μ = 9.00 seeds, σ = 3.00 seeds
- **(E)** μ = 1.00 seed, σ = 0.95 seeds

**13.** The supplier's catalogue says: *"The mean is 9, so every packet you buy will have exactly 9 seeds that germinate."* Which response is best?

- **(A)** Wrong. 9 is the mean over very many packets. Individual packets typically differ from 9 by about 0.95 seeds, and only about 38.7% of packets have exactly 9 that germinate.
- **(B)** Right: the mean of a binomial distribution is the number that occurs in every set of trials.
- **(C)** Wrong, because the mean should be 10: with p as high as 0.9, every seed is expected to germinate.
- **(D)** Wrong, but only in its wording: it should say "about 9", since every packet has 8, 9 or 10 seeds that germinate.
- **(E)** Right, provided every packet is bought from the same garden centre.

**14.** The probability that all 10 seeds in a packet germinate is 0.349. Which sentence interprets this correctly?

- **(A)** Each seed has a 34.9% chance of germinating.
- **(B)** 34.9% of all the seeds the garden centre sells will germinate.
- **(C)** If you buy three packets, one of them will have all 10 seeds germinate.
- **(D)** In about 34.9% of packets of 10 seeds, all 10 seeds germinate.
- **(E)** There is a 34.9% chance that a given seed fails to germinate.

---

## Questions 15–17 · Binomial or not

**15.** A teacher chooses **8** of the **24** students in a class, one after another and without replacement, to read aloud. **10** of the 24 students are left-handed. Let X be the number of left-handed students among the 8 chosen. Which response is best?

- **(A)** X is binomial with n = 8 and p = 10 ÷ 24 = 0.417: each chosen student is left-handed or not, and 8 are chosen.
- **(B)** X is not binomial, because p = 0.417 is not 0.5.
- **(C)** X is not binomial, because X could be 0, and a binomial count must be at least 1.
- **(D)** X is binomial: the 10% condition lets draws without replacement be treated as independent.
- **(E)** X is not binomial. The students are chosen without replacement from only 24, so the trials are not independent and p does not stay the same: once a left-handed student has been chosen, the probability that the next one is left-handed is 9 ÷ 23 = 0.391, not 0.417.

**16.** Which of these random variables is binomial?

- **(A)** The number of rolls of a die needed to get the first six.
- **(B)** The total time, in minutes, taken by 10 telephone calls.
- **(C)** The number of heads in 20 tosses of a fair coin.
- **(D)** The number of red cards among 5 cards dealt from a shuffled deck of 52.
- **(E)** The number of rainy days in one week in a town.

**17.** A student sits a 10-question quiz. The first five questions are easy, and she answers each correctly with probability 0.9; the last five are hard, and she answers each correctly with probability 0.4. Let X be the number she answers correctly. Which response is best?

- **(A)** X is not binomial: the probability of success is not the same on every trial — 0.9 on the five easy questions and 0.4 on the five hard ones.
- **(B)** X is binomial with n = 10 and p = 0.65, the average of 0.9 and 0.4.
- **(C)** X is not binomial, because the number of questions is not fixed.
- **(D)** X is not binomial, because each answer has more than two possible outcomes.
- **(E)** X is binomial, because she answers every question independently.

---

## Questions 18–20 · The call centre's simulation

> At a call centre, each call is resolved on the first attempt with probability **0.7**, independently of other calls. Let X be the number of calls resolved first time out of **6** calls. A supervisor simulated **50 observations**, each one a set of 6 calls, and recorded X for each.
>
> | x | 0 | 1 | 2 | 3 | 4 | 5 | 6 | Total |
> |---|---|---|---|---|---|---|---|---|
> | Observations | 0 | 0 | 5 | 11 | 15 | 12 | 7 | **50** |

**18.** From the simulation, the estimate of P(X ≥ 5) is

- **(A)** 0.420
- **(B)** 0.380
- **(C)** 0.240
- **(D)** 3.167
- **(E)** 0.140

**19.** The supervisor writes: *"The simulation proves that P(X ≥ 5) = 0.380."* The exact value from the binomial probability function is 0.420. Which response is best?

- **(A)** The supervisor is right: 50 observations are enough to establish a probability exactly.
- **(B)** The simulation is faulty, because 0.380 is not the exact value 0.420.
- **(C)** The supervisor should have run 6 observations, one for each call.
- **(D)** The supervisor is wrong: 0.380 is an estimate from these 50 observations, and another run would give a different one. The exact value is 0.420, and more observations would tend to bring the estimate closer to it.
- **(E)** The supervisor is right, and 0.420 should be replaced by 0.380, because simulated data outrank a formula.

**20.** A new supervisor wants to estimate P(X ≥ 5) by simulation. Which plan is correct?

- **(A)** Simulate 50 calls, each resolved with probability 0.7; the estimate is (number of calls resolved) ÷ 50.
- **(B)** Simulate many sets of 6 calls; the estimate is (number of sets with X ≥ 5) ÷ 6.
- **(C)** Simulate calls one at a time until a call is not resolved; the estimate is (number of runs of 5 or more resolved calls) ÷ (number of runs).
- **(D)** Simulate one set of 6 calls; the probability is 1 if X ≥ 5 and 0 otherwise.
- **(E)** Simulate one set of 6 calls, each resolved with probability 0.7, and record X, the number resolved; repeat for many sets; the estimate is (number of sets with X ≥ 5) ÷ (number of sets).

---

## Questions 21–22 · Two more

**21.** The number of passengers on one trip of an office lift has this distribution, with mean **μ = 2.60 passengers**.

| x | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| P(X = x) | 0.15 | 0.30 | 0.35 | 0.20 |

An engineer counts the passengers on 30 trips and finds a mean of 2.90 passengers. Which statement is correct?

- **(A)** μ = 2.60 is a parameter, a single fixed value of the distribution. 2.90 is a statistic from 30 trips; another 30 trips would give a different value, and its differing from 2.60 does not show that μ has changed.
- **(B)** μ should now be updated to 2.90, because it was measured more recently.
- **(C)** The best value for μ is (2.60 + 2.90) ÷ 2 = 2.75.
- **(D)** Both 2.60 and 2.90 are parameters, because both are means.
- **(E)** The 30 trips prove the distribution is wrong, because 2.90 is not 2.60.

**22.** The graphs show the probability distributions of two random variables, P and Q, drawn on the same scale. Both have mean 2.

![Two bar graphs on the same scale: distribution P piled up in the middle at 2, distribution Q piled up at 0 and 4](figures/t11-two-distributions.svg)

*Each bar's height is the probability of that value. The triangles mark the means.*

Which statement is correct?

- **(A)** P has the larger standard deviation, because its tallest bar is taller.
- **(B)** Q has the larger standard deviation: more of its probability sits at 0 and 4, two units from the mean, while most of P's sits at or next to 2.
- **(C)** They have the same standard deviation, because they have the same mean and the same five values.
- **(D)** Q has the larger standard deviation, because it has more bars.
- **(E)** The standard deviations cannot be compared without knowing how many observations each graph is based on.

---
---

# Answers and explanations

Each explanation says why the key is right **and what each wrong option reveals.**

> **Answers are collapsed.** Click a question to open it, or press **`e`** to open every explanation at once — useful when the test is on a shared screen.

## Answers 1–7 · The post office's parcels

<details>
<summary><strong>Question 1</strong></summary>

**Answer: (C)**

The probabilities of a discrete distribution sum to 1 (2.8.A.2), so the missing one is whatever is left: P(X = 4) = 1 − (0.500 + 0.300 + 0.150) = 1 − 0.950 = **0.050**.

- **(A)** 0.950 is the sum of the three printed probabilities — the step before subtracting from 1, mistaken for the answer.
- **(B)** 0.250 treats the four values as equally likely, one chance in four each. That is only true if the outcomes are equally likely, and the printed probabilities show they are not.
- **(D)** 0.150 copies the neighbouring entry.
- **(E)** 0.200 is 1 − (0.500 + 0.300): it forgets the 0.150 for x = 3.

</details>

<details>
<summary><strong>Question 2</strong></summary>

**Answer: (A)**

"At most 2" means 2 **or fewer**, so P(X ≤ 2) = P(X = 1) + P(X = 2) = 0.500 + 0.300 = **0.800**. That is the cumulative probability at x = 2 (2.8.A.5).

- **(B)** 0.300 is P(X = 2) alone, which leaves out the customers who post one parcel.
- **(C)** 0.500 is P(X < 2), which leaves out x = 2 itself. "At most" includes the value.
- **(D)** 0.200 is P(X > 2), the complement.
- **(E)** 0.950 is P(X ≤ 3), the cumulative probability one value too far along.

</details>

<details>
<summary><strong>Question 3</strong></summary>

**Answer: (D)**

A cumulative distribution gives "at most", so "more than two" must come from its complement: P(X > 2) = 1 − P(X ≤ 2) = 1 − 0.800 = **0.200**. As a check, P(X = 3) + P(X = 4) = 0.150 + 0.050 = 0.200.

- **(A)** 0.800 is the clerk's error: a cumulative probability read straight off the table for "more than". It answers the opposite question.
- **(B)** 0.500 is P(X ≥ 2). "More than two" does not include 2.
- **(C)** 0.150 counts only the customers with exactly three parcels and forgets those with four.
- **(E)** 0.050 counts only the top value.

</details>

<details>
<summary><strong>Question 4</strong></summary>

**Answer: (B)**

The expected value weights each value by its probability: E(X) = Σ x·P(x) = 1(0.500) + 2(0.300) + 3(0.150) + 4(0.050) = 0.500 + 0.600 + 0.450 + 0.200 = **1.75 parcels**. As a check from the counts: 875 parcels across 500 customers is 1.75.

- **(A)** 0.25 is the mean of the four probabilities. The probabilities always sum to 1, so their mean is 1 ÷ 4 whatever the distribution — it says nothing about parcels.
- **(C)** 2.50 is the unweighted mean of the values 1, 2, 3 and 4 — the session's named error. It would be right only if every value were equally likely, and half the customers post just one parcel.
- **(D)** 0.44 is 1.75 ÷ 4: the correct sum of products, then wrongly divided by the number of values. Σ x·P(x) is already the mean; the probabilities have done the dividing.
- **(E)** 1.00 is the **most likely** value, the mode. It is not the mean.

</details>

<details>
<summary><strong>Question 5</strong></summary>

**Answer: (E)**

The expected value is a long-run average (2.9.A.2), and it describes a specific population (2.9.B.1): over very many customers at this post office, the mean is 1.75 parcels per customer. A complete interpretation has the number, the units, "over very many", and the population.

- **(A)** No customer posts 1.75 parcels: it is not a possible value. A mean need not be one.
- **(B)** Rounding the mean to a possible value turns a long-run average into a claim about one customer, and the claim is wrong too — more customers post 1 parcel than 2.
- **(C)** The most likely value is 1, with probability 0.500. The mean and the mode are different things.
- **(D)** The expected value promises nothing about any particular small group. Four customers could post anything from 4 to 16 parcels between them.

</details>

<details>
<summary><strong>Question 6</strong></summary>

**Answer: (C)**

σ = √[Σ(x − μ)²·P(x)] with μ = 1.75:

(1 − 1.75)²(0.500) + (2 − 1.75)²(0.300) + (3 − 1.75)²(0.150) + (4 − 1.75)²(0.050) = 0.28125 + 0.01875 + 0.234375 + 0.253125 = 0.7875

So V(X) = 0.79 and σ = √0.7875 = **0.89 parcels**.

- **(A)** 0.00 comes from leaving out the squaring. The weighted deviations from the mean always sum to exactly 0, which is precisely why the formula squares them.
- **(B)** 0.79 is the **variance**, V(X). The calculation stopped one step early, before the square root — the session's named error. It is also in the wrong units: parcels squared.
- **(D)** 1.12 treats 1, 2, 3 and 4 as equally likely and ignores the probabilities altogether.
- **(E)** 1.16 uses the formula correctly but puts the unweighted mean, 2.50, in place of μ = 1.75.

</details>

<details>
<summary><strong>Question 7</strong></summary>

**Answer: (A)**

σ is the typical distance of individual values from the mean over the long run (2.9.A.3), and it is a **parameter** (2.9.A.1): a single fixed value describing this distribution. Both halves of the statement are right.

- **(B)** treats 1.75 ± 0.89 as the range of all values. Customers post 1, 2, 3 or 4 parcels; 3 and 4 lie outside that band, and a fifth of customers post one of them.
- **(C)** reads σ as a percentage. It is measured in parcels, not percent.
- **(D)** confuses a parameter with a **statistic**. Recording another 500 customers would give a new statistic; σ is a property of the distribution and stays fixed.
- **(E)** σ describes how individual customers vary, not how a daily average moves.

</details>

## Answers 8–14 · The garden centre's seed packets

<details>
<summary><strong>Question 8</strong></summary>

**Answer: (D)**

2.10.A is Skill 4.B, *justify a claim*, so the justification is where the marks are. A complete one names **all four conditions in the setting's own words** — two outcomes, with the success named; a fixed n; independent trials; the same p on every trial — and only then states the conclusion with its parameters.

- **(A)** names the four conditions without saying what any of them is in this setting. A bare list scores nothing: it would read the same for any setting, true or not.
- **(B)** gives two conditions at most, loosely, and leaves out independence and the same p.
- **(C)** The size of p is irrelevant. A binomial model works for any p from 0 to 1.
- **(E)** Whether np is a whole number has nothing to do with whether X is binomial.

</details>

<details>
<summary><strong>Question 9</strong></summary>

**Answer: (B)**

P(X = 9) = C(10, 9) × 0.9⁹ × 0.1¹ = 10 × 0.387420 × 0.1 = **0.387**. C(10, 9) = 10 counts the ten different seeds that could be the one that fails.

- **(A)** 0.039 is 0.9⁹ × 0.1 with C(10, 9) left out — the probability of one **particular** arrangement, such as "only the tenth seed fails". The coefficient counts how many arrangements there are.
- **(C)** 0.349 is P(X = 10), the probability that all ten germinate.
- **(D)** 0.736 is P(X ≥ 9), which also includes ten.
- **(E)** 0.000 swaps the exponents: 10 × 0.9¹ × 0.1⁹ is the probability that exactly one seed **germinates**.

</details>

<details>
<summary><strong>Question 10</strong></summary>

**Answer: (E)**

"At least 9" is 9 or 10: P(X ≥ 9) = P(X = 9) + P(X = 10) = 0.387 + 0.349 = **0.736**. Because the two values cannot both happen in one packet, their probabilities add.

- **(A)** 0.387 is P(X = 9) alone and leaves out ten.
- **(B)** 0.264 is P(X ≤ 8), the complement — "fewer than 9".
- **(C)** 0.651 is 1 − P(X = 10) = P(X ≤ 9).
- **(D)** 0.613 is 1 − P(X = 9): a complement taken of the wrong event.

</details>

<details>
<summary><strong>Question 11</strong></summary>

**Answer: (C)**

"At least one fails" is the complement of "**none** fails", which is all ten germinating. So P(at least one fails) = 1 − P(X = 10) = 1 − 0.349 = **0.651**.

- **(A)** 0.100 is the probability that **one particular** seed fails, not that at least one of ten does.
- **(B)** 1.000 adds 0.1 ten times. That double-counts every packet in which more than one seed fails — the same error as a union found by adding — and treats failure as certain.
- **(D)** 0.349 is P(X = 10), the complement itself, not 1 minus it.
- **(E)** 0.387 is "**exactly** one fails", P(X = 9). "At least one" also includes two, three or more failing.

</details>

<details>
<summary><strong>Question 12</strong></summary>

**Answer: (B)**

For a binomial variable, μ = np = 10 × 0.9 = **9.00 seeds** and σ = √(np(1 − p)) = √(10 × 0.9 × 0.1) = √0.90 = **0.95 seeds**.

- **(A)** σ = 0.90 is the **variance**, np(1 − p), with the square root left off.
- **(C)** μ = 0.90 is p itself — the probability for one seed, not the expected number out of ten.
- **(D)** σ = 3.00 is √(np), with the factor (1 − p) dropped.
- **(E)** μ = 1.00 is n(1 − p), the expected number of seeds that **fail**. The success here is germinating.

</details>

<details>
<summary><strong>Question 13</strong></summary>

**Answer: (A)**

μ = 9 is a long-run average over very many packets (2.10.C.1), and σ = 0.95 says individual packets typically miss it by about one seed. P(X = 9) = 0.387, so fewer than two packets in five have exactly 9 germinate.

- **(B)** No distribution with σ > 0 produces its mean every time. That is what a non-zero standard deviation means.
- **(C)** The expected number of seeds that germinate is np = 9, not 10. One seed in ten fails, on average.
- **(D)** has the right instinct and a false fact: 7.0% of packets have 7 or fewer seeds germinate, so not every packet has 8, 9 or 10.
- **(E)** Where the packet is bought has no bearing on it. The claim fails for every packet everywhere.

</details>

<details>
<summary><strong>Question 14</strong></summary>

**Answer: (D)**

A binomial probability describes **sets of n trials**, here packets of 10 seeds. Over very many packets, about 34.9% have all ten seeds germinate.

- **(A)** is about one individual seed. Each seed germinates with probability 0.9; 0.349 is the probability for a whole packet. The session's reference sheet lists exactly this kind of sentence — *"each patient has a 23% chance"* — as one that does not score.
- **(B)** About 90% of seeds germinate in the long run. 34.9% describes packets, not seeds.
- **(C)** A probability promises nothing over three packets. It is possible that none of the three, or all three, have every seed germinate.
- **(E)** A given seed fails with probability 0.1.

</details>

## Answers 15–17 · Binomial or not

<details>
<summary><strong>Question 15</strong></summary>

**Answer: (E)**

The class has only 24 students and none is put back, so each choice changes what is left. P(first is left-handed) = 10 ÷ 24 = 0.417. If the first is left-handed, P(second is left-handed) = 9 ÷ 23 = 0.391; if not, it is 10 ÷ 23 = 0.435. The trials are not independent, and the probability of success does not stay the same. A not-binomial answer names the condition that fails and what breaks it, as this one does.

- **(A)** checks two conditions — two outcomes and a fixed n — and asserts a binomial model without checking the other two. Session 10's error in a new form: the product of probabilities used before independence was established.
- **(B)** A binomial p can be any value from 0 to 1.
- **(C)** A binomial count runs from 0 to n. X = 0 is always a possible value.
- **(D)** The 10% condition is CED content for Unit 3 (3.2.B.1), and it gives no licence in Unit 2. Here it would not apply anyway: 8 is a third of 24.

</details>

<details>
<summary><strong>Question 16</strong></summary>

**Answer: (C)**

Each toss lands heads (success) or not; there are a fixed 20 tosses; tosses are independent; and P(heads) = 0.5 on every toss. All four conditions hold.

- **(A)** The number of trials is not fixed: it is decided by the results, since rolling stops at the first six. The prep books call this setting geometric; it is not in this course.
- **(B)** X is not a count of successes. It is a total time, which is not a count of anything.
- **(D)** Cards are dealt without replacement from a finite deck, so the probability that the next card is red changes with every card dealt: the trials are not independent.
- **(E)** Whether one day is rainy is linked to whether the day before was, so the days are not independent; and the chance of rain is not the same on every day.

</details>

<details>
<summary><strong>Question 17</strong></summary>

**Answer: (A)**

The setting states two different probabilities of success: 0.9 on five trials and 0.4 on the other five. The "same p" condition fails in plain sight, and the answer names it.

- **(B)** Averaging the two probabilities builds a binomial model the setting does not describe. It happens to give the right mean, 6.5 correct answers, but not the right distribution, so every probability calculated from it would be wrong.
- **(C)** There are exactly 10 questions. n is fixed.
- **(D)** Each answer is either correct (a success) or not. That is two outcomes, however many options the question offers.
- **(E)** Independence is only one of the four conditions. A setting that satisfies it but fails another is still not binomial.

</details>

## Answers 18–20 · The call centre's simulation

<details>
<summary><strong>Question 18</strong></summary>

**Answer: (B)**

The estimate is the number of observations in which the event occurred, divided by the number of observations (2.10.D.1). X ≥ 5 occurred in 12 + 7 = 19 of the 50 observations, so the estimate is 19 ÷ 50 = **0.380**.

- **(A)** 0.420 is the **exact** value from the binomial probability function. It is correct, but it is not an estimate from these data, which is what the question asked for.
- **(C)** 0.240 counts only X = 5, 12 ÷ 50, and leaves out the 7 observations with X = 6.
- **(D)** 3.167 is 19 ÷ 6, dividing by the number of calls in one observation instead of the number of observations. A probability cannot exceed 1, so this one fails the 0-to-1 check before any other reasoning is needed.
- **(E)** 0.140 counts only X = 6, 7 ÷ 50.

</details>

<details>
<summary><strong>Question 19</strong></summary>

**Answer: (D)**

A simulation gives an **estimate**, never a proof. A second run of 50 would give a different number. The gap between 0.380 and 0.420 is ordinary variation from one run to the next, and the law of large numbers (2.3.A.7) says more observations would tend to close it. Where an exact value is available, the comparison between the two is the point.

- **(A)** No finite number of observations establishes a probability exactly. 50 are enough to see the shape and centre of the distribution, and too few to pin a probability down to within a few hundredths — as this run shows.
- **(B)** A difference of 0.04 in 50 observations is what an honest simulation produces. A run that matched the exact value to three decimal places would be the surprising one.
- **(C)** One observation is a set of 6 calls. Six observations would give a far worse estimate, not a better one.
- **(E)** reverses the relationship: the exact value is what the estimate is trying to reach.

</details>

<details>
<summary><strong>Question 20</strong></summary>

**Answer: (E)**

Each part of a sound plan is there. One **observation** is a set of n = 6 calls, each resolved with the right probability, 0.7. The recorded value is X, the count of successes. The process is repeated many times. The estimate is the number of observations with the event, divided by the number of observations.

- **(A)** simulates single calls, so it estimates p = 0.7, the probability for **one call**, not the probability for a set of six.
- **(B)** divides by 6, the number of calls in one observation, instead of the number of sets.
- **(C)** stops when a call is not resolved, so the number of trials is not fixed. That is the setting from question 16(A), and it models a different variable.
- **(D)** One observation is a single 0 or 1. It cannot estimate a probability.

</details>

## Answers 21–22 · Two more

<details>
<summary><strong>Question 21</strong></summary>

**Answer: (A)**

μ = Σ x·P(x) = 1(0.15) + 2(0.30) + 3(0.35) + 4(0.20) = 2.60 passengers. It is a **parameter**: a single fixed value of the distribution (2.9.A.1). The engineer's 2.90 is a **statistic**: a mean of 30 trips drawn from that distribution. A different 30 trips would give a different statistic, so the two numbers differing is expected.

- **(B)** A recent statistic does not replace a parameter.
- **(C)** Averaging a parameter with a statistic gives a number that describes neither.
- **(D)** "Mean" names a calculation, not a status. The mean of the distribution is a parameter; the mean of 30 observed trips is a statistic.
- **(E)** A 30-trip mean of 2.90 is the kind of value this distribution produces. Session 1's distinction applies unchanged: statistics vary from sample to sample, and parameters do not.

</details>

<details>
<summary><strong>Question 22</strong></summary>

**Answer: (B)**

The standard deviation measures how far values typically lie from the mean, weighted by probability. In Q, 0.60 of the probability sits at 0 and 4, two units from the mean; in P, 0.80 of it sits at 1, 2 or 3, within one unit. Computed: σ for P is 1.10 and σ for Q is 1.64.

- **(A)** The height of the tallest bar measures how concentrated a distribution is at one value. P's tall bar sits exactly on the mean, which makes its spread *smaller*, not larger.
- **(C)** Two distributions can share a mean and a set of values and still have very different spreads. That is what this pair shows.
- **(D)** Both distributions have five bars.
- **(E)** These are probability distributions, not samples. Their standard deviations are parameters and are fixed by the probabilities shown; there are no observations to count.

</details>

---
---

# Marking and diagnosis

## Score

One mark per question. **Total 22.**

| Score | Reading |
|---|---|
| 19–22 | Secure. Session 12 can build the normal distribution straight on top. |
| 15–18 | Sound. Reteach only the items missed, using the table below. |
| 10–14 | The formulas are there but are not yet chosen from the words. Re-run Scenario B before Session 12. |
| 0–9 | Reteach Session 11. Session 12's sampling distributions are distributions of exactly this kind, and they will not hold. |

## What each miss points to

Each row names the **theory to reread** and **where it is applied**, in the order the session teaches them.

| Missed | Theory to reread | Where it is applied |
|---|---|---|
| 1 | The probability distribution of a discrete random variable (2.8.A.2) | The 400 orders, and the probability distribution they give |
| 2, 3 | The cumulative probability distribution (2.8.A.5) | The graph of the distribution, and the cumulative version |
| 4 | The expected value of a discrete random variable (2.9.A.2) | The owner's "the average order is three drinks" |
| 5, 7 | Interpreting μ and σ for a specific population (2.9.B.1) | What the café may now write about an order |
| 6, 22 | The standard deviation of a discrete random variable, and its variance (2.9.A.3) · Table, graph or function: three ways to show the same distribution (2.8.A.4) | The spread of the order size, and what one order typically does · The graph of the distribution, and the cumulative version |
| 8, 15, 16, 17 | The binomial random variable, and the four things that must hold (2.10.A.1) | Justifying the binomial model for the twelve booked patients · Two settings at the same clinic that are not binomial |
| 9, 10, 11 | The binomial probability function (2.10.E.1) | Exactly one, none, and at least two: the binomial probability function at work |
| 12 | The mean and standard deviation of a binomial distribution (2.10.B.1) | The mean and standard deviation of the number who miss |
| 13, 14 | Interpreting a binomial mean, standard deviation and probability (2.10.C.1) | The manager's "1.2 patients a session, so book one extra" · What St Mary's may now write about a session |
| 18, 19 | Estimating a binomial probability from simulated data (2.10.D.1) | Twenty trials, and how the prediction fared · A thousand trials, and the estimate that gets better |
| 20 | Where a distribution comes from: the rules of probability, or a simulation (2.8.A.3) · Estimating a binomial probability from simulated data (2.10.D.1) | The prediction, written down before anything is run |
| 21 | Parameters, and why a parameter is a single fixed value (2.9.A.1) | Twenty trials, and how the prediction fared |

> **The three misses to treat as urgent.** **Question 4 or 6.** Averaging the labels instead of weighting them, and stopping at the variance, are the two errors that survive a correct understanding of everything else. Both give a confident, wrong number. **Question 8 or 15.** 2.10.A is marked on what is written: a model asserted rather than justified scores nothing, however good the arithmetic that follows. **Question 14.** A binomial probability describes sets of trials, never one individual, and Session 12's sampling distributions rest on reading probabilities at the right level.

---

*CED references: Topic 2.8 (2.8.A.1–5), Topic 2.9 (2.9.A.1–3, 2.9.B.1), Topic 2.10 (2.10.A.1, 2.10.B.1, 2.10.C.1, 2.10.D.1, 2.10.E.1). Course and Exam Description effective Fall 2026; formulas as printed on its reference sheet, pdf page 233.*

*Every number in this test was computed and checked by script: every distribution sums to 1, every probability is exact to 3 decimal places, every mean and standard deviation was computed both from its formula and from the full distribution, and each distractor was recomputed from the specific error it represents so that none can coincide with its key. The call centre's 50 observations come from one simulation run whose seed was fixed before it ran; the run was not chosen for its result.*
