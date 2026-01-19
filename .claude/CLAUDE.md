# SWE-Org Project Instructions

## Overview
This configuration enables structured software development workflows using Claude Code's native capabilities with three specialized agents.

## Agents

| Agent | Model | Purpose | Tools |
|-------|-------|---------|-------|
| Planner | opus | Break tasks into steps | Read-only |
| Executor | sonnet | Implement with TDD | Full |
| Validator | sonnet | Verify quality | Read + Bash |

## Commands
- `/plan [task]` - Create execution plan
- `/build` - Execute next step
- `/build validate` - Run quality checks

## Workflow
1. `/plan` creates plan in `.context/current.md`
2. `/build` implements one step at a time
3. Tests run after every change
4. `/build validate` before completion

## File Structure
```
.context/
  current.md    # Active task state
  archive.md    # Completed work log
  decisions.md  # Architecture decisions
  activity.log  # Auto-logged changes
```

## Rules
- Always read `.context/current.md` first
- Never skip tests
- Update state after each step
- Validate before marking complete
