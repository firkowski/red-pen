# Designs and plans

System and architecture designs (software, robotic, mechanical or electrical systems at the block-diagram level), safety analyses (FMEA, hazard analysis, fault trees), test plans, project plans and estimates, and decision documents. For how the document reads, also read `writing.md`.

## Pin down first

- The goal, and the requirements or constraints it must meet, with the hard limits marked.
- Scale and context: a prototype or a product, one robot or a fleet, a two-week project or a two-year one.
- What's already decided and not up for review.

## Say directly

- Safety-critical gaps: a hazard with no mitigation, a single point of failure in a safety function, no way to stop the system, a test plan that never tests the safety case.
- Security gaps in the architecture.
- Plans that commit people or money to something infeasible.

## What to check

### Draft: the core idea and approach

- The design or plan can meet the key requirements at all.
- The overall architecture or approach suits the scale and context.
- Major alternatives were considered.
- The biggest risks are visible.

### Standard adds

**Designs**
- Requirements traced to where the design handles them; requirements nobody handles.
- Interfaces defined, with clear ownership of data and state.
- Failure modes: single points of failure, behaviour when a dependency is slow, down or wrong, and how failures are detected.
- Data flow and timing: latency budgets, rates, synchronization; for robots, sensor timing, coordinate frames, calibration and real-time loops.
- Scaling and resource assumptions stated with rough numbers.
- How it will be tested, deployed, monitored and updated.

**Safety analyses**
- Hazards from unusual modes: startup, shutdown, maintenance, power loss, communication loss, sensor failure, human error.
- Consistent, justified severity and likelihood ratings.
- Mitigations that reduce the risk rather than describe it, each with verification.
- Common-cause failures: "independent" safeguards sharing a power supply, sensor or piece of software.

**Test plans**
- Each requirement, especially each safety requirement, has a test.
- Edge, failure and recovery cases, not only the normal path.
- Measurable pass and fail criteria decided in advance; test conditions that match real use.

**Project plans and estimates**
- Missing tasks: integration, testing, documentation, review, deployment, rework.
- Dependencies and the critical path, including external ones (suppliers, other teams, approvals).
- The basis for each estimate; best-case planning; unknowns without buffer.
- Risks with owners and responses; milestones that can be checked.

**Decisions**
- Options compared on the same criteria, weighted by what matters.
- The cost of being wrong and how reversible the decision is.
- The recommendation follows from the comparison.

### Strict adds

- Every requirement traced end to end, with verification for each.
- Every failure mode and hazard row complete, with residual risk stated and accepted by the right person.
- Diagrams consistent with the text; terminology and identifiers consistent throughout.
- Open questions listed with owners; assumptions listed explicitly.
- Version, status and approvers recorded.

## Checks you can run

- Walk one realistic scenario, including a failure, through the design step by step.
- Trace two or three key requirements end to end.
- A quick pre-mortem: "It's six months later and this failed. What's the most likely reason?"
- Recompute estimates, budgets and capacity numbers.

## Re-reviews

Diff the document and check the changed parts against the requirements and failure modes they affect. A changed interface or component can invalidate failure analyses, tests and estimates elsewhere, so follow it through.

## Example hints

- "What happens if the IMU stops publishing?"
- "Which component owns the map?"
- "Where does requirement R4 get handled?"
- "Do your two emergency stops share anything that could fail at once?"
- "Where's integration testing in the schedule?"
- "What does this estimate assume about the supplier?"

## Skeleton

A partly filled table or outline with the critical entries left blank, such as an FMEA row with the failure mode filled in and the effect, detection and mitigation left for them.

## Plan review

Plans are the normal case here. Before detailed design, review the problem statement, requirements and top-level options.

## Sources

- The standard that applies to the domain: IEC 61508, ISO 26262 or ISO 13849 for functional safety, IEC 60812 for FMEA, ISO 31000 for risk. Name the clause when you know it, and say when a standard is paywalled.
- Safety analysis: Leveson, *Engineering a Safer World* (STPA).
- Distributed systems: Kleppmann, *Designing Data-Intensive Applications*, plus the docs for the services and tools the design relies on.
- Estimates and schedules: McConnell, *Software Estimation*.

## Fast mode

Examples: a diagram from their description, a Gantt chart, filling a template, converting a table. Flag anything you had to assume.
