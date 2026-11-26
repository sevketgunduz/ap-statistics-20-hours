# Session 9 — Definitions and Formula Sheet

**AP Statistics · Twenty-Hour Course · CED Topics 2.4–2.5 · one page to print and keep**

*The examples use one student drawn at random from Lincoln High's register of 1,842 (651 travel by bus, 294 live in the Villages, 250 do both) and one record drawn at random from St Mary's 1,000 appointment records.*

## Recalled from Session 8

| Term | Definition | Formula |
|---|---|---|
| Random process · outcome · event | results determined by chance · the result of one trial · a collection of outcomes | — |
| Probability from data | a relative frequency from empirical data estimates the probability | times it happened ÷ trials |
| Joint relative frequency | one cell over the table total | cell ÷ table total |
| Marginal relative frequency | a row or column total over the table total | total ÷ table total |

## The definitions

- **Sample space (2.4.A.1).** The set of all possible **nonoverlapping** outcomes of a random process. The probability of the sample space is 1.
- **Theoretical probability (2.4.A.2).** **If** all outcomes in the sample space are **equally likely**, the probability that event E occurs, written P(E), is the number of outcomes in E divided by the total number of outcomes in the sample space.
- **Outcomes not equally likely (2.4.A.2).** Find what is equally likely, usually one individual drawn at random from *N*, or take the probabilities from data (2.3.A.5–6). The number of categories on a list says nothing on its own.
- **The 0-to-1 bound (2.4.A.3).** The probability of an event is a number between 0 and 1, inclusive. An event that cannot occur has probability 0; a certain event, such as the sample space, has probability 1.
- **Complement (2.4.A.4).** The event "not E", written E′, Ē or E^C: everything in the sample space that is not in E. Its probability is 1 minus P(E).
- **Joint probability (2.5.A.1).** The probability that A and B **both** occur, for the same individual or trial: the intersection, written P(A ∩ B).
- **Mutually exclusive, or disjoint (2.5.A.2).** A and B cannot occur at the same time, so P(A ∩ B) = 0.

## The formulas

| Rule | Formula | Code |
|---|---|---|
| The sample space | P(sample space) = 1 | 2.4.A.1 |
| Counting, **only** if outcomes are equally likely | P(E) = (outcomes in E) ÷ (total outcomes in the sample space) | 2.4.A.2 |
| The 0-to-1 bound | 0 ≤ P(E) ≤ 1 | 2.4.A.3 |
| Complement | P(E′) = 1 − P(E), so P(E) + P(E′) = 1 | 2.4.A.4 |
| Joint probability, one individual from a table | P(A ∩ B) = the cell where A and B meet ÷ *N* | 2.5.A.1 |
| Mutually exclusive | P(A ∩ B) = 0 | 2.5.A.2 |

The cells of a two-way table are mutually exclusive, so an event built from whole cells has the sum of their counts: the Bus column's 85 + 316 + 250 = 651.

## Lincoln High and St Mary's, worked

For one Lincoln High student drawn at random, every probability is a count over 1,842.

| Probability | Count | Lincoln High |
|---|---|---|
| P(a row level) | row total ÷ *N* | P(Villages) = 294 ÷ 1,842 = **0.160** |
| P(a column level) | column total ÷ *N* | P(bus) = 651 ÷ 1,842 = **0.353** |
| P(row ∩ column) | the cell where they meet ÷ *N* | P(Villages ∩ bus) = 250 ÷ 1,842 = **0.136** |
| P(not a column level) | 1 − P(column level) | P(B′) = 1 − 0.353 = **0.647**, the 1,191 car users, walkers and cyclists |
| P(not a row level) | 1 − P(row level) | P(not Town) = 1 − 0.459 = **0.541** |
| two levels of one variable | 0 ÷ *N* | P(Town ∩ Villages) = **0**: mutually exclusive |

**St Mary's sample space.** {attended on time, attended late, cancelled in advance, missed without notice}: 0.770 + 0.070 + 0.060 + 0.100 = **1.000**, from the 1,000 records. P(attended) = 840 ÷ 1,000 = **0.840**, so P(did not attend) = 1 − 0.840 = **0.160**, the 60 + 100 = 160 records.

**A justification (Skill 4.B).** Name both events, give P(A ∩ B) as a number, say what it means: *"P(first appointment ∩ missed without notice) = 60 ÷ 1,000 = 0.060, which is not 0, so the two events occur together and are not mutually exclusive."*

## Mutually exclusive against complements

| | Mutually exclusive | An event and its complement |
|---|---|---|
| Can both happen? | no: P(A ∩ B) = 0 | no: P(E ∩ E′) = 0 |
| Cover the sample space? | not necessarily | yes |
| Probabilities add to | anything up to 1 | exactly 1 |
| May you subtract from 1? | **no** | yes: P(E′) = 1 − P(E) |
| Example | Town and Villages: 0.459 + 0.160 = 0.619 | Town and not Town: 0.459 + 0.541 = 1 |

**Mutually exclusive is not independent.** Mutually exclusive = they cannot both happen. Independent = whether one happens tells you nothing about the other (2.7.A.1, Session 10). Two events from **different** variables are mutually exclusive only when the cell where they meet holds 0; the table's layout decides nothing.

:::note amber Ask it every time
*"There are four outcomes, so each is 1/4"* is the most common wrong answer in this topic. Ask: **what makes those outcomes equally likely?** If nothing does, the probabilities come from counts of equally likely individuals, or from data.
:::

## Which rule is the question asking for?

| The question says | What is wanted | Rule |
|---|---|---|
| "one chosen at random from …" | P(E) by counting | outcomes in E ÷ *N*, the same denominator every time |
| a list of categories, "what is the probability of each?" | a check first | equally likely? If not, counts or data; then do they add to 1? |
| "and", "both" | joint | the cell where they meet ÷ *N*, never a product |
| "not", "none", "at least one", "more than" | complement | 1 − P(E); the boundary value belongs to the complement |
| "can they both happen?", "are they mutually exclusive?" | one number | is P(A ∩ B) = 0? |
| "or", today | count the outcomes in the event | bus or Villages: 651 + 38 + 6 = 695, so 695 ÷ 1,842 = 0.377 |
| "of the …", "given" | not today's probability | a conditional, Session 10 |

## The traps

1. **The 1-in-*k* reflex.** "Four outcomes, so P(missed) = 0.25"; the records give 100 ÷ 1,000 = 0.100.
2. **A list that overlaps.** {attends, attends late, cancels, misses} adds to 1.070; the excess 0.070 is the late attenders counted twice.
3. **"Different" read as mutually exclusive.** The officer called Villages and bus mutually exclusive; P(Villages ∩ bus) = 0.136, not 0.
4. **Rare read as mutually exclusive.** P(Villages ∩ walk or cycle) = 6 ÷ 1,842 = 0.003: not 0, so not mutually exclusive.
5. **A joint probability multiplied.** 0.353 × 0.160 = 0.056; the cell gives 0.136.
6. **A joint probability over the row total.** 250 ÷ 294 = 0.850 restricts to the Villages; today's answer is 250 ÷ 1,842 = 0.136.
7. **Mutually exclusive treated as complements.** P(Villages) is 0.160, not 1 − 0.459 = 0.541: the Suburbs are in neither event.
8. **Adding events that overlap.** 0.353 + 0.160 = 0.513 counts the 250 twice; the count gives 0.377. At St Mary's, first or missed is 440 records, 0.440, not 0.500.
9. **The wrong complement.** "At least one" has complement "none", not "exactly one"; 1 − 0.300 is for one named member, not for none of four.
