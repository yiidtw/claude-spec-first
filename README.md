# claude-spec-first

TLA+ spec-first development workflow plugin for Claude Code. Scaffold specifications, verify with TLC model checker, translate to TypeScript, and validate runtime invariants.

## Installation

```bash
claude --plugin-dir ~/claude_projects/claude-spec-first
```

## Prerequisites

- [TLA+ tools](https://github.com/tlaplus/tlaplus): `java -jar ~/tools/tla2tools.jar`
- Node.js + TypeScript (for translation targets)

## Skills

| Skill | Description |
|-------|-------------|
| `/spec-first:init <name> <desc>` | Scaffold TLA+ spec + BDD scenarios + TS stubs |
| `/spec-first:verify [spec.tla]` | Run TLC model checker, interpret results |
| `/spec-first:translate [spec.tla]` | Translate verified spec to TypeScript |
| `/spec-first:check [src-dir]` | Validate runtime invariant correctness |

## The Spec-First Development Combo

```
1. /spec-first:init         — scaffold spec + BDD + interface stubs
2. (refine TLA+ spec)       — iterate on the specification
3. /spec-first:verify       — model check (fix violations, repeat)
4. /code-review:review      — get spec reviewed by multiple models
5. /spec-first:translate    — generate TypeScript implementation skeleton
6. (implement)              — fill in action bodies
7. /code-review:review      — post-implementation review
8. /spec-first:check        — validate invariant mapping + run tests
```

## Workflow

### 1. Init — Scaffold

Creates a complete project structure from a system description:
- `spec/*.tla` — TLA+ specification with actions, invariants, liveness
- `spec/*.cfg` — TLC model configs (small, medium, large)
- `docs/BDD-SCENARIOS.md` — BDD scenarios mapped to invariants
- `src/` — TypeScript stubs (types, interfaces, errors, invariant checkers)
- `test/` — Test stubs (unit per action, integration per BDD scenario, property)

### 2. Verify — Model Check

Runs TLC and produces a structured report:
- States explored, time taken
- Violation counterexamples with root cause analysis
- Suggested fixes for spec issues

### 3. Translate — Spec to TypeScript

Faithful 1:1 translation following these rules:
- TLA+ CONSTANTS → branded types
- TLA+ VARIABLES → state interfaces with enums
- TLA+ actions → methods with guard checks
- TLA+ invariants → checker functions (`null | InvariantViolation`)
- BDD scenarios → integration test skeletons

### 4. Check — Runtime Validation

Verifies the implementation against the spec:
- Invariant mapping completeness
- Guard completeness per action
- Atomicity of state mutations
- Test coverage analysis

## Design Principles

1. **Spec is the source of truth** — code is derived from spec, not the other way around
2. **1:1 mapping** — every TLA+ element has exactly one TypeScript counterpart
3. **Invariants are runtime assertions** — violations throw, never silently fail
4. **Branded types prevent ID mixups** — `TaskId` and `SkillId` are incompatible at compile time
5. **Guards throw, not return** — failed preconditions are exceptional, not normal flow

## Inspired By

- [WonClaw Scheduler](https://github.com/yiidtw/wonclaw) — first project built with this workflow
- [Amazon's use of TLA+](https://lamport.azurewebsites.net/tla/amazon-excerpt.html)
- [ShardStore (SOSP '21)](https://www.usenix.org/conference/sosp21/presentation/bornholt) — lightweight formal methods in production
- [MongoDB's TLA+ specs](https://github.com/mongodb/mongo-repl-tla)
