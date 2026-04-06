# Production Review Fix Plan

## Title

- Review target: <branch-name> vs main
- Status: Ready for implementation
- Date: <yyyy-mm-dd>
- Plan path: `docs/plans/<branch-name>-review-fixes.md`

## Summary

Short explanation of why the branch is not production ready.

## Review Outcome

- Production ready: No
- Failure reason: blocker and/or major concerns found

## Confirmed Context

- Relevant repository facts confirmed during review
- Commands run and their outcomes
- Files or areas reviewed

## Blocker Issues

### 1. <short issue title>
- Severity: Blocker
- Why this matters:
- Evidence:
- Affected files:
- Required change:
- Validation after fix:

## Major Issues

### 1. <short issue title>
- Severity: Major
- Why this matters:
- Evidence:
- Affected files:
- Required change:
- Validation after fix:

## Possible Risks / Open Questions

- List only unresolved risks or questions that are not confirmed issues
- Mark whether each item is blocking or non-blocking

## Files / Areas Likely Touched

- `path/to/file`
- `path/to/another-file`

## Step-by-Step Implementation Plan

1. Address blocker issues first, in dependency order.
2. Fix each major issue with the minimum safe production-ready change.
3. Update or add tests for changed behavior.
4. Re-run validation and confirm no regressions.

## Acceptance Criteria

- All blocker issues are resolved.
- All major issues are resolved.
- Updated code follows project conventions.
- Lint passes.
- Typecheck passes.
- Relevant tests pass.
- No new confirmed risks are introduced.

## Validation

- Run `npm run lint`
- Run `npm run typecheck`
- Run targeted tests for the affected changed files when present
- Perform any issue-specific manual or automated verification noted above

## Notes for Implementing Agent

- Do not broaden scope beyond the issues listed here.
- Ask follow-up questions only if required to resolve an open question or ambiguous requirement.
- Prefer minimal, production-safe fixes.
