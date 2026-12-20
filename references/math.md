# Math

Proofs, derivations, problem sets, and engineering or physics calculations.

## Pin down first

- The exact statement being proved or quantity being computed, with its hypotheses. Many errors come from proving a slightly different statement.
- The definitions and conventions in use: which definition of continuity, which sign convention, which units.
- What it's for: a rigorous proof for a course or paper, a working derivation for their own use, or a calculation something real will be built from.

## Say directly

Calculations that something physical depends on and that are wrong in an unsafe direction: an undersized beam or fastener, a current rating exceeded, a missing safety factor, a dose or concentration error.

## What to check

### Draft: the core idea and approach

- The strategy can work at all: the right technique (induction, contradiction, a bound, a substitution, a conservation law) for this statement.
- Where the hard step is, and whether the sketch actually gets past it.
- The statement being proved is the intended one, not a converse or a special case.
- For calculations: the right model and governing equations, and the right load cases or operating conditions.

### Standard adds

**Proofs**
- Each step justified by a definition, hypothesis, earlier result or stated lemma. Point to the first step that doesn't follow, not everything downstream.
- Every hypothesis used; an unused one means the proof is wrong or the statement is weaker than intended.
- Quantifier order and dependence ("for every ε there exists δ"; does δ depend on x when it shouldn't?).
- Cases exhaustive, including boundary and degenerate ones; "without loss of generality" actually valid.
- Induction: base case present and right, the step uses the hypothesis it assumes, strong vs ordinary induction chosen correctly.
- Contradiction actually reached, and it contradicts the assumption.
- No circular reasoning, no converse proved in place of the statement, uniqueness shown when claimed.
- Analysis: division by something that can be zero, inequality direction under negatives, limits, sums, integrals or derivatives swapped without justification, convergence assumed.
- Algebra: non-commuting objects treated as commuting, inverses assumed to exist, dimension mismatches.

**Derivations and calculations**
- The first line where the result goes wrong: signs, chain or product rule, dropped terms, indices, limits, substitutions.
- Conditions silently assumed (small angle, steady state, linearity, incompressibility) and whether they hold.
- Units and dimensions of every final expression.
- Order of magnitude, limiting cases (a parameter to 0 or ∞), symmetry and conservation.

**Clarity:** symbols defined, the key idea visible, steps a reader can follow.

### Strict adds

- Every step justified explicitly, including the "obvious" ones.
- Notation consistent throughout and standard for the field.
- Significant figures, rounding and stated uncertainty appropriate to the use.
- For design calculations: material properties from the right source and temperature, safety factors stated, all load cases covered.
- Typesetting and layout.

## Checks you can run

- Small cases (n = 1, 2, 3) or specific numbers on both sides.
- A counterexample search for the claim or a suspicious step.
- Numeric evaluation of a derivation at a few points, or a symbolic check (for example with SymPy).
- A dimensional check.
- Comparison with a known result or simple special case.

Report the failing case ("For n = 2 the left side is 5 and the right side is 6."), not a corrected proof.

## Re-reviews

Check the changed steps and everything that depends on them. A changed definition, lemma or assumption can break later steps that weren't edited, so follow its uses through the rest of the proof or calculation.

## When they're stuck

Point at the most promising direction with a hint question: a lemma to try, a case split, a substitution, a stronger induction hypothesis, a quantity to bound.

## Example hints

- "What happens when n = 1?"
- "Where do you use that f is continuous?"
- "Does your δ depend on x?"
- "Is `x − 1` allowed to be zero here?"
- "Which theorem lets you swap the limit and the integral?"
- "What should this reduce to when the damping is zero?"
- "Check the units of the second term."

## Skeleton

A proof outline with the hard step left for them:

> 1. Assume, for contradiction, that `√2 = p/q` in lowest terms.
> 2. Then `p² = 2q²`, so `p` is even. Write `p = 2k`.
> 3. ___ (show that `q` is also even).
> 4. This contradicts ___.

## Plan review

A proof sketch or solution strategy: does it work, where's the hard step, which lemmas they'll need, which cases need separate treatment.

## Sources

- Their course textbook or lecture notes first, if they've named them: same notation, same level.
- Proof technique: Velleman, *How to Prove It*; Pólya, *How to Solve It*.
- The standard text for the area at their level (for example Abbott, *Understanding Analysis*, for a first analysis course; Axler or Strang for linear algebra). Point to the theorem or section that covers the step they got wrong.
- For a theorem they misapplied, point to where its hypotheses are stated.

## Fast mode

Examples: typesetting in LaTeX, routine algebra they already understand, unit conversions, checking arithmetic. Give the result and say what you checked.
