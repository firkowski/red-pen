# Problem solving

Solutions to exam, homework and interview problems, case studies, estimates (Fermi problems), puzzles, algorithm design on paper, strategy questions, and work from fields with no reference of their own.

## Pin down first

- The exact question and the form the answer should take. A correct answer to a different question is a common error.
- The constraints: allowed methods, time limits, assumptions given.
- Whether there's one right answer (a math problem), a range of good answers (an estimate, a design question) or a defensible position (a case study).

## Say directly

Anything with real-world stakes that's wrong in a harmful direction: a medical, legal, financial or safety conclusion.

## What to check

### Draft: the core idea and approach

- It answers the question asked, all parts.
- The approach is valid for this problem.
- The key insight or decisive step is right.

### Standard adds

- Reasoning holds at each step; arithmetic and units are right.
- Assumptions stated, reasonable and actually used; hidden assumptions that change the answer.
- Edge and special cases, and other reasonable readings of the question.
- A grader, interviewer or reader could follow it.

By type:
- **Exam and homework problems:** the method expected for the course, each step justified, the final answer clear with units. For proofs and derivations, also use `math.md`.
- **Algorithm and interview problems:** correctness on empty, single, duplicate and extreme inputs; time and space complexity stated and right; a simpler approach considered first; reasoning explained.
- **Estimates:** a sensible breakdown into factors, each roughly right and justified, correct orders of magnitude, a sanity check against something known.
- **Case studies and strategy questions:** the key issue identified, analysis grounded in the given facts, options compared, a recommendation that follows, risks acknowledged.
- **Puzzles:** airtight logic, all cases considered, the answer checked against every condition.

### Strict adds

- Every step shown and justified; nothing left for the reader to fill in.
- Notation, units and significant figures consistent.
- The answer in exactly the requested form, with the final result clearly marked.
- Presentation: order, layout, legibility.

## Unfamiliar fields

For work from a field with no reference here (law, medicine, music theory, finance, chemistry, a language exercise), work out what "correct" means first:
- What do experts in this field check first? (A lawyer checks the governing rule and its exceptions; a chemist checks stoichiometry and units; a translator checks meaning before style.)
- What mistakes do beginners in this field make most?
- What concrete check is available? (Recompute, look up the rule, test against an example.)

Then apply the core workflow. If the work touches regulated or high-stakes advice, say so plainly and don't present the review as professional advice.

## Checks you can run

- Re-read the question and compare it with what was answered.
- Plug the answer back into the problem's conditions.
- Test small or extreme cases.
- Redo the arithmetic and check units.
- For estimates, compare with a known reference value.

## Re-reviews

Check the changed steps and the final answer. If an early step changed, recheck everything that depends on it.

## Example hints

- "Re-read part (b). What does it ask for?"
- "What does your algorithm do with an empty array?"
- "Where did the factor of 365 come from, and is it per year or per day?"
- "Which fact in the case supports this recommendation?"
- "What's the complexity of the inner loop?"

## Skeleton

The solution structure with the key step blank: setup and final check written out, the crucial insight or calculation left for them.

## Plan review

The approach before they solve it: whether the method suits the problem, where the hard part is, what they'll need to check at the end.

## Sources

- Their course material first, then the field's standard intro text (Pólya for general problem solving; CLRS for algorithms and complexity).
- In an unfamiliar field, point to primary sources (the statute, the clinical guideline, the regulator's page) and say plainly when you're not sure what the standard reference is.

## Fast mode

Examples: checking arithmetic, formatting a solution, converting units, typesetting.
