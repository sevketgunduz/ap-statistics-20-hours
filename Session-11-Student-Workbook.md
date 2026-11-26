# Session 11 — Random Variables, Their Parameters and the Binomial Distribution

**AP Statistics · Twenty-Hour Course · Student edition, to work through on your own**
**CED Topics 2.8, 2.9, 2.10 · About 306 minutes, plus homework**

---

## How to use this

Sessions 8 to 10 built probability on a table of counts. Every question was about one randomly chosen individual and every answer was a share of a group: 250 of 294 Villages students, 60 of 400 first appointments. Today the object changes. Instead of asking *what is the probability of this event*, you attach a **number** to every outcome of a random process and describe the whole collection at once. That object is a **random variable**, and the list of its values with their probabilities is a **probability distribution** (2.8).

Once a distribution exists you can summarise it, and the two summaries are the ones Unit 1 used on data: a centre and a spread. Here they are **parameters** — single fixed values describing the distribution itself, not a sample from it (2.9.A.1). The expected value μ is the long-run average of the variable; the standard deviation σ is how far its values typically sit from that average. Interpreting them in context is a separate objective and carries separate marks (2.9.B).

The second half of the session is one particular random variable that appears everywhere: the **count of successes in n independent trials**, each with the same probability p. That is the **binomial** (2.10). Its four conditions have to be **justified**, not asserted, and its formula is printed on the exam's reference sheet — which means the marks are for knowing when it applies and what the answer means.

:::note amber Write first, then reveal
Every **Your turn** box asks you to do something before the text shows you the answer. **Do it on paper first.** Every distribution, every graph, every probability and every interpretation on these pages is hidden behind a reveal so that you cannot read it before you commit. A wrong answer you wrote and then corrected stays with you; a right one you read does not.
:::

**What you need:** paper, a pen, a calculator with an `nCr` key, and the **Binomial Explorer**, which is embedded in Part 4 and is also on the course's Interactive page. Part 4 cannot be done properly without it, and nothing else in the session needs it.

### How this maps to your tutor's document

Working alone with a pen is slower than working with a tutor, so each part is given about a quarter longer than the tutor's segment. Take the time; this is the longest session in the course because its three topics carry eight learning objectives between them.

| Your section | Tutor's section | Minutes |
|---|---|---|
| Part 1 — Your Session 10 homework, and a warm-up | 0–16 Homework debrief and diagnostic | 20 |
| Part 2 — Theory: random variables, their parameters and the binomial distribution | 16–92 Theory | 95 |
| Part 3 — The café's order size: a distribution built from 400 orders | 92–134 Scenario A | 52 |
| Part 4 — Predict and Confirm with n = 16 and p = 0.5 | 134–160 Activity | 32 |
| Part 5 — St Mary's clinic: twelve booked, and the number who miss | 160–208 Scenario B | 60 |
| Part 6 — On your own: the library's eight members and their e-books | 208–232 Solo case | 30 |
| Part 7 — Explain it back | 232–246 Teach it back | 17 |
| **Total** | **246 minutes** | **306** |

If your tutor has not yet set the **Session 9 test**, take it before Part 1: 16 questions, 30 minutes, timed, answer key closed.

:::note red Content and names the course description does not have
**Combining and transforming random variables** — rules for the mean or variance of a sum or difference of random variables, and for what happens when a random variable is multiplied by a constant — has **zero occurrences** in the course description. Unit 2 runs from 2.1 to 2.12 and has no such topic. Barron's teaches it at pdf 287–288 and 5 Steps at pdf 160 and 174, so you will meet it if you read ahead: it is not examinable, nothing in this course uses it, and no question here needs it.

