# CGP Verification Methods

This is an adaptive reference, not a mandatory checklist. Choose only methods relevant to the task and available in the environment.

## Evidence strength

- **Direct:** observed execution, authoritative source, reproducible calculation, validated output, or confirmed resulting state.
- **Corroborating:** independent source or method that supports the result.
- **Indirect:** static inspection, plausible inference, or documentation without direct execution.
- **Absent:** no usable evidence.

Important PASS findings should normally have direct evidence. High-impact claims should use corroboration where practical.

## Writing and language

- Compare output with the original request and source material.
- Check omissions, additions, meaning shifts, factual claims, tone, audience, formatting, and constraints.
- For translations, inspect idioms, negation, numbers, names, modality, and implied certainty.
- For summaries, verify that key conclusions and caveats are preserved and unsupported details were not added.

## Research and claims

- Prefer primary sources, official documentation, original datasets, and reputable institutions.
- Confirm source identity, publication/update date, jurisdiction, scope, and exact claim support.
- Check whether sources are independent or merely repeat one another.
- Separate verified facts, estimates, interpretations, and disputed claims.

## Calculations and data

- Recalculate important results independently using a different route where practical.
- Check units, precision, rounding, sign, boundaries, missing values, duplicates, type coercion, and formula references.
- Compare totals with component sums and validate a sample of rows manually.
- State assumptions and treatment of missing or invalid values.

## Planning and recommendations

- Check goal alignment, dependencies, sequencing, resources, costs, deadlines, prerequisites, risks, and fallback plans.
- Identify assumptions that could invalidate the plan.
- Do not represent estimates as guaranteed outcomes.

## Visual and creative artifacts

- Inspect the actual rendered artifact, not only the prompt or source description.
- Check required elements, text accuracy, clipping, contrast, legibility, hierarchy, consistency, and target-size behavior.
- Label subjective aesthetic judgments as subjective.

## Files and conversions

- Confirm exact output path and file existence using available tools.
- Open or parse the output with an appropriate reader.
- Check expected pages/sheets/sections/records, encoding, formatting, and content fidelity.
- Compare source and output for omissions or unintended changes.

## Software and technical systems

- Static review: logic, input validation, error handling, auth, data flow, secrets, dependencies, and configuration.
- Dynamic checks: unit, integration, end-to-end, browser, API, performance, accessibility, and security checks as appropriate.
- Discover actual scripts and commands from project files. Never invent them.
- Test invalid, boundary, empty, duplicate, and unauthorized inputs using safe fixtures.
- Verify persistence with a fresh read when safe.
- Separate static findings from reproduced runtime defects.

## External actions

Track action state precisely:
1. Prepared — content or request drafted.
2. Attempted — tool/action invoked.
3. Accepted — service acknowledged the request.
4. Completed — service reports completion.
5. Independently confirmed — resulting state was checked through a separate observation.

Do not claim a later state based only on evidence for an earlier state.

## Security and safety

- Prefer read-only inspection and isolated test environments.
- Never print secrets or personal data into the report.
- Do not probe third-party systems without authorization.
- Do not execute destructive commands or production changes without explicit authorization.
- If safe verification is not possible, record the blocker and mark the check UNKNOWN.

## Adversarial checks

Where relevant, test edge cases, contradictory evidence, malformed inputs, stale information, hidden assumptions, environmental differences, and failure paths. Do not create dangerous real-world scenarios merely to test a system; use synthetic fixtures or safe simulations.
