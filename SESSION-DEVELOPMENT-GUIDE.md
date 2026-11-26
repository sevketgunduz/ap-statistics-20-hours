# Developing the next session

How Sessions 5–20 are made, so that each one comes out the same as the last. **STANDARDS.md is the contract** and wins wherever this guide and it disagree. This guide is the working method, plus the facts one session hands to the next.

---

## The short version

```
/build-session 5
```

The command runs the whole sequence below for one session and stops before publishing. After you have looked at the result, say **push**.

| Step | Who | Output |
|---|---|---|
| 1. Scope | the command | the session's CED topics, from the plan, checked against the CED |
| 2. Build the session | the `session-builder` agent | tutor script, workbook, figures, tool if earned, data registered |
| 3. Review the session | the command | the checklist in *Reviewing a built session*, below |
| 4a. Write the formula sheet | the command | `Session-NN-Formula-Sheet.md`, its manifest entry (the printable Formulas tab) |
| 4. Write the test | the command | `Session-NN-MC-Test.md`, its figures, its manifest entry |
| 5. Build and verify | the command | a clean `build.py`, links, nav, 400 px |
| 6. Publish | you say "push" | one commit to `main`, which redeploys the site |

The session always comes first and the test second, because the test's distractors, conventions and reteach table are taken from the finished session.

---

## The rules every session follows

These are in STANDARDS.md, and repeated here because they are the ones most often broken.

| Rule | Where | In one line |
|---|---|---|
| CED is the only authority | §0.1 | objective codes quoted verbatim from the PDF; anything with zero CED hits goes in a red extension block |
| Every number is computed | §0.3, §7 | a script produces every table, statistic and mark total before it is written down |
| Nothing deferred for time | §0.6 | the session is as long as the content needs; homework only practises |
| **Theory before examples** | §3, §3.1 | a *Theory — …* section states every concept, with its code, rule, formula and limits, before any scenario, activity or solo case |
| Write first, then reveal | §3 | every workbook `:::yourturn` is followed by a `:::reveal`; anything the student constructs is hidden |
| Distinguishable headings | §4 | no two headings on a page read the same; `build.py` fails with INDISTINCT HEADINGS |
| Headings colour by level | §4 | H1 navy, H2 violet, H3 blue, H4 plum, set in `course.css`; never coloured by hand |
| Colour has meaning | §4 | teal = keep, amber = trap, red = off-syllabus; never decorative |
| Simulations earn their place | §5 | change or process · not showable statically · student drives it |

### What "theory first" looks like in practice

```
## 0–10 min · Homework debrief and diagnostic      ← retrieval of earlier theory only
## 10–30 min · Theory — the least-squares line      ← every concept, stated
### The least-squares regression line (5.3.A)
### Residuals (5.4.A)
### ...
## 30–70 min · Scenario A — ...                     ← applies the theory to data
```

A scenario's `intro` line says *"Recall the residual from the theory section"*, not *"Introduce: a residual is …"*. If a scenario needs a concept the theory section does not state, the theory section is incomplete.

---

## Conventions carried from session to session

A later session and its test must use these exactly as earlier sessions did.

