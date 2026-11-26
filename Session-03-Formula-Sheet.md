# Session 3 — Definitions and Formula Sheet

**AP Statistics · Twenty-Hour Course · CED Topics 1.7–1.9 · one page to print and keep**

*The examples use 25 Lincoln High journey times (8 to 68 minutes), the waiting times at St Mary's (84 patients) and Riverside (71 patients), the Central and Westside library branches, and the café's midday temperatures.*

## Recalled from Session 2

| Term | Definition | Formula |
|---|---|---|
| Description | shape, centre, variability and unusual features, in context | — |
| Skewed right / left | the right / left tail is longer; named for the tail | — |
| Unimodal, bimodal, uniform | one main peak, two prominent peaks, no prominent peak | — |
| Outlier, gap, cluster | unusually far from the rest; a region with no data; a concentration of values | — |
| Middle value | the centre of the ordered values | position (n + 1) ÷ 2 |

## The definitions

- **Mean and median (1.7.A.1–3).** The two measures of centre. The mean is the sum of the values divided by their number. The median is the middle of the **ordered** data: the middle value when *n* is odd, the mean of the two middle values when *n* is even.
- **Minimum and maximum (1.7.A.4).** The smallest and largest values.
- **Quartiles (1.7.A.5).** Q1 is the median of the lower half and Q3 of the upper half; about 25% of values are at or below Q1 and about 75% at or below Q3, so they bound the middle 50%. The median is Q2.
- **pth percentile (1.7.A.6).** The value with p% of the data **less than or equal to** it. Q1 and Q3 are the 25th and 75th.
- **Range, IQR, standard deviation (1.7.B.1–4).** The three measures of variability. The standard deviation *s* is a typical distance of the values from their mean; its square, *s*², is the sample variance.
- **Changing units (1.7.C.1).** Changing the units of measurement changes the calculated statistics, by the rules below.
- **Outlier rules (1.7.D.1).** Two frequently used methods, both examinable: more than 1.5 × IQR beyond a quartile, or more than 2 standard deviations from the mean.
- **Five-number summary and boxplot (1.8.A.1–2).** Minimum, Q1, median, Q3, maximum. A boxplot draws it: a box from Q1 to Q3 with a line at the median, whiskers to the most extreme values that are **not** outliers, and each outlier marked separately.
- **Resistant statistic (1.7.F.1).** One that outliers do not greatly affect, if at all.
- **Mean, median and shape (1.8.B.1).** Roughly symmetric: mean and median close. Skewed right: mean usually larger than median. Skewed left: mean usually smaller.
- **Comparing distributions (1.7.E.1, 1.9.A–C).** Summaries and graphs compare centre, variability, shape and outliers of two or more independent samples, and justify claims in context.
- **z-score (1.9.D.1–2, 1.9.E.1).** The number of standard deviations a value lies above (positive) or below (negative) the mean. It has no units, so it compares relative positions within a distribution or **between** distributions.

:::note amber The quartile convention for this course
Q1 is the median of the lower half and Q3 of the upper half. **When n is odd, the median belongs to neither half** (TI-84 1-Var Stats). Use it every time and show your working.
:::

## The formulas

| Rule | Formula | Code |
|---|---|---|
| Mean | x̄ = Σ xᵢ ÷ n | 1.7.A.2 |
| Percentile of a value | p = (number of values ≤ it) ÷ n × 100 | 1.7.A.6 |
| Range | maximum − minimum | 1.7.B.2 |
| Interquartile range | IQR = Q3 − Q1 | 1.7.B.3 |
| Sample standard deviation, divisor *n* − 1 | s = √[ Σ(xᵢ − x̄)² ÷ (n − 1) ] | 1.7.B.4 |
| 1.5 × IQR rule ("fences", the course's word, not the CED's) | Q1 − 1.5 × IQR and Q3 + 1.5 × IQR | 1.7.D.1.i |
| 2 SD rule | x̄ − 2s and x̄ + 2s | 1.7.D.1.ii |
| New units: new = a + b × old | centre and position: a + b × (old value); spread: b × (old value) | 1.7.C.1 |
| z-score (use x̄ and *s* when μ and σ are unknown) | z = (x − μ) ÷ σ | 1.9.D.1–2 |
| The value with a given z | x = μ + zσ | 1.9.D.1 |

A value exactly on a cut-off is **not** an outlier: both rules say *more than*. The deviations xᵢ − x̄ always total 0.

## Worked lines from the session

**The 25 journey times.** Mean 536 ÷ 25 = **21.44 minutes**; median the 13th value, **18**; halves of 12, so Q1 = (12 + 13) ÷ 2 = **12.5** and Q3 = (25 + 27) ÷ 2 = **26**. Five-number summary **8, 12.5, 18, 26, 68**. Range 68 − 8 = **60**; IQR 26 − 12.5 = **13.5 minutes**. 21 of the 25 are at most 30, and 21 ÷ 25 = 84%, so 30 minutes is the **84th percentile**.

