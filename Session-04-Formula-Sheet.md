# Session 4 — Definitions and Formula Sheet

**AP Statistics · Twenty-Hour Course · CED Topics 5.1, 5.2 · one page to print and keep**

*The examples use the 25 Lincoln High students' distance from school (0.5 to 28 km) and journey time (8 to 68 minutes). They also use St Mary's 20 evening shifts, the café's 10 days of temperature and drinks sold, and the library's 35 Central branch members.*

## Recalled from Session 3

| Term | Definition | Formula |
|---|---|---|
| Sample standard deviation | the typical distance of the values from their mean, divisor *n* − 1 | *s* |
| z-score | how many standard deviations a value is above (+) or below (−) the mean | z = (*x* − x̄) ÷ *s* |
| 1.5 × IQR rule | flags an outlier in **one** variable | fences Q1 − 1.5 × IQR and Q3 + 1.5 × IQR |
| Changing units | adding or multiplying by a positive constant moves the mean and stretches *s* by the same amount | z-scores unchanged |

## The definitions

- **Bivariate quantitative data (5.1.A.1).** Ordered pairs: the values of two quantitative variables recorded on the **same individuals**. Two lists from different individuals are not bivariate data.
- **Explanatory variable (5.1.A.2).** The variable whose values are used to explain or predict the other; it goes on the **x-axis**. Explanatory names a role in the question, not a proven cause.
- **Response variable (5.1.A.2).** The variable being explained or predicted; it goes on the **y-axis**.
- **Scatterplot (5.1.A).** One point per individual: explanatory across, response up, each axis labelled with the variable **and its units**. The individuals need not be people.
- **Describing an association (5.1.B.1).** Form, direction, strength and unusual features, every one **in context**. This course takes them in the order the eye finds them: direction, unusual features, form, strength.
- **Direction (5.1.B.3).** Positive: as the explanatory variable increases, the response **tends to** increase. Negative: it tends to decrease.
- **Unusual features (5.1.B.5).** Clusters of points, or points that **don't fit the general pattern**, judged against the pattern, not against either variable on its own.
- **Form (5.1.B.2).** Linear or non-linear. The evidence for linear is that the response changes at a **roughly steady rate** across the whole range of *x*.
- **Strength (5.1.B.4).** How closely the points follow the pattern: strong, moderate or weak. Strength is not steepness.
- **Scatterplot as evidence (5.1.C.1).** State the claim · quote what the plot shows, with numbers · say what it does and does not establish · keep it in context.
- **Correlation coefficient, *r* (5.2.A.1).** A number that summarises the **strength and direction of the linear association** between two quantitative variables. Found with technology (5.5.A.4).
- **Confounding variable (1.10.D.5, taught in Session 6).** A variable associated with **both** the explanatory and the response variable, which offers another explanation for the association.

## The formulas

| Rule | Formula | Code |
|---|---|---|
| Correlation, as the exam formula sheet prints it | r = (1 ÷ (n − 1)) × Σ [ (xᵢ − x̄) ÷ sₓ ] × [ (yᵢ − ȳ) ÷ s_y ] | formula sheet |
| The same, in z-scores | r = (1 ÷ (n − 1)) Σ zₓ z_y | 5.2.A.1 |
| The bound | −1 ≤ *r* ≤ 1, inclusive, always | 5.2.A.1 |
| Direction | the sign of *r* | 5.2.A.1 |
| Strength | how close *r* is to −1 or 1; −0.93 is stronger than 0.78 | 5.2.A.2 |
| *r* = 0 | **no linear** association, not no association | 5.2.A.2 |
| *r* = −1 or 1 | a perfect linear association: every point exactly on a line | 5.2.A.2 |
| Unit-free | changing units leaves *r* exactly as it was | 5.2.A.1 |
| Strength guide, a course rule, **not** the CED's | \|*r*\| about 0.8 or more strong · about 0.5 to 0.8 moderate · below about 0.5 weak | course |

On a TI-84: *x* in L1, *y* in L2, then STAT → CALC → LinReg(a+bx). If *r* is missing, turn on Stat Diagnostics.

:::note amber Look at the scatterplot before you trust r
*r* measures the strength and direction of a **linear** association only. An *r* near 0 can hide a strong curve, and an *r* near 1 can belong to a curve. Plot first, guide second, every time.
:::

## Worked lines from the session

