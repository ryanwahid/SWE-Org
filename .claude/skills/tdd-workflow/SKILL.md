# TDD Workflow Skill

## Trigger
Activated when implementing features or fixing bugs that require code changes.

## Description
Test-Driven Development workflow that ensures code quality through the Red-Green-Refactor cycle.

## Workflow

### Phase 1: Red (Write Failing Test)
1. Understand the requirement
2. Write a test that describes expected behavior
3. Run test to confirm it fails with expected error
4. If test passes, the test is wrong or feature already exists

### Phase 2: Green (Make Test Pass)
1. Write the minimum code to make the test pass
2. Don't optimize or refactor yet
3. Run tests after each small change
4. Stop immediately when tests pass

### Phase 3: Refactor (Improve Code)
1. Only refactor when all tests are green
2. Improve code quality, remove duplication
3. Run tests after each refactor step
4. Never change behavior during refactor

## Commands by Language

### Python
```bash
# Run all tests
pytest tests/ -v

# Run specific test
pytest tests/test_file.py::test_name -v

# Run with coverage
pytest tests/ --cov=src --cov-report=term-missing
```

### JavaScript/TypeScript
```bash
# Run tests
npm test

# Run specific test
npm test -- --grep "test name"

# Watch mode
npm test -- --watch
```

### Rust
```bash
# Run tests
cargo test

# Run specific test
cargo test test_name

# With output
cargo test -- --nocapture
```

## Success Criteria
- All tests pass
- No test was written after the implementation
- Each test tests one thing
- Tests are deterministic (no flaky tests)

## Anti-Patterns to Avoid
- Writing tests after code (not TDD)
- Writing multiple tests before any implementation
- Making tests pass by deleting assertions
- Skipping the refactor phase
- Testing implementation details instead of behavior
