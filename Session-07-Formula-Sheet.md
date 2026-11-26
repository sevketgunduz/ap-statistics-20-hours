# Session 7 — Definitions and Formula Sheet

**AP Statistics · Twenty-Hour Course · CED Topics 1.12–1.13 · one page to print and keep**

*The examples use Lincoln High's 1,842 students, of whom 651 travel by bus (the parameter, 0.353), St Mary's reminder experiment on next month's 800 outpatients, and Riverside's hand-cream trial on 30 volunteer nurses.*

## Recalled from Sessions 1 and 6

| Term | Definition | Code |
|---|---|---|
| Parameter, statistic | a parameter summarises a population; a statistic summarises a sample | Session 1 |
| Experiment | the researcher imposes treatments | 1.10.C.1 |
| Units, treatments, response | who receives the treatments, what they receive, what is measured | 1.10.C.2–4 |
| Confounding variable, observational study | associated with both the explanatory and the response variable | 1.10.D.5 |
| Random selection | decides how far a generalization reaches | 1.10.E.1–4 |

## The definitions: bias in a sampling method

- **Bias (1.12.A.1).** A systematic error in the sampling procedure that makes a statistic **consistently larger** or **consistently smaller** than the parameter. It is a property of the **method**, not of one sample's miss.
- **Convenience and voluntary response (1.12.A.6, 1.12.A.2).** Nonrandom methods introduce potential bias because they do not use random chance to select the individuals. A convenience sample takes those easiest to reach; **voluntary response bias** may occur when the sample consists entirely of volunteers.
- **Undercoverage bias (1.12.A.3).** The method fails to include part of the population, or makes a part **less likely** to be selected.
- **Nonresponse bias (1.12.A.4).** Some individuals **chosen** for the sample do not respond, and respondents and nonrespondents differ in ways that matter for the study.
- **Response bias (1.12.A.5).** Answers or measurements tend to differ from the true value **in one direction**: confusing or leading questions (**question wording bias**) and self-reported responses.

## The definitions: a well-designed experiment

- **The four elements (1.13.A.1).** **Comparison** of at least two treatment groups, one of which could be a control group; **random assignment** of treatments to units; **replication**; **direct control** of potential extraneous sources of variation.
- **Control group (1.13.A.2).** Units created for comparison; it may receive a different treatment, such as a **placebo** (an inactive substance), or the usual one.
- **Placebo effect (1.13.A.3).** The difference between the average response to a placebo and the average response to no treatment.
- **Single-blind and double-blind (1.13.A.4–5).** Single-blind: the participants do not know their treatment but the team who interact with them do, **or vice versa**. Double-blind: neither knows.
- **Extraneous variable (1.13.A.6).** Known or believed to affect the response, but not an explanatory variable being studied.
- **Random assignment (1.13.A.7).** Creates treatment groups as similar as possible with respect to extraneous variables, **all of them at once**, including those nobody measured.
- **Confounding variable in an experiment (1.13.A.8).** Related to the explanatory variable, so it is difficult to tell which one changed the response; it **travels with the treatment**.
- **Replication (1.13.A.9).** More than one experimental unit is assigned to each treatment.
- **Direct control (1.13.A.10).** Keeping the settings of extraneous variables the same from unit to unit.
- **Purpose of blocking (1.13.B.3).** To separate the variation caused by the blocking variable from the rest, for **more precise comparisons**.
- **Cause and effect (1.13.D.1).** Random assignment allows cause-and-effect conclusions, because the potential for confounding is reduced. A **statistically significant** difference is too large to be explained plausibly by the chance variation of random assignment.
- **Volunteers (1.13.D.2).** Experimental units obtained from volunteers represent only units **similar to those who participated**.

## The formulas

| Rule | Formula | Code |
|---|---|---|
| A sample proportion | estimate = count with the feature ÷ number in the data | 1.12.A |
| Placebo effect | (average response, placebo group) − (average response, no-treatment group) | 1.13.A.3 |
| Treatment's effect beyond the placebo | (average response, treatment) − (average response, placebo) | 1.13.A.3 |

Illustration: averages of 12 (treatment), 9 (placebo) and 6 (no treatment) give a placebo effect of 9 − 6 = 3. With no no-treatment group, there is no placebo effect to measure.

## Lincoln High's four estimates, against 0.353

