# Session 11 — Random Variables, Their Parameters and the Binomial Distribution

**AP Statistics · Twenty-Hour Course · One-to-one tutoring edition**
**CED Topics 2.8, 2.9, 2.10 · Skills 3.A, 3.B, 3.C, 3.D, 4.B, 4.D · about 246 minutes, plus the 30-minute Session 9 test**

---

## Where this session sits

Sessions 8 to 10 built probability on top of a table of counts. Every question was about one randomly chosen individual, and every answer was a share of a group: 250 of 294 Villages students, 60 of 400 first appointments. Today the object of study changes. Instead of asking *what is the probability of this event*, we attach a **number** to each outcome of a random process and then describe the whole collection of numbers at once. That object is a **random variable**, and the list of its values with their probabilities is a **probability distribution** (2.8).

Once a distribution exists it can be summarised, and the two summaries are the ones Unit 1 used on data: a centre and a spread. Here they are **parameters** rather than statistics, because they describe the distribution itself and not a sample from it — a single fixed value each (2.9.A.1). The expected value μ is the long-run average of the random variable, and the standard deviation σ is the typical distance of its values from that average (2.9). Both must be interpreted for a specific population, which is a separate learning objective and a separate mark (2.9.B).

The session's second half is one particular random variable that turns up everywhere: the **count of successes in n independent trials**, each with the same probability p. That is the **binomial** random variable (2.10). Its four conditions have to be *justified*, not asserted — the course description makes that a Skill 4.B objective of its own. Its probabilities come from a formula that is printed on the exam's reference sheet, and so do its mean and standard deviation. What is not printed, and what the marks are actually for, is knowing when the model applies and what the answers mean.

Both scenarios carry forward. The **café**, whose drinks-per-hour and loyalty data have run since Session 2, supplies a distribution built from 400 till records — a random variable that is *not* binomial, worked end to end. **St Mary's clinic**, whose 1,000 appointment records have run since Session 8, supplies the binomial: twelve patients booked into one session, each missing with the probability the records give.

### Learning objectives for topics 2.8, 2.9 and 2.10

Verbatim from the course description.

| Code | Objective | Skill |
|---|---|---|
| 2.8.A | Construct a probability distribution for a discrete random variable. | 3.A |
| 2.9.A | Calculate the mean and standard deviation for a discrete random variable. | 3.B |
| 2.9.B | Interpret the mean and standard deviation for a discrete random variable. | 4.D |
| 2.10.A | Justify why a random variable is or is not a binomial random variable. | 4.B |
| 2.10.B | Calculate the mean and standard deviation for a binomial distribution. | 3.D |
| 2.10.C | Interpret the mean, standard deviation, and probabilities for a binomial distribution. | 4.D |
| 2.10.D | Estimate probabilities of binomial random variables using data from a simulation. | 3.C |
| 2.10.E | Calculate probabilities for a binomial distribution. | 3.C |

The skills, verbatim: **3.A** *Construct tabular and graphical representations of data and distributions.* · **3.B** *Calculate summary statistics, relative positions of points within a distribution, and predicted responses.* · **3.C** *Calculate and estimate expected counts, percentages, probabilities, and intervals.* · **3.D** *Calculate means, standard deviations, and parameters for probability distributions.* · **4.B** *Justify a claim based on statistical calculations and results.* · **4.D** *Interpret statistical calculations and results to assess meaning or a claim.*

Eight objectives and fifteen essential-knowledge statements — 2.8.A.1 to 2.8.A.5, 2.9.A.1 to 2.9.A.3, 2.9.B.1, 2.10.A.1, 2.10.B.1, 2.10.C.1, 2.10.D.1 and 2.10.E.1. Every one is stated in the theory section and then applied at least twice.

### What the course description does and does not ask for

Read this before teaching. On these three topics the prep books carry a whole extra topic that the 2026 framework does not have, and several names it never uses.

- **Combining and transforming random variables is not in this framework.** There is no rule here for the mean or the variance of a sum or a difference of random variables, and no rule for what happens to μ and σ when a random variable is multiplied by a constant. Eight separate phrasings were searched through the whole course description and every one returns **zero** occurrences; Unit 2 runs 2.1 to 2.12 and contains no such topic. Barron's still teaches it at pdf 287–288 and 5 Steps at pdf 160 and 174. **Teach none of it**, and if the student raises it, use the red box below.
- **Every formula this session needs is printed on the exam's reference sheet**, which is reproduced in the course description at pdf page 233. Section II of that sheet gives P(A ∪ B), P(A | B), μ and σ for a discrete random variable, the binomial probability function, and μ = np with σ = √(np(1 − p)). The student does not memorise any of them. What the sheet cannot do is tell them which one applies, and that is where every mark on this topic is.
- **"Variance" is content here**, but only as far as 2.9.A.3 takes it: the square of the standard deviation of a random variable, written V(X). There is no further use of variance in Unit 2 — in particular, no adding of variances, because that belongs to the topic the framework has dropped.
- **2.9.A.1's definition of a parameter is the one from Session 1**, now stated for a probability distribution: a numerical value measuring a characteristic of a probability distribution of a random variable, or of a population, whose value is a single fixed value. Recall the parameter-and-statistic distinction; do not re-teach it.
- **The binomial conditions must be justified, not listed.** 2.10.A is Skill 4.B, the justification skill. A complete answer names each condition *and* says what in the setting satisfies it, in the setting's own words.
- **Session 10's content is assumed.** Conditional probability (2.6.A.1), the general multiplication rule (2.6.A.2), independence (2.7.A.1) and the union (2.7.A.3) are recalled by name where they are used, and not re-taught. Independence matters today because 2.10.A.1 requires the trials to be **independent**; the probability that the first two of twelve patients both miss is last session's product form, used with its condition checked.
- **The framework gives no numerical licence for treating draws without replacement as independent in Unit 2.** The **10% condition** does exist in the course description — it is essential knowledge 3.2.B.1.ii and reappears in every proportion and mean procedure in Units 3 and 4 — but it belongs to sampling distributions, not to the binomial setting. In Unit 2 the honest move is to state the independence assumption out loud and say what would break it.

:::note red Off-syllabus content and off-syllabus names, not taught as examinable
**Combining and transforming random variables** — the mean and variance of a sum or difference, and the effect of adding or multiplying by a constant — has **zero occurrences** in the course description and is on the removed-topics register. Barron's pdf 287–288 and 5 Steps pdf 160 and 174 still teach it. Nothing in this session, this homework or this course's tests uses it.

