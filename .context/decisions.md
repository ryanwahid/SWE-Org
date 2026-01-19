# Architectural Decisions Log

## Format
Each decision should include:
- **Date**: When decided
- **Context**: What prompted this decision
- **Decision**: What was decided
- **Rationale**: Why this approach
- **Consequences**: What this enables/prevents

---

## Decisions

### ADR-001: Three-Agent Architecture
**Date**: 2026-01-19
**Context**: Need structured workflow for complex development tasks
**Decision**: Use Planner (opus), Executor (sonnet), Validator (sonnet)
**Rationale**:
- Opus for planning (better at architecture/decomposition)
- Sonnet for execution (faster, good enough for implementation)
- Separation prevents scope creep in each phase
**Consequences**:
- Clear handoffs between phases
- State must be persisted between agent invocations
- Slightly more overhead for simple tasks
