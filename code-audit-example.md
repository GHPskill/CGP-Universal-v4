# Example: code audit

A user supplies a checkout function and asks CGP to find and fix defects.

Expected CGP behavior:
1. Read the stated business rules and derive observable conditions.
2. Inspect the actual function and identify candidate defects without assuming every suspicion is confirmed.
3. Create safe tests for invalid quantities, unknown products, coupon casing, discount eligibility, shipping threshold, negative totals, and monetary precision.
4. Execute tests only if a runtime is available; otherwise label them as proposed or reasoned tests, not executed tests.
5. Fix only if requested, then rerun the same tests and relevant regression cases.
6. Report exact evidence, remaining gaps, and whether the runtime was actually used.

A code review without execution must be labeled static review only.
