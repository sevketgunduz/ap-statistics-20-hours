# Session 6 — Definitions and Formula Sheet

**AP Statistics · Twenty-Hour Course · CED Topics 1.10, 1.11 · one page to print and keep**

*The examples use Lincoln High's roll of 1,842 students (846 Town, 702 Suburbs, 294 Villages; 72 tutor groups) and its five sampling plans. They also use St Mary's 400 outpatients, selected at random from last year's 9,600.*

## Recalled from Sessions 1 and 4

| Term | Definition | Example |
|---|---|---|
| Parameter | a number that summarises a **population** | the proportion of all 1,842 students who travel mainly by bus |
| Statistic | a number that summarises a **sample** | 43 out of 120 |
| Investigative question | has a defined purpose, is not changed after seeing the results, and can be answered with data that can be collected (1.1.B) | — |
| Explanatory and response | the variable that explains, and the variable explained | signing up for reminders; missing the appointment |

## The definitions: questions and study types

- **First component (1.10.A.1).** Guides the data collection: the **variable or variables of interest**, named completely enough to be collected. "Time" or "areas" is not a variable.
- **Second component (1.10.A.2).** Guides the analysis: the **parameter**, and either a **test** with the direction of the alternative (not equal to, greater than, less than, associated / not independent) or an **interval** to estimate it within a range of values.
- **Third component (1.10.A.3).** The **population** the conclusions apply to, stated as exactly as the question allows, and, only for an experiment that uses random assignment, a **cause-and-effect** conclusion.
- **Census (1.10.B.1).** Information recorded from **all** individuals in a population. A summary from a census is a parameter.
- **Experiment (1.10.C.1).** The researcher **assigns treatments** to experimental units. With random assignment, a random mechanism allocates the treatments.
- **Experimental unit (1.10.C.2).** The unit a treatment is assigned to; *subjects* or *participants* when they are people. It need not be a person.
- **Factor and levels (1.10.C.3).** The explanatory variable imposed, and its categories.
- **Treatments (1.10.C.3).** The levels; with more than one factor, the **combinations** of their levels.
- **Response variable (1.10.C.4).** The outcome measured on each unit **after** the treatment.
- **Observational study (1.10.D.1).** Treatments are **not imposed**; the values of the variables are recorded.
- **Prospective study (1.10.D.2).** Units selected at a point in time; data gathered then **and into the future**.
- **Retrospective study (1.10.D.3).** Units selected at a point in time; data gathered **from the past**.
- **Survey (1.10.D.4).** An observational study collecting data from people with a **standard set of questions**.
- **Confounding variable (1.10.D.5).** In an observational study, a variable that offers an alternative explanation for the relationship between the explanatory and response variables. It must be associated with **both**.

## The definitions: random samples

- **Random sample (1.10.E.1).** Every unit selected from the population by a **random mechanism**, such as a random number generator.
- **Not a random sample (1.10.E.3).** Units **chosen deliberately**, or units that **volunteer themselves**.
- **Generalising (1.10.E.2, 1.10.E.4).** A random sample generalises to the **entire population it was drawn from**; a non-random one only to individuals **similar** to those in the study.
- **Without and with replacement (1.11.A.1–2).** Without: a unit can be chosen **only once**. With: it is returned and can be chosen again.
- **Simple random sample, SRS (1.11.A.3).** **Every sample of size *n*** has the same chance of being selected.
- **Stratified random sample (1.11.A.4).** Split **all** individuals into non-overlapping **strata** by a shared attribute; take an SRS **inside every stratum**; combine.
- **Cluster random sample (1.11.A.5).** Split into **clusters**, ideally each mirroring the population; take an SRS **of clusters**; collect data from **everyone** in the chosen clusters.
- **Systematic random sample (1.11.A.6).** A **random start**, then a **fixed interval**.
- **Choosing a method (1.11.B.1).** Each method has characteristics that make it more appropriate depending on the question. A justification names the characteristic **and** connects it to the question.

## What each design lets you conclude

| Selected at random? | Treatments imposed at random? | You may conclude | St Mary's or Lincoln High |
|---|---|---|---|
| Yes | No | an **association**, generalised to the population sampled | the records: 400 of 9,600, generalised to all 9,600 |
| No | Yes | **cause and effect**, for units similar to those in the study | the reminder experiment on next month's patients |
| No | No | an association, for individuals similar to those in the study | Plan E, the first 120 at the main gate |