**s by hand.** For 10, 14, 18, 22, 36: x̄ = 20; squared deviations total 400; s² = 400 ÷ 4 = **100**; s = **10 minutes**. All 25 by calculator (*Sx*): s = **13.07 minutes**, s² = 170.76 minutes².

**Outliers.** 1.5 × 13.5 = 20.25; fences 12.5 − 20.25 = **−7.75** and 26 + 20.25 = **46.25**, so 68 is an outlier and 42 is not. By the 2 SD rule, 21.44 ± 2(13.07) gives −4.70 to 47.58: 68 again. The boxplot's upper whisker ends at **42**.

**Changing units.** In hours: mean 21.44 ÷ 60 = 0.357 h, s 13.07 ÷ 60 = 0.218 h. Minus 3 minutes from every journey: mean 18.44, s still 13.07. Café temperatures, F = 1.8C + 32: mean 1.8(18.0) + 32 = **64.4 °F**, s 1.8(4.714) = **8.49 °F**.

**z-scores.** St Mary's wait of 62: (62 − 37.1) ÷ 16.3 = **1.53**. Riverside wait of 41: (41 − 26.0) ÷ 7.4 = **2.03**. The shorter wait is the more unusual one for its hospital.

**A comparison.** *"The median wait at St Mary's (34 minutes) is longer than at Riverside (26 minutes). Waits at St Mary's are more variable: IQR 19.5 minutes against 10. St Mary's is skewed right (mean 37.1 above median 34), Riverside roughly symmetric (mean and median both 26). St Mary's has three high outliers, at 75, 88 and 97 minutes; Riverside has none."* Claim supported positionally: Riverside's Q3 (31) is below St Mary's median (34). What it does not show is **why**.

## Resistant against nonresistant

| | Resistant | Nonresistant |
|---|---|---|
| Centre | median | mean |
| Spread | IQR | standard deviation, range |
| Depends on | which value is in which position | the size of every value |
| 68 → 118 | median stays 18, IQR stays 13.5 | mean 21.44 → 23.44, s 13.07 → 21.56, range 60 → 110 |
| Report when | strong skew or outliers (in either group, when comparing) | roughly symmetric, no outliers |

| Display | Can compare |
|---|---|
| Dotplots, histograms, back-to-back stemplots | centre, variability, shape, outliers, **clusters and gaps** |
| Boxplots | centre, variability, outliers, skewness or symmetry, but **not** clusters or gaps |

| Change to every value | Centre and position | Spread |
|---|---|---|
| Add or subtract a constant | shift by that constant | **unchanged** |
| Multiply or divide by a positive constant | multiplied or divided by it | multiplied or divided by it |

## Which rule is the question asking for?

| The question says | What is wanted | Rule |
|---|---|---|
| "typical", strong skew or outliers | a resistant centre and spread | median and IQR |
| "typical", roughly symmetric | centre and spread using every value | mean and *s* |
| "what percentile is …?" | a position | values ≤ it, ÷ n |
| "use the 1.5 × IQR rule" | fences | Q1 − 1.5 × IQR, Q3 + 1.5 × IQR |
| "more than 2 standard deviations" | the other rule | x̄ ± 2s |
| "converted to hours", "°C to °F" | new summaries | centre: a + b × old; spread: b × old |
| "more unusual for its own group" | relative position | z = (x − mean) ÷ SD |
| "compare" | a relationship | centre, variability, shape, outliers, a comparative word in every sentence |
| "is it skewed?" from a table | evidence | mean against median; Q1 → median against median → Q3 |

## The eight traps

1. **The median put in both halves.** Q1 = 13 and Q3 = 25 instead of 12.5 and 26.
2. **Percentile slips.** 30 minutes is the 84th percentile, not the 80th (the 30 itself left out), the 21st (its position) or the 44th (30 ÷ 68).
3. **s with the wrong divisor, or no root.** For 8, 12, 15, 20, 30: dividing by *n* gives 7.59, stopping at the variance gives 72; s = √72 = 8.49.
4. **A whisker to the fence or to the outlier.** The whisker ends at 42, a data value: not at 46.25, not at 68.
5. **Adding the constant to a measure of spread.** In °F the standard deviation is 8.49, not 40.49.
6. **Two descriptions instead of a comparison.** "St Mary's has a median of 34 … Riverside has a median of 26" earns no comparison mark.
7. **"It is right-skewed" with no evidence.** Quote the comparison: mean 37.1 above median 34, or Q1 → median (8.5) shorter than median → Q3 (11).
8. **Comparing standard deviations when there is an outlier.** Westside's s of 17.2 against Central's 11.0 comes from one 96-hour member; the IQRs, 17 and 16, are almost equal.