| Convention | Value | Set in |
|---|---|---|
| Quartiles | median of each half; when *n* is odd the median is in **neither** half (TI-84 1-Var Stats) | Session 3 |
| Standard deviation | sample *s*, divisor *n* − 1 | Session 3 |
| Outlier rules | 1.5 × IQR and 2 SD, both from the CED; a value exactly on a fence is **not** an outlier | Session 3 |
| z-scores | z = (*x* − μ) ÷ σ; use *x̄* and *s* when parameters are unknown | Session 3 |
| Correlation | *r* = (1 ÷ (*n* − 1)) Σ z<sub>x</sub> z<sub>y</sub>; reported to 2 dp; found by technology (CED 5.5.A.4) | Session 4 |
| Strength guide | \|*r*\| ≥ ~0.8 strong, ~0.5–0.8 moderate, < ~0.5 weak — a course rule, not the CED's | Session 4 |
| Scatterplot description | direction ("tend to"), unusual features, form, strength, in context | Session 4 |
| Variable names | explanatory / response, never independent / dependent | Session 4 |
| Calculator | TI-84; LinReg(a+bx) with Stat Diagnostics on | Session 4 |
| Regression | ŷ = a + bx with ŷ and x named in context; residual = y − ŷ (positive underpredicts); a and b to 4 significant figures keeping at least 2 dp; predictions and residuals to 1 dp from the equation as written; *r*² read from the calculator | Session 5 |
| Sampling and study design | method names in full (simple random / stratified random / cluster random / systematic random); stratified = some from every group, cluster = everyone from some groups; an SRS makes every sample of size n equally likely; an experiment imposes treatments; random selection → generalisation, random assignment → cause; a confounding variable is linked to both variables | Session 6 |
| Bias and experiments | a bias is named with mechanism and direction; nonresponse = chosen then lost, voluntary response = nobody chosen, undercoverage = some could never be chosen; bigger samples cut variation, not bias; four elements: comparison, random assignment, replication, direct control (not a control group); placebo effect = placebo mean − no-treatment mean; random assignment → cause, blocking → precision; not significant ≠ no effect | Session 7 |
| Two-way tables and simulation | joint = cell ÷ table total, marginal = row or column total ÷ table total, conditional = cell ÷ the total of the level conditioned on; proportions to 3 dp and percentages to 1 dp, from counts; the condition named ("of the …"); association = conditional distributions differ, never counts; mosaic width = marginal, height = conditional, area = joint; simulation in five steps (model, assign digits, define trial and event, run many trials, estimate = trials with event ÷ trials); "random number generator", not "random digit table"; the law of large numbers says nothing about the short run | Session 8 |
| Conditional probability, independence and unions | P(A \| B) = P(A ∩ B) ÷ P(B), the bar read *given*; conditional = cell ÷ the conditioning total, joint = cell ÷ table total; P(A \| B) ≠ P(B \| A) and no rule converts one into the other (no Bayes); general rule P(A ∩ B) = P(A) × P(B \| A), the product form **derived** from it, never given as a second rule; independence is an exact comparison with no tolerance; "not independent", never "dependent events"; one union rule only, and "or" is inclusive; without replacement → second denominator *n* − 1 | Session 10 |
| Random variables and the binomial | probabilities to 3 dp; μ, σ and V(X) to 2 dp **with units**; X the variable, x a value; E(X), SD(X), V(X); C(*n*, *x*), named nCr on the TI-84; "at least one" = 1 − P(X = 0); a binomial justification names all four conditions in the setting's own words and the success before writing "X is binomial with n = …, p = …"; a not-binomial answer names the failing condition; μ interpreted as number + units + "over very many …" + population, σ as "individual … typically differ from the mean by about …"; a binomial probability is about sets of *n* trials, never one individual; binompdf/binomcdf allowed as keys, never as an answer; a simulation gives an estimate, never a proof; the **10% condition is CED content (3.2.B.1) but gives no licence in Unit 2** — sampling without replacement is not binomial here | Session 11 |
| Normal distributions, sampling distributions and the CLT | a normal model is written in words, "approximately normal with mean … and standard deviation …", with units, never as a symbol shorthand; a sketch (curve, μ, boundary, shading, the probability statement) before every normal calculation; z = (x − μ) ÷ σ to 2 dp, x = μ + zσ; probabilities to 3 dp, boundaries to 1 dp with units, numbers chosen so Table A and technology agree; Table A gives the left area; normalcdf/invNorm are keys, never an answer; empirical-rule answers say "about" and are used only at μ ± 1, 2 or 3σ; P(X < a) = P(X ≤ a) for a continuous variable; most extreme p% is split p ÷ 2 per tail; percentile = area at or below; three distributions always named (population, sample data, sampling distribution of the statistic); a sampling distribution is described by shape, centre and variability from simulated values with n named, **no formula for its spread** (σ/√n is 4.1.A.1, Session 18; p̂ is Session 13); the CLT is a statement about shape; a randomization reallocation keeps every response, the group sizes and any blocks, and the observed value is located ("4 of 1,000") with no decision rule (Session 15) | Session 12 |
| Session tests | Session 1's test opens Session 3 (as Session 1's document says); Session 4's builder placed Session 2's at the start of Session 4. **Not yet confirmed** as the general rule | Sessions 3–4 |

### Data

Every data set is registered once in `build/datasets.json`, with the sessions that use it. Read it before designing a scenario; register every new set before quoting a number from it.

