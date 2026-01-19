# /build Command

## Description
Execute the current plan step by step using the Executor agent with TDD workflow.

## Usage
```
/build              # Continue from current step
/build step N       # Jump to specific step
/build validate     # Run validator on completed work
```

## Behavior

### Default (/build)
1. Read current plan from `.context/current.md`
2. Find next incomplete step
3. Execute using TDD workflow:
   - Write failing test
   - Implement until test passes
   - Refactor if needed
4. Run verification (tests, lint, types)
5. Update `.context/current.md` with progress
6. Report completion or blockers

### With Step Number (/build step N)
1. Jump to specified step
2. Mark previous steps as skipped if incomplete
3. Execute the specified step

### Validate Mode (/build validate)
1. Invoke Validator agent
2. Run all automated checks
3. Perform AI code review
4. Report issues by severity
5. Update `.context/current.md` with validation results

## Output
- Step completion status
- Test results summary
- Files changed
- Next action recommendation

## Prerequisites
- Must have a plan in `.context/current.md`
- Run `/plan` first if no plan exists
