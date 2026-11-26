# Session 5 — Definitions and Formula Sheet

**AP Statistics · Twenty-Hour Course · CED Topics 5.3–5.5 · one page to print and keep**

*The examples use the 25 Lincoln High students' distance from school (0.5 to 28 km) and journey time (8 to 68 minutes), with least-squares line ŷ = 8.762 + 2.019x. They also use the café's iced drinks on 10 days (12 to 28 °C) and St Mary's 20 evening shifts.*

## Recalled from Session 4

| Term | Definition | Formula |
|---|---|---|
| Explanatory and response | *x* explains or predicts *y*; *x* across, *y* up | — |
| Form | linear or non-linear; linear means a roughly steady rate of change | — |
| Correlation | strength and direction of the **linear** association; unit-free | −1 ≤ *r* ≤ 1 |
| A high *r* is not linear form | *r* close to −1 or 1 does not necessarily mean a linear model is appropriate (5.2.A.3) | — |
| Sample standard deviations | *sₓ* and *s_y*, divisor *n* − 1 | — |

## The definitions

- **Linear regression model (5.3.A.1).** If the form **appears linear**, a linear equation that uses the explanatory variable *x* to predict the response variable *y*.
- **Predicted value, ŷ (5.3.A.2).** The response the model gives for a particular *x*. It is a prediction, not the observed value: write ŷ, not *y*.
- **Interpolation (5.3.A.4).** Predicting with an *x*-value **within** the interval of *x*-values used to fit the line.
- **Extrapolation (5.3.A.3).** Predicting with an *x*-value **beyond** that interval. The prediction is less reliable the further it is extrapolated; always say that it is an extrapolation.
- **Residual (5.4.A.1).** Observed *y* minus predicted *y*: the vertical distance from the point to the line, in the units of *y*.
- **Sign of a residual (5.4.B.1).** Positive: the model **underpredicts**. Negative: the model **overpredicts**.
- **Residual plot (5.4.C.1–2).** A scatterplot of the residuals against the predicted values or against *x*, with a line at 0, used to judge whether a linear model is appropriate.
- **Randomness or curvature (5.4.C.3–4).** Apparent randomness in a residual plot confirms a linear form: the linear model is appropriate. Curvature suggests the linear model is not the most appropriate.
- **Least-squares regression line, LSRL (5.5.A.1).** The line that minimises the sum of the squared residuals. Found with technology; it always passes through (x̄, ȳ).
- **Coefficients (5.5.B.1).** The slope *b* and *y*-intercept *a*, calculated from a sample: statistics.
- **Slope (5.5.B.2).** The **predicted** increase or decrease in the response for a one-unit increase in the explanatory variable, in context.
- **y-intercept (5.5.B.3).** The **predicted** response when *x* is 0, in context. It has no reasonable meaning when *x* = 0 is beyond the interval of *x*-values, and no logical meaning when it is a negative value for a response that cannot be negative.
- **Coefficient of determination, *r*² (5.5.A.5).** The proportion of the variation in the response variable that is explained by the linear relationship with the explanatory variable.

## The formulas

| Rule | Formula | Code |
|---|---|---|
| The regression line | ŷ = a + bx | 5.3.A.2 |
| Residual | residual = y − ŷ = observed y − predicted y | 5.4.A.1 |
| From a residual back to the individual | actual = predicted + residual | derived |
| Least squares | the one line that makes Σ(y − ŷ)² as small as possible | 5.5.A.1 |
| Point of means, on every LSRL | ȳ = a + b x̄ | 5.5.A.1 |
| Slope from summary statistics | b = r × (s_y ÷ sₓ); slope and *r* always have the same sign | formula sheet |
| Intercept from summary statistics | a = ȳ − b x̄ | formula sheet |
| Coefficient of determination | r² = (r)², a proportion from 0 to 1, usually quoted as a percentage | 5.5.A.5 |

**Rounding.** *a* and *b* to 4 significant figures, keeping at least 2 decimal places (8.762, 2.019, −133.03, 0.4183; exact values as they are, −3.75). Predictions and residuals from the equation as written, to 1 decimal place. *r* and *r*² to 2 decimal places; in *b* = *r*(*s_y* ÷ *sₓ*), carry *r* to 4.

On a TI-84: *x* in L1, *y* in L2, STAT → CALC → LinReg(a+bx), with Stat Diagnostics on. a=8.762237762 and b=2.018751949 become ŷ = 8.762 + 2.019*x*, where ŷ is the predicted journey time in minutes and *x* the distance from school in km.

:::note amber A high r or r² does not show a straight line is right
The café's iced drinks have *r* = 0.96 and *r*² = 0.92, and the residual plot curves. **Look at the residual plot.**
:::

## Worked lines from Lincoln High