**Geometric distributions** (Barron's pdf 296–298, 5 Steps pdf 191–198) remain on the register: zero occurrences, and — checked directly — the Fall 2026 formula sheet at pdf page 233 does **not** print them either. "The number of trials until the first success" is not a distribution this course knows.

Three **names** that are absent from the framework, though the ideas behind two of them are not. A **probability histogram** (5 Steps pdf 167) is what the framework calls a **graph** of the distribution (2.8.A.4); draw it, call it a graph. A **Bernoulli trial** (5 Steps pdf 192) is what the framework calls a trial with two possible outcomes. **binompdf** and **binomcdf** (Barron's pdf 292–294, 5 Steps pdf 193–196) are calculator keys, not framework terms: they are allowed in the exam and they are not an answer on their own, because a justification needs the formula and the numbers in it.
:::

### What the formula sheet gives you in the exam

Checked against the course description's own copy of the sheet, pdf page 233, section II. Students who know this stop wasting revision time on memorising and start spending it on recognition.

| On the sheet, free | Not on the sheet — you supply it |
|---|---|
| μ = E(X) = Σ xᵢ · P(xᵢ) | that the probabilities must sum to 1 |
| σ = √[ Σ (xᵢ − μ)² · P(xᵢ) ] | that V(X) = σ², and what σ means in context |
| P(X = x) = C(n, x) pˣ (1 − p)ⁿ⁻ˣ | the four conditions that let you use it at all |
| μ = np and σ = √(np(1 − p)) | that these two apply **only** to a binomial |
| P(A ∪ B) and P(A \| B), from Sessions 9 and 10 | which of them the question is asking for |

### Timing and who talks

**The Session 9 test comes first.** Following the pattern of the earlier sessions — Session 7's test opened Session 9, Session 8's opened Session 10 — give Session 9's multiple-choice test at the start of this session, before the homework debrief: 16 questions, 30 minutes, as the test page states. The pattern has not been confirmed as a rule; if your own plan differs, follow it. The clock below starts when the test is finished.

| Minutes | Segment | Who talks |
|---|---|---|
| 0–16 | Homework debrief and diagnostic | Student |
| 16–92 | **Theory**: random variables; the distribution and its two rules; where a distribution comes from; table, graph and function; the cumulative distribution; parameters; expected value; standard deviation and variance; interpreting both; the binomial setting and its four conditions; the binomial probability function; np and √(np(1 − p)); interpreting a binomial; estimating from a simulation (2.8–2.10) | Both |
| 92–134 | **Scenario A**: the café's 400 orders — a distribution, its graph, its cumulative version, μ, σ and V(X), and the owner's unweighted average | Both |
| 134–160 | **Activity**: Predict and Confirm with the Binomial Explorer, n = 16 and p = 0.5 | Student |
| 160–208 | **Scenario B**: St Mary's — twelve booked patients, the binomial justified, its probabilities, its mean and standard deviation, and two settings that are not binomial | Both |
| 208–232 | Solo case: the library's eight members and their e-books | Student |
| 232–246 | Teach it back, set homework | Student |
| **Total** | **246 minutes of teaching, after the 30-minute Session 9 test** | |

The course description allots **six class periods** to these three topics — two each — against four for Session 9 and four for Session 10. This is the longest session in the course, and deliberately so: eight learning objectives, fifteen essential-knowledge statements, four formulas and one model whose conditions carry their own marks. Nothing is cut, compressed or moved into the homework; the homework practises what the session has already taught.

---

## 0–16 min · Homework debrief and diagnostic

### The Session 10 homework: two lists and two errors

The student arrives with the Session 10 homework self-marked. Ask for the two lists: *"Which did you get wrong, and which did you put a question mark on?"* Spend the time on those only.

**The two errors to check for specifically:**

- **Part D: the product form used before independence was established.** D3 asked for the probability that both of two patients drawn from Hillcrest's 18 would recommend it; the answer is (9 ÷ 18) × (8 ÷ 17) = 0.235, and D4 asked why 0.500 × 0.500 = 0.250 is wrong. A student who multiplied two unconditional probabilities has imported a rule without its condition. Six minutes here, because **today's binomial model is built on exactly that condition**: 2.10.A.1 requires the n trials to be **independent**, and the whole reason the clinic's twelve booked patients can be modelled binomially — while an audit of twelve records drawn from a day's list cannot — is the difference D3 and D4 were about.
- **Part C: a union found by adding, with the overlap left double-counted.** C2 asked for P(Central ∪ borrows both formats) and C3 named the 45 members counted twice. Four minutes, and then point forward: today the union is still available, but the question will more often be *at least one*, where the efficient route is the complement, 1 − P(none), with the multiplication rule underneath it.

Worth a minute each if they were wrong: **A5**, the derivation of P(A ∩ B) = P(A) × P(B), which is the single line that makes the binomial formula's pˣ(1 − p)ⁿ⁻ˣ make sense; and **E6**, the two Hillcrest draws, which is the first thing the binomial conditions will exclude.

Then the diagnostic.

### Four diagnostic questions on values, chances and what to expect

Four quick questions, answers out loud. They test what today is built on: a sample space with numbers attached, the product form with its condition, and the difference between a parameter and a statistic.

**Q1.** *"One fair six-sided die is rolled. Write down every possible value of the number showing, with its probability. What do the probabilities add to, and why must they?"*

**Q2.** *"Three fair coins are tossed. What is the probability all three come up heads? Name the rule you used and the condition it needs."*

**Q3.** *"Of Oakfield's 200 surveyed students, 95 have a school lunch. If 40 students are chosen at random, how many would you expect to have a school lunch? Say how you got the number."*

**Q4.** *"A school's 900 students have a mean of 1.4 siblings each. Is 1.4 a parameter or a statistic? Can any one student have 1.4 siblings?"*

| What you hear | What it means | Where to start |
|---|---|---|
| Q1: six values, each 1 ÷ 6, "they add to 1 because one of them must happen" | The idea of a distribution is already there; only the name is new | Move briskly through the first three theory subsections and spend the time saved on the binomial conditions |
| Q1: the probabilities given but no reason they total 1 | 2.8.A.2's second sentence is the gap, and it is the check that catches half of all table errors | Teach *The probability distribution of a discrete random variable* slowly, and insist on the Σ P(x) = 1 check on every table today |
| Q2: 0.125, "multiplication, and the tosses are independent" | Session 10 landed, and the binomial formula's power terms will follow easily | Say so; the binomial is this answer with the counting put in front of it |
| Q2: 0.125 with no condition named, or 3 × 0.5 = 1.5 | The product form has no condition attached to it | Rerun Session 10's derivation before the binomial subsections, or 2.10.A.1's "independent" will be read as decoration |
| Q3: 19, "40 × 0.475" | The expected count is already intuitive; np will be a name for something they do | Introduce μ = np as the formula for what they just did, and spend the time on σ |
| Q3: "you cannot know" | True of any single sample, and not what the question asks | Teach *The expected value of a discrete random variable* as a long-run average, and come back to this question at the end of it |
| Q4: "parameter — it describes all 900 — and no student can have 1.4 siblings" | Ready for 2.9.A.1 and for the session's first trap | Confirm, and tell them the café's owner is about to make the opposite mistake |
| Q4: "statistic", or "so 1.4 must be wrong" | Session 1's distinction has faded, and the attainability trap is live | Reteach nothing: ask who the 1.4 describes. Then make *Parameters, and why a parameter is a single fixed value* the slowest subsection of the theory |

---

## 16–92 min · Theory — random variables, their parameters and the binomial distribution

Every concept the session uses is stated here, before any scenario data. Put each subsection on the shared screen, read the rule with the student, and have them say what it does **not** say. Each subsection carries two examples doing different jobs: the *Illustration* is deliberately bare, so the structure shows with nothing to distract from it, and the *Education example* is a study of the kind this course is about, so the rule is seen doing something. Read bare first and concrete second.

The bare case is one made-up random variable **X** taking the values 0, 1, 2 and 3, and later one made-up binomial with n = 4 and p = 0.25. The café, St Mary's and the library come afterwards and apply these rules; when a question there needs a definition, point back to the subsection here.

**The education examples continue the strand from Sessions 6 to 10**: the **district** — its 400 Year 11 pupils, now recorded by how many of the four mock papers each one passed, and its summer-school lottery of 50 applicants for 30 places — and the **university's first-year statistics module**, whose marking moderation panel selects one script in six at random, independently, from each marker's batch of twelve.

**The made-up random variable, for reference.**

| x | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| P(X = x) | 0.100 | 0.400 | 0.300 | 0.200 |

:::checks
Σ P(X = x) = 0.100 + 0.400 + 0.300 + 0.200 = 1
every probability is between 0 and 1 (2.4.A.3, Session 9)
:::

### What Sessions 8 to 10 established, and the object today adds (2.1–2.7 recalled)

Retrieval, not teaching. Make the student give all six back before anything new is said.

| From Sessions 8–10 | In one line | Code |
|---|---|---|
| Sample space | all possible **nonoverlapping** outcomes of a random process | 2.4.A.1 |
| P(E) by counting | outcomes in E ÷ outcomes in the sample space, if they are equally likely | 2.4.A.2 |
| The complement | P(E′) = 1 − P(E), which is how "at least one" is computed | 2.4.A.4 |
| Conditional probability | P(A \| B) = P(A ∩ B) ÷ P(B) — the cell over the conditioning total | 2.6.A.1 |
| Independence | knowing about A does not change the probability of B; then P(A ∩ B) = P(A) × P(B) | 2.7.A.1 |
| Estimating by simulation | model the chance device, define a trial and the event, run many trials, estimate = trials with the event ÷ trials | 2.3.A |

What those sessions could not do. Every probability so far attached to **one event at a time**. There was no single object holding *all* the outcomes of a process together with their probabilities, and therefore nothing to take an average of. A table of counts has a mean only because the data are sitting there; a random process has one only once every outcome has a number and a probability. Supplying that object is topic 2.8, and the two summaries that follow from it are topic 2.9.

*Illustration:* Session 9 could say that for the made-up X above, P(X = 1) = 0.400 and P(X ≥ 2) = 0.500. What it could not say is what X is **on average** — that question needs all four values and all four probabilities at once.

*Education example:* the district knows that of its 400 Year 11 pupils, 180 passed all four mock papers and 12 passed none. Sessions 8 to 10 could give the probability that a randomly chosen pupil passed all four, 0.450, and the probability of passing at least one, 0.970. The governors' question — *how many papers does a pupil pass on average, and how much do pupils vary?* — needs the whole distribution, and is today's.

### Random variables (2.8.A.1)

A **random variable** is a variable whose values have **numerical outcomes** that result from a random phenomenon. Write the variable with a capital letter, X, and a particular value with a small letter, x; "X = 2" is then an event, and P(X = 2) is its probability.

The word doing the work is *numerical*. Session 8's two-way tables held categorical outcomes — bus, car, walk — and a random variable requires a number attached to each outcome of the random process. Sometimes the number is already there (the drinks in an order); sometimes it is a **count of outcomes of interest** (how many of twelve patients miss). A **discrete** random variable, which is all of Unit 2 until topic 2.11, takes values that are countable: you can list them.

What it does not say. It does not say the values must be equally likely — that was Session 9's counting formula, and it is a special case. It does not say the values must be whole numbers, only numerical. And it does not say the variable is random in the loose sense of "haphazard": the randomness is in the *phenomenon*, and X is a perfectly definite function of its outcome.

*Illustration:* for the made-up X, the possible values are 0, 1, 2 and 3. "X = 1" is an event with probability 0.400; "X" on its own is not a number, it is the variable.

*Education example:* for one of the district's 400 Year 11 pupils chosen at random, let **X = the number of the four mock papers that pupil passed**. Its possible values are 0, 1, 2, 3 and 4 — a numerical outcome of a random phenomenon, the random choice of the pupil. The pupil's *form group* is also an outcome of that choice, and is not a random variable, because it is not a number.

### The probability distribution of a discrete random variable (2.8.A.2)

A **probability distribution** for a discrete random variable shows the probability associated with **every possible value** of the random variable. The sum of the probabilities over all possible values is **1**.

:::formula
Σ P(X = x) = 1, the sum taken over every possible value x

P(X = x) — the probability that the random variable takes the particular value x
every P(X = x) is between 0 and 1 (2.4.A.3)
:::

Two conditions, then: no value is left out, and the probabilities total 1. They are not decorations. The total is the arithmetic check that catches a missed value or a mis-typed probability, and it is the first thing to write under any distribution you have constructed.

What it does not say. It does not say the probabilities are equal. It does not say the values have to start at 0 or run consecutively. It does not permit a probability above 1 or below 0, so a distribution containing 1.2 is not a rounding problem but a wrong distribution. And it does not say a value with probability 0 must be omitted — if a value is possible in principle and has probability 0.000 to three places, write it down and say so.

*Illustration:* the table above is a probability distribution: four values, each with a probability, totalling 0.100 + 0.400 + 0.300 + 0.200 = 1. Drop the value 3 and the remaining probabilities total 0.800, which is the signal that a value is missing.

*Education example:* the district's 400 Year 11 pupils, by the number of the four mock papers passed — 12 passed none, 28 passed one, 60 passed two, 120 passed three and 180 passed all four. Dividing each count by 400 gives the distribution of X for a randomly chosen pupil:

| x | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| P(X = x) | 0.030 | 0.070 | 0.150 | 0.300 | 0.450 |

:::checks
counts 12 + 28 + 60 + 120 + 180 = 400
probabilities 0.030 + 0.070 + 0.150 + 0.300 + 0.450 = 1
:::

### Where a distribution comes from: the rules of probability, or a simulation (2.8.A.3)

A discrete probability distribution can be **determined using the rules of probability** or **estimated with a simulation**. Those are the only two sources, and they answer different needs.

The rules of probability give the distribution **exactly**, and they are what you use when the random phenomenon is simple enough to analyse: a die, a draw from a known population, n independent trials with a known p. A **simulation** gives an **estimate**, and it is what you use when the process is too tangled to analyse — Session 8's overbooked clinic was exactly that case — or when you want to check an analysis you do not trust. Session 8's five steps are unchanged: model the chance device, define one trial, define the event, run many trials, and estimate the probability as the number of trials with the event divided by the number of trials.

What it does not say. It does not say the simulation gives the probability; it gives an **estimate** of it, and a different run gives a different estimate. It does not say more trials remove the error — they shrink it, which is the law of large numbers from Session 8 (2.3.A.7) and is a statement about the long run only. And it does not say the two routes compete: where both are available, agreement between them is the best check there is, and this session's activity is built on exactly that comparison.

*Illustration:* the made-up X above could be given to you as a table (the rules of probability route, finished), or you could run 1,000 trials of whatever process produces it and read off relative frequencies of 0.093, 0.411, 0.289 and 0.207. The second is an estimate of the first.

*Education example:* the university module's moderation panel selects one script in six at random. The probability that a batch of twelve contains exactly two selected scripts can be computed exactly — it is 0.296, later in this section — or estimated by simulating 200 batches, which gave 66 batches with exactly two and so an estimate of 0.330. The exact route is available here, so use it; the simulation's job is to show that the model behaves as claimed.

### Table, graph or function: three ways to show the same distribution (2.8.A.4)

A discrete probability distribution can be represented as a **graph**, a **table**, or a **function** showing the probabilities associated with the values of the random variable. All three are the same object; the exam asks for whichever is useful, and Skill 3.A is the constructing of them.

The **table** lists x across the top and P(X = x) underneath. The **graph** puts x on the horizontal axis and the probability on the vertical, one bar per value, bars separated because the values are discrete; its shape is described exactly as Unit 1 described a distribution's shape. The **function** is a rule, like the binomial probability function later in this section, which returns P(X = x) when you feed it x.

![The probability distribution of the made-up X, as a graph, with its cumulative version beside it](figures/s11-theory-distribution.svg)

*The same random variable twice. Left: P(X = x), four bars totalling 1, with the mean marked on the axis. Right: P(X ≤ x), which can only climb and must finish at 1.*

What it does not say. It does not say the graph is a histogram of data: the vertical axis is a probability, not a frequency, and nothing was measured. It does not say the bars touch — they are separate because the values are separate. And it does not say the three forms are interchangeable in an exam answer: if the question says *construct a probability distribution*, a table or a graph is an answer and a sentence is not.

*Illustration:* the figure above is the made-up X as a graph; the table at the head of this section is the same variable; and "P(X = x) = 0.1, 0.4, 0.3, 0.2 for x = 0, 1, 2, 3" is the same again, written as a rule.

*Education example:* the district reports its mock-paper distribution as a table in the governors' papers and as a graph in the slide deck. The graph makes one thing visible that the table hides: the distribution is strongly **left-skewed** — most pupils pass three or four papers and a thin tail passes none or one — which is the shape Unit 1 taught them to describe, now describing probabilities instead of data.

### The cumulative probability distribution (2.8.A.5)

A **cumulative probability distribution** can be represented as a table or a function and shows the probability of being **less than or equal to** each value of the discrete random variable.

:::formula
P(X ≤ x) = the sum of P(X = v) for every possible value v that is at most x

the final entry is always 1, because every value is at most the largest one
:::

It is the running total of the distribution, in order of x, and it exists because the questions people actually ask are usually *at most*, *at least*, *fewer than* or *more than* rather than *exactly*. Two translations are worth writing in the margin once and never deriving again: **P(X > x) = 1 − P(X ≤ x)**, and for a whole-number variable **P(X ≥ x) = 1 − P(X ≤ x − 1)**.

What it does not say. It does not say *less than*: P(X ≤ 2) includes x = 2, and P(X < 2) does not. The whole of the difference between the two is one bar, and on a whole-number variable that bar is usually large. It does not run downwards — a cumulative distribution can only climb or stay level, so a decreasing one has an arithmetic error in it. And it is not a second distribution: it is the same information, re-added.

*Illustration:* for the made-up X, the cumulative distribution is 0.100, 0.500, 0.800 and 1.000 at x = 0, 1, 2 and 3. So P(X ≤ 1) = 0.500, while P(X < 1) = P(X = 0) = 0.100, and P(X > 1) = 1 − 0.500 = 0.500.

*Education example:* the district's cumulative distribution for the mock papers is 0.030, 0.100, 0.250, 0.550 and 1.000. The line the governors wanted — *what share of pupils pass at most two papers?* — is P(X ≤ 2) = **0.250**, and the follow-up — *what share pass at least three?* — is 1 − 0.250 = **0.750**. One table answers both, and reading 0.550 for the second is the error that the word *at least* invites.

### Parameters, and why a parameter is a single fixed value (2.9.A.1)

A numerical value measuring a characteristic of a **probability distribution of a random variable, or a population**, is a **parameter**. The value of a parameter is a **single, fixed value**.

This is Session 1's parameter-and-statistic distinction, now attached to a distribution rather than to a population of individuals. The mean of a probability distribution is a parameter; the mean of 40 observations drawn from it is a statistic, and it varies from sample to sample, which is exactly what Session 1's Sample & Estimate tool showed. Everything in this session's second half — μ, σ, V(X), np — is a parameter.

What it does not say. It does not say a parameter is unknown: here they are all computed exactly, because the distribution is given. It does not say a parameter is a value the variable can take — μ = 1.6 for the made-up X, and X is never 1.6. And it does not say "fixed" means "unchanging across settings": change p and you have a different distribution with a different parameter, not a parameter that moved.

*Illustration:* for the made-up X, μ = 1.60 is a parameter: one number, describing the distribution. Simulate 20 observations of X and average them and you get something near 1.60 but rarely equal to it — that average is a statistic.

*Education example:* μ = **3.07** papers is a parameter of the district's distribution, fixed by the 400 pupils' results. When the district's improvement team takes a random sample of 40 pupils and finds a mean of 3.15 papers, that is a **statistic**: a different 40 pupils would give a different number, while 3.07 does not move. Session 1 made exactly this distinction about a proportion; it is the same distinction about a mean.

### The expected value of a discrete random variable (2.9.A.2)

The **expected value**, or **mean**, of a probability distribution is a parameter, denoted **E(X)** or **μ**. For a discrete random variable it is calculated as the sum of each value multiplied by its probability.

:::formula
μ = E(X) = Σ xᵢ · P(xᵢ)

xᵢ — a possible value of the random variable
P(xᵢ) — the probability of that value
the sum runs over every possible value
:::

It is a **weighted** average: each value counts in proportion to how probable it is, which is why a value with probability 0.03 barely moves it. The interpretation the course description gives is the one to say out loud every time: the expected value is the **long-run average outcome** of the random variable — the average you would approach if the random phenomenon were repeated indefinitely.

What it does not say. It does not say the average of the possible values. Averaging 0, 1, 2 and 3 gives 1.5, and the expected value of the made-up X is 1.6; the two agree only when the probabilities happen to be equal, and that is the session's first trap. It does not say a value the variable can take — expected values are routinely impossible outcomes, and 1.6 is one. It does not say what will happen next time: μ says nothing about one observation. And it is not the most likely value — that is the tallest bar, which for the made-up X is 1, not 1.6.

*Illustration:* for the made-up X, μ = 0(0.100) + 1(0.400) + 2(0.300) + 3(0.200) = 0 + 0.400 + 0.600 + 0.600 = **1.60**. The unweighted average of 0, 1, 2 and 3 is 1.5 — close here, and that closeness is a coincidence of these numbers, not a method.

*Education example:* for the district's mock papers, μ = 0(0.030) + 1(0.070) + 2(0.150) + 3(0.300) + 4(0.450) = **3.07** papers. Over very many pupils the average number of papers passed is 3.07, and no single pupil passes 3.07 papers. The district's head of year can use it to plan: 500 pupils next year, on the same distribution, means about 500 × 3.07 = **1,535** paper passes in total.

### The standard deviation of a discrete random variable, and its variance (2.9.A.3)

The **standard deviation** of a probability distribution is a parameter, denoted **SD(X)** or **σ**, and is the square root of the probability-weighted average squared distance from the mean. The **square** of the standard deviation is the **variance**, written **V(X)**.

:::formula
σ = SD(X) = √[ Σ (xᵢ − μ)² · P(xᵢ) ]        V(X) = σ²

xᵢ — a possible value   ·   μ — the mean from 2.9.A.2   ·   P(xᵢ) — the probability of that value
:::

Work it in four columns: the value, its distance from μ, that distance squared, and the square multiplied by the probability. Add the last column and take the square root. The interpretation the course description gives is again the one to say: σ is the **typical deviation of the values of the random variable from the mean, over the long run**.

What it does not say. It does not say the largest distance from the mean, nor the average distance without squaring. It does not have the same units squared — σ is in the variable's own units, while V(X) is in units squared and is therefore a number you report but rarely interpret. It does not divide by n − 1: that was Session 3's *sample* standard deviation, computed from data; this is a parameter computed from probabilities, and nothing is subtracted from anything. And μ must be computed first — using a rounded μ here is the commonest arithmetic slip in the whole topic, so keep μ exact.

*Illustration:* for the made-up X, with μ = 1.60: (0 − 1.6)² (0.1) = 0.256, (1 − 1.6)² (0.4) = 0.144, (2 − 1.6)² (0.3) = 0.048, (3 − 1.6)² (0.2) = 0.392. The total is V(X) = **0.84**, so σ = √0.84 = **0.92**.

*Education example:* for the district's mock papers, the four-column calculation gives 0.283 + 0.300 + 0.172 + 0.001 + 0.389, so V(X) = **1.15 papers squared** and σ = **1.07 papers**. Typically a pupil's number of passes is about 1.07 papers away from the average of 3.07 — which, given that the variable only runs from 0 to 4, is a large spread, and is the governors' real finding.

### Interpreting μ and σ for a specific population (2.9.B.1)

The mean and standard deviation for the probability distribution of a discrete random variable **should be interpreted in the context of a specific population**. That is a learning objective of its own — 2.9.B, Skill 4.D — and it is where marks are lost by students whose arithmetic is perfect.

A complete interpretation of **μ** has three parts: the number, its **units**, and the words *on average* or *in the long run*, attached to the **named population**. A complete interpretation of **σ** has the same three parts with *typically differs from the mean by*. Two sentences, every time:

> *"Over very many [individuals] from [this population], the mean [variable] is [μ] [units]."*
> *"Individual [variables] typically differ from that mean by about [σ] [units]."*

What it does not say. It does not accept "the average is 3.07" with no population and no units. It does not accept "σ = 1.07 means the data are spread out", which says nothing a reader could use. It does not license a prediction about one individual: μ is not what the next one will be, and σ is not a maximum error. And it does not license generalising past the population the distribution came from — the district's distribution is the district's.

*Illustration:* for the made-up X: *"over very many repetitions, X averages 1.60, and individual values of X typically differ from 1.60 by about 0.92."* Strip away either the "over very many" or the number's units and the sentence stops being an interpretation.

*Education example:* for the district: *"Over very many Year 11 pupils in this district, the mean number of mock papers passed is 3.07 papers."* And: *"An individual pupil's number of passes typically differs from 3.07 by about 1.07 papers."* Note what the second sentence lets the district do that the first does not: plan for the pupils who pass one or two, who are a real fraction of the cohort and are invisible in the mean.

### The binomial random variable, and the four things that must hold (2.10.A.1)

A **binomial random variable X** is a discrete random variable that counts the **number of successes** in repeated **independent** trials, **n**, that have **only two possible outcomes** (success or failure), with the probability of success **p** and the probability of failure **1 − p**.

Unpacked into the four things a setting must have, which is the form the justification takes:

| # | Condition | What to check in the setting |
|---|---|---|
| 1 | **Two outcomes** per trial | each trial can be labelled success or failure, with nothing in between |
| 2 | **A fixed number of trials, n** | n is decided before you start, not determined by the results |
| 3 | **Independent** trials | the outcome of one trial does not change the probability for any other |
| 4 | **The same p** on every trial | the probability of success does not drift between trials |

And then X must be the **count of successes**, not something else measured on the same trials.

2.10.A is Skill 4.B, **justify**. A list of four condition names earns little; the mark is for saying, in the setting's own words, what makes each one true or false. If one fails, name **which**, and why.

What it does not say. It does not say "success" means good — a missed appointment is a success if X counts missed appointments, and the label is yours to choose and state. It does not say the trials happen in sequence; twelve patients booked into one session are twelve trials even though they are not in order. It does not say p must be small or n large. And it does not give a numerical rule for draws without replacement in Unit 2. Drawing without replacement always changes the probability a little; what decides the verdict is how much. When the group drawn from is small compared with the number drawn — four tickets from a bag of eight, twelve records from a list of 100 — the change is visible, and the verdict is **not binomial**, naming constant p and independence. When the group is very large compared with the number drawn — eight calls from a membership of several thousand — the change is negligible, and the binomial model may be used provided the justification states independence **as an assumption**. The numerical form of that judgement, the 10% condition (3.2.B.1.ii), arrives with sampling distributions in Session 13.

*Illustration:* four independent trials, each a success with probability 0.25, and X = the number of successes. Two outcomes, n = 4 fixed, independent, p = 0.25 throughout: binomial. Change one thing — let the trials be four draws without replacement from a bag of eight tickets, two of which win — and condition 4 fails, because after the first draw p is 1 ÷ 7 or 2 ÷ 7, never 0.25 again.

*Education example:* the university module. The moderation panel selects **one script in six at random and independently** from a marker's batch of **twelve**; let **Y = the number of the twelve selected**. Two outcomes per script (selected, not selected); n = 12 fixed; independent, because the panel's draw for one script does not depend on any other; p = 1 ÷ 6 for every script, because the rule is the same for all of them. **Binomial.** Now two variables in the same strand that are **not**: the district's **X**, the number of the four mock papers a pupil passed, fails independence *and* constant p — a pupil who passes paper 1 is more likely to pass paper 2, and the papers are not equally hard; and the district's **summer-school lottery**, 30 places drawn without replacement from 50 applicants, fails constant p, because after each name is drawn the pool is smaller. Three settings in one strand, one binomial and two not, and in each case the failing condition is nameable.

### The binomial probability function (2.10.E.1)

The probability that a binomial random variable X has **exactly x successes** in n independent trials, when the probability of success is p, is given by the **binomial probability function**.

:::formula
P(X = x) = C(n, x) · pˣ · (1 − p)ⁿ⁻ˣ,   for x = 0, 1, 2, …, n

C(n, x) — the number of ways to choose which x of the n trials are the successes
pˣ — the probability that those x trials are all successes
(1 − p)ⁿ⁻ˣ — the probability that the other n − x trials are all failures
:::

The formula is on the reference sheet. Its three factors are worth saying aloud once, because they are Session 10's rules in sequence: the two powers are the product form for independent events, and C(n, x) counts the equally probable arrangements that all give the same count. On a TI-84 the factor C(n, x) is `nCr`.

What it does not say. It does not give P(X ≤ x) or P(X ≥ x): those need a sum of terms, or a complement. It does not apply unless the four conditions hold, which is why 2.10.A comes first in the teaching order and should come first in an answer. And the exponents are not interchangeable — pˣ goes with the successes, (1 − p)ⁿ⁻ˣ with the failures, and swapping them is the commonest slip when p is above 0.5.

*Illustration:* n = 4, p = 0.25. P(X = 1) = C(4, 1) × 0.25¹ × 0.75³ = 4 × 0.25 × 0.421875 = **0.422**. The whole distribution is 0.316, 0.422, 0.211, 0.047, 0.004, which totals 1.000 as every distribution must.

*Education example:* for the module's batch of twelve, Y is binomial with n = 12 and p = 1 ÷ 6. P(Y = 2) = C(12, 2) × (1 ÷ 6)² × (5 ÷ 6)¹⁰ = 66 × 0.0278 × 0.1615 = **0.296**. The panel's real question is *how often does a batch contain no selected script at all?*, which is P(Y = 0) = (5 ÷ 6)¹² = **0.112** — about one batch in nine, which the panel had assumed was impossible.

### The mean and standard deviation of a binomial distribution (2.10.B.1)

If a random variable is binomial, its mean is **np** and its standard deviation is **√(np(1 − p))**.

:::formula
μ = np        σ = √(np(1 − p))        V(X) = np(1 − p)

n — the number of trials   ·   p — the probability of success on each trial
:::

Both are on the reference sheet, and both are shortcuts: they give exactly what 2.9.A.2 and 2.9.A.3 would give if you built the whole distribution and summed, which is worth demonstrating once and never repeating. The mean is the intuitive one — twelve trials at probability 0.1 average 1.2 successes — and the standard deviation is not intuitive at all, which is what the Binomial Explorer is for.

What it does not say. It does not apply to any other distribution: np is a binomial result, and using it on the café's order sizes in the next section would be nonsense, because there is no n and no p. It does not say μ is attainable — np = 1.2 patients. It does not say σ is largest when n is largest alone; σ depends on p as well, and for fixed n it is largest at p = 0.5 and shrinks towards 0 as p approaches 0 or 1. And it is not a substitute for the conditions: if the setting is not binomial, neither formula is available.

*Illustration:* n = 4, p = 0.25 gives μ = 4 × 0.25 = **1.00** and σ = √(4 × 0.25 × 0.75) = √0.75 = **0.87**. Check it the long way from the distribution 0.316, 0.422, 0.211, 0.047, 0.004: Σ x P(x) = 1.00, and Σ (x − 1)² P(x) = 0.75. The shortcut and the definition agree, as they must.

*Education example:* for the module's batch of twelve scripts, μ = 12 × (1 ÷ 6) = **2.00 scripts** and σ = √(12 × (1 ÷ 6) × (5 ÷ 6)) = √1.667 = **1.29 scripts**. The panel's staffing plan assumed "two per batch"; the standard deviation says batches routinely contain none or four, and the plan has to cope with that, not with the average.

### Interpreting a binomial mean, standard deviation and probability (2.10.C.1)

The mean, standard deviation, and probabilities for a binomial distribution **should be interpreted in context**. Same objective as 2.9.B, now with the three quantities a binomial produces, and the same rule: number, units, population, long run.

> **μ:** *"Over very many [sets of n trials], the mean number of [successes] is [np]."*
> **σ:** *"The number of [successes] in a set of n typically differs from [np] by about [σ]."*
> **A probability:** *"In about [100 × P]% of [sets of n trials], exactly / at least [x] [successes] occur."*

The third is the one students mangle, because a binomial probability is a statement about **repetitions of the whole set of n trials**, not about one trial and not about one individual.

What it does not say. It does not say "1.2 patients will miss" — no session loses 1.2 patients, and the sentence that fixes it is *on average, over many sessions*. It does not say the mean is what to plan for: planning uses the spread, and that is the practical point of σ. And a probability of 0.230 does not mean "230 out of every 1,000 patients"; it means 230 of every 1,000 **sessions of twelve patients**.

*Illustration:* n = 4, p = 0.25, μ = 1.00, σ = 0.87, P(X = 1) = 0.422. *"Over very many sets of four trials, the mean number of successes is 1.00, individual sets typically differ from that by about 0.87 successes, and about 42.2% of sets contain exactly one success."*

*Education example:* the module. *"Over very many batches of twelve scripts, the mean number selected for moderation is 2.00 scripts."* *"The number selected from a batch typically differs from 2.00 by about 1.29 scripts."* *"About 11.2% of batches contain no selected script at all."* The third sentence is the one that changed the panel's procedure, and note that it is about batches, not about scripts.

### Estimating a binomial probability from simulated data (2.10.D.1)

A probability distribution can be constructed using the rules of probability **or estimated with a simulation** — the same statement as 2.8.A.3, restated for the binomial because it is a separate objective, 2.10.D, Skill 3.C.

The method is Session 8's, unchanged. Model one trial with a chance device that has the right probability; define one **observation** as n of those trials and record the count of successes; repeat for many observations; and estimate the probability of an event as

:::formula
estimated probability = (number of observations in which the event occurred) ÷ (number of observations)
:::

What it does not say. It does not say the estimate equals the probability: it is an estimate, and a second run gives a different one. It does not say twenty observations are enough — twenty place the centre and the spread well enough to recognise, and estimate a tail probability badly, which the activity demonstrates on purpose. It does not replace the exact calculation where one is available; where both exist, the comparison is the point. And the estimate's error shrinks with more observations, by the law of large numbers (2.3.A.7), which says nothing about any particular run.

*Illustration:* n = 4, p = 0.25, 200 simulated observations, of which 63 had no successes. The estimate of P(X = 0) is 63 ÷ 200 = **0.315**, against the exact 0.316. Another 200 observations would give something else near it.

*Education example:* the module's panel simulated 200 batches of twelve scripts, each script selected with probability 1 ÷ 6. The results were 20 batches with none selected, 59 with one, 66 with two, 31 with three, 12 with four, 11 with five and 1 with six. The estimate of P(Y ≥ 4) is (12 + 11 + 1) ÷ 200 = 24 ÷ 200 = **0.120**, against the exact **0.125**; and the simulated mean number selected per batch is 393 ÷ 200 = **1.97** scripts, against np = 2.00. Close, and not equal, which is what an estimate is.

### Eight check questions before the scenarios

Ask all eight. If any goes wrong, reread that subsection's "what it does not say" paragraph before Scenario A.

**C1.** *"What makes something a random variable, and what is the difference between X and x?"*
→ *A variable whose values are numerical outcomes of a random phenomenon (2.8.A.1). X is the variable, x a particular value, and "X = x" is an event.*

**C2.** *"I give you a distribution whose probabilities total 0.94. What do you say?"*
→ *It is not a probability distribution: the probabilities over all possible values must total 1, so a value is missing or a probability is wrong (2.8.A.2).*

**C3.** *"Give me P(X ≤ 1), P(X < 1) and P(X > 1) for the made-up X."*
→ *0.500, 0.100 and 0.500. "At most 1" includes x = 1; "less than 1" does not; "more than 1" is 1 − P(X ≤ 1) (2.8.A.5).*

**C4.** *"Compute μ for the made-up X, then tell me two things μ is not."*
→ *μ = 1.60. It is not the average of the values 0 to 3, which is 1.5, and it is not a value X can take. It is the long-run average (2.9.A.2).*

**C5.** *"Compute σ for the made-up X and interpret it in one sentence."*
→ *V(X) = 0.84, so σ = 0.92: over the long run, values of X typically differ from 1.60 by about 0.92 (2.9.A.3, 2.9.B.1).*

**C6.** *"A bag holds eight tickets, two of them winners. Four are drawn without replacement and X counts the winners. Binomial? Justify."*
→ *No. Two outcomes and n = 4 fixed, but the draws are not independent and p changes with each draw — after one winner is removed it is 1 ÷ 7, not 2 ÷ 8 (2.10.A.1).*

**C7.** *"n = 4 and p = 0.25. Give me P(X = 1), μ and σ, and say where each formula came from."*
→ *P(X = 1) = C(4,1)(0.25)(0.75)³ = 0.422 (2.10.E.1); μ = np = 1.00 and σ = √(np(1 − p)) = 0.87 (2.10.B.1). All three are on the reference sheet.*

**C8.** *"I simulate 200 sets of four trials and 63 have no successes. What have I got, and what have I not got?"*
→ *An estimate of P(X = 0), 0.315, from 2.10.D.1. Not the probability: another 200 sets give another estimate, and the exact value here is 0.316.*

---

## 92–134 min · Scenario A — the café's order size: a distribution built from 400 orders

The café from Sessions 2 to 10. Its till records the number of **drinks** in each order; the owner has pulled the **400 orders** from last week's morning period and wants to know what a typical order looks like and how much orders vary, because the question in front of her is whether to put in a second machine.

**The trap this scenario carries: the mean of the possible values instead of the probability-weighted mean.** The owner's own summary — *"orders run from one to five drinks, so the average is three"* — is the error, and it is attractive because it is a genuine average of genuine numbers. The real expected value is 1.96, and the gap of more than a whole drink is the difference between needing a second machine and not. The scenario's second half carries the companion misreading: that μ should be a possible order size.

### The 400 orders, and the probability distribution they give

| Drinks in the order, x | 1 | 2 | 3 | 4 | 5 | Total |
|---|---|---|---|---|---|---|
| Orders | 168 | 132 | 60 | 28 | 12 | **400** |

:::checks
counts 168 + 132 + 60 + 28 + 12 = 400
:::

:::script
ask | Ask | "One of these 400 orders is chosen at random. Define the random variable in a sentence, using a capital letter."
listen | Listen for | Let X = the number of drinks in the chosen order. A numerical outcome of a random phenomenon, with possible values 1, 2, 3, 4, 5.
intro | Recall | *Random variables (2.8.A.1)*.
ask | Ask | "Build the probability distribution. What do you divide by, and what must your row total?"
listen | Listen for | Each count ÷ 400; the probabilities must total 1. P = 0.420, 0.330, 0.150, 0.070, 0.030, totalling 1.000.
intro | Recall | *The probability distribution of a discrete random variable (2.8.A.2)*.
ask | Ask | "Which of the two sources did that distribution come from?"
listen | Listen for | The rules of probability, applied to a known set of 400 orders — not a simulation. It is exact for these 400 orders.
intro | Recall | *Where a distribution comes from: the rules of probability, or a simulation (2.8.A.3)*.
ask | Ask | "Give me P(X = 2) and P(X ≥ 4), and say what each one is about."
listen | Listen for | P(X = 2) = 0.330: of the 400 orders, 33.0% were for exactly two drinks. P(X ≥ 4) = 0.070 + 0.030 = 0.100.
ifsay | If they write 0.33 | "Three decimal places, as in every session since Session 8. 0.330."
:::

| x | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| P(X = x) | 0.420 | 0.330 | 0.150 | 0.070 | 0.030 |

:::checks
0.420 + 0.330 + 0.150 + 0.070 + 0.030 = 1
each probability is between 0 and 1
:::

### The graph of the distribution, and the cumulative version

:::script
ask | Ask | "Draw the graph. What goes on each axis, and should the bars touch?"
listen | Listen for | x on the horizontal axis, P(X = x) on the vertical; separate bars, because the values are discrete. Not a histogram of data — the vertical axis is a probability.
intro | Recall | *Table, graph or function: three ways to show the same distribution (2.8.A.4)*.
ask | Ask | "Describe its shape in Unit 1's language."
listen | Listen for | Unimodal, right-skewed, with a peak at one drink and a thin tail out to five. Most orders are small.
ask | Ask | "Now the cumulative distribution. Give me all five entries."
listen | Listen for | 0.420, 0.750, 0.900, 0.970, 1.000 — each one the running total, finishing at 1.
intro | Recall | *The cumulative probability distribution (2.8.A.5)*.
ask | Ask | "The owner asks what share of orders are 'two drinks or fewer' and what share are 'more than two'. Give both, and say which entry you used."
listen | Listen for | P(X ≤ 2) = 0.750 straight from the cumulative table; P(X > 2) = 1 − 0.750 = 0.250.
ifsay | If they give 0.900 for 'more than two' | "That is P(X ≤ 3). Read your own sentence: more than two does not include two, and it does not include three either — it is everything above two, which is the complement of at most two."
ask | Ask | "And 'fewer than two'?"
listen | Listen for | P(X < 2) = P(X = 1) = 0.420 — one whole bar smaller than P(X ≤ 2), and that bar is 0.330 of the distribution.
:::

![The café's order size distribution as a graph, with the mean marked on the axis and the interval one standard deviation either side shaded](figures/s11-cafe-orders.svg)

*The 400 orders as a probability distribution. The triangle on the axis is μ = 1.96 drinks; the shaded band runs one standard deviation either side of it.*

### The owner's "the average order is three drinks"

This is the trap. The owner's note to her supplier reads:

> *"Orders run from one to five drinks, so the average order is three drinks. At 400 orders a morning that is 1,200 drinks, and one machine cannot do it."*

:::script
ask | Ask | "Is three right? Before computing anything, say what she has averaged."
listen | Listen for | She has averaged the possible **values**, 1 to 5, not the distribution. That treats all five order sizes as equally probable, and they are not: 0.420 of orders are a single drink.
intro | Recall | *The expected value of a discrete random variable (2.9.A.2)*.
ask | Ask | "Compute the expected value properly. Show the five products."
listen | Listen for | 1(0.420) + 2(0.330) + 3(0.150) + 4(0.070) + 5(0.030) = 0.420 + 0.660 + 0.450 + 0.280 + 0.150 = **1.96 drinks**.
ask | Ask | "Check it against the raw counts, without probabilities."
listen | Listen for | Total drinks = 168(1) + 132(2) + 60(3) + 28(4) + 12(5) = 784, and 784 ÷ 400 = 1.96. Same number: the expected value is the ordinary mean of the 400 orders.
ask | Ask | "So how many drinks does her 400-order morning actually need?"
listen | Listen for | 400 × 1.96 = **784**, not 1,200. Her estimate was 53% too high, and the second machine may not be needed.
ifsay | If "but 1.96 is not a possible order" | "Correct, and it is not meant to be. No order is 1.96 drinks. The expected value is the long-run average, and a long-run average of a whole-number variable is almost never a whole number."
ask | Ask | "Her mistake has a one-line description. Give it."
listen | Listen for | She averaged the values instead of weighting each value by its probability. The expected value is a weighted average, and the weights are the probabilities.
ask | Ask | "When would she have been right?"
listen | Listen for | Only if all five order sizes were equally probable, each 0.200 — then Σ x P(x) = 3.00. The equal-weights case is the special case, not the rule.
:::

> **The sentence to write down:** *The expected value is Σ xᵢ · P(xᵢ) — every value counted in proportion to its probability. The unweighted average of the possible values is a different number, and it is only correct when the probabilities happen to be equal.*

### The spread of the order size, and what one order typically does

:::script
ask | Ask | "Four columns: value, distance from μ, that distance squared, and the square times the probability. Fill them in."
listen | Listen for | (1 − 1.96)²(0.420) = 0.387; (2 − 1.96)²(0.330) = 0.001; (3 − 1.96)²(0.150) = 0.162; (4 − 1.96)²(0.070) = 0.291; (5 − 1.96)²(0.030) = 0.277.
intro | Recall | *The standard deviation of a discrete random variable, and its variance (2.9.A.3)*.
ask | Ask | "Total them. What have you got, and what are its units?"
listen | Listen for | V(X) = **1.12 drinks squared** — the variance. Then σ = √1.1184 = **1.06 drinks**, in the variable's own units.
ifsay | If they stop at 1.12 | "That is the variance, V(X). The standard deviation is its square root, and it is the one with the usable units."
ask | Ask | "Why did the x = 4 and x = 5 columns contribute so much, when so few orders are that size?"
listen | Listen for | Because the distance is squared: a five-drink order is 3.04 away, and 3.04² = 9.24, which survives being multiplied by a probability of only 0.030. Squaring is what makes the far tail matter.
ask | Ask | "Now interpret both numbers, in two sentences, for the café."
listen | Listen for | *"Over very many morning orders at this café, the mean order is 1.96 drinks."* *"An individual order typically differs from 1.96 by about 1.06 drinks."*
intro | Recall | *Interpreting μ and σ for a specific population (2.9.B.1)*.
ifsay | If "the orders are spread out" | "That sentence would be true of any café in the world. Put the number, the units and the population in it."
ask | Ask | "Which of the two numbers answers her actual question about a second machine?"
listen | Listen for | Both, and σ more than μ: the average load is 784 drinks a morning, but the variation between orders — and so between mornings — is what makes a queue. A plan built on the mean alone has nothing to say about the busy half-hour.
:::

### What the café may now write about an order

:::script
ask | Ask | "One short paragraph for the supplier, using today's rules. Write it."
listen | Listen for | Something like: *"Of 400 morning orders, the number of drinks per order has the distribution 0.420, 0.330, 0.150, 0.070, 0.030 for one to five drinks. The expected value is 1.96 drinks per order, so 400 orders need about 784 drinks, not 1,200. Individual orders typically differ from 1.96 by about 1.06 drinks, and 0.750 of orders are for two drinks or fewer."*
ask | Ask | "What may that paragraph not claim?"
listen | Listen for | That the next order will be 1.96 drinks, or 2; that these figures hold for the afternoon, or for another café (Session 6's scope of inference); and that the distribution will stay the same if the menu changes.
ask | Ask | "Is X binomial? Answer before the next section."
listen | Listen for | No — there is no n and no p, no trials, and X is not a count of successes in repeated trials; it is a count of drinks in a single order. np would be meaningless here.
:::

---

## 134–160 min · Activity — Predict and Confirm with n = 16 and p = 0.5

The course description's own Sample Instructional Activity for topic 2.10, adapted for one student. Its instruction is to **predict** what values a distribution will take and how often, **before** running the simulation, and then to run it and compare — and its own example is *a binomial setting with p = 0.5 and n = 16, over 20 trials*. That is exactly what the tool opens on.

The rule of the activity is the rule of every prediction: **it does not count unless it was written down first.** Make the student type both numbers into the tool and press *Lock my prediction* before anything is run.

:::sim binomial-explorer | Binomial Explorer | 1180
Set n and p, predict, then run trials. Two sets of bars sit side by side: the exact probabilities from the binomial probability function (2.10.E.1), and the relative frequencies your trials produced (2.10.D.1); the key under the chart says which colour is which. The exact probability of your chosen event stays hidden until you tick the box, so the prediction has to be committed first.
:::

### The prediction, written down before anything is run

:::script
intro | Set up | The tool opens at n = 16, p = 0.5, with the event X ≥ 10. Each observation is sixteen independent trials, each a success with probability 0.5 — the course description's example.
ask | Ask | "Before you touch anything: what values can X take, and which do you think is the most likely?"
listen | Listen for | 0 to 16, seventeen values; most likely 8, because successes and failures are equally probable and 8 is half of 16.
ask | Ask | "How often do you expect X ≥ 10 in 20 trials? Give a number, not a feeling."
listen | Listen for | Anything reasoned. A good argument: X ≥ 10 is a bit less than half the distribution because 8 is the centre, so perhaps 5 or 6 of 20.
ask | Ask | "Type both into the tool and lock them. Now predict the shape in words."
listen | Listen for | Symmetric, unimodal, centred at 8, with nearly everything between 4 and 12.
ask | Ask | "And μ and σ, before you look at the readout?"
listen | Listen for | μ = np = 16 × 0.5 = 8.00, σ = √(16 × 0.5 × 0.5) = √4 = 2.00.
intro | Recall | *The mean and standard deviation of a binomial distribution (2.10.B.1)*.
:::

### Twenty trials, and how the prediction fared

:::script
ask | Ask | "Run 20 trials. Read me the three numbers: trials, times the event happened, and the estimate."
listen | Listen for | Whatever the run gives. A typical run: 20 trials, 2 with X ≥ 10, estimate 0.100.
intro | Recall | *Estimating a binomial probability from simulated data (2.10.D.1)*: estimate = observations with the event ÷ observations.
ask | Ask | "Was your prediction of the most likely value right?"
listen | Listen for | The simulated mode is often not 8 in 20 trials — 9 and 7 are common. The exact distribution's mode is 8.
ask | Ask | "Now tick the box and compare your estimate with the exact probability."
listen | Listen for | Exact P(X ≥ 10) = **0.227**. A 20-trial estimate of 0.100 or 0.350 is entirely ordinary, and is a long way from 0.227 in relative terms.
ask | Ask | "So what did 20 trials get right, and what did it get wrong?"
listen | Listen for | Right: the centre, near 8, and the spread, roughly 4 to 12. Wrong: the tail probability, which needs far more trials to pin down.
ifsay | If "so the simulation is useless" | "It is an estimate, and it told you the shape in twenty tries. Ask it for a tail and it needs hundreds. That is not a flaw in the method, it is the method's precision."
:::

![The exact binomial distribution for n = 16 and p = 0.5 against one recorded run of twenty trials](figures/s11-binomial-predict.svg)

*One recorded run, for comparison if the tool is unavailable: 20 trials gave 4, 5, 5, 5, 7, 7, 7, 8, 8, 8, 8, 9, 9, 9, 9, 9, 9, 9, 10, 12 — a mean of 7.85 against μ = 8.00, a spread of 1.95 against σ = 2.00, and 2 of 20 at X ≥ 10 against the exact 0.227.*

### A thousand trials, and the estimate that gets better

:::script
ask | Ask | "Press Run 1,000 trials, twice. Watch the estimate for X ≥ 10."
listen | Listen for | It settles near 0.227 — typically within about 0.02 after 2,000 trials, where after 20 it could be anywhere from 0.05 to 0.40.
intro | Recall | Session 8's **law of large numbers** (2.3.A.7): the relative frequency approaches the probability as the number of trials grows. It says nothing about any one run.
ask | Ask | "Compare the pale bars with the solid ones now."
listen | Listen for | They almost coincide, value by value. With 20 trials several values were missing entirely.
ask | Ask | "If the exact answer is available, why would anyone simulate?"
listen | Listen for | Because it often is not: Session 8's overbooked clinic had no formula. Here the simulation's job is to confirm the model and to show what an estimate is worth.
ask | Ask | "How many trials would you want before quoting an estimate to three decimal places?"
listen | Listen for | Thousands. Three decimal places implies a precision that 20 trials — whose estimates move in steps of 0.05 — cannot deliver.
:::

### Moving n and p: what each slider does to the picture

:::script
ask | Ask | "Hold n at 16 and drag p from 0.05 to 0.95, slowly. Say what μ does, and what σ does."
listen | Listen for | μ = np slides straight across, 0.8 up to 15.2. σ is largest in the middle, 2.00 at p = 0.5, and shrinks towards the ends — 0.87 at p = 0.05.
ask | Ask | "Why is σ small at both ends?"
listen | Listen for | Because at p near 0 or 1 almost every trial goes the same way, so the count barely varies. At p = 0.5 the trials are least predictable.
ask | Ask | "Now hold p at 0.2 and drag n from 4 to 30. What changes about the shape?"
listen | Listen for | At n = 4 it is strongly right-skewed; by n = 30 it is nearly symmetric. The centre moves right as np grows, and the spread grows too, though more slowly — √(np(1 − p)).
ask | Ask | "Set n = 12 and p = 0.1, and leave it there. What are μ and σ?"
listen | Listen for | μ = 1.20 and σ = 1.04. That is the next scenario, and the student has now seen its picture.
ask | Ask | "One sentence: what did the tool show you that the two formulas do not?"
listen | Listen for | That the same two formulas describe shapes as different as a long right tail and a symmetric mound, and that σ depends on p in a way the symbol √(np(1 − p)) does not make visible.
:::

---

## 160–208 min · Scenario B — St Mary's clinic: twelve booked, and the number who miss

St Mary's outpatient clinic from Sessions 6 to 10. Its **1,000 appointment records** gave, in Session 9, P(missed without notice) = 100 ÷ 1,000 = **0.100**, and Session 10 showed that missing is not independent of whether the appointment is a patient's first. The manager is now planning a **new clinic session with twelve patients booked**, drawn from the general outpatient list, and asks the question Session 8 could only simulate: *how many will miss, and how confident can we be about that?*

**The trap this scenario carries: a binomial model asserted rather than justified — and then used where a condition fails.** Both halves matter. The first half is the Skill 4.B mark: a student who writes "this is binomial" and starts calculating has thrown away the marks the objective exists for. The second half is where the model is genuinely wrong, and the scenario finishes with two settings from the same clinic in which it is, each failing a different condition.

### Justifying the binomial model for the twelve booked patients

:::script
ask | Ask | "Define the random variable first, with its population."
listen | Listen for | Let X = the number of the 12 booked patients who miss their appointment without notice.
ask | Ask | "Now go through the four conditions one at a time, and say what in this setting satisfies each. Do not say 'binomial' until you are through all four."
listen | Listen for | **Two outcomes**: each booked patient either misses without notice or does not. **Fixed n**: 12 patients are booked before the session starts. **Independent**: the clinic's patients are booked separately from the general list, so one patient's attendance does not change another's probability. **Constant p**: each is a general outpatient appointment, and the records give p = 0.100 for all of them. And X counts successes, where "success" is defined as a missed appointment.
intro | Recall | *The binomial random variable, and the four things that must hold (2.10.A.1)*.
ifsay | If they call "missed" a strange success | "It is the outcome you are counting, so it is the success. Say so explicitly — defining success is part of the justification, not a quirk."
ask | Ask | "Which of the four is the one you would challenge if you were marking this?"
listen | Listen for | Independence. It holds only because the twelve are unrelated patients booked separately; if two were from one household, or if the clinic ran a shuttle bus that could fail, it would not.
ask | Ask | "And where does p = 0.100 come from? Is it a parameter or a statistic?"
listen | Listen for | From the clinic's 1,000 records: 100 missed, so 0.100. It is being **used** as a parameter of the model, and it was estimated from data — which is a modelling assumption worth saying out loud.
intro | Recall | *Parameters, and why a parameter is a single fixed value (2.9.A.1)*.
ask | Ask | "Write the model in one line."
listen | Listen for | X is binomial with n = 12 and p = 0.100.
:::

> **The sentence to write down:** *Name the variable, check all four conditions in the setting's own words, say which outcome you are calling a success, and only then write "X is binomial with n = … and p = …". The justification is the mark.*

### Exactly one, none, and at least two: the binomial probability function at work

:::script
ask | Ask | "The manager asks how often a session of twelve loses exactly one patient. Set it up before you compute."
listen | Listen for | P(X = 1) = C(12, 1) × 0.100¹ × 0.900¹¹.
intro | Recall | *The binomial probability function (2.10.E.1)*.
ask | Ask | "Compute it, to three decimal places."
listen | Listen for | 12 × 0.100 × 0.31381 = **0.377**.
ask | Ask | "Now the probability that nobody misses."
listen | Listen for | P(X = 0) = C(12, 0) × 0.100⁰ × 0.900¹² = 0.900¹² = **0.282**.
ifsay | If they are unsure about C(12, 0) | "There is exactly one way for none of the twelve to be a success, so C(12, 0) = 1, and both the 0.100⁰ and the C are 1. The whole term is 0.900¹²."
ask | Ask | "And the probability that at least two miss? Think about which route is shorter."
listen | Listen for | The complement: P(X ≥ 2) = 1 − P(X = 0) − P(X = 1) = 1 − 0.282 − 0.377 = **0.341**. Summing P(X = 2) to P(X = 12) gives the same, with eleven terms instead of two.
intro | Recall | *The complement (2.4.A.4)*, Session 9, and *The cumulative probability distribution (2.8.A.5)*.
ask | Ask | "Give me P(X = 2) as well, with its C term, since the manager will ask."
listen | Listen for | C(12, 2) = 66, so 66 × 0.0100 × 0.900¹⁰ = 66 × 0.0100 × 0.34868 = **0.230**.
ask | Ask | "What does 0.230 mean, in a sentence? Be careful what it is 230 out of 1,000 of."
listen | Listen for | In about 23.0% of **sessions of twelve booked patients**, exactly two miss. Not 23% of patients, and not 23% of appointments.
intro | Recall | *Interpreting a binomial mean, standard deviation and probability (2.10.C.1)*.
:::

![The binomial distribution for twelve booked patients with p = 0.100, with the mean and one standard deviation either side marked](figures/s11-stmarys-binomial.svg)

*X = the number of twelve booked patients who miss. The whole distribution to three decimal places: 0.282, 0.377, 0.230, 0.085, 0.021, 0.004, 0.000, and every value from 7 to 12 below 0.0005.*

### The mean and standard deviation of the number who miss

:::script
ask | Ask | "μ and σ for this model, from the formulas, with units."
listen | Listen for | μ = np = 12 × 0.100 = **1.20 patients**; σ = √(12 × 0.100 × 0.900) = √1.08 = **1.04 patients**. V(X) = 1.08 patients squared.
intro | Recall | *The mean and standard deviation of a binomial distribution (2.10.B.1)*.
ask | Ask | "Check μ against the long definition, using the distribution in the figure."
listen | Listen for | 0(0.282) + 1(0.377) + 2(0.230) + 3(0.085) + 4(0.021) + 5(0.004) + … = 1.20. The shortcut and Σ x P(x) agree.
intro | Recall | *The expected value of a discrete random variable (2.9.A.2)*.
ask | Ask | "Interpret both, in two sentences, for this clinic."
listen | Listen for | *"Over very many sessions of twelve booked patients at this clinic, the mean number who miss without notice is 1.20 patients."* *"The number who miss in a session typically differs from 1.20 by about 1.04 patients."*
ask | Ask | "Why is σ almost as large as μ here, and what does that tell the manager?"
listen | Listen for | Because p is small, so the count is usually 0, 1 or 2 and the relative variation is large. The practical reading: sessions lose nobody about 28% of the time and two or more about 34% of the time, so planning around "about one" is planning around something that happens less than 40% of the time.
:::

### The manager's "1.2 patients a session, so book one extra"

:::script
intro | Set up | The manager writes: *"The model says 1.2 patients miss, so we will book one extra patient into every session and the slots will be full."*
ask | Ask | "Two separate things are wrong with that sentence. Name the first."
listen | Listen for | **1.2 patients never miss.** μ is a long-run average over many sessions, not a prediction for one session. The number who miss in a given session is 0, 1, 2 or more, whole numbers.
intro | Recall | *Interpreting a binomial mean, standard deviation and probability (2.10.C.1)*.
ask | Ask | "And the second?"
listen | Listen for | Booking for the **mean** ignores the spread. With σ = 1.04, the number missing is 0 in 28.2% of sessions — and in those sessions the extra patient has no slot. Planning uses the distribution, not the mean.
ask | Ask | "Put a number on the risk the manager has not computed."
listen | Listen for | With one extra booked, the session is overfull whenever nobody misses: P(X = 0) = **0.282**, so more than a quarter of sessions. That is the number the decision needs.
ifsay | If they want to defend the manager | "She may well still book the extra one — 28% overfull against 72% full may be the right trade. The objection is not to the decision, it is to a decision made from μ alone with no idea of what σ was telling her."
ask | Ask | "Write the two sentences the manager should have written."
listen | Listen for | *"Over many sessions, on average 1.20 of the twelve booked patients miss."* *"In 28.2% of sessions nobody misses at all, so booking a thirteenth patient would leave that session overfull about 28% of the time."*
:::

:::note amber The interpretation that loses the mark, every year
**"1.2 patients will miss"** and **"the probability that a patient misses is 0.230"** are the two sentences to strike out. The first turns a long-run average into a prediction about one session; the second turns a probability about a **session of twelve** into a probability about one patient. Both come from a correct calculation, and both score zero on a Skill 4.D interpretation mark. The fix is mechanical: say **over very many sessions of twelve** before any binomial number, and the sentence cannot go wrong.
:::

### Two settings at the same clinic that are not binomial

:::script
intro | Set up | The clinic proposes two more counts. Each one fails a different condition, and each is a model a student would be tempted to accept.
ask | Ask | "First: the auditor pulls **twelve records at random, without replacement**, from one day's list of 100 records, of which 10 are missed appointments. Let Y count the missed ones. Binomial?"
listen | Listen for | No. Two outcomes and n = 12 fixed, but **p does not stay constant and the draws are not independent**: the first record is missed with probability 10 ÷ 100 = 0.100, and then the second is missed with probability 9 ÷ 99 = 0.091 or 10 ÷ 99 = 0.101 depending on the first.
intro | Recall | *Drawing without replacement* from Session 10 (2.6.A.2, 1.11.A.1), and condition 4 of *The binomial random variable, and the four things that must hold (2.10.A.1)*.
ask | Ask | "How far wrong would the binomial be here?"
listen | Listen for | Not far — P(exactly 2) is 0.230 under the binomial model against 0.245 for the correct without-replacement calculation on these numbers. The point is not the size of the error; the point is that the model does not apply and the justification would be false.
ifsay | If "so it is close enough" | "The framework gives no 'close enough' rule in Unit 2. The condition you would be appealing to — the 10% condition — is real, it is essential knowledge 3.2.B.1.ii, and it arrives in Session 13 for sampling distributions. Today, say the condition fails and say why."
ask | Ask | "Second: the clinic books **one household of four** into a session, and Z counts how many of the four miss. Binomial?"
listen | Listen for | No. Two outcomes, n = 4 fixed, and p may be the same for each, but the four are **not independent**: they travel together, so if one misses, the others very probably miss too.
ask | Ask | "Which condition does each of the two break, in one word each?"
listen | Listen for | The audit breaks **constant p** (and independence with it); the household breaks **independence** alone.
ask | Ask | "One more: W = the total number of minutes the twelve booked patients wait. Binomial?"
listen | Listen for | No — W is not a count of successes at all. It is a numerical outcome, so it is a random variable, but the binomial model counts successes in trials and W counts minutes.
ask | Ask | "So what do you need to say in an exam when a setting is not binomial?"
listen | Listen for | Name the condition that fails and say what in the setting breaks it. "It is not binomial" with no reason earns nothing.
:::

### What St Mary's may now write about a session

:::script
ask | Ask | "A short note for the board, using today's rules. Write it."
listen | Listen for | Something like: *"For a session of twelve booked general outpatients, the number who miss without notice can be modelled as binomial with n = 12 and p = 0.100: each patient either misses or attends, the twelve are booked separately so their outcomes are independent, and the clinic's 1,000 records give the same probability 0.100 for each. On that model the mean number who miss is 1.20 patients and the standard deviation is 1.04 patients. About 28.2% of sessions lose nobody, 37.7% lose exactly one, and 34.1% lose two or more."*
ask | Ask | "What may the note not claim?"
listen | Listen for | That 1.2 patients will miss on a given day; that the figures hold for a session of four from one household, or for an audit drawn without replacement; that p would stay at 0.100 if the clinic changed its reminder policy (Session 7: that was an experiment, and it moved the rate).
ask | Ask | "Session 8 simulated an overbooked clinic and estimated a probability. What can today do that Session 8 could not?"
listen | Listen for | Compute it exactly, as long as the four conditions hold. Session 8's simulation remains the method when they do not — and 2.10.D keeps it available even when they do.
:::

---

## 208–232 min · Solo case — the library's eight members and their e-books

Unaided. The library service from Sessions 3 to 10: its random sample of 250 members found **100 who borrow e-books** in either form — 25 e-books only plus 75 who borrow both formats — so the service uses **p = 0.400** as the probability that a member borrows e-books. The service now telephones **eight members chosen at random from its several-thousand-strong membership**, and treats the eight as independent because the membership is very large relative to eight. Let **X = the number of the eight who borrow e-books.**

Watch, say nothing, note where they hesitate. Give every probability to **3 decimal places** and every mean or standard deviation to **2 decimal places with units**.

1. Justify, condition by condition, why X can be modelled as binomial, and state the assumption the service is making that is not strictly guaranteed.
2. Give P(X = 3), showing the three factors of the formula separately.
3. Give the probability that at least one of the eight borrows e-books, by the shortest route, and name the rule that route uses.
4. Give μ and σ, and interpret each in one sentence about this library service.
5. The service's manager writes: *"p is 0.400 and we called eight members, so between three and four of them borrow e-books."* Say what is wrong with that sentence and write a correct version.
6. The service also wants the number of the **first eight names on one branch's alphabetical list** who borrow e-books. Is that binomial? Say which condition is at risk and why.
7. The team runs a simulation of 200 calls of eight members and finds that 23 of the 200 had at most one e-book borrower. Give their estimate of P(X ≤ 1), compare it with the exact value, and say which number you would quote in a report.

**Answers.**

1. **Two outcomes**: each member called either borrows e-books or does not. **Fixed n**: eight members are called. **Independent**: the members are chosen at random from a membership of several thousand, so one member's answer does not change another's probability — this is the assumption, and it is not strictly true, because the eight are drawn without replacement and p shifts very slightly after each call. **Constant p = 0.400** for every call, from the 250-member sample. So X is binomial with n = 8 and p = 0.400, on the stated assumption. (A student who says the independence assumption is exact has missed the only soft condition; a student who refuses the model altogether has missed that stating the assumption is what the justification is for.)
2. P(X = 3) = C(8, 3) × 0.400³ × 0.600⁵ = 56 × 0.064 × 0.07776 = **0.279**.
3. The complement: P(X ≥ 1) = 1 − P(X = 0) = 1 − 0.600⁸ = 1 − 0.016796 = **0.983**. The rule is the complement, 2.4.A.4, which turns nine terms into one.
4. μ = np = 8 × 0.400 = **3.20 members**; σ = √(8 × 0.400 × 0.600) = √1.92 = **1.39 members**. *"Over very many calls of eight randomly chosen members, the mean number who borrow e-books is 3.20 members."* *"The number in a call of eight typically differs from 3.20 by about 1.39 members."*
5. Two faults. **"Between three and four"** treats μ = 3.20 as a prediction about one call of eight, when it is a long-run average over very many calls; the number in any one call is a whole number from 0 to 8. And the sentence **ignores σ = 1.39**, which is large: calls of eight produce 2 members (0.209), 3 (0.279), 4 (0.232) and 5 (0.124) often enough that "three or four" happens in only 0.511 of calls. Correct version: *"Over very many calls of eight members, the mean number who borrow e-books is 3.20, and an individual call typically differs from that by about 1.39 members; about half of all calls give three or four."*
6. **Not binomial as it stands.** The eight are no longer a random sample: the **first eight names on one branch's alphabetical list** are a cluster from one branch, and neither independence nor the constant p = 0.400 can be claimed for them — a branch may have a quite different e-book rate, as Session 8's two branches were checked for. The condition at risk is **constant p** (and independence with it), and the fix is to choose the eight at random, which is what question 1's setting does.
7. Estimate = 23 ÷ 200 = **0.115**. Exact: P(X ≤ 1) = 0.016796 + 0.089580 = **0.106**. The estimate is close to it but not equal, and another 200 calls would give a different estimate. **Quote the exact value, 0.106**, because the conditions hold and the formula is available; the simulation's value is an estimate of the same quantity and is the one to use only when no exact route exists (2.10.D.1).

![The binomial distribution for eight members with p = 0.400, with the mean and one standard deviation either side marked](figures/s11-library-binomial.svg)

*The solo case in full: P(X = x) for x = 0 to 8 is 0.017, 0.090, 0.209, 0.279, 0.232, 0.124, 0.041, 0.008, 0.001, totalling 1.000, with μ = 3.20 and σ = 1.39 members.*

**Watch for:** in question 1, four condition names with nothing from the setting attached — that is the Skill 4.B mark gone; in question 2, 0.400³ × 0.600⁵ written without C(8, 3), which gives 0.004977 and is the probability of **one particular** arrangement of three borrowers, not of three borrowers; in question 3, nine terms added up when one subtraction was available, or 1 − P(X = 1); in question 4, σ given with no units or interpreted as "the data are spread out"; in question 5, only one of the two faults named — both carry marks; in question 6, "yes, because 0.400 is still the probability", which is the assumption the question is asking them to doubt; and in question 7, the estimate quoted in preference to an exact value that exists.

---

## 232–246 min · Teach it back

> *"Explain to me what a random variable is, and how a probability distribution differs from the two-way tables we spent three sessions on. Then tell me what the expected value is and why it is almost never one of the values. Finish with the binomial: what has to be true before you may use it, where its formula comes from, and what np and √(np(1 − p)) mean for a real population."*

A good answer contains six things. A **random variable** attaches a number to each outcome of a random phenomenon (2.8.A.1), and the **probability distribution** lists every possible value with its probability, totalling 1 (2.8.A.2) — where a two-way table held categories and counts, this holds numbers and probabilities, which is what makes an average possible at all. The **expected value** is Σ xᵢ · P(xᵢ), a probability-weighted average and the long-run average outcome (2.9.A.2), so it is almost never attainable: the café's is 1.96 drinks and no order is 1.96 drinks. The **standard deviation** is √[Σ (xᵢ − μ)² P(xᵢ)], the typical distance of values from μ, with V(X) = σ² (2.9.A.3), and both must be stated for a named population with units and the words *over very many* (2.9.B.1). The **binomial** requires four things — two outcomes, a fixed n, independent trials and the same p — justified in the setting's own words, with X the count of successes (2.10.A.1); its formula C(n, x) pˣ (1 − p)ⁿ⁻ˣ is the product form for independent events multiplied by the number of arrangements (2.10.E.1). And **np and √(np(1 − p))** are the same two parameters as before, shortcut for a binomial (2.10.B.1): at St Mary's, 1.20 patients on average per session of twelve, with session-to-session variation of about 1.04 patients (2.10.C.1).

If they say "the expected value is what you expect", ask what the café should expect from one order. If they justify a binomial by naming the four conditions without the setting, hand back the clinic's household of four and ask which name changes. If they interpret a binomial probability as a statement about one individual, make them start the sentence with *"over very many sessions of twelve…"* and finish it. Then set the homework.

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
