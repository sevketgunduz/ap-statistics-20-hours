# Session 10 — Definitions and Formula Sheet

**AP Statistics · Twenty-Hour Course · CED Topics 2.6, 2.7 · one page to print and keep**

*The examples use Lincoln High's register of 1,842 students: 294 live in the Villages, 651 take the bus, and 250 do both. They also use St Mary's clinic, with 1,000 appointment records.*

## Recalled from Session 9

| Term | Definition | Formula |
|---|---|---|
| Sample space | all possible outcomes of a random process, none overlapping | — |
| P(E) by counting | outcomes in E ÷ all outcomes, **if** equally likely | — |
| The 0-to-1 bound | every probability lies from 0 to 1 inclusive | 0 ≤ P(E) ≤ 1 |
| Complement | E does not occur | P(E′) = 1 − P(E) |
| Joint probability | A **and** B both occur | P(A ∩ B) |
| Mutually exclusive | A and B cannot occur together | P(A ∩ B) = 0 |

## The five definitions

- **Conditional probability (2.6.A.1).** P(A | B) is the probability that A occurs **given** that B has occurred. Conditioning shrinks the sample space to B, then asks what share of B is also A. The bar reads "given"; it is not division.
- **General multiplication rule (2.6.A.2).** The probability that A and B both occur is P(A) multiplied by the probability of B given that A has occurred.
- **Independent events (2.7.A.1).** A and B are independent **if and only if** knowing whether one has occurred does not change the probability of the other.
- **Union (2.7.A.2).** A ∪ B is the event that A occurs, **or** B occurs, **or both**. The statistical "or" is inclusive.
- **Without replacement (1.11.A.1).** A selected individual is not returned before the next draw, so the second probability depends on the first.

## The formulas

| Rule | Formula | Code |
|---|---|---|
| Conditional probability | P(A \| B) = P(A ∩ B) ÷ P(B), with P(B) ≠ 0 | 2.6.A.1 |
| General multiplication rule | P(A ∩ B) = P(A) × P(B \| A) = P(B) × P(A \| B) | 2.6.A.2 |
| Two draws without replacement | P(both A) = (*a* ÷ *n*) × ((*a* − 1) ÷ (*n* − 1)) | 2.6.A.2 |
| Independence | P(A \| B) = P(A), and then also P(B \| A) = P(B) | 2.7.A.1 |
| Product form, **only** if independent | P(A ∩ B) = P(A) × P(B) | derived |
| Probability of a union | P(A ∪ B) = P(A) + P(B) − P(A ∩ B) | 2.7.A.3 |
| Union, mutually exclusive events | P(A ∪ B) = P(A) + P(B), because the overlap is 0 | 2.5.A.2 |

:::note amber Where the product form comes from
Take the general rule, P(A ∩ B) = P(A) × P(B | A). If A and B are independent, P(B | A) = P(B), so P(A ∩ B) = P(A) × P(B). It is a consequence of independence, not a rule of its own, and never its definition. **Multiply only when you have the conditional, or when you have checked independence.**
:::

The exam's own formula sheet (CED appendix) prints P(A ∪ B) and P(A | B). It does not print the product form.

## Reading a two-way table

The cell stays the same; only the denominator changes. Say *"of the …"* out loud first: the group you name is the denominator.

| Wanted | Divide the cell by | Lincoln High |
|---|---|---|
| P(A ∩ B), joint | the table total | P(Villages ∩ bus) = 250 ÷ 1,842 = **0.136** |
| P(B \| A), conditional | the A group's total | P(bus \| Villages) = 250 ÷ 294 = **0.850** |
| P(A \| B), the other direction | the B group's total | P(Villages \| bus) = 250 ÷ 651 = **0.384** |
| P(A ∪ B), union | add, then subtract the overlap | 0.160 + 0.353 − 0.136 = **0.377** (695 ÷ 1,842) |

**Testing independence.** Compare P(B | A) with P(B). Equal means independent; unequal means **not independent**. There is no "close enough". At Lincoln High, P(bus | Villages) = 0.850 against P(bus) = 0.353, so bus and Villages are not independent. The product form would give 0.160 × 0.353 = 0.056 against an actual 0.136.

**Two draws without replacement.** St Mary's has 100 missed appointments in 1,000 records. P(both of two audited records are missed) = (100 ÷ 1,000) × (99 ÷ 999) = **0.010**.

## Mutually exclusive against independent

| | Mutually exclusive | Independent |
|---|---|---|
| The question | can both happen? | does knowing one change the other? |
| The test | P(A ∩ B) = 0 | P(A \| B) = P(A) |
| Usual source | two levels of the **same** variable | one level from **each** of two variables |
| If one occurs | the other certainly did not | the other's probability is unchanged |

**No pair with non-zero probabilities is both.** Mutually exclusive forces P(A | B) = 0 ÷ P(B) = 0, while independence needs P(A | B) = P(A) > 0. Most real pairs are **neither**: Villages and bus, for example.

## Which rule is the question asking for?

| The question says | What is wanted | Rule |
|---|---|---|
| "and", "both" | joint | cell ÷ table total, or P(A) × P(B \| A) |
| "given", "of the …", "among", "for those who" | conditional | cell ÷ the named group's total |
| "or", "at least one of the two" | union | P(A) + P(B) − P(A ∩ B) |
| "not", "none", "at least one" (of several) | complement | 1 − P(E) |
| "are they independent?" | a comparison | P(A \| B) against P(A) |
| "can they both happen?" | one number | is P(A ∩ B) = 0? |
| two drawn, nothing returned | general multiplication rule | P(A) × P(B \| A), second denominator *n* − 1 |

## The four traps

1. **Reading P(A | B) as P(B | A).** 0.850 is not 0.384. To reverse a conditional, divide the same cell by the other total; never flip the fraction.
2. **Multiplying P(A) × P(B) without checking independence.** Lincoln High gives 0.056 where the truth is 0.136.
3. **Adding without subtracting the overlap.** A total above 1 gives it away, but not always: St Mary's "first appointment or missed" is 0.440, and the wrong sum, 0.500, looks perfectly legal.
4. **Treating draws without replacement as independent.** The second draw comes from *n* − 1 individuals.
