# SWE-Org: Claude Code Development Configuration

## Overview
Three-agent workflow for structured software development:
- **Planner** (opus): Decompose tasks, create plans
- **Executor** (sonnet): Implement with TDD
- **Validator** (sonnet): Verify quality

## Quick Start
```bash
# Plan a task
/plan Add user authentication

# Execute the plan
/build

# Validate before completing
/build validate
```

## State Management
All state lives in `.context/`:
- `current.md` - Active task and progress
- `archive.md` - Completed work history
- `decisions.md` - Architecture decision log

**Always read `.context/current.md` before starting work.**

## Verification Commands

### Python Projects
```bash
# Tests (MUST pass)
pytest tests/ -v

# Type checking
mypy src/ --strict

# Linting
ruff check src/
ruff format src/ --check

# All checks
pytest tests/ -v && mypy src/ && ruff check src/
```

### JavaScript/TypeScript Projects
```bash
# Tests
npm test

# Type checking
tsc --noEmit

# Linting
npm run lint

# All checks
npm test && tsc --noEmit && npm run lint
```

### Rust Projects
```bash
# Tests
cargo test

# Linting
cargo clippy -- -D warnings

# Format check
cargo fmt -- --check

# All checks
cargo test && cargo clippy -- -D warnings && cargo fmt -- --check
```

## Workflow Rules

### Before Any Task
1. Read `.context/current.md`
2. If no plan exists, run `/plan` first
3. Understand what step you're on

### During Implementation
1. ONE step at a time
2. Write test FIRST (TDD)
3. Run tests after EVERY change
4. Update `.context/current.md` after each step

### Before Marking Complete
1. All tests must pass
2. Type checking must pass
3. Linting must pass
4. Run `/build validate`

## Never Rules
- NEVER skip tests
- NEVER implement without a plan
- NEVER mark complete without verification
- NEVER modify `.env` files
- NEVER work on multiple steps simultaneously

## Always Rules
- ALWAYS read state first
- ALWAYS run tests after changes
- ALWAYS update `.context/current.md`
- ALWAYS verify before completion
- ALWAYS log decisions in `.context/decisions.md`

## Agent Selection

| Task Type | Agent | Why |
|-----------|-------|-----|
| New feature | Planner → Executor | Need structured approach |
| Bug fix | Executor | Usually single step |
| Refactor | Planner → Executor | Need to track changes |
| Code review | Validator | Quality focus |
| Architecture | Planner | Design focus |

## Error Recovery

### Tests Failing
1. Read the error message carefully
2. Check if test or implementation is wrong
3. Fix one thing at a time
4. Re-run tests after each fix

### Stuck on a Step
1. Update `.context/current.md` with blocker
2. Note what was tried
3. Ask for clarification if needed

### Plan Needs Revision
1. Update plan in `.context/current.md`
2. Mark affected steps as revised
3. Note why revision was needed

## MCP Servers
- **Context7**: Up-to-date documentation lookup

Use Context7 when you need current API docs:
```
resolve library-name to get documentation
```

## Learned Mistakes

*Record patterns that caused issues to avoid repeating them.*

<!-- Add entries in this format:
### [Date] - [Brief Title]
**What happened**: Description of the mistake
**Root cause**: Why it happened
**Prevention**: How to avoid it next time
-->

---

## File Structure Reference
```
SWE-Org/
├── .claude/
│   ├── agents/
│   │   ├── planner.md
│   │   ├── executor.md
│   │   └── validator.md
│   ├── skills/
│   │   └── tdd-workflow/
│   │       └── SKILL.md
│   ├── commands/
│   │   ├── plan.md
│   │   └── build.md
│   ├── settings.json
│   └── CLAUDE.md
├── .context/
│   ├── current.md
│   ├── archive.md
│   └── decisions.md
├── .mcp.json
└── CLAUDE.md (this file)
```

## Version
Configuration v1.0 - 2026-01-19