**Describing Lincoln High.** *"There is a strong, positive, linear association between distance from school and journey time for these 25 students: students who live further from school tend to have longer journeys. One student does not fit the pattern: she lives 2.5 km away but took 33 minutes, while the other three students living 2 to 3 km away took 12 to 14 minutes."* Technology gives **r = 0.95**.

**r by hand, five students.** Distances 1, 3, 7, 5, 14 km (x̄ = 6, *s* = 5); times 10, 14, 18, 22, 36 minutes (ȳ = 20, *s* = 10).

| km | z for distance | min | z for time | product |
|---|---|---|---|---|
| 1 | −1.0 | 10 | −1.0 | +1.00 |
| 3 | −0.6 | 14 | −0.6 | +0.36 |
| 7 | +0.2 | 18 | −0.2 | −0.04 |
| 5 | −0.2 | 22 | +0.2 | −0.04 |
| 14 | +1.6 | 36 | +1.6 | +2.56 |

Total 3.84, so *r* = 3.84 ÷ (5 − 1) = **0.96**. Above or below the mean on both variables gives a positive product; above on one and below on the other gives a negative one.

**Unit-free.** In miles and hours the journeys still have **r = 0.95**: every z-score is unchanged.

**Justifying a claim.** All **4** students living more than 10 km away took at least 30 minutes; of the **21** within 10 km, only **1** did. Supported for these 25 students; 4 students are too few to be sure about the whole school.

**Strength from the guide.** St Mary's doctors on duty and mean wait, *r* = 0.68: **moderate**, and the plot agrees (shifts with 5 doctors ranged from 28 to 38 minutes).

## Outlier in one variable against off the pattern

| | Outlier (Session 3) | Unusual in a scatterplot |
|---|---|---|
| Judged against | one variable at a time | the pattern of the other points |
| The test | outside the 1.5 × IQR fences | does the point fit the general pattern? |
| The 28 km, 68-minute student | an outlier for **both** distance and time | **fits** the pattern |
| The 2.5 km, 33-minute student | inside **all four** fences | the one point that does **not** fit |

The fences: distance −6.0 and 16.0 km; time −7.75 and 46.25 minutes. A cluster is a group, and a description says so rather than calling its members outliers.

## Which rule is the question asking for?

| The question says | What is wanted | Rule |
|---|---|---|
| "which variable goes on the x-axis?" | explanatory and response | the variable that explains or predicts goes across |
| "describe the association" | four features | direction, unusual features, form, strength, **in context**, with "tend to" |
| "is any point unusual?" | off the pattern | judge against the pattern, not either axis |
| "is the form linear?" | the scatterplot | a roughly steady rate of change; never *r* alone |
| "interpret *r*" | strength and direction of the **linear** association | sign for direction, closeness to −1 or 1 for strength |
| "find *r* from the data" | z-scores | multiply each pair's z-scores, add, divide by *n* − 1 |
| "what happens to *r* if the units change?" | nothing | *r* is unit-free |
| "does the plot support the claim?" | evidence | claim · numbers · what it does and does not establish · context |
| "does *x* cause *y*?" | no, from an association | correlation does not necessarily imply causation; name a confounding variable linked to **both** |

## The six traps

1. **Calling the 68-minute journey unusual.** It is an outlier for time but fits the pattern; the unusual student is the 2.5 km, 33-minute one.
2. **"It's linear because it's a line."** The course description names this error. The evidence is a roughly steady rate: journey time rises by about the same amount for each extra kilometre.
3. **Reading *r* = 0 as no relationship.** The café's total drinks have *r* = −0.01, yet a strong U-shape: 257 on the coldest day, 181 at 21 °C, 259 on the hottest.
4. **Reading a high *r* as linear form.** The café's iced drinks have *r* = 0.96, and the points curve upwards.
5. **Reading correlation as causation.** St Mary's shifts with more doctors had longer waits (*r* = 0.68). Patients arriving is associated with doctors (*r* = 0.93) and with waits (*r* = 0.88): busy evenings get more doctors **and** longer waits.
6. **Dividing by *n*, or trusting *r* without the plot.** Dividing the five students' 3.84 by 5 gives 0.768, not 0.96. The library's *r* = 0.40 is not "weak": most members follow a strong positive pattern, and a cluster of five (49 to 56 hours, 2 to 6 items) pulls *r* down.
