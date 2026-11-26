# Session 8 — Definitions and Formula Sheet

**AP Statistics · Twenty-Hour Course · CED Topics 2.1–2.3 · one page to print and keep**

*The examples use Lincoln High's travel register, a census of all 1,842 students by home area and travel mode, and St Mary's clinic sessions: 10 slots, 11 patients booked, a miss probability of 0.10.*

## Recalled from earlier sessions

| Term | Definition | Formula |
|---|---|---|
| Relative frequency (Session 1) | a count as a share of the total | rf = f ÷ n |
| Comparing groups of different sizes (Session 2) | compare shares, never counts | — |
| Observational study (Session 6) | nothing assigned, so it shows association, not cause | — |
| Random number generator (Session 6) | chooses at random; each digit 0 to 9 equally likely | — |

## The definitions

- **Two-way table, or contingency table (2.1.A.1).** Summarizes and compares data for two categorical variables. Each individual is in exactly **one cell**; the cells hold frequencies or relative frequencies.
- **Joint relative frequency (2.2.A.1).** A cell frequency divided by the total for the entire table: a pair of levels among **everyone**. Listen for **and**.
- **Marginal relative frequency (2.2.A.2).** A row total or column total divided by the table total: **one variable on its own**.
- **Conditional relative frequency (2.2.A.3).** Computed by **restricting to one level**: a cell over its own row total, or over its own column total. The condition follows **of**, **among**, **within**, **for** or **given**.
- **Side-by-side, segmented and mosaic (2.1.A.2).** Graphs showing the relative frequency of one variable's levels within each level of the other. A **mosaic plot** is a segmented bar chart whose bar widths are the marginal relative frequencies.
- **Associated (2.1.A.3, 2.2.B.1).** The conditional relative frequencies of one variable **differ** across the levels of the other. The same shares mean not associated.
- **A justified claim (2.1.B.1, 2.2.C.1).** The claim, **both** conditional relative frequencies with the condition named, what they do not establish, in context.
- **Random process, outcome, event (2.3.A.1–3).** Results determined by chance · the result of one **trial** · a collection of outcomes.
- **Simulation (2.3.A.4).** Models a random process so that simulated outcomes closely match real ones: every outcome is given values chosen by chance, with shares equal to its probability, and the counts and the count total are recorded.
- **Probability (2.3.A.5–6).** The long-run relative frequency of an outcome or event. A relative frequency from data or from a simulation **estimates** it.
- **Law of large numbers (2.3.A.7).** For **independent trials**, as the number of trials increases, the relative frequency gets closer and closer to a single value. It says nothing about the short run or the next trial.

## The formulas

| Rule | Formula | Code |
|---|---|---|
| Joint relative frequency | cell frequency ÷ table total | 2.2.A.1 |
| Marginal relative frequency | row total ÷ table total, or column total ÷ table total | 2.2.A.2 |
| Conditional relative frequency | cell frequency ÷ its row total, or ÷ its column total | 2.2.A.3 |
| Table checks | Σ cells in a row = row total; Σ row totals = Σ column totals = table total | 2.1.A.1 |
| Mosaic tile area | (row total ÷ table total) × (cell ÷ row total) = cell ÷ table total | 2.1.A.2 |
| Relative frequency of an event | (number of times it happened) ÷ (number of trials) | 2.3.A.5 |
| Simulation estimate | (trials in which the event happened) ÷ (total number of trials) | 2.3.A.4 |

**Rounding.** From the counts: proportions to 3 decimal places, percentages to 1. Conditional relative frequencies within one level add to 1; 0.999 or 1.001 is rounding.

## Reading Lincoln High's register

| Home area | Bus | Car | Walk or cycle | Total |
|---|---|---|---|---|
| Town | 85 | 203 | 558 | 846 |
| Suburbs | 316 | 281 | 105 | 702 |
| Villages | 250 | 38 | 6 | 294 |
| **Total** | **651** | **522** | **669** | **1,842** |

