# Session 1 — Definitions and Formula Sheet

**AP Statistics · Twenty-Hour Course · CED Topics 1.1–1.3 · one page to print and keep**

*The examples use Lincoln High's commute study (120 of its 1,842 students surveyed, 43 of them by bus), the hospital network's survey of 300 of its 12,400 discharged patients, and the gym's survey of 180 of its 2,300 members.*

## The parts of a study

- **Statistical study (1.1.A.1–2).** Data are collected from a sample to answer an investigative question about a larger population, because the population is too large, or too hard to reach, to measure every member.
- **Datum, data, data set (1.1.A.3).** A datum is one piece of information about one item or individual; *data* is the plural; a collection of data is a data set.
- **Population, N (1.1.A.4).** All the items or individuals of interest. It is fixed by the **question**, not by the data.
- **Sample, n (1.1.A.5).** The subset of the population from which data are actually obtained; *n* is the sample size. Data from every member is a **census**, and then there is no sample (1.10.B.1).
- **In context (1.1.A.6).** Every component of a study, and every number from it, is tied back to the real situation: the variable, its units and the individuals.
- **Investigative question (1.1.B.1–2).** Has a defined purpose, is posed so the required data can be collected and analysed, and is **not changed based on the data analysis or results**. A decision ("Should we buy more?") or an action ("How can we increase it?") is not one.
- **Observational unit (1.2.A.1).** The item or individual a datum is collected *from*: one row of the spreadsheet.
- **Variable (1.2.A.2–3).** A characteristic that may change from one observational unit to another: one column. Something the same for every unit is not a variable in that study.
- **Parameter (1.2.A.4).** A numerical summary of the variable of interest for a **population**. Usually unknown.
- **Statistic (1.2.A.5).** A numerical summary of the variable of interest for a **sample**. Known, because you computed it; often not equal to the parameter, but the basis for inferences about it.

## Variables and tables

- **Categorical, or qualitative (1.2.B.1).** Values are category names or group labels.
- **Quantitative, or numerical (1.2.B.2).** Numerical values for a measured or counted quantity, generally with units of measure.
- **Discrete (1.2.C.1).** A countable number of values. You **count** it.
- **Continuous (1.2.C.2).** Infinitely many values within an interval. You **measure** it.
- **Frequency table (1.3.A.1).** The number of observational units in each category.
- **Relative frequency table (1.3.A.2).** The proportion of observational units in each category.
- **Proportions, percentages and ratios (1.3.B.1–2).** All give the same information as proportions, and counts and relative frequencies are used to justify claims in context.

## The formulas and self-checks

| Quantity | Formula | Code |
|---|---|---|
| Frequency | *f* = the count in one category | 1.3.A.1 |
| Relative frequency | rf = f ÷ n | 1.3.A.2 |
| Percentage | 100rf = (f ÷ n) × 100 | 1.3.B.1 |
| Self-checks | Σf = n · Σrf = 1 · Σ100rf = 100% | — |

*n* is always the total of the whole table (for a survey, the sample size), never another category's count and never the population size.

:::note amber The digits test
Does the value have **units of measure**? Does **arithmetic on it mean anything**? If not, the variable is categorical however it is written: room number, locker number, ZIP code, a 1/0 code for yes and no.
:::

## Worked lines from the session

**The commute study.** N = 1,842 and n = 120; one row is **one student**. Mode of travel is categorical, journey time quantitative and continuous, number of vehicle changes quantitative and discrete. 43 ÷ 120 = **0.358** is a statistic; the proportion of all 1,842 who come by bus is a parameter, and unknown.

**The hospital survey.** N = 12,400 and n = 300. St Mary's: rf = 84 ÷ 300 = **0.280**, so 100rf = **28.0%**.

| Hospital | St Mary's | Riverside | Northgate | Parkview | Eastwood | Hillcrest | Total |
|---|---|---|---|---|---|---|---|
| *f* | 84 | 71 | 52 | 45 | 30 | 18 | 300 |
| *rf* | 0.280 | 0.237 | 0.173 | 0.150 | 0.100 | 0.060 | 1.000 |
| *100rf* | 28.0% | 23.7% | 17.3% | 15.0% | 10.0% | 6.0% | 100% |

**The gym.** N = 2,300 and n = 180; 54 premium members give rf = 54 ÷ 180 = **0.300**, or **30.0%**, a statistic. Locker number is categorical.

**A justified claim**, in four parts: state the claim · quote the number · say what it does and does not establish · keep it in context. *"St Mary's accounted for more discharged patients than any other single hospital in the sample, at 28.0%, though it still treated fewer than three in ten."*

## Parameter against statistic

| | Parameter | Statistic |
|---|---|---|
| Summarises | the **population** | the **sample** |
| Known? | usually not; nobody measured everyone | yes; you computed it |
| Commute study | proportion of all 1,842 who come by bus | 43 ÷ 120 = 0.358 |
| | mean journey time of all 1,842 | 24.6 minutes, the mean for the 120 |
| Memory hook | **P**opulation → **P**arameter | **S**ample → **S**tatistic |

**N and n are neither**: they are sizes, not summaries of a variable. And "the mean" is neither until you know whose it is: the teacher's mean of all 28 marks in her class is a **parameter**, because she measured everyone.

## Which rule is the question asking for?

| The question says | What is wanted | Rule |
|---|---|---|
| "who is the study about?" | the population, N | whoever the question is about, measured or not |
| "who was measured?" | the sample, n | the subset data came from |
| "what is one row?" | the observational unit | the individual each datum is collected from |
| "categorical or quantitative?" | the variable type | the digits test: units? arithmetic? |
| "discrete or continuous?" | the quantitative type | counted or measured? |
| "parameter or statistic?" | whose summary | of everyone of interest, or of the units measured? |
| "what proportion / percentage?" | a relative frequency | f ÷ n, with n the table total |
| "either of two categories" | a combined share | **add** the two shares |
| "do most …?" | a majority | is the share **above** 50%? |

## The six traps

1. **Digits taken for a quantity.** Room number is categorical: an "average room number" such as 247.6 means nothing. Locker number and a 1/0 code are categorical too.
2. **Calling the sample statistic the parameter.** 0.358 is the proportion of the 120 surveyed; the proportion of all 1,842 is unknown.
3. **The wrong denominator.** St Mary's share is 84 ÷ 300 = 0.280, not 84 ÷ 12,400, and not 84 ÷ another hospital's count.
4. **Largest is not most.** St Mary's, at 28.0%, is the most common hospital, but "most patients came from St Mary's" is false: most means more than half, and exactly 50% is half.
5. **Averaging percentages.** Espresso at 23.0% and tea at 19.0% of the same orders are together **42.0%**, not 21.0%.
6. **Changing the question after seeing the data.** "Why do cyclists take so long?", asked because the results suggested it, breaks 1.1.B.1. It needs a new study with new data.
