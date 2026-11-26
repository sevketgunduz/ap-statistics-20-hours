# Session 2 — Definitions and Formula Sheet

**AP Statistics · Twenty-Hour Course · CED Topics 1.4–1.6 · one page to print and keep**

*The examples use the hospital network's 300 surveyed patients (and the 200 it surveyed the year before), 25 Lincoln High journey times from 8 to 68 minutes, and the café's drinks sold per hour over 20 opening hours.*

## Recalled from Session 1

| Term | Definition | Formula |
|---|---|---|
| Frequency | the count in one category | *f* |
| Relative frequency | the proportion in one category; *n* is the table total | rf = f ÷ n |
| Percentage | the same proportion out of 100 | 100rf = (f ÷ n) × 100 |
| In context | naming the variable, its units and the individuals | — |
| "Most" | more than half; the largest category is not automatically most | share > 50% |

## The definitions

- **Bar chart, or bar graph (1.4.A.1).** One bar per category of a categorical variable; its height or length is the frequency or the relative frequency. The bars do not touch.
- **Pie chart (1.4.A.2).** One slice per category; each slice's area, as a fraction of the whole, is its relative frequency, so the slices total 1, or 100% of the area. The slices must be parts of **one whole**.
- **Comparing data sets (1.4.C.1).** Tables, bar charts and pie charts compare two or more data sets on the same categorical variable. With different totals, compare **relative frequencies**, never counts.
- **Distribution (1.5.A.1).** Which values a quantitative variable takes, and how often. Histograms, stem-and-leaf plots and dotplots all show it and keep the natural ordering of the values.
- **Dotplot (1.5.A.4).** One dot per value at its place on the axis; nearly identical values stack.
- **Stem-and-leaf plot (1.5.A.3).** Each value splits into a stem (the leading digit or digits) and a leaf (usually the next digit), both ordered smallest to largest. Every stem between the smallest and the largest is written, even when it has no leaves.
- **Histogram (1.5.A.2).** Values grouped into ordered, equal-width intervals called **bins**; each bar's height is the frequency or relative frequency in its bin. Bars touch. Altering the bin width can change its appearance.
- **A description (1.6.A.1).** **Shape, centre, variability (spread)** and any **unusual features**, in context. All four, every time.
- **Skewed right / skewed left / approximately symmetric (1.6.A.2).** The right tail (toward larger values) is longer / the left tail (toward smaller values) is longer / the left half roughly mirrors the right.
- **Unimodal / bimodal / approximately uniform (1.6.A.3).** One main peak / two prominent peaks / all frequencies about the same, with no prominent peak.
- **Outlier, gap, cluster (1.6.A.4–6).** An outlier is unusually small or large relative to the rest; a gap is a region with no observed data; a cluster is a concentration of values, usually separated by gaps.
- **Justifying a claim (1.4.B.1, 1.6.B.1).** Graphs of a variable reveal information that justifies claims in context: state the claim · quote the number · say what it does and does not establish · keep it in context.

## The formulas

| Rule | Formula | Code |
|---|---|---|
| Bar height, or histogram bar height | *f* or *rf* (in that bin) | 1.4.A.1, 1.5.A.2 |
| Pie slice angle | (f ÷ n) × 360°, worked from f ÷ n, not a rounded *rf* | 1.4.A.2 |
| Pie slice share of the area | 100rf | 1.4.A.2 |
| Bin width, when the number of bins is fixed | (max − min) ÷ number of bins; a working rule, not the CED's | — |
| Middle value of *n* ordered values | position (n + 1) ÷ 2; when *n* is even, halfway between the (n ÷ 2)th and (n ÷ 2 + 1)th | 1.6.A.1 |
| Self-checks | Σf = n · Σrf = 1 · angles total 360° · bin frequencies total *n* | — |

Bins are written "10 – under 20": a value exactly on a boundary goes in the **upper** bin.

## Worked lines from the session