**Geometric distributions** — "the number of trials until the first success" — are also absent (Barron's pdf 296–298, 5 Steps pdf 191–198), and the Fall 2026 formula sheet does not print them either. If a setting has no fixed number of trials, the right answer in this course is *"not binomial, because n is not fixed"*, and nothing more.

Three names you may meet that the framework never uses. A **probability histogram** (5 Steps pdf 167) is what the framework calls a **graph** of the distribution (2.8.A.4). A **Bernoulli trial** (5 Steps pdf 192) is a trial with two outcomes. **binompdf** and **binomcdf** (Barron's pdf 292–294, 5 Steps pdf 193–196) are calculator keys: you may use them, and they are never an answer on their own, because the marks are for the conditions and the interpretation.
:::

:::note teal Every formula you need is printed in the exam
Checked against the course description's own copy of the formula sheet, pdf page 233, section II. It gives you μ = E(X) = Σ xᵢ · P(xᵢ), σ = √[Σ (xᵢ − μ)² · P(xᵢ)], the binomial probability function C(n, x) pˣ (1 − p)ⁿ⁻ˣ, and μ = np with σ = √(np(1 − p)) — as well as Sessions 9 and 10's P(A ∪ B) and P(A | B). **Do not spend revision time memorising them.** Spend it on the three things the sheet cannot give you: that the probabilities must total 1, the four conditions that let you use the binomial at all, and the sentence that interprets the answer.
:::

---

## Part 1 — Your Session 10 homework, and a warm-up

Get out your marked Session 10 homework and make two lists: the questions you got **wrong**, and the questions you marked with a **?**, including the ones that turned out right.

**Two specific things to check.** Both come back today.

- **Part D: did you multiply before establishing independence?** D3 wanted (9 ÷ 18) × (8 ÷ 17) = 0.235 for two Hillcrest patients, and D4 asked why 0.500 × 0.500 = 0.250 is wrong. Spend real time here, because **today's whole binomial model stands on that condition**: 2.10.A.1 requires the n trials to be **independent**. The reason twelve separately booked patients can be modelled binomially, while twelve records drawn without replacement cannot, is exactly the difference D3 and D4 were about.
- **Part C: did you add two probabilities and leave the overlap counted twice?** C2 and C3 were the union and the 45 members counted twice. Today the union is still available, but the question will usually be *at least one*, and there the efficient route is the complement: 1 − P(none).

Worth a minute each if they were wrong: **A5**, the derivation of P(A ∩ B) = P(A) × P(B), which is what makes the binomial formula's pˣ(1 − p)ⁿ⁻ˣ make sense; and **E6**, the two Hillcrest draws, which is the first thing the binomial conditions exclude.

### Warm-up: four questions on values, chances and what to expect

:::yourturn
Answer all four on paper before revealing.

1. One fair six-sided die is rolled. Write down every possible value of the number showing, with its probability. What do the probabilities add to, and why must they?
2. Three fair coins are tossed. What is the probability all three come up heads? Name the rule and the condition it needs.
3. Of Oakfield's 200 surveyed students, 95 have a school lunch. If 40 students are chosen at random, how many would you expect to have a school lunch? Say how you got the number.
4. A school's 900 students have a mean of 1.4 siblings each. Is 1.4 a parameter or a statistic? Can any one student have 1.4 siblings?
:::

:::reveal Reveal — the four warm-up answers
1. Values **1, 2, 3, 4, 5, 6**, each with probability **1 ÷ 6 = 0.167**. They add to **1** because the six outcomes are all the outcomes there are and they do not overlap — exactly one of them must happen. That is the rule you will meet in Part 2 as 2.8.A.2, and it is the arithmetic check on every distribution you build today.
2. **0.125.** The three tosses are **independent**, so P(all three heads) = 0.5 × 0.5 × 0.5 — Session 10's product form, which is only available because independence holds (2.7.A.1). If you wrote 3 × 0.5, you have added where the rule multiplies.
3. **19.** Of the 200, 95 have a school lunch, so the probability is 95 ÷ 200 = 0.475, and 40 × 0.475 = 19. You have just computed **np** without being told its name; it is 2.10.B.1, and it arrives in Part 2.
4. **A parameter** — it describes all 900 students, and it is a single fixed value (2.9.A.1, and Session 1's distinction). **No student has 1.4 siblings**, and that is not a problem: a mean is almost never a value the variable can take. Hold on to that, because a café owner is about to get it wrong in Part 3.
:::

---

## Part 2 — Theory: random variables, their parameters and the binomial distribution

Read this part in full before you do anything else. It states every rule the rest of the session uses, in the order the course description states them, each with its formula, what it does **not** say, a bare illustration and a real study. Read the bare one first — it shows the structure with nothing to distract you. Then read the study, which shows the rule doing something.

The bare case is one made-up random variable **X** taking the values 0, 1, 2 and 3, and later one made-up binomial with n = 4 and p = 0.25. The café, St Mary's and the library come afterwards and apply these rules.

The real studies continue the strand from Sessions 6 to 10: the **district** — its 400 Year 11 pupils, now recorded by how many of the four mock papers each passed, and its summer-school lottery of 50 applicants for 30 places — and the **university's first-year statistics module**, whose marking moderation panel selects one script in six at random, independently, from each marker's batch of twelve.

**The made-up random variable, for reference.**

| x | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| P(X = x) | 0.100 | 0.400 | 0.300 | 0.200 |

:::checks
Σ P(X = x) = 0.100 + 0.400 + 0.300 + 0.200 = 1
every probability is between 0 and 1 (2.4.A.3, Session 9)
:::

### What Sessions 8 to 10 established, and the object today adds (2.1–2.7 recalled)

Say all six of these back before you read on. If one has gone, reread that subsection of the earlier session now, because everything below is phrased in them.

| From Sessions 8–10 | In one line | Code |
|---|---|---|
| Sample space | all possible **nonoverlapping** outcomes of a random process | 2.4.A.1 |
| P(E) by counting | outcomes in E ÷ outcomes in the sample space, if they are equally likely | 2.4.A.2 |
| The complement | P(E′) = 1 − P(E), which is how "at least one" is computed | 2.4.A.4 |
| Conditional probability | P(A \| B) = P(A ∩ B) ÷ P(B) — the cell over the conditioning total | 2.6.A.1 |
| Independence | knowing about A does not change the probability of B; then P(A ∩ B) = P(A) × P(B) | 2.7.A.1 |
| Estimating by simulation | model the chance device, define a trial and the event, run many trials, estimate = trials with the event ÷ trials | 2.3.A |

What those sessions could not do. Every probability so far attached to **one event at a time**. There was no single object holding *all* the outcomes of a process together with their probabilities, and so nothing to take an average of. A table of counts has a mean because the data are sitting there; a random process has one only once every outcome carries a number and a probability. Supplying that object is topic 2.8, and the two summaries that follow are topic 2.9.

*Illustration:* Session 9 could tell you that for the made-up X, P(X = 1) = 0.400 and P(X ≥ 2) = 0.500. It could not tell you what X is **on average** — that needs all four values and all four probabilities at once.

*Education example:* the district knows that of its 400 Year 11 pupils, 180 passed all four mock papers and 12 passed none. Sessions 8 to 10 could give the probability that a randomly chosen pupil passed all four, 0.450, and of passing at least one, 0.970. The governors' question — *how many papers does a pupil pass on average, and how much do pupils vary?* — needs the whole distribution, and is today's.

### Random variables (2.8.A.1)

A **random variable** is a variable whose values have **numerical outcomes** that result from a random phenomenon. Write the variable with a capital letter, X, and a particular value with a small letter, x; "X = 2" is then an event, and P(X = 2) is its probability.

The word doing the work is *numerical*. Session 8's two-way tables held categorical outcomes — bus, car, walk — and a random variable needs a number attached to each outcome of the random process. Sometimes the number is already there (the drinks in an order); sometimes it is a **count of outcomes of interest** (how many of twelve patients miss). A **discrete** random variable, which is all of Unit 2 until topic 2.11, takes values you can list.

What it does not say. It does not say the values are equally likely — that was Session 9's counting formula, a special case. It does not say the values must be whole numbers, only numerical. And it does not say the variable is "random" in the loose sense of haphazard: the randomness is in the *phenomenon*, and X is a perfectly definite number once the outcome is known.

*Illustration:* for the made-up X the possible values are 0, 1, 2 and 3. "X = 1" is an event with probability 0.400; "X" on its own is not a number, it is the variable.

*Education example:* for one of the district's 400 Year 11 pupils chosen at random, let **X = the number of the four mock papers that pupil passed**. Values 0, 1, 2, 3, 4 — a numerical outcome of a random phenomenon, the random choice of pupil. The pupil's *form group* is also an outcome of that choice and is **not** a random variable, because it is not a number.

### The probability distribution of a discrete random variable (2.8.A.2)

A **probability distribution** for a discrete random variable shows the probability associated with **every possible value**. The sum of the probabilities over all possible values is **1**.

:::formula
Σ P(X = x) = 1, the sum taken over every possible value x

P(X = x) — the probability that the random variable takes the particular value x
every P(X = x) is between 0 and 1 (2.4.A.3)
:::

Two conditions: no value is left out, and the probabilities total 1. Neither is decoration. The total is the arithmetic check that catches a missed value or a mistyped probability, and it is the first thing to write under any distribution you construct.

What it does not say. It does not say the probabilities are equal. It does not say the values start at 0 or run consecutively. It does not permit a probability above 1 or below 0 — a distribution containing 1.2 is not a rounding problem, it is a wrong distribution. And it does not say a value with probability 0 must be dropped: if a value is possible in principle and rounds to 0.000, write it and say so.

*Illustration:* the table above is a probability distribution: four values, four probabilities, 0.100 + 0.400 + 0.300 + 0.200 = 1. Drop the value 3 and the rest total 0.800 — which is the signal that a value is missing.

*Education example:* the district's 400 Year 11 pupils, by the number of the four mock papers passed — 12 passed none, 28 passed one, 60 passed two, 120 passed three, 180 passed all four. Each count ÷ 400:

| x | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| P(X = x) | 0.030 | 0.070 | 0.150 | 0.300 | 0.450 |

:::checks
counts 12 + 28 + 60 + 120 + 180 = 400
probabilities 0.030 + 0.070 + 0.150 + 0.300 + 0.450 = 1
:::

### Where a distribution comes from: the rules of probability, or a simulation (2.8.A.3)

A discrete probability distribution can be **determined using the rules of probability** or **estimated with a simulation**. Those are the only two sources, and they answer different needs.

The rules of probability give the distribution **exactly**, and are what you use when the phenomenon is simple enough to analyse: a die, a draw from a known population, n independent trials with a known p. A **simulation** gives an **estimate**, and is what you use when the process is too tangled to analyse — Session 8's overbooked clinic was exactly that — or when you want to check an analysis you do not trust. Session 8's five steps are unchanged: model the chance device, define one trial, define the event, run many trials, estimate = trials with the event ÷ trials.

What it does not say. It does not say the simulation gives the probability; it gives an **estimate**, and another run gives another estimate. It does not say more trials remove the error — they shrink it, which is the law of large numbers (2.3.A.7), a statement about the long run only. And it does not say the two routes compete: where both exist, their agreement is the best check available, and Part 4 is built on that comparison.

*Illustration:* the made-up X could be handed to you as a table (the rules of probability, finished), or you could run 1,000 trials of the process behind it and read relative frequencies of 0.093, 0.411, 0.289, 0.207. The second estimates the first.

*Education example:* the module's moderation panel selects one script in six. The probability that a batch of twelve contains exactly two selected scripts can be computed exactly — 0.296, later in this part — or estimated by simulating 200 batches, which gave 66 with exactly two, an estimate of 0.330. The exact route exists here, so use it; the simulation's job is to show the model behaves as claimed.

### Table, graph or function: three ways to show the same distribution (2.8.A.4)

A discrete probability distribution can be represented as a **graph**, a **table**, or a **function** showing the probabilities associated with the values of the random variable. All three are the same object, and constructing them is Skill 3.A.

The **table** lists x across the top and P(X = x) underneath. The **graph** puts x on the horizontal axis and probability on the vertical, one bar per value, bars separated because the values are discrete; describe its shape exactly as Unit 1 described a distribution's. The **function** is a rule — like the binomial probability function later in this part — that returns P(X = x) when fed x.

![The probability distribution of the made-up X, as a graph, with its cumulative version beside it](figures/s11-theory-distribution.svg)

*The same random variable twice. Left: P(X = x), four bars totalling 1, with the mean marked on the axis. Right: P(X ≤ x), which can only climb and must finish at 1.*

What it does not say. It does not say the graph is a histogram of data: the vertical axis is a probability and nothing was measured. It does not say the bars touch — they are separate because the values are. And the three forms are not interchangeable in an answer: if a question says *construct a probability distribution*, a table or a graph is an answer and a sentence is not.

*Illustration:* the figure is the made-up X as a graph; the table at the head of this part is the same variable; "P(X = x) = 0.1, 0.4, 0.3, 0.2 for x = 0, 1, 2, 3" is the same again as a rule.

*Education example:* the district prints the mock-paper distribution as a table in the governors' papers and as a graph in the slide deck. The graph shows what the table hides: the distribution is strongly **left-skewed** — most pupils pass three or four and a thin tail passes none or one — which is Unit 1's vocabulary describing probabilities instead of data.

### The cumulative probability distribution (2.8.A.5)

A **cumulative probability distribution** can be represented as a table or a function and shows the probability of being **less than or equal to** each value of the discrete random variable.

:::formula
P(X ≤ x) = the sum of P(X = v) for every possible value v that is at most x

the final entry is always 1, because every value is at most the largest one
:::

It is the running total of the distribution in order of x, and it exists because real questions ask *at most*, *at least*, *fewer than* or *more than* far more often than *exactly*. Two translations are worth writing in the margin once: **P(X > x) = 1 − P(X ≤ x)**, and for a whole-number variable **P(X ≥ x) = 1 − P(X ≤ x − 1)**.

What it does not say. It does not say *less than*: P(X ≤ 2) includes x = 2 and P(X < 2) does not, and the difference between them is one whole bar. It cannot go down — a cumulative distribution climbs or stays level, so a decreasing one has an arithmetic error in it. And it is not a second distribution; it is the same information, re-added.

*Illustration:* for the made-up X the cumulative distribution is 0.100, 0.500, 0.800, 1.000. So P(X ≤ 1) = 0.500, P(X < 1) = P(X = 0) = 0.100, and P(X > 1) = 1 − 0.500 = 0.500.

*Education example:* the district's cumulative distribution is 0.030, 0.100, 0.250, 0.550, 1.000. The governors asked *what share of pupils pass at most two papers?* — that is P(X ≤ 2) = **0.250** — and then *what share pass at least three?*, which is 1 − 0.250 = **0.750**. Reading 0.550 for the second is the error the words *at least* invite.

### Parameters, and why a parameter is a single fixed value (2.9.A.1)

A numerical value measuring a characteristic of a **probability distribution of a random variable, or a population**, is a **parameter**. The value of a parameter is a **single, fixed value**.

This is Session 1's parameter-and-statistic distinction, now attached to a distribution rather than to a population of individuals. The mean of a probability distribution is a parameter; the mean of 40 observations drawn from it is a statistic, and it moves from sample to sample — which is what Session 1's Sample & Estimate tool showed you. Everything in the second half of this part — μ, σ, V(X), np — is a parameter.

What it does not say. It does not say a parameter is unknown: here they are computed exactly, because the distribution is given. It does not say a parameter is a value the variable can take — μ = 1.6 for the made-up X, and X is never 1.6. And "fixed" does not mean "the same in every setting": change p and you have a different distribution with a different parameter, not a parameter that moved.

*Illustration:* μ = 1.60 is a parameter of the made-up X: one number, describing the distribution. Simulate 20 observations and average them and you get something near 1.60 and rarely equal to it — that average is a statistic.

*Education example:* μ = **3.07** papers is a parameter of the district's distribution, fixed by the 400 pupils' results. When the improvement team samples 40 pupils and finds a mean of 3.15 papers, that is a **statistic**: another 40 pupils would give another number, while 3.07 does not move.

### The expected value of a discrete random variable (2.9.A.2)

The **expected value**, or **mean**, of a probability distribution is a parameter, denoted **E(X)** or **μ**. For a discrete random variable it is the sum of each value multiplied by its probability.

:::formula
μ = E(X) = Σ xᵢ · P(xᵢ)

xᵢ — a possible value of the random variable
P(xᵢ) — the probability of that value
the sum runs over every possible value
:::

It is a **weighted** average: each value counts in proportion to how probable it is, so a value with probability 0.03 barely moves it. The course description's own interpretation is the one to say every time: the expected value is the **long-run average outcome** of the random variable.

What it does not say. It does not say the average of the possible values — averaging 0, 1, 2 and 3 gives 1.5 while μ = 1.6, and the two agree only when the probabilities happen to be equal. That is this session's first trap. It does not say a value the variable can take: expected values are routinely impossible outcomes. It says nothing about what happens next time. And it is not the most likely value, which is the tallest bar — for the made-up X that is 1, not 1.6.

*Illustration:* μ = 0(0.100) + 1(0.400) + 2(0.300) + 3(0.200) = 0 + 0.400 + 0.600 + 0.600 = **1.60**. The unweighted average of 0 to 3 is 1.5 — close here, and that closeness is a coincidence of these numbers, not a method.

*Education example:* for the district's mock papers, μ = 0(0.030) + 1(0.070) + 2(0.150) + 3(0.300) + 4(0.450) = **3.07 papers**. Over very many pupils the average number passed is 3.07, and no single pupil passes 3.07 papers. The head of year can plan with it: 500 pupils next year on the same distribution means about 500 × 3.07 = **1,535** paper passes.

### The standard deviation of a discrete random variable, and its variance (2.9.A.3)

The **standard deviation** of a probability distribution is a parameter, denoted **SD(X)** or **σ**: the square root of the probability-weighted average squared distance from the mean. Its **square** is the **variance**, written **V(X)**.

:::formula
σ = SD(X) = √[ Σ (xᵢ − μ)² · P(xᵢ) ]        V(X) = σ²

xᵢ — a possible value   ·   μ — the mean from 2.9.A.2   ·   P(xᵢ) — the probability of that value
:::

Work it in four columns: the value, its distance from μ, that distance squared, and the square times the probability. Add the last column and take the square root. The course description's interpretation: σ is the **typical deviation of the values from the mean, over the long run**.

What it does not say. It does not say the largest distance from the mean, nor the average distance without squaring. σ is in the variable's own units; V(X) is in units squared, which is why you report V(X) and interpret σ. It does **not** divide by n − 1 — that was Session 3's *sample* standard deviation computed from data, and this is a parameter computed from probabilities. And μ must be computed first and kept unrounded: using a rounded μ here is the commonest arithmetic slip in the topic.

*Illustration:* for the made-up X with μ = 1.60: (0 − 1.6)²(0.1) = 0.256, (1 − 1.6)²(0.4) = 0.144, (2 − 1.6)²(0.3) = 0.048, (3 − 1.6)²(0.2) = 0.392. Total V(X) = **0.84**, so σ = √0.84 = **0.92**.

*Education example:* for the district's mock papers the four columns give 0.283 + 0.300 + 0.172 + 0.001 + 0.389, so V(X) = **1.15 papers squared** and σ = **1.07 papers**. A pupil's number of passes typically sits about 1.07 papers from the average of 3.07 — a large spread for a variable that only runs from 0 to 4, and the governors' real finding.

### Interpreting μ and σ for a specific population (2.9.B.1)

The mean and standard deviation for the probability distribution of a discrete random variable **should be interpreted in the context of a specific population**. That is its own objective — 2.9.B, Skill 4.D — and it is where students with perfect arithmetic lose marks.

A complete interpretation of **μ** has three parts: the number, its **units**, and the words *on average* or *in the long run*, attached to the **named population**. A complete interpretation of **σ** has the same three with *typically differs from the mean by*. Two sentences, every time:

> *"Over very many [individuals] from [this population], the mean [variable] is [μ] [units]."*
> *"Individual [variables] typically differ from that mean by about [σ] [units]."*

What it does not say. It does not accept "the average is 3.07" with no population and no units. It does not accept "σ = 1.07 means the data are spread out", which tells a reader nothing. It licenses no prediction about one individual — μ is not what the next one will be, and σ is not a maximum error. And it does not license generalising past the population the distribution came from.

*Illustration:* *"Over very many repetitions, X averages 1.60, and individual values of X typically differ from 1.60 by about 0.92."* Remove either the "over very many" or the units and it stops being an interpretation.

*Education example:* *"Over very many Year 11 pupils in this district, the mean number of mock papers passed is 3.07 papers."* And: *"An individual pupil's number of passes typically differs from 3.07 by about 1.07 papers."* The second sentence is the one that lets the district plan for the pupils who pass one or two — who are a real fraction of the cohort, and are invisible in the mean.

### The binomial random variable, and the four things that must hold (2.10.A.1)

A **binomial random variable X** is a discrete random variable that counts the **number of successes** in repeated **independent** trials, **n**, that have **only two possible outcomes** (success or failure), with the probability of success **p** and of failure **1 − p**.

Unpacked into the four things a setting must have, which is the form your justification takes:

| # | Condition | What to check in the setting |
|---|---|---|
| 1 | **Two outcomes** per trial | each trial can be labelled success or failure, with nothing in between |
| 2 | **A fixed number of trials, n** | n is decided before you start, not determined by the results |
| 3 | **Independent** trials | one trial's outcome does not change the probability for any other |
| 4 | **The same p** on every trial | the probability of success does not drift between trials |

And X must be the **count of successes**, not something else measured on the same trials.

2.10.A is Skill 4.B, **justify**. A list of four condition names earns little; the mark is for saying, in the setting's own words, what makes each one true or false. If one fails, name **which**, and why.

What it does not say. It does not say "success" means good — a missed appointment is a success if X counts missed appointments, and you choose and state the label. It does not say the trials happen in sequence: twelve patients booked into one session are twelve trials. It does not say p must be small or n large. And it does not give a numerical rule for draws without replacement in Unit 2. Drawing without replacement always changes the probability a little; what decides the verdict is how much. When the group drawn from is small compared with the number drawn — four tickets from a bag of eight, twelve records from a list of 100 — the change is visible, and the verdict is **not binomial**, naming constant p and independence. When the group is very large compared with the number drawn — eight calls from a membership of several thousand — the change is negligible, and the binomial model may be used provided the justification states independence **as an assumption**. The numerical form of that judgement, the 10% condition (3.2.B.1.ii), arrives with sampling distributions in Session 13.

*Illustration:* four independent trials, each a success with probability 0.25, X = the number of successes. Two outcomes, n = 4 fixed, independent, p = 0.25 throughout: **binomial**. Change one thing — let the four be draws without replacement from a bag of eight tickets of which two win — and condition 4 fails, because after the first draw p is 1 ÷ 7 or 2 ÷ 7 and never 0.25 again.

*Education example:* the university module. The panel selects **one script in six at random and independently** from a batch of **twelve**; let **Y = the number of the twelve selected**. Two outcomes per script; n = 12 fixed; independent, because the draw for one script does not depend on any other; p = 1 ÷ 6 for every script. **Binomial.** Two variables in the same strand that are **not**: the district's **X**, the number of four mock papers passed, fails independence *and* constant p — a pupil who passes paper 1 is likelier to pass paper 2, and the papers differ in difficulty; and the **summer-school lottery**, 30 places drawn without replacement from 50 applicants, fails constant p, because the pool shrinks with every name. One binomial, two not, and each failing condition nameable.

### The binomial probability function (2.10.E.1)

The probability that a binomial random variable X has **exactly x successes** in n independent trials, when the probability of success is p, is the **binomial probability function**.

:::formula
P(X = x) = C(n, x) · pˣ · (1 − p)ⁿ⁻ˣ,   for x = 0, 1, 2, …, n

C(n, x) — the number of ways to choose which x of the n trials are the successes
pˣ — the probability that those x trials are all successes
(1 − p)ⁿ⁻ˣ — the probability that the other n − x trials are all failures
:::

It is printed on the reference sheet. Its three factors are Session 10's rules in sequence: the two powers are the product form for independent events, and C(n, x) counts the equally probable arrangements that give the same count. On a TI-84, C(n, x) is `nCr`.

What it does not say. It does not give P(X ≤ x) or P(X ≥ x) — those need a sum of terms or a complement. It does not apply unless the four conditions hold, which is why the justification comes first in an answer. And the exponents are not interchangeable: pˣ goes with the successes and (1 − p)ⁿ⁻ˣ with the failures, and swapping them is the commonest slip when p is above 0.5.

*Illustration:* n = 4, p = 0.25. P(X = 1) = C(4, 1) × 0.25¹ × 0.75³ = 4 × 0.25 × 0.421875 = **0.422**. The whole distribution is 0.316, 0.422, 0.211, 0.047, 0.004 — totalling 1.000, as every distribution must.

*Education example:* for the module's batch of twelve, Y is binomial with n = 12 and p = 1 ÷ 6, so P(Y = 2) = C(12, 2) × (1 ÷ 6)² × (5 ÷ 6)¹⁰ = 66 × 0.0278 × 0.1615 = **0.296**. The panel's real question was *how often does a batch contain no selected script at all?* — P(Y = 0) = (5 ÷ 6)¹² = **0.112**, about one batch in nine, which the panel had assumed could not happen.

### The mean and standard deviation of a binomial distribution (2.10.B.1)

If a random variable is binomial, its mean is **np** and its standard deviation is **√(np(1 − p))**.

:::formula
μ = np        σ = √(np(1 − p))        V(X) = np(1 − p)

n — the number of trials   ·   p — the probability of success on each trial
:::

Both are on the reference sheet, and both are shortcuts: they give exactly what 2.9.A.2 and 2.9.A.3 give if you build the whole distribution and sum. The mean is intuitive — twelve trials at probability 0.1 average 1.2 successes — and the standard deviation is not, which is what Part 4's tool is for.

What it does not say. It does not apply to any other distribution: np is a binomial result, and using it on the café's order sizes in Part 3 would be meaningless, because there is no n and no p. It does not say μ is attainable — np = 1.2 patients. It does not say σ grows only with n: for a fixed n, σ is largest at p = 0.5 and shrinks as p approaches 0 or 1. And neither formula is available if the setting is not binomial.

*Illustration:* n = 4, p = 0.25 gives μ = **1.00** and σ = √(4 × 0.25 × 0.75) = √0.75 = **0.87**. Check the long way from 0.316, 0.422, 0.211, 0.047, 0.004: Σ x P(x) = 1.00 and Σ (x − 1)² P(x) = 0.75. Shortcut and definition agree, as they must.

*Education example:* for the module's batch of twelve, μ = 12 × (1 ÷ 6) = **2.00 scripts** and σ = √(12 × (1 ÷ 6) × (5 ÷ 6)) = √1.667 = **1.29 scripts**. The panel's staffing plan assumed "two per batch"; σ says batches routinely hold none or four, and the plan has to cope with that rather than with the average.

### Interpreting a binomial mean, standard deviation and probability (2.10.C.1)

The mean, standard deviation and probabilities for a binomial distribution **should be interpreted in context** — the same objective as 2.9.B, now with the three quantities a binomial produces, and the same rule: number, units, population, long run.

> **μ:** *"Over very many [sets of n trials], the mean number of [successes] is [np]."*
> **σ:** *"The number of [successes] in a set of n typically differs from [np] by about [σ]."*
> **A probability:** *"In about [100 × P]% of [sets of n trials], exactly / at least [x] [successes] occur."*

The third is the one students mangle, because a binomial probability is a statement about **repetitions of the whole set of n trials** — not about one trial and not about one individual.

What it does not say. It does not say "1.2 patients will miss": no session loses 1.2 patients, and the fix is the phrase *on average, over many sessions*. It does not say the mean is what to plan for: planning uses the spread. And a probability of 0.230 does not mean "230 of every 1,000 patients"; it means 230 of every 1,000 **sessions of twelve**.

*Illustration:* n = 4, p = 0.25, μ = 1.00, σ = 0.87, P(X = 1) = 0.422. *"Over very many sets of four trials the mean number of successes is 1.00, individual sets typically differ from that by about 0.87 successes, and about 42.2% of sets contain exactly one success."*

*Education example:* the module. *"Over very many batches of twelve scripts, the mean number selected is 2.00 scripts."* *"The number selected typically differs from 2.00 by about 1.29 scripts."* *"About 11.2% of batches contain no selected script at all."* The third sentence changed the panel's procedure — and it is about batches, not about scripts.

### Estimating a binomial probability from simulated data (2.10.D.1)

A probability distribution can be constructed using the rules of probability **or estimated with a simulation** — the same statement as 2.8.A.3, restated for the binomial because it is its own objective, 2.10.D, Skill 3.C.

The method is Session 8's, unchanged. Model one trial with a chance device that has the right probability; define one **observation** as n of those trials and record the count of successes; repeat for many observations; and estimate:

:::formula
estimated probability = (number of observations in which the event occurred) ÷ (number of observations)
:::

What it does not say. It does not say the estimate equals the probability. It does not say twenty observations are enough: twenty place the centre and the spread well enough to recognise and estimate a tail probability badly, which Part 4 shows you deliberately. It does not replace an exact calculation where one exists — where both exist, the comparison is the point. And the error shrinks with more observations by the law of large numbers (2.3.A.7), which promises nothing about any one run.

*Illustration:* n = 4, p = 0.25, 200 simulated observations, 63 of them with no successes. The estimate of P(X = 0) is 63 ÷ 200 = **0.315**, against the exact 0.316. Another 200 would give something else nearby.

*Education example:* the panel simulated 200 batches of twelve scripts: 20 batches with none selected, 59 with one, 66 with two, 31 with three, 12 with four, 11 with five, 1 with six. The estimate of P(Y ≥ 4) is (12 + 11 + 1) ÷ 200 = **0.120** against the exact **0.125**, and the simulated mean per batch is 393 ÷ 200 = **1.97** scripts against np = 2.00. Close, and not equal — which is what an estimate is.

### Eight self-checks before Part 3

:::yourturn
Answer all eight on paper. If one goes wrong, reread that subsection's "what it does not say" paragraph before you start Part 3.

1. What makes something a random variable, and what is the difference between X and x?
2. Someone hands you a distribution whose probabilities total 0.94. What do you say?
3. For the made-up X, give P(X ≤ 1), P(X < 1) and P(X > 1).
4. Compute μ for the made-up X, then name two things μ is not.
5. Compute σ for the made-up X and interpret it in one sentence.
6. A bag holds eight tickets, two of them winners. Four are drawn without replacement and X counts the winners. Binomial? Justify.
7. For n = 4 and p = 0.25, give P(X = 1), μ and σ, and say where each formula came from.
8. You simulate 200 sets of four trials and 63 have no successes. What have you got, and what have you not got?
:::

:::reveal Reveal — the eight self-checks
1. A variable whose values are **numerical outcomes of a random phenomenon** (2.8.A.1). **X** is the variable, **x** a particular value it can take, so "X = x" is an event with a probability.
2. That it is **not a probability distribution**: the probabilities over all possible values must total 1, so either a value is missing or one of the probabilities is wrong (2.8.A.2).
3. **0.500, 0.100 and 0.500.** "At most 1" includes x = 1; "less than 1" does not, and equals P(X = 0); "more than 1" is 1 − P(X ≤ 1) (2.8.A.5).
4. μ = 0(0.1) + 1(0.4) + 2(0.3) + 3(0.2) = **1.60**. It is **not** the average of the values 0 to 3, which is 1.5, and it is **not** a value X can take. It is the long-run average (2.9.A.2).
5. V(X) = 0.256 + 0.144 + 0.048 + 0.392 = 0.84, so σ = **0.92**: over the long run, values of X typically differ from 1.60 by about 0.92 (2.9.A.3, 2.9.B.1).
6. **No.** Two outcomes and n = 4 fixed, but the draws are **not independent** and **p changes**: after one winner is removed the next probability is 1 ÷ 7, not 2 ÷ 8 (2.10.A.1).
7. P(X = 1) = C(4,1)(0.25)(0.75)³ = **0.422** from the binomial probability function (2.10.E.1); μ = np = **1.00** and σ = √(np(1 − p)) = **0.87** (2.10.B.1). All three are printed on the exam's formula sheet.
8. An **estimate** of P(X = 0), namely 0.315 (2.10.D.1). **Not** the probability: another 200 sets give another estimate, and the exact value here is 0.316.
:::

---

## Part 3 — The café's order size: a distribution built from 400 orders

The café from Sessions 2 to 10. Its till records the number of **drinks** in each order; the owner has pulled the **400 orders** from last week's morning period, because the question in front of her is whether to buy a second machine.

| Drinks in the order, x | 1 | 2 | 3 | 4 | 5 | Total |
|---|---|---|---|---|---|---|
| Orders | 168 | 132 | 60 | 28 | 12 | **400** |

:::checks
counts 168 + 132 + 60 + 28 + 12 = 400
:::

### The 400 orders, and the probability distribution they give

:::yourturn
One of the 400 orders is chosen at random. Work on paper, three decimal places for probabilities.

1. Define the random variable in a sentence, using a capital letter, and list its possible values.
2. Construct its probability distribution as a table, and write the check underneath.
3. Which of the two sources did that distribution come from — the rules of probability, or a simulation?
4. Give P(X = 2) and P(X ≥ 4), and say in words what each one is about.
:::

:::reveal Reveal — the distribution, and the check that it is one
1. Let **X = the number of drinks in the chosen order**. A numerical outcome of a random phenomenon (2.8.A.1), with possible values 1, 2, 3, 4 and 5.
2. Each count ÷ 400:

| x | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| P(X = x) | 0.420 | 0.330 | 0.150 | 0.070 | 0.030 |

The check: 0.420 + 0.330 + 0.150 + 0.070 + 0.030 = **1**, and every probability lies between 0 and 1 (2.8.A.2). Write that line every time; it is what catches a missing value.
3. The **rules of probability**, applied to a known set of 400 orders. No simulation is involved, so the distribution is exact for these orders (2.8.A.3).
4. P(X = 2) = **0.330** — of the morning's orders, 33.0% were for exactly two drinks. P(X ≥ 4) = 0.070 + 0.030 = **0.100** — one order in ten was for four or five drinks. Two decimal places is not enough here; the convention since Session 8 is three.
:::

### The graph of the distribution, and the cumulative version

:::yourturn
1. Draw the graph of the distribution. Decide before you start what goes on each axis and whether the bars touch.
2. Describe its shape in Unit 1's language.
3. Write the cumulative probability distribution — all five entries.
4. The owner asks what share of orders are "two drinks or fewer" and what share are "more than two". Give both, and say which cumulative entry you used.
5. And what share are "fewer than two"?
:::

:::reveal Reveal — the graph, the shape and the four cumulative readings
1. **x on the horizontal axis, P(X = x) on the vertical, one separate bar per value.** The bars do not touch, because the values are discrete, and the vertical axis is a probability, not a frequency — this is a graph of a distribution, not a histogram of data (2.8.A.4). Your bars should be at heights 0.420, 0.330, 0.150, 0.070, 0.030.

![The café's order size distribution as a graph, with the mean marked on the axis and the interval one standard deviation either side shaded](figures/s11-cafe-orders.svg)

*The 400 orders as a probability distribution. The triangle on the axis is μ = 1.96 drinks, which you compute next; the shaded band runs one standard deviation either side of it.*

2. **Unimodal and right-skewed**, with the peak at one drink and a thin tail out to five. Most orders are small.
3. **0.420, 0.750, 0.900, 0.970, 1.000** — each one the running total, finishing at 1 (2.8.A.5).
4. "Two or fewer" is P(X ≤ 2) = **0.750**, read straight off the second cumulative entry. "More than two" is its complement, 1 − 0.750 = **0.250**. If you answered 0.900 for the second, you gave P(X ≤ 3): *more than two* excludes two and three alike — it is everything above two.
5. P(X < 2) = P(X = 1) = **0.420**. That is a whole bar — 0.330 of the distribution — smaller than P(X ≤ 2), and the gap between "fewer than" and "at most" is where most marks on 2.8.A.5 are lost.
:::

### The owner's "the average order is three drinks"

The owner's note to her supplier reads:

> *"Orders run from one to five drinks, so the average order is three drinks. At 400 orders a morning that is 1,200 drinks, and one machine cannot do it."*

:::yourturn
1. Before computing anything: what has she averaged?
2. Compute the expected value properly, showing all five products.
3. Check your answer a second way, from the raw counts and without using probabilities at all.
4. How many drinks does her 400-order morning actually need?
5. Is 1.96 a possible order size? Does that matter?
6. Under what circumstances would her method have given the right answer?
:::

:::reveal Reveal — 1.96 drinks, and why 3.00 was never going to be right
1. She has averaged the **possible values** 1 to 5, which treats all five order sizes as **equally probable**. They are not: 0.420 of orders are for a single drink and 0.030 are for five. The expected value weights each value by its probability (2.9.A.2).
2. μ = 1(0.420) + 2(0.330) + 3(0.150) + 4(0.070) + 5(0.030) = 0.420 + 0.660 + 0.450 + 0.280 + 0.150 = **1.96 drinks**.
3. Total drinks in the 400 orders = 168(1) + 132(2) + 60(3) + 28(4) + 12(5) = **784**, and 784 ÷ 400 = **1.96**. The expected value is the ordinary mean of the 400 orders — the probabilities were just the counts, rescaled.
4. 400 × 1.96 = **784 drinks**, not 1,200. Her figure was 53% too high, and the second machine may not be needed.
5. **No order is 1.96 drinks, and it does not matter.** A long-run average of a whole-number variable is almost never a whole number; μ is a parameter of the distribution (2.9.A.1), not a prediction about one order.
6. Only if all five order sizes were equally probable, each 0.200 — then Σ x P(x) = 3.00. Equal weights are the special case, not the rule.

**The sentence to write down:** *The expected value is Σ xᵢ · P(xᵢ) — every value counted in proportion to its probability. The unweighted average of the possible values is a different number, and it is right only when the probabilities happen to be equal.*
:::

### The spread of the order size, and what one order typically does

:::yourturn
1. Build the four columns: value, distance from μ, that distance squared, and the square multiplied by the probability. Keep μ = 1.96 exact throughout.
2. Total the last column. What is that number called, and what are its units?
3. Now give σ, with its units.
4. Explain why the x = 4 and x = 5 rows contributed so much, when so few orders are that size.
5. Interpret μ and σ in one sentence each, for this café.
6. Which of the two numbers speaks to her question about a second machine?
:::

:::reveal Reveal — the variance, the standard deviation and the two sentences
1. (1 − 1.96)²(0.420) = 0.9216 × 0.420 = 0.387; (2 − 1.96)²(0.330) = 0.0016 × 0.330 = 0.001; (3 − 1.96)²(0.150) = 1.0816 × 0.150 = 0.162; (4 − 1.96)²(0.070) = 4.1616 × 0.070 = 0.291; (5 − 1.96)²(0.030) = 9.2416 × 0.030 = 0.277.
2. The total is **V(X) = 1.12 drinks squared** — the **variance** (2.9.A.3). Units squared, which is why it is reported rather than interpreted.
3. σ = √1.1184 = **1.06 drinks**, in the variable's own units.
4. Because the distance is **squared**. A five-drink order is 3.04 away from the mean, and 3.04² = 9.24 — large enough to survive being multiplied by a probability of only 0.030. Squaring is what makes the far tail matter, and it is why σ is so much larger here than the typical order-to-order difference looks.
5. *"Over very many morning orders at this café, the mean order is 1.96 drinks."* *"An individual order typically differs from 1.96 by about 1.06 drinks."* (2.9.B.1 — number, units, population, long run. "The orders are spread out" would be true of every café in the world.)
6. **Both, and σ more than μ.** The average load is 784 drinks a morning; the variation between orders, and so between mornings, is what makes a queue. A plan built on the mean alone has nothing to say about the busy half-hour.
:::

### What the café may now write about an order

:::yourturn
1. Write one short paragraph for the supplier, using today's rules and the numbers you have computed.
2. Name three things that paragraph may **not** claim.
3. Is X binomial? Answer before you start Part 4.
:::

:::reveal Reveal — the paragraph, its limits, and why X is not binomial
1. Something like: *"Of 400 morning orders, the number of drinks per order has the distribution 0.420, 0.330, 0.150, 0.070, 0.030 for one to five drinks. The expected value is 1.96 drinks per order, so 400 orders need about 784 drinks, not 1,200. Individual orders typically differ from 1.96 by about 1.06 drinks, and 0.750 of orders are for two drinks or fewer."*
2. That the next order will be 1.96 drinks, or 2. That the figures hold for the afternoon, or for another café — Session 6's scope of inference. And that the distribution will survive a change to the menu or the prices.
3. **No.** There are no trials and no p, and X is not a count of successes in repeated trials — it is a count of drinks within a single order. np would be meaningless here, and the fact that you can compute μ and σ for X without it is the point of 2.9: those two formulas work for **any** discrete random variable, binomial or not.
:::

---

## Part 4 — Predict and Confirm with n = 16 and p = 0.5

This is the course description's own Sample Instructional Activity for topic 2.10. Its instruction is to **predict** what values the distribution will take and how often, **before** running the simulation, and then to run it and compare — and its own example is *a binomial setting with p = 0.5 and n = 16, over 20 trials*. That is what the tool opens on.

The rule of the activity is the rule of every prediction: **it does not count unless you wrote it down first.** Type both numbers into the tool and press *Lock my prediction* before you run anything.

:::sim binomial-explorer | Binomial Explorer | 1180
Set n and p, predict, then run trials. Two sets of bars sit side by side: the exact probabilities from the binomial probability function (2.10.E.1), and the relative frequencies your trials produced (2.10.D.1); the key under the chart says which colour is which. The exact probability of your chosen event stays hidden until you tick the box, so your prediction has to be committed first.
:::

### The prediction, written down before anything is run

:::yourturn
With the tool open at n = 16, p = 0.5 and the event X ≥ 10, and **before running a single trial**:

1. What values can X take, and which do you think is the most likely?
2. In how many of 20 trials do you expect X ≥ 10? Give a number and a reason.
3. Type both into the tool and press **Lock my prediction**. Then describe the shape you expect, in words.
4. Predict μ and σ from the formulas, before you look at the readout.
:::

:::reveal Reveal — what a good prediction looks like
1. **0 to 16**, seventeen values. The most likely is **8**: successes and failures are equally probable, so the count should centre on half of 16.
2. Any reasoned number. A good argument: 8 is the centre, so X ≥ 10 takes rather less than half the distribution — perhaps **5 or 6 of 20**. (The exact answer, which the tool is hiding, is 0.227, so 4 or 5 of 20 on average. If you predicted 10 of 20 you were treating "10 or more out of 16" as if it were "more than half", which is a different event.)
3. **Symmetric, unimodal, centred at 8**, with almost everything between 4 and 12 — because 4 and 12 are two standard deviations either side.
4. μ = np = 16 × 0.5 = **8.00**; σ = √(16 × 0.5 × 0.5) = √4 = **2.00** (2.10.B.1).
:::

### Twenty trials, and how the prediction fared

:::yourturn
1. Press **Run 20 trials**. Write down the three numbers in the readout: trials, times the event happened, and the estimate.
2. Was your most likely value right? Compare the tallest pale bar with the tallest solid bar.
3. Now tick **Show the exact probability** and compare your estimate with it.
4. What did 20 trials get right, and what did it get wrong?
:::

:::reveal Reveal — twenty trials, and what they are worth
1. Whatever your run gave. The recorded run below gave 20 trials, 2 with X ≥ 10, and an estimate of **0.100**.
2. The simulated mode is often **not** 8 after 20 trials — 7 and 9 are both common, and in the recorded run the commonest value was 9. The exact distribution's mode is 8, and 20 observations are not enough to show it reliably.
3. The exact value is **P(X ≥ 10) = 0.227**. An estimate of 0.100 or 0.350 from 20 trials is entirely ordinary, and in relative terms it is a long way out (2.10.D.1).
4. **Right: the centre and the spread.** The recorded run's mean was 7.85 against μ = 8.00, and its spread 1.95 against σ = 2.00. **Wrong: the tail.** Estimating P(X ≥ 10) to anything like three decimal places needs hundreds of trials, not twenty. That is not a flaw in simulation; it is its precision.

![The exact binomial distribution for n = 16 and p = 0.5 against one recorded run of twenty trials](figures/s11-binomial-predict.svg)

*The recorded run, for comparison if the tool is unavailable: 4, 5, 5, 5, 7, 7, 7, 8, 8, 8, 8, 9, 9, 9, 9, 9, 9, 9, 10, 12 — mean 7.85 against μ = 8.00, spread 1.95 against σ = 2.00, and 2 of 20 at X ≥ 10 against the exact 0.227.*
:::

### A thousand trials, and the estimate that gets better

:::yourturn
1. Press **Run 1,000 trials** twice, watching the estimate for X ≥ 10 as you go. Where does it settle?
2. Compare the pale bars with the solid bars now, value by value.
3. If the exact answer is available from a formula, why would anyone simulate at all?
4. How many trials would you want before quoting an estimate to three decimal places?
:::

:::reveal Reveal — the law of large numbers, doing its one job
1. It settles near **0.227**, typically within about 0.02 after 2,000 trials — where after 20 trials it could have been anywhere from 0.05 to 0.40. That is Session 8's **law of large numbers** (2.3.A.7): the relative frequency approaches the probability as the number of trials grows. It promises nothing about any single run.
2. They almost coincide. With 20 trials several values had no pale bar at all; with 2,000 every value has one, in close to the right proportion.
3. Because the exact answer often is **not** available — Session 8's overbooked clinic had no formula for the event in question. Where both routes exist, the simulation's job is to confirm that the model behaves as claimed, and that is what you have just done.
4. **Thousands.** Twenty trials give estimates that move in steps of 0.05; quoting 0.100 to three decimal places from them implies a precision that is not there.
:::

### Moving n and p: what each slider does to the picture

:::yourturn
1. Hold n at 16 and drag p slowly from 0.05 to 0.95. Say what μ does and what σ does.
2. Why is σ small at both ends and largest in the middle?
3. Now hold p at 0.2 and drag n from 4 to 30. What changes about the shape?
4. Set n = 12 and p = 0.1. Write down μ and σ — you will need them in Part 5.
5. One sentence: what did the tool show you that the two formulas do not?
:::

:::reveal Reveal — what the sliders teach that the symbols do not
1. **μ = np slides straight across**, from 0.80 at p = 0.05 to 15.20 at p = 0.95. **σ** is largest in the middle — 2.00 at p = 0.5 — and shrinks towards both ends, down to 0.87 at p = 0.05 and the same at p = 0.95.
2. Because at p near 0 or 1, almost every trial goes the same way, so the count hardly varies from one set of 16 to the next. At p = 0.5 the individual trials are least predictable, so the count varies most.
3. At n = 4 the distribution is strongly **right-skewed**; by n = 30 it is nearly **symmetric**. The centre moves right as np grows, and the spread grows too, but more slowly — √(np(1 − p)) grows like the square root of n.
4. μ = 12 × 0.1 = **1.20** and σ = √(12 × 0.1 × 0.9) = √1.08 = **1.04**. That is Part 5's model, and you have now seen its picture: a long right tail, with 0 and 1 the commonest values.
5. Something like: *the same two formulas describe shapes as different as a long right tail and a symmetric mound, and σ depends on p in a way the symbol √(np(1 − p)) does not make visible until you move it.*
:::

---

## Part 5 — St Mary's clinic: twelve booked, and the number who miss

St Mary's outpatient clinic from Sessions 6 to 10. Its **1,000 appointment records** gave, in Session 9, P(missed without notice) = 100 ÷ 1,000 = **0.100**. The manager is planning a **new clinic session with twelve patients booked** from the general outpatient list, and asks the question Session 8 could only simulate: *how many will miss, and how sure can we be?*

### Justifying the binomial model for the twelve booked patients

:::yourturn
1. Define the random variable, with its population.
2. Go through the four conditions one at a time and say what in **this setting** satisfies each. Do not write the word "binomial" until you have been through all four.
3. Which of the four would you challenge hardest if you were marking it?
4. Where does p = 0.100 come from, and is it a parameter or a statistic?
5. Write the model in one line.
:::

:::reveal Reveal — the justification, which is where the marks are
1. Let **X = the number of the 12 booked patients who miss their appointment without notice**, for one session at this clinic.
2. **Two outcomes**: each booked patient either misses without notice or does not. **Fixed n**: 12 patients are booked before the session starts, and that number does not depend on what happens. **Independent**: the twelve are booked separately from the general outpatient list, so one patient's attendance does not change another's probability. **Constant p**: each is a general outpatient appointment and the clinic's records give the same probability, 0.100, for each. And X counts the **missed** appointments, so "misses" is the **success** — say that explicitly; it is part of the justification, not a quirk (2.10.A.1).
3. **Independence.** It holds only because the twelve are unrelated patients booked separately. Two patients from one household, or a shuttle bus that could fail, would break it immediately.
4. From the clinic's 1,000 records: 100 missed, so 0.100. It is being **used as a parameter** of the model, and it was estimated from data — a modelling assumption worth stating out loud (2.9.A.1).
5. **X is binomial with n = 12 and p = 0.100.**

**The sentence to write down:** *Name the variable, check all four conditions in the setting's own words, say which outcome you are calling a success, and only then write "X is binomial with n = … and p = …". The justification is the mark.*
:::

### Exactly one, none, and at least two: the binomial probability function at work

:::yourturn
Three decimal places. Set each one up with its formula before you compute.

1. How often does a session of twelve lose **exactly one** patient?
2. How often does it lose **nobody**?
3. How often does it lose **at least two**? Think about which route is shorter before you start.
4. Give P(X = 2) as well, with its C term.
5. Write a sentence saying what 0.230 means. Be careful what it is 230 out of 1,000 **of**.
:::

:::reveal Reveal — the four probabilities, and the sentence that goes with the last
1. P(X = 1) = C(12, 1) × 0.100¹ × 0.900¹¹ = 12 × 0.100 × 0.313811 = **0.377** (2.10.E.1).
2. P(X = 0) = C(12, 0) × 0.100⁰ × 0.900¹² = 1 × 1 × 0.282430 = **0.282**. There is exactly one way for none of the twelve to be a success, so C(12, 0) = 1, and the whole term is 0.900¹².
3. The **complement** is far shorter: P(X ≥ 2) = 1 − P(X = 0) − P(X = 1) = 1 − 0.282 − 0.377 = **0.341**. Summing P(X = 2) through P(X = 12) gives the same answer with eleven terms instead of two (2.4.A.4).
4. C(12, 2) = 66, so P(X = 2) = 66 × 0.0100 × 0.900¹⁰ = 66 × 0.0100 × 0.348678 = **0.230**.
5. *"In about 23.0% of **sessions of twelve booked patients**, exactly two miss."* Not 23% of patients, and not 23% of appointments — a binomial probability is a statement about repetitions of the whole set of twelve trials (2.10.C.1).

![The binomial distribution for twelve booked patients with p = 0.100, with the mean and one standard deviation either side marked](figures/s11-stmarys-binomial.svg)

*X = the number of twelve booked patients who miss. The distribution in full: 0.282, 0.377, 0.230, 0.085, 0.021, 0.004, 0.000, with every value from 7 to 12 below 0.0005.*
:::

### The mean and standard deviation of the number who miss

:::yourturn
1. Give μ, σ and V(X) for this model, from the formulas, with units.
2. Check μ a second way, against the definition Σ x P(x), using the distribution in the figure above.
3. Interpret μ and σ in one sentence each, for this clinic.
4. Why is σ almost as large as μ here, and what should the manager take from that?
:::

:::reveal Reveal — 1.20 and 1.04 patients, and what they are for
1. μ = np = 12 × 0.100 = **1.20 patients**; σ = √(12 × 0.100 × 0.900) = √1.08 = **1.04 patients**; V(X) = **1.08 patients squared** (2.10.B.1).
2. 0(0.282) + 1(0.377) + 2(0.230) + 3(0.085) + 4(0.021) + 5(0.004) + … = 0.377 + 0.460 + 0.255 + 0.084 + 0.020 + … = **1.20**. The shortcut np and the definition Σ x P(x) agree, as 2.9.A.2 guarantees they must.
3. *"Over very many sessions of twelve booked patients at this clinic, the mean number who miss without notice is 1.20 patients."* *"The number who miss in a session typically differs from 1.20 by about 1.04 patients."*
4. Because **p is small**: the count is nearly always 0, 1 or 2, so the variation is large relative to the average. For the manager: sessions lose nobody 28.2% of the time and two or more 34.1% of the time, so "about one a session" describes something that actually happens in only 37.7% of sessions.
:::

### The manager's "1.2 patients a session, so book one extra"

The manager writes:

> *"The model says 1.2 patients miss, so we will book one extra patient into every session and the slots will be full."*

:::yourturn
1. Two separate things are wrong with that sentence. Name the first.
2. Name the second.
3. Put a number on the risk she has not computed.
4. Write the two sentences she should have written.
:::

:::reveal Reveal — the two faults, and the number that settles it
1. **1.2 patients never miss.** μ is a long-run average over many sessions, not a prediction for one. The number who miss in a given session is a whole number: 0, 1, 2 or more (2.10.C.1).
2. **Booking for the mean ignores the spread.** With σ = 1.04, the number missing is 0 in 28.2% of sessions — and in each of those the extra patient has no slot. Planning uses the distribution, not the mean.
3. With a thirteenth patient booked, the session is overfull whenever nobody misses: P(X = 0) = **0.282**, so more than a quarter of sessions. That is the number the decision needs, and she did not compute it. (She may still book the extra one — 28% overfull against 72% full may be the right trade. The objection is to deciding from μ alone.)
4. *"Over many sessions, on average 1.20 of the twelve booked patients miss."* *"In 28.2% of sessions nobody misses at all, so booking a thirteenth patient would leave that session overfull about 28% of the time."*
:::

:::note amber The interpretation that loses the mark, every year
**"1.2 patients will miss"** and **"the probability that a patient misses is 0.230"** are the two sentences to strike out. The first turns a long-run average into a prediction about one session; the second turns a probability about a **session of twelve** into a probability about one patient. Both follow correct calculations, and both score zero on a Skill 4.D interpretation mark. The fix is mechanical: say **over very many sessions of twelve** before any binomial number, and the sentence cannot go wrong.
:::

### Two settings at the same clinic that are not binomial

:::yourturn
The clinic proposes three more counts. For each, say whether it is binomial, and if not, **name the condition that fails and say what breaks it**.

1. The auditor pulls **twelve records at random, without replacement**, from one day's list of 100 records, of which 10 are missed appointments. Y counts the missed ones.
2. How far wrong would a binomial model be in setting 1 — and does that change your answer?
3. The clinic books **one household of four** into a session. Z counts how many of the four miss.
4. W = the total number of minutes the twelve booked patients spend waiting.
5. In one line: what must an exam answer contain when a setting is **not** binomial?
:::

:::reveal Reveal — three counts, three verdicts
1. **Not binomial.** Two outcomes and n = 12 fixed, but the draws are **without replacement**, so **p does not stay constant and the draws are not independent**: the first record is missed with probability 10 ÷ 100 = 0.100, and the second with 9 ÷ 99 = 0.091 or 10 ÷ 99 = 0.101 depending on the first (Session 10's without-replacement draws, 2.6.A.2).
2. Not far wrong at all: P(exactly 2) is 0.230 under the binomial model against **0.245** for the correct without-replacement calculation. **It does not change the answer.** The framework gives no "close enough" rule in Unit 2 — the condition you would be appealing to is the **10% condition**, which is real essential knowledge (3.2.B.1.ii) and arrives in Session 13 for sampling distributions. Today, say the condition fails and say why.
3. **Not binomial.** Two outcomes, n = 4 fixed, and p may be the same for each, but the four are **not independent**: a household travels together, so if one misses the others very probably miss too.
4. **Not binomial**, and not for a condition reason: W is **not a count of successes**. It is a numerical outcome, so it is a random variable with a mean and a standard deviation, but the binomial counts successes in trials and W counts minutes.
5. **Name the condition that fails and say what in the setting breaks it.** "It is not binomial" with no reason earns nothing — 2.10.A is Skill 4.B, *justify a claim*.
:::

### What St Mary's may now write about a session

:::yourturn
1. Write a short note for the board, using today's rules and your numbers.
2. Name three things the note may not claim.
3. Session 8 simulated an overbooked clinic and estimated a probability. What can today do that Session 8 could not — and when is Session 8's method still the only one?
:::

:::reveal Reveal — the note, and what it may not say
1. Something like: *"For a session of twelve booked general outpatients, the number who miss without notice can be modelled as binomial with n = 12 and p = 0.100: each patient either misses or attends, the twelve are booked separately so their outcomes are independent, and the clinic's 1,000 records give the same probability 0.100 for each. On that model the mean number who miss is 1.20 patients and the standard deviation is 1.04 patients. About 28.2% of sessions lose nobody, 37.7% lose exactly one, and 34.1% lose two or more."*
2. That 1.2 patients will miss on a given day. That the same figures apply to a household of four or to an audit drawn without replacement. And that p would stay at 0.100 if the clinic changed its reminder policy — Session 7's experiment moved exactly that rate.
3. Today can compute the probability **exactly**, as long as the four conditions hold. Session 8's simulation remains the method when they do not — and 2.10.D keeps it available as a check even when they do.
:::

---

## Part 6 — On your own: the library's eight members and their e-books

Unaided, and with the answers closed until you have finished all seven. The library service from Sessions 3 to 10: its random sample of 250 members found **100 who borrow e-books** in either form — 25 e-books only plus 75 who borrow both formats — so the service uses **p = 0.400**. It now telephones **eight members chosen at random from its several-thousand-strong membership**, and treats the eight as independent because the membership is very large relative to eight. Let **X = the number of the eight who borrow e-books.**

Three decimal places for probabilities; two decimal places with units for means and standard deviations.

:::yourturn
1. Justify, condition by condition, why X can be modelled as binomial, and state the assumption the service is making that is not strictly guaranteed.
2. Give P(X = 3), showing the three factors of the formula separately.
3. Give the probability that at least one of the eight borrows e-books, by the shortest route, and name the rule that route uses.
4. Give μ and σ, and interpret each in one sentence about this library service.
5. The manager writes: *"p is 0.400 and we called eight members, so between three and four of them borrow e-books."* Say what is wrong and write a correct version.
6. The service also wants the number of the **first eight names on one branch's alphabetical list** who borrow e-books. Is that binomial? Say which condition is at risk and why.
7. The team simulates 200 calls of eight members and finds 23 of the 200 had at most one e-book borrower. Give their estimate of P(X ≤ 1), compare it with the exact value, and say which you would quote in a report.
:::

:::reveal Reveal — the seven answers, and what to watch for
1. **Two outcomes**: each member called either borrows e-books or does not. **Fixed n**: eight are called. **Independent**: the members are chosen at random from several thousand, so one member's answer does not change another's probability — **this is the assumption**, and it is not strictly true, because the eight are drawn without replacement and p shifts very slightly after each call. **Constant p = 0.400** for every call, from the 250-member sample. So X is binomial with n = 8 and p = 0.400, on the stated assumption (2.10.A.1).
2. P(X = 3) = C(8, 3) × 0.400³ × 0.600⁵ = **56** × **0.064** × **0.07776** = **0.279**.
3. P(X ≥ 1) = 1 − P(X = 0) = 1 − 0.600⁸ = 1 − 0.016796 = **0.983**. The rule is the **complement** (2.4.A.4), which turns eight terms into one subtraction.
4. μ = np = 8 × 0.400 = **3.20 members**; σ = √(8 × 0.400 × 0.600) = √1.92 = **1.39 members**. *"Over very many calls of eight randomly chosen members, the mean number who borrow e-books is 3.20 members."* *"The number in a call of eight typically differs from 3.20 by about 1.39 members."*
5. Two faults. **"Between three and four"** treats μ = 3.20 as a prediction about one call, when it is a long-run average over very many calls; one call gives a whole number from 0 to 8. And it **ignores σ = 1.39**, which is large: calls give 2 members (0.209), 3 (0.279), 4 (0.232) and 5 (0.124) often enough that "three or four" happens in only 0.511 of calls. Correct version: *"Over very many calls of eight members, the mean number who borrow e-books is 3.20, and an individual call typically differs from that by about 1.39 members; about half of all calls give three or four."*
6. **Not binomial as it stands.** The first eight names on one branch's alphabetical list are a **cluster from one branch**, not a random sample, so neither independence nor p = 0.400 can be claimed — a branch may have a quite different e-book rate. The condition at risk is **constant p**, and independence with it. The fix is to choose the eight at random, which is what question 1's setting does.
7. Estimate = 23 ÷ 200 = **0.115**. Exact: P(X ≤ 1) = 0.016796 + 0.089580 = **0.106**. The estimate is close to it but not equal, and another 200 calls would give a different estimate. **Quote the exact 0.106**: the conditions hold and the formula is available, so the simulation's number is an estimate of something you already know exactly (2.10.D.1).

![The binomial distribution for eight members with p = 0.400, with the mean and one standard deviation either side marked](figures/s11-library-binomial.svg)

*The whole distribution: 0.017, 0.090, 0.209, 0.279, 0.232, 0.124, 0.041, 0.008, 0.001, totalling 1.000, with μ = 3.20 and σ = 1.39 members.*

**Watch for:** in 1, four condition names with nothing from the setting attached — that is the Skill 4.B mark gone; in 2, 0.400³ × 0.600⁵ = 0.004977 written without C(8, 3), which is the probability of **one particular** arrangement of three borrowers, not of three borrowers; in 3, eight terms added when one subtraction was available, or 1 − P(X = 1); in 4, σ with no units or "the data are spread out"; in 5, only one of the two faults named — both carry marks; in 6, "yes, 0.400 is still the probability", which is exactly the assumption the question asks you to doubt; in 7, the estimate quoted in preference to an exact value that exists.
:::

---

## Part 7 — Explain it back

:::yourturn
Say all of this out loud, from memory, to someone or to the wall. Then check yourself against the reveal.

*"What is a random variable, and how does a probability distribution differ from the two-way tables of Sessions 8 to 10? What is the expected value, and why is it almost never one of the values? What has to be true before I may use the binomial, where does its formula come from, and what do np and √(np(1 − p)) mean for a real population?"*
:::

:::reveal Reveal — the six things a complete answer contains
A **random variable** attaches a number to each outcome of a random phenomenon (2.8.A.1), and the **probability distribution** lists every possible value with its probability, totalling 1 (2.8.A.2) — where a two-way table held categories and counts, this holds numbers and probabilities, which is what makes an average possible at all. The **expected value** is Σ xᵢ · P(xᵢ), a probability-weighted average and the long-run average outcome (2.9.A.2), so it is almost never attainable: the café's is 1.96 drinks and no order is 1.96 drinks. The **standard deviation** is √[Σ (xᵢ − μ)² P(xᵢ)], the typical distance of the values from μ, with V(X) = σ² (2.9.A.3); both must be stated for a named population, with units and the words *over very many* (2.9.B.1). The **binomial** requires four things — two outcomes, a fixed n, independent trials, the same p — justified in the setting's own words, with X the count of successes (2.10.A.1); its formula C(n, x) pˣ (1 − p)ⁿ⁻ˣ is Session 10's product form for independent events multiplied by the number of arrangements (2.10.E.1). And **np** and **√(np(1 − p))** are those same two parameters, shortcut for a binomial (2.10.B.1): at St Mary's, 1.20 patients on average per session of twelve, with session-to-session variation of about 1.04 patients (2.10.C.1).

Three things to check in your own answer. If you said "the expected value is what you expect", ask yourself what the café should expect from one order. If you justified the binomial by naming four conditions without the setting, go back to the clinic's household of four and say which name changes. And if you interpreted a binomial probability as a statement about one individual, start the sentence again with *"over very many sessions of twelve…"*.
:::

---
---

# Homework — Session 11

**40 marks · bring to Session 12, self-marked**

## How to do this homework

1. Do every part **with the answer key closed.** Where you are unsure, answer anyway and put a **?** beside it.
2. Then open the key and **mark your own work honestly.** Write the correct answer beside anything wrong — do not erase what you originally wrote.
3. **Bring the marked sheet.** Your wrong answers and your question marks are what Session 12 opens with.

Everything here was taught in the session; this sheet is practice. Give every **probability to 3 decimal places** and every **mean, standard deviation and variance to 2 decimal places with its units**. **Define the random variable in a sentence** before using a letter for it. When you claim a setting is binomial, **justify all four conditions in that setting's own words**; when you claim it is not, **name the condition that fails and say what breaks it**. Nothing here uses rules for combining or transforming random variables, which are not in this course.

---

## Part A — Notation, the distribution rules and the binomial conditions (8 marks)

One mark each. Answer in a line.

**A1.** Define a random variable, and say what distinguishes X from x. (1)

**A2.** State the two things that make a table of values and probabilities a probability distribution. (1)

**A3.** Write the formula for the expected value of a discrete random variable, and say what the course description says it can be interpreted as. (1)

**A4.** Write the formula for the standard deviation of a discrete random variable, and say how the variance V(X) relates to it. (1)

**A5.** A distribution has P(X ≤ 2) = 0.640 and P(X = 3) = 0.150. Give P(X ≤ 3) and P(X > 3). (1)

**A6.** List the four conditions a setting must meet for a count to be a binomial random variable. (1)

**A7.** Write the binomial probability function and say what each of its three factors contributes. (1)

**A8.** For a binomial with n = 20 and p = 0.300, give μ and σ. (1)

## Part B — Oakfield's clubs: a distribution and its parameters (10 marks)

Oakfield School's council asked a random sample of **200 students** how many of the school's after-school clubs they attended last week. This is a new question put to the Sessions 8 to 10 sample.

| Clubs attended, x | 0 | 1 | 2 | 3 | 4 | Total |
|---|---|---|---|---|---|---|
| Students | 64 | 70 | 40 | 18 | 8 | **200** |

One of the 200 students is chosen at random; let X be the number of clubs that student attended.

**B1.** Construct the probability distribution of X as a table, and show the check that it is one. (2)

**B2.** Give the cumulative probability distribution, and use it to give P(X ≤ 2) and P(X > 2). (2)

**B3.** Give P(X < 2), and say in one sentence why it differs from P(X ≤ 2). (1)

**B4.** Calculate the expected value of X, showing the five products. (2)

**B5.** Calculate V(X) and σ, and interpret σ in one sentence about Oakfield's students. (2)

**B6.** The council writes: *"Students attend between 0 and 4 clubs, so the average is 2."* Say what is wrong, and give the correct figure. (1)

## Part C — The gym's class of twelve: a binomial model end to end (10 marks)

The gym from Sessions 1 and 9 runs a circuits class with **twelve booked places**. Its records show that a booked member attends **80% of the time**, and members book individually. Let X be the number of the twelve booked members who attend a given class.

**C1.** Justify, condition by condition, that X can be modelled as binomial, and state n, p and which outcome you are calling a success. (3)

**C2.** Give the probability that all twelve attend, showing the formula with its numbers. (2)

**C3.** Give the probability that at least eleven attend. (2)

**C4.** Give μ and σ, with units. (1)

**C5.** Interpret μ and σ in one sentence each, for this gym. (2)

## Part D — Sixty simulated classes: estimating a probability from data (6 marks)

Rather than use the formula, the gym's manager simulated **60 classes** on the same model — twelve members, each attending with probability 0.800, independently — and recorded how many attended each time.

| Attended | 6 | 7 | 8 | 9 | 10 | 11 | 12 | Total |
|---|---|---|---|---|---|---|---|---|
| Classes | 1 | 6 | 7 | 16 | 13 | 11 | 6 | **60** |

**D1.** From the simulation, estimate the probability that at least eleven members attend, and compare it with your exact answer to C3. (2)

**D2.** From the simulation, estimate the mean number who attend, and compare it with np. (2)

**D3.** The manager says the simulation proves the probability of all twelve attending is 0.100. Say what is wrong with the word "proves", and what the simulation does give. (2)

## Part E — Binomial or not: six settings and the condition that decides (6 marks)

One mark each. For each setting, say whether the count described is binomial. If it is, give n and p. If it is not, **name the condition that fails and say what breaks it**.

**E1.** A fair coin is tossed 30 times; X is the number of heads. (1)

**E2.** The library's reading group has 40 members, 24 of whom borrow print only. Ten of the 40 are drawn **without replacement**; X is the number of the ten who borrow print only. (1)

**E3.** A school nurse sees 15 pupils one morning, each independently needing a referral with probability 0.08; X is the number referred. (1)

**E4.** A student answers questions until she gets one wrong; X is the number of questions she answered. (1)

**E5.** Twelve patients are booked into a clinic, each missing independently with probability 0.100; X is the total number of minutes they spend waiting. (1)

**E6.** A teacher picks one pupil at random from each of 5 streamed classes, whose pass rates are 0.95, 0.80, 0.70, 0.55 and 0.40; X is the number of the five who passed. (1)

---
---

# Answer key

*For the student to mark their own work, after attempting everything.*

### Part A answers · Notation, the distribution rules and the binomial conditions (8 marks, 1 each)

**A1.** (1) A variable whose values are **numerical outcomes of a random phenomenon** (2.8.A.1). **X** is the random variable itself; **x** is one particular value it can take, so "X = x" is an event.

**A2.** (1) Every possible value appears, each with its probability; and **the probabilities total 1** (2.8.A.2). Each must also lie between 0 and 1.

**A3.** (1) μ = E(X) = Σ xᵢ · P(xᵢ). It can be interpreted as the **long-run average outcome** of the random variable (2.9.A.2).

**A4.** (1) σ = √[ Σ (xᵢ − μ)² · P(xᵢ) ], the typical deviation of the values from the mean over the long run. The **variance is its square**, V(X) = σ² (2.9.A.3).

**A5.** (1) P(X ≤ 3) = 0.640 + 0.150 = **0.790**; P(X > 3) = 1 − 0.790 = **0.210**.

**A6.** (1) Two possible outcomes per trial; a **fixed** number of trials n; the trials are **independent**; the probability of success **p is the same** on every trial — and X counts the successes (2.10.A.1).

**A7.** (1) P(X = x) = C(n, x) pˣ (1 − p)ⁿ⁻ˣ. **C(n, x)** counts the ways of choosing which x trials are the successes; **pˣ** is the probability those x all succeed; **(1 − p)ⁿ⁻ˣ** is the probability the other n − x all fail (2.10.E.1).

**A8.** (1) μ = np = 20 × 0.300 = **6.00**; σ = √(20 × 0.300 × 0.700) = √4.2 = **2.05**.

> A6 and A7 are the two that pay for themselves. Every binomial question in Units 2 and 3 begins with A6, and A7 is printed on the formula sheet — which means the examiner is not testing your memory of it, but whether you knew it applied.

### Part B answers · Oakfield's clubs: a distribution and its parameters (10 marks)

**B1.** (2) Each count ÷ 200 (1):

| x | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| P(X = x) | 0.320 | 0.350 | 0.200 | 0.090 | 0.040 |

The check: 0.320 + 0.350 + 0.200 + 0.090 + 0.040 = **1**, and each probability lies between 0 and 1 (1).

**B2.** (2) Cumulative: **0.320, 0.670, 0.870, 0.960, 1.000** (1). P(X ≤ 2) = **0.870** and P(X > 2) = 1 − 0.870 = **0.130** (1).

**B3.** (1) P(X < 2) = P(X = 0) + P(X = 1) = **0.670**. It is smaller because "fewer than 2" excludes x = 2, whose probability is 0.200, while "at most 2" includes it.

**B4.** (2) 0(0.320) + 1(0.350) + 2(0.200) + 3(0.090) + 4(0.040) (1) = 0 + 0.350 + 0.400 + 0.270 + 0.160 = **1.18 clubs** (1).

**B5.** (2) (0 − 1.18)²(0.320) = 0.446; (1 − 1.18)²(0.350) = 0.011; (2 − 1.18)²(0.200) = 0.134; (3 − 1.18)²(0.090) = 0.298; (4 − 1.18)²(0.040) = 0.318. V(X) = **1.21 clubs squared**, so σ = √1.2076 = **1.10 clubs** (1). *"An individual Oakfield student's number of clubs typically differs from the mean of 1.18 by about 1.10 clubs"* (1).

**B6.** (1) The council has averaged the **possible values** 0 to 4 instead of weighting each value by its probability; that would be right only if all five were equally likely, and they are not — 0.320 of students attend none. The expected value is **1.18 clubs**.

> B6 is the session's first trap on new numbers, and B3 is the cumulative trap. If B5 came out as 1.21 clubs, you stopped at the variance: the standard deviation is its square root, and it is the one with usable units.

### Part C answers · The gym's class of twelve: a binomial model end to end (10 marks)

**C1.** (3) **Two outcomes**: each booked member either attends or does not (1). **Fixed n = 12**: twelve places are booked before the class. **Independent**: members book individually, so one member's attendance does not change another's probability. **Constant p = 0.800**: the records give the same attendance probability for each booked member (1). X counts the **attendances**, so "attends" is the success; X is binomial with n = 12 and p = 0.800 (1).

**C2.** (2) P(X = 12) = C(12, 12) × 0.800¹² × 0.200⁰ = 1 × 0.068719 × 1 (1) = **0.069** (1).

**C3.** (2) P(X ≥ 11) = P(X = 11) + P(X = 12) = C(12, 11) × 0.800¹¹ × 0.200 + 0.068719 = 12 × 0.085899 × 0.200 + 0.068719 = 0.206158 + 0.068719 (1) = **0.275** (1).

**C4.** (1) μ = np = 12 × 0.800 = **9.60 members**; σ = √(12 × 0.800 × 0.200) = √1.92 = **1.39 members**.

**C5.** (2) *"Over very many classes of twelve booked members at this gym, the mean number who attend is 9.60 members"* (1). *"The number attending a class typically differs from 9.60 by about 1.39 members"* (1).

> The two ways to lose marks here are both in the words. In C1, four condition names with nothing from the gym attached is not a justification — 2.10.A is the *justify* skill. In C5, "9.6 members attend" is wrong twice over: no class has 9.6 members in it, and the sentence drops the population.

### Part D answers · Sixty simulated classes: estimating a probability from data (6 marks)

**D1.** (2) At least eleven attended in 11 + 6 = **17** of the 60 classes, so the estimate is 17 ÷ 60 = **0.283** (1). The exact value from C3 is **0.275**; the estimate is close to it but not equal, and a second run of 60 would give a different estimate (1).

**D2.** (2) Total attendances = 6(1) + 7(6) + 8(7) + 9(16) + 10(13) + 11(11) + 12(6) = 571, so the simulated mean is 571 ÷ 60 = **9.52 members** (1), against np = **9.60 members** — again close, not equal, and the gap is what 60 observations buy you (1).

**D3.** (2) A simulation **estimates**; it never proves (1). Six of the 60 classes had all twelve attend, so the estimate of P(X = 12) is 0.100, while the exact value is **0.069**: 60 observations are far too few to pin down a probability that small, and the estimate here is nearly half as large again as the truth (1).

> The honest summary of Part D is the one the session made at the Binomial Explorer: 60 observations place the centre well — 9.52 against 9.60 — and estimate a tail badly. Where an exact calculation exists, quote it.

### Part E answers · Binomial or not: six settings and the condition that decides (6 marks)

**E1.** (1) **Binomial**, n = 30 and p = 0.500. Two outcomes, fixed n, tosses independent, p constant.

**E2.** (1) **Not binomial.** The draws are **without replacement** from only 40 members, so p does not stay constant and the draws are not independent: the first member borrows print only with probability 24 ÷ 40 = 0.600, the second with 23 ÷ 39 = 0.590 or 24 ÷ 39 = 0.615. Ten draws from forty is a quarter of the group, far too many for independence to be stated as an assumption.

**E3.** (1) **Binomial**, n = 15 and p = 0.080. Each pupil either is referred or is not, the number seen is fixed at 15, the pupils are stated to be independent, and p is the same for each.

**E4.** (1) **Not binomial.** The **number of trials is not fixed** — it is decided by the results, since she stops when she gets one wrong. (This is the setting the prep books call geometric; it is not in this course.)

**E5.** (1) **Not binomial.** X is **not a count of successes**: it is a total number of minutes. The patients may well satisfy all four conditions for a *different* variable, the number who miss, but waiting time is not that variable.

**E6.** (1) **Not binomial.** **p is not constant**: the five classes are streamed and have pass rates from 0.95 down to 0.40, so the probability of success differs from trial to trial. (The trials are independent, and n = 5 is fixed, which is why this one is tempting.)

> Four of the six are not binomial, and in each case one named condition does the work. A verdict with no condition named scores nothing here, exactly as it would in an exam: 2.10.A is Skill 4.B, *justify a claim*.

### Marks summary

| Part | Marks |
|---|---|
| A — Notation, the distribution rules and the binomial conditions | 8 |
| B — Oakfield's clubs: a distribution and its parameters | 10 |
| C — The gym's class of twelve: a binomial model end to end | 10 |
| D — Sixty simulated classes: estimating a probability from data | 6 |
| E — Binomial or not: six settings and the condition that decides | 6 |
| **Total** | **40** |

---
---

# Reference sheet — keep this

*Every term carries an example from this session. The café's distribution comes from 400 orders; St Mary's model has twelve booked patients with p = 0.100; the library's has eight members with p = 0.400.*

### Random variables and the distribution rules (2.8.A.1–2.8.A.4)

A **random variable** X has values that are **numerical** outcomes of a random phenomenon. A **probability distribution** gives every possible value with its probability, and the probabilities **total 1**. It may be shown as a **table**, a **graph** (bars separated, probability on the vertical axis) or a **function**.

| Example | The distribution |
|---|---|
| Café: X = drinks in one order | 0.420, 0.330, 0.150, 0.070, 0.030 for x = 1 to 5 — totals 1 |
| St Mary's: X = missed, of 12 booked | 0.282, 0.377, 0.230, 0.085, 0.021, 0.004, then 0.000 |
| Library: X = e-book borrowers, of 8 | 0.017, 0.090, 0.209, 0.279, 0.232, 0.124, 0.041, 0.008, 0.001 |

A distribution is found **by the rules of probability** (exact) or **estimated by simulation** (2.8.A.3): the café's came from 400 records, St Mary's from the binomial function, and the Predict and Confirm activity's 20 trials were an estimate.

### Cumulative probabilities: reading "at most", "fewer than" and "more than" (2.8.A.5)

The **cumulative distribution** gives P(X ≤ x), the running total, finishing at 1.

:::formula
P(X > x) = 1 − P(X ≤ x)        P(X ≥ x) = 1 − P(X ≤ x − 1), for a whole-number variable
:::

| The question says | The calculation | Café, x = 2 |
|---|---|---|
| "at most two", "two or fewer" | P(X ≤ 2), straight from the cumulative table | **0.750** |
| "fewer than two" | P(X ≤ 1) — one whole bar less | **0.420** |
| "more than two" | 1 − P(X ≤ 2) | **0.250** |
| "at least two" | 1 − P(X ≤ 1) | **0.580** |

The café's cumulative distribution in full: 0.420, 0.750, 0.900, 0.970, 1.000.

### Expected value: the formula and the sentence it needs (2.9.A.2, 2.9.B.1)

:::formula
μ = E(X) = Σ xᵢ · P(xᵢ)
:::

A **probability-weighted** average, and the **long-run average outcome**. It is a **parameter** (2.9.A.1): one fixed value, and usually not a value X can take.

- Café: 1(0.420) + 2(0.330) + 3(0.150) + 4(0.070) + 5(0.030) = **1.96 drinks**. The unweighted average of 1 to 5 is 3.00 and is **wrong**.
- St Mary's: 1.20 patients · Library: 3.20 members · Oakfield's clubs: 1.18 clubs.
- The sentence: *"Over very many morning orders at this café, the mean order is 1.96 drinks."*

### Standard deviation and variance of a random variable (2.9.A.3)

:::formula
σ = SD(X) = √[ Σ (xᵢ − μ)² · P(xᵢ) ]        V(X) = σ²
:::

Four columns: value · distance from μ · squared · times the probability. Add, then take the root. Keep μ unrounded while you do it.

| Example | V(X) | σ | The sentence |
|---|---|---|---|
| Café order | 1.12 drinks² | **1.06 drinks** | an order typically differs from 1.96 by about 1.06 drinks |
| St Mary's session | 1.08 patients² | **1.04 patients** | a session typically differs from 1.20 by about 1.04 patients |
| Library call of eight | 1.92 members² | **1.39 members** | a call typically differs from 3.20 by about 1.39 members |

σ is in the variable's own units; V(X) is in units squared and is reported, not interpreted. Neither divides by n − 1 — that was Session 3's statistic from data, and these are parameters from probabilities.

### The binomial setting: the four-condition checklist (2.10.A.1)

X counts **successes** in n **independent** trials with **two outcomes** each and the **same p** throughout. Justify each condition in the setting's own words; Skill 4.B gives no marks for the list alone.

| Condition | St Mary's, twelve booked | Where it failed this session |
|---|---|---|
| Two outcomes | misses, or does not | — |
| Fixed n | 12 booked before the session | the student who answers until she gets one wrong |
| Independent | booked separately from the general list | the household of four who travel together |
| Same p | 0.100 for every general outpatient | twelve records drawn without replacement; five streamed classes |
| X counts successes | X = how many miss | total minutes waited is not a count of successes |

Say **which** outcome is the success. "Missed" is a perfectly good success if that is what X counts.

### Binomial probability, mean and standard deviation (2.10.B.1, 2.10.E.1)

:::formula
P(X = x) = C(n, x) · pˣ · (1 − p)ⁿ⁻ˣ        μ = np        σ = √(np(1 − p))
:::

All three are printed on the exam's reference sheet (course description pdf p233, section II). What is not printed is the checklist above.

| Example | Calculation | Result |
|---|---|---|
| St Mary's, exactly one misses | C(12,1) × 0.100 × 0.900¹¹ | **0.377** |
| St Mary's, nobody misses | 0.900¹² | **0.282** |
| St Mary's, at least two miss | 1 − 0.282 − 0.377 | **0.341** |
| St Mary's, μ and σ | 12 × 0.100; √(12 × 0.100 × 0.900) | **1.20 and 1.04 patients** |
| Library, exactly three of eight | C(8,3) × 0.400³ × 0.600⁵ | **0.279** |
| Library, at least one of eight | 1 − 0.600⁸ | **0.983** |
| Gym, at least eleven of twelve | C(12,11) × 0.800¹¹ × 0.200 + 0.800¹² | **0.275** |

**"At least one" is always a complement**, 1 − P(X = 0), never a sum of terms.

### Interpreting a binomial result, and the two sentences that lose marks (2.10.C.1)

Start every interpretation with **"over very many sets of n…"**, give units, and name the population.

| Quantity | The sentence that scores | The sentence that does not |
|---|---|---|
| μ = 1.20 patients | over very many sessions of twelve, on average 1.20 miss | "1.2 patients will miss" |
| σ = 1.04 patients | a session typically differs from 1.20 by about 1.04 patients | "the results are spread out" |
| P(X = 2) = 0.230 | in about 23.0% of sessions of twelve, exactly two miss | "each patient has a 23% chance" |

### Estimating a probability from a simulation (2.10.D.1)

:::formula
estimated probability = observations in which the event occurred ÷ observations run
:::

Session 8's five steps, unchanged: model one trial, define an observation as n trials, define the event, run many observations, divide.

| From this session | Estimate | Exact | What it shows |
|---|---|---|---|
| 20 trials, n = 16, p = 0.5, X ≥ 10 | 2 ÷ 20 = **0.100** | 0.227 | 20 observations estimate a tail badly |
| the same 20 trials, mean | **7.85** | μ = 8.00 | 20 observations find the centre well |
| 60 simulated gym classes, X ≥ 11 | 17 ÷ 60 = **0.283** | 0.275 | 60 is better, and still an estimate |
| 200 simulated batches of 12 scripts, Y ≥ 4 | 24 ÷ 200 = **0.120** | 0.125 | the estimate improves with observations, not with hope |

Where an exact calculation is available, quote the exact value. Where it is not — Session 8's overbooked clinic — the simulation is the method.

### Which calculation the question is asking for: the café, St Mary's and the library side by side

| The question says | What is wanted | Café | St Mary's | Library |
|---|---|---|---|---|
| "exactly" | one value of the distribution | P(X = 2) = 0.330 | P(X = 1) = 0.377 | P(X = 3) = 0.279 |
| "at most", "or fewer" | the cumulative value | P(X ≤ 2) = 0.750 | P(X ≤ 1) = 0.659 | P(X ≤ 1) = 0.106 |
| "at least one" | 1 − P(X = 0) | — | 1 − 0.282 = 0.718 | 1 − 0.600⁸ = 0.983 |
| "on average", "expect" | μ = Σ x P(x), or np | 1.96 drinks | 1.20 patients | 3.20 members |
| "how much do they vary" | σ | 1.06 drinks | 1.04 patients | 1.39 members |
| "is this binomial?" | the four conditions, justified | no — no trials, no p | yes, n = 12, p = 0.100 | yes, n = 8, p = 0.400, on the independence assumption |
| "estimate from the simulation" | event observations ÷ observations | — | — | 23 ÷ 200 = 0.115 against an exact 0.106 |
