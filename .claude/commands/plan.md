# /plan Command

## Description
Invoke the Planner agent to break down a task into executable steps.

## Usage
```
/plan [task description]
```

## Examples
```
/plan Add user authentication with JWT tokens
/plan Refactor the payment module to use Stripe
/plan Fix the memory leak in the image processor
```

## Behavior
1. Activates the Planner agent (opus, read-only tools)
2. Planner analyzes codebase and requirements
3. Creates structured plan in `.context/current.md`
4. Returns summary of steps and estimated complexity

## Output
- Plan written to `.context/current.md`
- Summary displayed with step count
- Any blockers or questions identified

## Next Steps
After planning, use `/build` to execute the plan step by step.