**Hospital slice angles.** St Mary's: 84 ÷ 300 × 360 = **100.8°**, a slice of 28.0%.

| Hospital | St Mary's | Riverside | Northgate | Parkview | Eastwood | Hillcrest | Total |
|---|---|---|---|---|---|---|---|
| *f* | 84 | 71 | 52 | 45 | 30 | 18 | 300 |
| Angle | 100.8° | 85.2° | 62.4° | 54.0° | 36.0° | 21.6° | 360.0° |

**Different totals.** Last year St Mary's had 70 of 200 surveyed patients, **35.0%**; this year 84 of 300, **28.0%**. The count went up and the share went **down**.

**The journey-time histogram.** Width (68 − 8) ÷ 6 = **10**; starting at 0, below the minimum of 8, it takes seven bins. The bin "10 – under 20" has height 12, or 12 ÷ 25 = **0.480**. The 50 – under 60 bin is empty, so there is a space there.

**The description, all four components.** *"The distribution of journey times for these 25 students is skewed right and unimodal, with one main peak between 10 and 20 minutes. The centre is about 18 minutes (the 13th value, at (25 + 1) ÷ 2 = 13). Journey times range from 8 to 68 minutes. There is an outlier at 68 minutes, separated from the rest by a gap between 42 and 68."*

**A claim checked.** "We usually sell over 30 drinks an hour" is not supported: the café's centre is about 24 drinks per hour, and only 4 of the 20 hours (20%) sold more than 30.

## Bar chart against histogram

| | Bar chart | Histogram |
|---|---|---|
| Variable | categorical | quantitative |
| One bar per | category | bin (an interval of values) |
| Bars | apart: categories are separate | touch: the axis is a number line |
| Order of the bars | not fixed by the CED | the natural order of the values |
| Has a shape (skew, peaks)? | no | yes |

**The trade-off between quantitative displays.** A dotplot and a stem-and-leaf plot keep every value, so 68 can be read off exactly, but they become unreadable when *n* is large. A histogram gives up the individual values for a clearer shape, at any *n*.

:::note amber Skew is named for the tail, not the bulk
Put a finger on the long thin tail and say its direction out loud. The bulk always sits on the opposite side: journey times, bulk between 10 and 20 minutes and tail out to 68, are skewed **right**.
:::

## Which rule is the question asking for?

| The question says | What is wanted | Display or rule |
|---|---|---|
| "share of the whole", "more than half?" | part to whole | pie chart, or 100rf |
| "how many more … than …?" (two categories) | a comparison of categories | bar chart: the eye judges length well |
| "compare this year with last", different totals | a fair comparison | relative frequencies, never counts |
| "the exact value", "the longest" | an individual value | dotplot or stem-and-leaf plot |
| "the overall shape" | shape | histogram |
| "a value far from the rest?" | outliers and gaps | dotplot or stem-and-leaf plot |
| "describe the distribution" | four components | shape, centre, variability, unusual features, in context |
| "is the claim supported?" | a justification | count the values from the display; quote the number |

## The eight traps

1. **Skew named for the bulk.** A tail stretching toward small values is skewed **left**, wherever the tall bars are.
2. **Comparing counts across different totals.** St Mary's 84 is more than 70, yet its share fell from 35.0% to 28.0%.
3. **The angle from a rounded relative frequency.** 0.237 × 360 gives 85.3°; the angle is 71 ÷ 300 × 360 = 85.2°.
4. **Dropping an empty stem.** The blank `5 |` row is the gap between 42 and 68; skip it and the gap disappears.
5. **Bar-chart bars that touch, histogram bars that don't.** Touching bars mean a number line; the only space in a histogram is an empty bin.
6. **Describing shape and centre, then stopping.** All four components, every time.
7. **No context.** "Skewed right with an outlier" loses the interpretation mark: name the variable, its units and the individuals.
8. **A claim built on the tail.** "A typical journey takes about half an hour" fails: the centre is about 18 minutes, and only five of the 25 journeys took 30 minutes or more.