| Task | Working | Result |
|---|---|---|
| Point of means | 8.762 + 2.019 × 6.28 = 21.44 | the line passes through **(6.28, 21.44)** |
| Formula-sheet route | *b* = 0.9450 × 13.07 ÷ 6.117; *a* = 21.44 − 2.019 × 6.28 | ***b* = 2.019**, ***a* = 8.76**: the same line |
| Interpolation, 12 km | ŷ = 8.762 + 2.019 × 12 | **33.0 minutes**, inside 0.5 to 28 km |
| Extrapolation, 45 km | ŷ = 8.762 + 2.019 × 45 | **99.6 minutes**, 17 km beyond the data: less reliable |
| Residual, 2.5 km and 33 minutes | ŷ = 13.8; 33 − 13.8 | **+19.2 minutes**: the model underpredicts |
| Residual, 28 km and 68 minutes | ŷ = 65.3; 68 − 65.3 | **+2.7 minutes**: he fits the pattern |
| Back from a residual, 7 km, −4.9 | ŷ = 22.9; 22.9 + (−4.9) | **18.0 minutes**: the model overpredicts |
| Least squares | Σ(residual²) for the Lincoln line | **438.3**, smaller than for any other line; 19.2² ≈ 368 of it |
| *r*² | read from the screen, .8930 | about **89%** |

| Quantity | Model sentence | Lincoln High |
|---|---|---|
| **Slope** | For each additional [unit of *x*], the **predicted** [*y*] increases (decreases) by [*b* and units] | For each additional kilometre from school, the predicted journey time increases by about 2.02 minutes |
| **Intercept** | The **predicted** [*y*] when [*x*] is 0 is [*a*]; then check that 0 is inside the *x*-values and the value is possible | The predicted journey time at 0 km is 8.762 minutes, but no student lives closer than 0.5 km, so it is an extrapolation |
| ***r*²** | About [*r*² as %] of the variation in [*y*] is explained by the linear relationship with [*x*] | About 89% of the variation in journey time is explained by the linear relationship with distance |
| **Residual** | the size in *y*'s units · *more* or *less than predicted* · the individual's *x* | 4.9 minutes less than the line predicts for a student who lives 7 km away |

## Apparent randomness against curvature

| | Lincoln High journeys | The café's iced drinks |
|---|---|---|
| The line | ŷ = 8.762 + 2.019*x*, *r*² = 0.89 | ŷ = −133.03 + 9.885*x*, *r*² = 0.92 |
| The residual plot | a flat band around 0 from 0.5 to 28 km; one large residual, +19.2 | +23 at 12 °C, −14 at 18 °C, +23 at 28 °C |
| What it shows | **apparent randomness** | **curvature** |
| The verdict | the linear model is appropriate | the linear model is not the most appropriate |
| The intercept | 8.762 minutes at 0 km: a small extrapolation | −133.03 drinks at 0 °C: outside 12 to 28 °C **and** impossible |

The café's line even predicts −14.4 iced drinks at 12 °C, **inside** the interval: the problem is the model, not extrapolation. Its one slope, 9.885, hides a rate of about 2.75 drinks per degree from 12 to 16 °C and about 15.5 per degree from 22 to 28 °C.

## Which rule is the question asking for?

| The question says | What is wanted | Rule |
|---|---|---|
| "write the equation" | the line in context | ŷ = *a* + *bx*, ŷ and *x* named, *a* and *b* to 4 significant figures |
| "predict … for *x* = …" | ŷ | substitute; say interpolation or extrapolation |
| "find the residual" | observed − predicted | *y* − ŷ, in *y*'s units, with its sign |
| "residual is …, what was the actual value?" | the individual | actual = predicted + residual |
| "interpret the slope" | predicted change per unit of *x* | model sentence with **predicted** |
| "interpret the intercept" | predicted *y* at *x* = 0 | then the two checks: inside the *x*-values? possible? |
| "interpret *r*²" | share of variation in *y* | "about …% of the variation in … is explained by the linear relationship with …" |
| "is a linear model appropriate?" | the residual plot | randomness: appropriate · curvature: not the most appropriate |
| "only means, SDs and *r* are given" | the formula-sheet route | *b* = *r*(*s_y* ÷ *sₓ*), then *a* = ȳ − *b*x̄ |

## The seven traps

1. **The residual backwards.** Predicted − observed gives −19.2 for the 2.5 km student; observed − predicted gives **+19.2**. For card A, adding 4.9 gives 27.8; the actual time is **18.0**.
2. **Comparing with the mean.** "19.2 minutes longer than average" is wrong: the mean journey is 21.44 minutes, and she took 11.6 more than that. A residual compares with the prediction **for her distance**.
3. **Dropping "predicted" from the slope.** "Each kilometre adds 2.02 minutes" is contradicted by the student 7 km away who took 18 minutes and the one 5 km away who took 22.
4. **Extrapolating without saying so.** 99.6 minutes at 45 km is as easy to compute as 33.0 at 12 km, and much less reliable.
5. **A high *r*² as proof of a good model.** The café's *r*² = 0.92 is right as a statement about variation, and its residual plot still curves.
6. **Squaring the rounded *r*.** 0.95² = 0.90; the screen's *r*² is 0.8930, so about **89%**, not 90%. And 89% is of the **variation** in journey time, not of the students.
7. **Rounding *r* too early in the formula route.** *r* = 0.95 gives *b* = 2.03; *r* = 0.9450 gives **2.019**.
