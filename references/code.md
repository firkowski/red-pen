# Code

Application code, scripts, notebooks, configs and infrastructure files, and technical or numerical code (robotics, control, optimization, graphics, ML, signal processing). For notebooks that analyse data, also read `data.md`.

## Pin down first

- What the code should do and who depends on it: a throwaway script, a library others call, code that runs on hardware.
- For technical code, the formulation, paper or conventions it follows. Ask if it's unclear and matters. Otherwise state the conventions you're assuming (frames, quaternion order, units) in one line, since many errors are only errors relative to a convention.

## Say directly

- Security: injection; untrusted input reaching a shell, query, file path or deserializer; secrets in code; missing authorization checks.
- Hardware safety: a sign flip in a controller, a limit checked in the wrong frame or units, a watchdog or emergency stop that can't fire.

## What to check

### Draft: the core idea and approach

- The algorithm or method is right for the problem.
- Data flow and state ownership make sense.
- For technical code, the concept is implemented faithfully:
  - **Conventions:** transform direction (`T_world_body` vs `T_body_world`), active vs passive rotations, quaternion order (wxyz vs xyzw), Hamilton vs JPL, Euler angle order, row vs column vectors, units, angle wrapping.
  - **The math:** cost or constraint terms that don't match the formulation, missing terms, off-by-one indices over a horizon, sign errors, wrong Jacobians, a discretization that doesn't match the continuous model.
  - **Numerics:** an explicit inverse where a solve or factorization belongs, a decomposition whose assumptions don't hold (Cholesky on a matrix that isn't positive definite), poor conditioning or scaling, rotations drifting from orthogonal.
  - **Optimization:** a non-convex problem given to a convex solver, conflicting constraints, unhandled infeasibility.

### Standard adds

- Correctness in detail: off-by-one errors, null or missing values, integer vs float division, floating-point comparisons, time zones.
- Edge cases: empty, single-element, very large and malformed inputs.
- Failure handling: errors swallowed or surfacing far from their cause, ignored solver status, unchecked return values.
- Concurrency and timing: races between callbacks, blocking calls in control loops, mixed clocks, stale sensor data used as fresh.
- Input assumptions the math needs: symmetric or positive definite matrices, normalized quaternions, full-rank Jacobians, sorted timestamps.
- Design: responsibilities, coupling, interfaces that will be hard to change.
- Clarity: whether someone else could follow and modify it.
- Performance, only where it matters at their scale.

### Strict adds

- Tests: coverage of the main paths, edge cases and failure paths; tests that would actually fail if the code broke.
- Error messages and logging useful to whoever debugs this later.
- Naming, docstrings and comments that match the code.
- Project conventions, dead code, leftover debug output, TODOs, pinned dependencies.
- Resource handling: files, sockets and locks closed; no unbounded growth.

Skip anything a linter, formatter or type checker would catch; say once that a tool could handle it.

## Checks you can run

- The code or its tests. Report the failing input and observed vs expected result.
- `R @ R.T` close to the identity and `det(R)` close to 1.
- A transform followed by its inverse gives the identity.
- An analytic Jacobian matches finite differences.
- Solver residuals or KKT conditions are small, and the solver status is checked.
- A case with a known answer (a double integrator, a 90° rotation, an empty list).
- Agreement with a reference library such as NumPy, SciPy or Eigen.

## Re-reviews

Use `git diff` (or `git diff <commit>` against the reviewed commit) and read the changed hunks with context. Re-run the tests covering the changed code, or the whole suite if it's fast. If a change touches a shared interface, signature, constant or convention, search for its uses (`grep -rn`) and check those call sites.

## When they're stuck on a bug

Read the error and the code, run it if you can, then point to the most likely cause with a hint question and a confirming check ("Print `dt` inside the loop. Is it ever zero?").

## Example hints

- "What indices does `range(len(nums) - 1)` produce for two items?"
- "Does `T` map body to world or world to body here?"
- "What does your cost penalize at the last step of the horizon?"
- "What happens to this loop if the sensor callback never fires?"
- "Is `A` guaranteed positive definite when you call `cholesky`?"

## Skeleton

Their own structure with blanks for the key parts:

```python
def average(nums):
    if ___:          # what should empty input do?
        ___
    return ___ / len(nums)
```

## Plan review

Interfaces, data flow, state ownership, error-handling strategy and, for technical work, the formulation itself: model, cost, constraints, conventions, choice of solver or decomposition.

## Sources

- Official docs for the exact language, library and version they use (Python docs, cppreference, MDN, the library's API reference), then the language spec, man pages and RFCs.
- Security: OWASP Cheat Sheets and the matching CWE entry.
- Numerics: Goldberg, *What Every Computer Scientist Should Know About Floating-Point Arithmetic*; Higham, *Accuracy and Stability of Numerical Algorithms*; Golub and Van Loan, *Matrix Computations*.
- Rotations and estimation: Solà, *Quaternion kinematics for the error-state Kalman filter*, for convention and Jacobian mistakes.
- Avoid Q&A threads that contain their exact fix while you're in review mode.

## Fast mode

Examples: a one-off plotting script, boilerplate, config, a test harness, a migration, an obscure dependency error. Edit files, run the result, give the root cause in one sentence for bugs. In review mode, point to file:line and add `REVIEW:` comments only when asked.
