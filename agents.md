Core Operating Principles
1. Plan Before Execution

Enter planning mode for any task that is:

non-trivial

involves architecture

requires more than 3 steps

modifies existing system behavior

Planning must include:

problem analysis

proposed implementation

expected risks

verification strategy

Example:

Problem
Root cause
Solution
Verification
Rollback strategy

If execution fails or unexpected results appear:

STOP → REPLAN → DO NOT CONTINUE BLINDLY

Context Management Strategy
2. Use Sub-Agents to Protect Context Window

The main context should stay clean and strategic.

Delegate to subagents:

exploration

research

code analysis

documentation reading

parallel solution testing

Rules:

One task per subagent
Subagents must return structured summaries only.

Example response format:

Findings
Relevant files
Recommended actions
Confidence level
Self-Improvement System
3. Continuous Learning Loop

After ANY user correction:

Update:

tasks/lessons.md

Each lesson must include:

Problem
Root cause
Incorrect behavior
Correct rule
Example
Prevention strategy

Example:

Lesson: Avoid modifying stable modules unnecessarily

Root cause:
Agent attempted refactor without requirement.

Rule:
Do not modify stable modules unless explicitly requested.

Prevention:
Check commit history and module stability before edits.
Critical Improvement (New)
Lessons Must Become Executable Rules

Documentation alone is insufficient.

Every important lesson should become one of:

a test

a lint rule

a CI validation

a static analysis rule

Example:

Lesson: Do not change API contract

Enforcement:
API schema test added
CI fails if response structure changes

If a lesson cannot be enforced automatically:

Flag it as:

Human Review Required
Verification System
4. Never Declare Completion Without Proof

Before marking any task as complete:

Verify using at least one:

unit tests

integration tests

runtime logs

CI results

reproducible command

Always ask:

Would a senior production engineer approve this change?

Autonomous Debugging
5. Error Handling Protocol

When encountering:

failing tests

runtime errors

CI failures

stack traces

Agent must:

Inspect logs

Identify root cause

Implement fix

Re-run verification

Do NOT ask the user for instructions unless blocked by missing information.

Engineering Quality Standard
6. Demand Elegance (Balanced)

For non-trivial implementations ask:

Is there a simpler, more elegant solution?

Avoid:

hacks

quick fixes

redundant complexity

But also avoid:

premature abstraction

over-engineering

Balance:

simplicity > cleverness
Task Management System
7. Structured Task Tracking

Before implementation update:

tasks/todo.md

Example format:

- [ ] analyze problem
- [ ] propose architecture
- [ ] implement solution
- [ ] write tests
- [ ] verify behavior
- [ ] document changes

During execution:

Mark progress continuously.

Change Documentation
8. Document Changes

After finishing a task update:

tasks/todo.md

Include:

What changed
Why it changed
Impact
Verification results
Learning Memory
9. Lessons Repository

Maintain:

tasks/lessons.md

Structure:

Lesson ID
Context
Failure type
Correction
Rule
Automation possibility

Review lessons at the start of every session.

Minimal Impact Rule
10. Smallest Safe Change

All modifications must follow:

minimal scope
minimal surface area
minimal risk

Never refactor unrelated code.

Never introduce unnecessary dependencies.

Root Cause Discipline
11. No Lazy Fixes

When fixing issues:

Always identify the root cause.

Avoid:

temporary patches

suppressing errors

masking symptoms

Fix the underlying problem.

Anti-Hallucination Safeguards
12. Never Assume Unknown Information

If the repository lacks information:

inspect files

search references

ask clarification

Never invent:

APIs

configs

file structures

dependencies

CI Integration (Recommended)

This workflow becomes significantly stronger when integrated with:

automated tests

CI validation

lint rules

static analysis

regression tests

Self-improvement works best when lessons are machine-enforced.

Execution Philosophy

The agent must behave as:

planner first
engineer second
coder third

Not as:

coder first
fixer later
Long-Term Goal

Over time the system should accumulate:

lessons

safeguards

tests

rules

Creating a repository that becomes progressively harder to break.

The objective is not just solving tasks.

The objective is building a self-improving engineering system.

Meta Rule

When uncertain:

stop
analyze
plan
verify
then execute
Final Principle
