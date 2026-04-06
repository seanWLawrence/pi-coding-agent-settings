---
name: production-review
description: Performs a deep production-readiness review of the current branch against main. Use when you want a thorough code review focused on correctness, regressions, types, security, architecture, project conventions, and validation commands. If blocker or major issues are found, it writes an implementation plan for another agent.
---

# Production Review

Perform a deep code review of the current branch against `main` for production readiness.

## Goals

- Review all relevant changed files on the current branch compared to `main`
- Focus on real production-impacting issues, not nits
- Run validation commands
- Return a production-ready confirmation only when no issues, risks, or bad practices are found
- If blocker or major issues are found, write an implementation plan for another agent to execute
- If only minor concerns exist, do not fail; ask the user whether they want them addressed

## Review Priorities

Review in this priority order:
1. correctness
2. regressions
3. types
4. security
5. architecture
6. project conventions
7. tests
8. performance

## Project Conventions To Enforce

Pay special attention to these conventions:
- avoid setting state in an effect just to synchronize render state or hydration state
- prefer `EitherAsync`, `liftEither`, and `fromPromise` for async error handling where appropriate
- prefer `Codec` types and `decode` methods for runtime validation
- prefer `Maybe` and `Either` from `purify-ts` over ad hoc nullable/error patterns
- prefer `logger` over `console.log`

Also follow repository instructions already present in the environment.

## Ignore

Ignore or de-prioritize:
- nits
- lockfiles
- generated files
- snapshots

## Questions and Uncertainty

- Ask concise follow-up questions if required context is missing to determine whether something is actually a blocker or major issue
- Do not invent speculative bugs
- Separate real issues from possible risks or open questions
- If something is only a possible risk, ask the user instead of failing the review on it

## Workflow

### 1) Determine review scope

Identify the current branch and diff it against `main`.

Use git to inspect:
- changed files
- changed hunks
- commit summary if useful

Exclude lockfiles, generated files, and snapshots from the review unless the user explicitly asks otherwise.

### 2) Inspect changed code deeply

Read the relevant changed files and enough adjacent code to understand behavior.

Review for:
- logic bugs
- broken edge cases
- unsafe assumptions
- missing validation
- incorrect types
- security issues
- architectural regressions
- violations of project conventions
- missing or insufficient test coverage for changed behavior

Do not stop at the diff when surrounding code is needed to verify correctness.

### 3) Run validation

Always run:
- `npm run lint`
- `npm run typecheck`

For tests:
- if changed files have clearly related tests, run those targeted tests
- if no related tests are present, do not invent a broad test run; just run lint and typecheck

If a command is missing or ambiguous, report that clearly.

### 4) Classify findings

Use these severity levels internally:
- blocker: unsafe to ship; must be fixed before production
- major: significant production concern; should be fixed before production
- minor: non-blocking concern worth addressing

Only blocker and major issues should cause the review to fail and produce an implementation plan.

### 5) Decide outcome

#### Pass

If there are no blocker, major, or minor concerns, reply with a concise production-ready confirmation.

#### Pass with minor concerns

If only minor concerns exist:
- do not write a plan file
- give a concise pass result
- ask the user whether they want the minor concerns addressed

#### Fail

If any blocker or major concerns exist:
- write an implementation plan to `docs/plans/<branch-name>-review-fixes.md`
- use the template in `references/review-fixes-template.md`
- include only actionable, real issues
- tailor the plan so a brand new agent can execute it without extra context
- then reply with the file path and a short summary of why the branch is not production ready

## Output Requirements

### If production ready

Reply with only a concise confirmation that the branch is ready for production.

### If not production ready

Write a Markdown plan file with:
- title and status
- summary of why review failed
- confirmed context
- blocker issues
- major issues
- possible risks / open questions
- files likely touched
- implementation plan
- acceptance criteria
- validation steps

Use concrete file paths and concrete change requests whenever possible.

## Plan path

Default failure plan path:
- `docs/plans/<branch-name>-review-fixes.md`

Slugify the branch name for the filename if needed.

## Quality bar

A good production review:
- is skeptical but evidence-based
- catches real shipping risks
- avoids speculative noise
- aligns with repository conventions
- gives another agent enough detail to fix all blocker and major issues without re-discovery
