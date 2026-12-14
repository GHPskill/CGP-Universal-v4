# CGP — Cross-domain Grounded Proof

CGP is a general-purpose AI verification skill. It helps an AI agent independently determine what should be checked, choose domain-appropriate methods, perform safe checks with available tools, challenge apparent success, and report evidence-backed results.

## Supported work

Writing, editing, translation, summaries, research, factual claims, mathematics, spreadsheets, data analysis, planning, recommendations, visual design, images, presentations, files, conversions, code, websites, applications, APIs, databases, integrations, and tool-mediated actions. For unfamiliar tasks, CGP derives verification criteria from the user's goal instead of forcing a predefined checklist.

## Package structure

```text
cgp/
├── SKILL.md
├── README.md
├── references/
│   ├── verification-methods.md
│   └── report-template.md
└── examples/
    ├── code-audit-example.md
    └── non-code-verification-example.md
```

## Installation

Install the complete `cgp/` folder using the skill installation method supported by your AI agent. Keep `SKILL.md` at the root of the `cgp` folder and retain the `references/` and `examples/` directories. Exact installation steps vary by host; this package does not automatically grant shell, browser, network, file, or external-service access.

## Quick activation test

Ask the agent to verify a supplied artifact without telling it where the errors are. A working installation should independently derive acceptance criteria, choose relevant checks, execute available checks, report evidence and unknowns, and avoid claiming tests that did not run.

## Important limitations

- CGP is an instruction package, not a standalone testing engine.
- Results depend on the host agent following the skill and the tools, permissions, runtime, and evidence available to it.
- No skill can guarantee 100% detection of all errors across all domains.
- `PASS` means the stated condition passed the checks actually performed; it does not prove universal correctness or security.
- Verify host compatibility and actual skill loading in the target agent. A successful ZIP integrity check is not an installation test.