| Wanted | Divide by | Lincoln High |
|---|---|---|
| joint: Villages **and** bus | the table total | 250 ÷ 1,842 = **0.136** |
| marginal: Villages; bus | the table total | 294 ÷ 1,842 = **0.160**; 651 ÷ 1,842 = **0.353** |
| conditional: **of the Villages students**, bus | the Villages row total | 250 ÷ 294 = **0.850** |
| conditional: **of the bus users**, Villages | the Bus column total | 250 ÷ 651 = **0.384** |
| mosaic widths: Town, Suburbs, Villages | the table total | **0.459**, **0.381**, **0.160** |
| mosaic tile: Villages and bus | width × height | 0.160 × 0.850 = **0.136** |

**Association.** Bus use is 10.0% in Town, 45.0% in the Suburbs and 85.0% in the Villages: the conditional relative frequencies differ, so home area and travel mode are associated. It is a census with nothing assigned: an association, not a cause.

## St Mary's overbooking, in five steps

1. **Model.** Each of the 11 booked patients misses with probability 0.10 (100 ÷ 1,000 records), independently.
2. **Assign.** One random digit per patient: 0 = misses, 1–9 = turns up.
3. **Trial and event.** One trial = 11 digits = one clinic session. Event: all 11 turn up, more patients than the 10 slots.
4. **Run many trials.** Record the count of each outcome and the count total: 20 sessions by hand.
5. **Estimate.** All 11 came in 8 of the 20 sessions: 8 ÷ 20 = **0.40**. After 5,000 sessions the estimate settles near **0.31**, in every run.

## The three graphs compared

| Graph | Easy to read | Hidden or hard | Lincoln High |
|---|---|---|---|
| Side-by-side bar chart | one category across groups, by bar height | group sizes; that each cluster is a whole | bus bars 10.0%, 45.0%, 85.0% |
| Segmented bar chart | each group as a whole; the bottom segment | middle segments; group sizes | the Suburbs car segment runs from 45% to 85%: 40.0% |
| Mosaic plot | widths = marginal, heights = conditional, areas = joint | exact values in narrow bars | Town 45.9% wide, Villages 16.0% |

:::note amber The condition names the denominator
The condition is the group you are restricting to, named after "of" or "among". **Its total goes underneath**: of the Villages students, 250 ÷ 294 = 85.0% take the bus; of the bus users, 250 ÷ 651 = 38.4% live in the Villages.
:::

## Which rule is the question asking for?

| The question says | What is wanted | Rule |
|---|---|---|
| "and", "both", "of all the students" | joint | cell ÷ table total |
| "what proportion of the school …" (one variable) | marginal | row or column total ÷ table total |
| "of the …", "among", "within", "for those who", "given" | conditional | cell ÷ the named level's total |
| "are they associated?" | a comparison | conditional relative frequencies across the levels, never counts |
| "which graph shows the group sizes?" | a graph | the mosaic plot |
| "estimate the probability by simulation" | five steps | trials with the event ÷ trials |
| "what happens as the trials go on?" | the long run | law of large numbers |

## The traps

1. **Conditioning the wrong way.** The officer's "85% of bus users come from the Villages" used 250 ÷ 294; of the bus users it is 250 ÷ 651 = 38.4%.
2. **Counts as evidence of association.** "316 Suburbs students take the bus and only 85 Town students" compares groups of 702 and 846; the evidence is 45.0% against 10.0%.
3. **Reading a segment's top edge.** The Suburbs car segment ends at 85%, but its value is its height, 40.0%.
4. **A tall mosaic tile read as many individuals.** The Villages bus tile is 0.136 of the area; the Suburbs bus tile, 0.381 × 0.450 = 0.172 (316 students), is larger.
5. **Dividing by digits, not trials.** 21 ÷ 220 = 0.095 estimates one patient's miss probability; the manager asked about sessions: 8 ÷ 20 = 0.40.
6. **Expecting the short run to even out.** After two overflowing sessions the third is no less likely to overflow; 0.40 from 20 trials is an estimate, not an error.
7. **Association read as cause.** A two-way table from observational data shows an association only.