| Plan | How chosen | Estimate | Bias, and direction |
|---|---|---|---|
| A | random number generator, 120 | 43 ÷ 120 = **0.358** | none: one random sample misses by chance |
| E | first 120 through the main gate | 12 ÷ 120 = **0.100** | undercoverage (and convenience): bus students use the side bus bay; too low |
| F | newsletter link, first 212 replies | 128 ÷ 212 = **0.604** | voluntary response: bus users' parents reply; too high |
| G | 120 chosen at random, phoned at 4:30 pm | 17 ÷ 87 = **0.195** | nonresponse: 33 of 120 did not answer, bus users still travelling; too low |
| Late bus | two wordings, 60 students each | 49 ÷ 60 = **81.7%** against 17 ÷ 60 = **28.3%** | response bias, question wording |

**A bigger sample does not cure bias.** At n = 480 every method clustered more tightly, the biased ones around their own wrong values (the newsletter near 0.580).

## St Mary's reminder experiment, worked

- **Elements.** Comparison: text against no text. Random assignment: a random number generator, inside each block. Replication: 200 patients per treatment in each block. Direct control: same wording, sent at 10 am the day before, same rule for "missed".
- **Why randomize.** In 1,000 completely randomized assignments the text group was 44.5% to 55.0% self-booked, against 87.5% when patients chose.
- **Blinding.** Single-blind: patients know, the receptionists who record arrivals do not.
- **Results (Plan 2, blocked).** Text 38 ÷ 400 = **9.5%** missed; no text 62 ÷ 400 = **15.5%**, statistically significant. So texts **caused** fewer missed appointments, for patients similar to that month's outpatients.
- **Riverside.** Matched pairs: a coin chooses which hand gets the new cream. Double-blind: nurses and specialist both unaware. Cause, for nurses similar to the 30 volunteers.

## Three designs, and what each conclusion reaches

| Design | What is random | Choose it when | Example |
|---|---|---|---|
| Completely randomized (1.13.B.1) | every unit's treatment, no grouping first | no strong extraneous variable is known in advance | Plan 1: 400 of the 800 texted |
| Randomized block (1.13.B.2) | treatments **within** each block; blocks formed deliberately | a known variable is strongly related to the response | Plan 2: blocks by booking method, 200 texted in each |
| Matched pairs (1.13.B.4) | which member of each pair gets which treatment, or the order for one unit | two treatments, and close matching is possible | Riverside's two hands |

| Selected at random? | Assigned at random? | You may conclude |
|---|---|---|
| Yes | Yes | cause, for the whole population sampled |
| No | Yes | cause, for units similar to those in the study: St Mary's, Riverside |
| Yes | No | an association, for the population sampled |
| No | No | an association, for units similar to those in the study |

:::note amber One element per job
Direct control fixes what it can. Blocking separates one known variable, for **precision**. Random assignment balances everything else, and it is **the only element to cite for cause**.
:::

## Which term is the question asking for?

| The question says | The term |
|---|---|
| "chosen by random number", then "did not reply" or "could not be reached" | nonresponse bias |
| "anyone could reply", "phone in", "link", "volunteers" | voluntary response bias |
| part of the population "never on the list" or "less likely to be picked" | undercoverage bias |
| a leading question, a self-report, a measuring device that reads one way | response bias |
| "easiest to reach", "whoever walked past" | convenience sample |
| treatments given by day, place or choice | confounding variable in an experiment |
| "can we conclude that … causes …?" | cite random assignment and a statistically significant difference |
| "to whom does the conclusion apply?" | random selection, or units similar to the volunteers |
| "why block?" or "justify the design" | name the variable, its link to the response, and precision |

## The traps

1. **"Biased" with no mechanism or direction.** "It's biased because it's not random" earns nothing; "undercoverage: bus students use the side bus bay, so the estimate is too low" earns the marks.
2. **More data to cure bias.** 212 newsletter replies gave 0.604 against the true 0.353; Plan A's 120 random students gave 0.358.
3. **Nonresponse called voluntary response.** Plan G's 33 missing students were chosen first, by random number: chosen then lost is nonresponse.
4. **Citing blocking, blinding or a placebo for cause.** The reason is random assignment.
5. **"Blocking is more random."** Both plans assign every patient by random number; Plan 2 is more **precise**, not more random.
6. **A placebo group measures the placebo effect.** Only against a no-treatment group: Riverside has no untreated hand.
7. **Not significant read as no effect.** 58 ÷ 400 = 14.5% against 15.5% would not have shown that texts do nothing.
8. **Generalising past the units.** "All nurses" or "all hospitals": the conclusion reaches units similar to those in the study.
9. **Direct control confused with a control group.** Direct control keeps extraneous variables the same; a control group is part of comparison.