:::note amber Random selection lets you generalise. Random assignment lets you conclude cause.
A random sample, a large sample and even a census cannot remove a confounding variable: the patients still chose whether to sign up.
:::

## The counts

| Rule | How | Example |
|---|---|---|
| Treatments with two or more factors | multiply the numbers of levels | method (text, phone call) × timing (1 day, 3 days) = 2 × 2 = **4** |
| Size of a systematic sample | population ÷ interval | 1,842 ÷ 15 = 122.8: **122 or 123** students |
| Possible systematic samples | the interval *k* | every 15th: only **15** samples, each student a 1 in 15 chance |
| Strata in proportion (a choice, not a requirement) | stratum ÷ population × *n* | 846 ÷ 1,842 × 120 = 55.1 → **55** Town, 46 Suburbs, 19 Villages |
| A conditional percentage | cell ÷ group total | signed up: 12 ÷ 160 = **7.5%** missed; not signed up: 48 ÷ 240 = **20.0%** |

**Lincoln High's five plans.** A: 120 different numbers from 0001 to 1842, repeats ignored: **simple random sample**, without replacement. B: 55 Town, 46 Suburbs, 19 Villages: **stratified random sample**. C: every student in 5 of the 72 tutor groups: **cluster random sample**. D: a random start from 1 to 15, then every 15th: **systematic random sample**. E: the first 120 at the main gate: **not a random sample**.

**St Mary's confounding variable.** Booking method is associated with signing up (self-booked 70.0% against hospital-booked 10.0%) **and** with missing (5.0% against 25.0%), so the records cannot show that reminders caused the difference.

## Stratified against cluster

| | Stratified random sample | Cluster random sample |
|---|---|---|
| Who is taken | **some** from **every** group | **everyone** from **some** groups |
| A good group is | alike inside (homogeneous) | a small copy of the population |
| Lincoln High | Plan B: home areas, 55 of 846 Town students | Plan C: 5 tutor groups; 67 of the 72 contribute nobody |
| Cite it when | the variable differs **between** groups: every group guaranteed, less variation from sample to sample, separate estimates per group | individuals come in natural groups that each mirror the population: cheaper and quicker |
| It fails when | the strata are not known for everyone before sampling | the clusters differ from one another and miss whole parts of the population |

## Which rule is the question asking for?

| The question says | What is wanted | Rule |
|---|---|---|
| "give the components of the question" | three components | variables · parameter and test or interval · population and type of conclusion |
| "greater than", "different from", "less than" | a test | the direction is the word in the question |
| "between what values" | an interval | estimate the parameter within a range |
| "experiment or observational study?" | the one test | did the researcher **impose** the treatment? |
| "which kind of observational study?" | when the data come from | then and into the future: prospective · the past: retrospective · standard questions to people: survey |
| "how many treatments?" | combinations | multiply the numbers of levels |
| "is … a confounding variable?" | two links | associated with the explanatory **and** the response variable |
| "name the sampling method" | the method in full | simple random · stratified random · cluster random · systematic random |
| "is it random?" | a random mechanism | chosen deliberately or volunteers: not random |
| "to whom can the results be generalised?" | how the units were selected | random: the population sampled · not random: individuals similar to those in the study |
| "can we conclude cause?" | how treatments were given | only with random assignment in an experiment |

## The seven traps

1. **Stratified and cluster swapped.** Plan C is not "stratified by tutor group": no student came from 67 of the 72 groups. Plan B is not "cluster by area": it took 55 of 846 Town students, not all of them.
2. **"Random sample" without the method.** The course description's scoring rejects it; name the method in full.
3. **Random selection taken for random assignment.** St Mary's 400 were chosen at random, so the association (7.5% against 20.0%) generalises to all 9,600; the patients chose the reminders, so it is not evidence of cause.
4. **Experiment or not, judged by the wrong thing.** Comparing two groups does not make an experiment (Oakfield's maths club); volunteers can be in an experiment (the reading challenge); following people forward does not make one (the library's 200 January joiners).
5. **"Nobody chose who arrives first, so the gate sample is random."** No random mechanism chose them: the results reach only students similar to those who arrive first at the main gate.
6. **A confounding variable linked to one variable only.** "Richer people spend more" names a link to the response alone and earns half; name the link to the explanatory variable too.
7. **Equal chance for every individual taken as an SRS.** Plan D gives every student a 1 in 15 chance but allows only 15 different samples.
