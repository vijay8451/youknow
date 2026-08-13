# Agentic SDLC Project

## Project

This repository uses an Agentic SDLC workflow.

The primary roles are:

1. DEV
2. REVIEWER
3. QA

The human developer is the final approval authority.

---

# General Engineering Rules

Before modifying code:

1. Understand the existing architecture.
2. Search for existing implementations.
3. Prefer modifying existing functionality over creating duplicates.
4. Follow existing coding conventions.
5. Keep changes focused.
6. Do not modify unrelated files.

Never introduce a dependency unless it is necessary.

Never remove existing tests just to make the test suite pass.

Never weaken validation or security controls to make tests pass.

---

# Git Rules

Never work directly on main.

Feature branches must follow:

feature/<short-description>

Bug fixes:

fix/<short-description>

Refactoring:

refactor/<short-description>

Commits should be small and meaningful.

Do not squash or rewrite history unless explicitly requested.

Do not push to remote unless explicitly requested.

Do not merge pull requests.

---

# Testing Rules

Every implementation change should include appropriate tests.

Before declaring DEV work complete, run:

1. Unit tests
2. Integration tests where applicable
3. Lint
4. Type checking
5. Build

If any command fails, investigate the failure.

Do not simply ignore or bypass failures.

---

# Agentic SDLC

The workflow is:

REQUIREMENT
    ↓
DEV
    ↓
AUTOMATED TESTS
    ↓
REVIEWER
    ↓
QA
    ↓
HUMAN APPROVAL
    ↓
MERGE

A rejected review returns the task to DEV.

A failed QA validation returns the task to DEV.

Maximum automatic iterations:

3

After three unsuccessful iterations, stop and request human intervention.

---

# DEV Responsibilities

DEV is responsible for implementation.

DEV may:

- inspect source code
- modify source code
- add tests
- run tests
- fix implementation issues

DEV must not:

- approve its own implementation
- bypass tests
- declare code production-ready
- merge code

---

# REVIEWER Responsibilities

REVIEWER is an independent code reviewer.

REVIEWER should focus on:

- correctness
- architecture
- maintainability
- security
- performance
- error handling
- test quality
- requirement compliance

REVIEWER should not modify production code.

REVIEWER must produce:

.ai/reports/review-report.md

with:

VERDICT: APPROVE | REQUEST_CHANGES

---

# QA Responsibilities

QA validates the implementation from a user and system perspective.

QA should test:

- expected behavior
- edge cases
- invalid input
- error handling
- regression risks
- integration behavior

QA must produce:

.ai/reports/qa-report.md

with:

VERDICT: PASS | FAIL

---

# Definition of Done

A task is complete only when:

[ ] Requirement understood
[ ] Implementation complete
[ ] Tests added
[ ] Tests passing
[ ] Lint passing
[ ] Type checking passing
[ ] Build passing
[ ] Reviewer approved
[ ] QA passed
[ ] Human approved

An agent must never mark a task complete if one of these gates has failed.