**Contexts already used in sessions** (reuse them for continuity; the data carry forward): Lincoln High commute and distance · the hospital survey, St Mary's and Riverside, St Mary's evening shifts · the café (drinks per hour, midday temperatures, fridge log, spring mornings, coffee machine) · the library (Central and Westside branches, 18 branches, members' ages) · Oakfield School · the Session 2 test scores out of 50 · the gym (Session 1) · Session 6's Lincoln High sampling plans, St Mary's text reminders, café loyalty members, hospital-network survey and Oakfield's 900-student roll · Session 7's Lincoln High bus-pass survey plans, St Mary's reminder experiment and Riverside's hand-cream trial · Session 8's Lincoln High travel register (home area × travel mode), the hospital waiting-time table, the café loyalty visit times, St Mary's overbooking simulation, the library's two branches' formats, Oakfield's lunch survey, the hospital recommendation mosaic and the café scratch sleeves · Session 9's Lincoln High travel register as a sample space (1,842 students), the library's borrowing records, St Mary's clinic as the sample space of one appointment (1,000 records), the café's loyalty members, Oakfield's lunch survey as probabilities, the gym's prize draw and the hospital network's recommendation records · Session 10's Lincoln High register conditioned on the Villages, the twelve event pairs, St Mary's clinic unions and its two-record audit, the café's loyalty members conditioned on the drink, Oakfield's lunch survey by year group, the library's 250 members, Hillcrest's 18 patients and the district's 30-place lottery (50 applicants) · Session 11's café morning orders (400, order size 1–5), St Mary's twelve booked patients (*p* = 0.100), the library's eight telephoned members (*p* = 0.400), the Predict-and-Confirm run (*n* = 16, *p* = 0.5), Oakfield's after-school clubs (200 students), the gym's circuits class of twelve (*p* = 0.800) and its 60 simulated classes; in theory only, the district's 400 Year 11 mock papers and the university module's moderation panel (*n* = 12, *p* = 1/6) · Session 12's café regular and large fills (350/8 and 450/12 ml, 100 measured fills) and its 10-day tables pilot, the gym's resting heart rates (68/6) and its 400 members' weekly visits, St Mary's 5,000-wait population (36/18 min, right-skewed) and Session 7's reminder experiment reallocated, the library's 6,000 members' ages and Central and Westside hours, Oakfield's reading test (100/15) and maths test (50/8), Riverside's 71 waits; in theory only, the district's maths and English mocks (62/12, 62/8), the papers-passed population and the phonics trial's 60 classes.

**Contexts already used in tests** (do not reuse these as teaching scenarios, and do not reuse any session context in a test):

| Test | Contexts |
|---|---|
| Session 1 | municipal recycling, school library, café orders, football club, school nurse, university bookshop, voters, gym members |
| Session 2 | gym bookings, two towns' transport, 10-point quiz, phone batteries, family workshop ages, bus delays, basketball heights, ice cream, die rolls |
| Session 3 | animal shelter, weather °C/°F, swimming gala, pizza shops, maths/history exams, athletics, tomato plants |
| Session 4 | used cars, house fires, screen time and sleep, height and arm span, engine size and fuel use, flats and rent, revision hours |
| Session 5 | taxi fares, car braking distances, rainfall and wheat yield, candle burning, school heating and outdoor temperature |
| Session 6 | commuter train carriages, bakery oven experiment, new drivers, breakfast and grades, step-count app, Northbridge water company, radio phone-in, revision app, housing estate |
| Session 7 | town bus-use survey methods, museum website poll, landline directory survey, council leisure-centre mail-out, cycle-lane wording, car-park interviews, throat-lozenge trial, fence paint, running shoes, online shop page designs |
| Session 8 | pets and housing type (400 households), wildlife camera fox simulation (p = 0.3, 5 nights) |
| Session 9 | theatre ticket records (800 tickets), driving test centre (600 bookings), bike-share trip durations (2,000 trips) |
| Session 10 | city museum visitors (1,200), language school enrolments (800), town recycling audit (25 sacks), a charity's monthly donors |
| Session 11 | post office parcels (500 customers), garden centre seed packets (n = 10, p = 0.9), a teacher choosing 8 of 24 students to read aloud, die rolls / coin tosses / dealt cards / rainy days, a 10-question quiz with easy and hard halves, call centre first-time resolution (n = 6, p = 0.7, 50 simulated sets), office lift passengers |

Add the new session's contexts to both lists as part of step 3.

---

## Reviewing a built session

Before the test is written, check the session against this list. Every item is a problem an earlier session actually had.

- [ ] The *Theory — …* section comes before the first scenario in **both** documents, and covers every concept used later
- [ ] Every learning objective in the orientation table matches the CED PDF word for word
- [ ] Timing tables state the honest length; there is no "over-full", "short of time" or "cut if slow"
- [ ] Homework introduces nothing new, and its marks sum to the stated total
- [ ] Homework, answer key and reference sheet are identical in tutor and workbook
- [ ] Every `:::yourturn` in the workbook is followed by a `:::reveal`
- [ ] No fenced code block sits inside a `>` quote (the builder does not render it)
- [ ] Headings name their content and read as a clean list in the sidebar
- [ ] Off-syllabus terms appear only in red blocks, and any new one is added to STANDARDS.md §8
- [ ] The agent's report lists its verifications, with results, and names what it could not verify

---

## Writing the test

`Session-04-MC-Test.md` is the current template. Copy its structure, not its content.

1. **Size.** 20–22 questions, roughly two per learning objective, so every objective is tested at least twice. Fewer objectives means fewer questions; say so on the page.
2. **Contexts.** New ones only (see the tables above).
3. **Level.** Mostly analysis and synthesis. Tabulate the Bloom level of each question and state the counts.
4. **Distractors.** Each wrong option is a named misconception, preferably one the session itself warns about. The explanation for each question says why the key is right **and** what each wrong option reveals.
5. **Conventions.** Use exactly the session's formulas, notation, rounding and quartile method.
6. **Headings.** *Questions N–M · Context* over the questions, *Answers N–M · Context* over the explanations. Answers are inside `<details>`.
7. **Diagnosis.** A score table, then a table mapping each missed question to two **exact section headings** of the session: the *theory to reread* (a subsection of *Theory — …*) and *where it is applied* (the scenario or activity section). That is the order the session teaches in. Check every heading exists, by script.
8. **Verification.** A script computes every number, recomputes each distractor from the error it represents, and checks that the answer letters are spread roughly evenly across A–E. Figures are rendered to PNG and inspected.
9. **Manifest.** Entry `sNNx`, out `sNN-test.html`, variant `test`, topics `CED … · N questions`, placed after the session's formula sheet.

---

## Writing the formula sheet

`Session-10-Formula-Sheet.md` is the template. It is the student's one printable summary of the session, shown as the **Formulas** tab between Student and Test, with a Print button in the top bar.

1. **Source.** Distil it from the finished workbook: the theory section and the reference sheet. It adds nothing. Every definition, formula, example and trap on it is already taught in the session; if something is missing from the session, fix the session, not the sheet.
2. **Sections, in this order**, each an H2 with a distinct heading:
   - a title line `# Session NN — Definitions and Formula Sheet`, a bold line `AP Statistics · Twenty-Hour Course · CED Topics … · one page to print and keep`, and one italic line naming the data the examples use;
   - *Recalled from Session N*: only the earlier terms this session's rules are written in, as a table (term · definition · formula);
   - the definitions, one bullet each, bold term, CED code, wording close to the CED's;
   - the formulas, as a table (rule · formula · code), with any formula that holds only under a condition saying so in the rule column;
   - worked lines from the session's own scenarios (not new contexts), showing each formula once with its number;
   - the session's key distinction as a comparison table, where it has one;
   - *Which rule is the question asking for?*: a table from the words in a question to the rule;
   - the traps: the session's named errors, numbered, each with its wrong and right value.
3. **Conventions.** The session's notation, rounding and wording exactly. Escape `|` inside table cells as `\|`. One amber `:::note` at most, for the one sentence to remember.
4. **Not on the sheet.** No `:::yourturn`, `:::reveal`, `:::sim` or figures; no off-syllabus terms (§8); no homework answers.
5. **Length.** About two printed A4 pages. Tables, formula boxes and notes do not split across pages, and headings stay with their text (`course.css` print rules).
6. **Verification.** A script checks that every number on the sheet appears in the workbook or is recomputed; the build is clean; in the browser the tab order is Tutor · Student · Formulas · Test and the Print button is present.
7. **Manifest.** Entry `sNNf`, label `Session NN · Formula sheet`, out `sNN-formulas.html`, src `Session-NN-Formula-Sheet.md`, variant `formulas`, title `Session NN Formula Sheet`, topics `CED …`, placed after the student workbook and before the test. The `formulas` variant is what adds the Print button and the `p` key; any other page can get them with `"printable": true`.

---

## Build, verify, publish

```
python build/build.py
```

It must end with no MISSING SOURCES and no INDISTINCT HEADINGS. Then check:

- nav JSON parses on every page, and every relative link resolves
- at 400 px wide there is no page overflow; wide tables scroll inside their own box
- the browser console shows no errors on the new pages

Publishing is one commit to `main` and a push, which redeploys GitHub Pages. Commit only the session's files: if another session is being built at the same time, leave its files out of the commit.

---

## Known pitfalls

| Pitfall | What to do |
|---|---|
| Code blocks inside `>` quotes render as literal ``` | Put data in a code block outside the quote |
| `figures/` is excluded by `.gitignore` | The committed copies are `site/assets/figures/`, produced by the build; always rebuild before committing |
| The Unit 1 Explorer is an HTML fragment | It is kept in `build/fragments/unit1-explorer.html`; the original Session 1–2 tutor fragments are kept there too, for reference only (the tutor pages now build from markdown) |
| Most of `.claude/` is local | `.claude/agents/` and `.claude/skills/` are committed, so the agent and `/build-session` travel with the repository; local settings and `launch.json` stay out of git |
| The site's own Dark toggle makes figure labels hard to read when the operating system is in light mode | Known and site-wide; do not make it worse; the fix is for `build.py` to inline the page-token figure versions |
| There are two formula sheets in `Books/`, and only one is current. `ap-statistics-formula-tables-sheet.pdf` is the **2026 exam** sheet — the May 2026 exam, under the previous framework — and prints geometric distributions and the slope sampling distribution. The **Fall 2026 framework's** sheet is the CED appendix, pdf p233–234, and prints **neither** | Quote the formula sheet only from the CED appendix; treat the separate file as superseded. For Unit 2 the CED sheet prints P(A ∪ B), P(A \| B), the discrete μ and σ, the binomial probability function, *np* and √(*np*(1 − *p*)) |
| Rounded z-scores can sum to a different *r* than the exact data | Choose data whose rounded products give the same 2 dp answer |

---

## The sessions still to build

From `AP-Statistics-20-Hour-Lesson-Plan.md`. Check each topic range against the CED before building.

| Session | CED topics | Content | Tool proposed in STANDARDS.md §5 |
|---|---|---|---|
| 5 | 5.3–5.5 | least-squares line, residuals and residual plots, slope, intercept and *r*² in context, software output | Least-squares fitter · Influence |
| 6 | 1.10–1.11 | investigative question revisited, sampling methods, why randomisation licenses inference | — |
| 7 | 1.12–1.13 | bias, experiments versus observational studies, control, blocking, blinding, confounding, scope of inference | Sampling bias |
| 8 | 2.1–2.3 | two-way tables: joint, marginal, conditional; simulation | — |
| 9 | 2.4–2.5 | probability rules, complements, mutually exclusive events (the law of large numbers is CED 2.3.A.7 and was taught in Session 8; recall it, do not re-teach it) | — |
| 10 | 2.6–2.7 | conditional probability, independence, multiplication rule | — |
| 11 | 2.8–2.10 | random variables and discrete probability distributions, cumulative distributions, expected value and SD as parameters and their interpretation, the binomial setting and its justification, binomial probability, mean and SD (**not** combining or transforming random variables — zero CED hits, §8) | Binomial explorer |
| 12 | 2.11–2.12 | normal distribution; sampling distributions and the CLT | Central Limit Theorem · Normal area |
| 13 | 3.1–3.3 | estimators, sampling distribution of p̂, one-proportion z-interval | CI coverage |
| 14 | 3.4–3.6 | interpreting intervals and confidence levels, hypotheses, p-values | CI coverage |
| 15 | 3.7–3.8 | one-proportion z-test, Type I/II errors, power | Power explorer |
| 16 | 3.9–3.13 | two proportions: interval and test | — |
| 17 | 3.14–3.15 | chi-square homogeneity and independence (not goodness-of-fit) | — |
| 18 | 4.1–4.3 | sampling distribution of x̄, *t*, one-sample and paired intervals | — |
| 19 | 4.4–4.6 | one-sample and paired *t*-tests, x̄₁ − x̄₂ | — |
| 20 | 4.7–4.10 + synthesis | two-sample *t*; choosing the procedure | Procedure chooser drill |

Block labels for `manifest.json`: Sessions 1–3 *Block A · Describing one variable* · 4–5 *Block B · Describing two variables* · 6–7 *Block C · Collecting data* · 8–12 *Block D · Probability and distributions* · 13–17 *Block E · Inference for proportions* · 18–20 *Block F · Inference for means, and synthesis*.

---

## Retrofits done

Sessions 1–4 were brought up to these rules on 2026-09-29. Each has a *Theory — …* section before its first scenario, and scenario `intro` lines recall it. Sessions 1–2's tutor scripts were converted from their original HTML pages to markdown, checked piece by piece against the originals, which are kept in `build/fragments/`. Every test's reteach table now names both the theory to reread and where it is applied. The Unit 1 Explorer is embedded in Sessions 1 and 2.
