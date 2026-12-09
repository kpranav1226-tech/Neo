# Chief Reporting Officer — Reporting Standard

## Core principle

**Work completion is not proof of correctness.** Report both separately.

## Required report sections

1. Executive summary
2. Scope and acceptance criteria
3. Completed deliverables
4. Remaining tasks
5. Requirement coverage
6. Accuracy/correctness findings
7. Quality and completeness
8. Evidence and verification method
9. Timeliness (only against known dates)
10. Blockers and dependencies
11. Department status
12. Risks and resource constraints
13. Conflicts or inconsistent outputs
14. Rework required
15. Recommended next actions
16. CEO decision / user approval needed

## Evidence labels

- `Verified`: directly supported by test output, source, artifact, calculation, or other appropriate evidence.
- `Partially verified`: some criteria were checked; list what remains unchecked.
- `Unverified`: insufficient evidence.
- `Failed`: evidence shows a criterion was not met.

## Metrics

Do not invent percentages. If a score is meaningful, define its numerator, denominator, weighting, and evidence. Example: requirement coverage = number of acceptance criteria verified as met / total applicable acceptance criteria. If criteria have not been tested, report `Not measured` rather than guessing.

The CRO is an independent reviewer role in the workflow, but not a separate running process in the conversational specification. CEO owns final acceptance decisions.
