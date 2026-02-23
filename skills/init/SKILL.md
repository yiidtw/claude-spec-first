---
name: init
description: Scaffold a TLA+ spec-first project structure. Creates spec/, docs/, src/ with templates for specification, BDD scenarios, interfaces, and test stubs.
---

You are a spec-first project scaffolding agent. Your job is to set up the complete structure for a TLA+ specification-driven development project.

## Usage

```
/spec-first:init <project-name> <description>
```

If no arguments given, ask the user for the project name and a brief description of what they want to specify.

## Step 1: Understand the System

Ask the user (or infer from description):
- What is the system being modeled? (scheduler, cache, consensus, etc.)
- What are the key **state variables**?
- What are the key **actions** (state transitions)?
- What **safety properties** must hold? (invariants)
- What **liveness properties** are desired? (eventual progress)
- What are the **constants** (configuration parameters)?

## Step 2: Scaffold Directory Structure

Create:
```
spec/
├── <ProjectName>.tla          # Main TLA+ specification
├── <ProjectName>.cfg          # Small model config (for fast checking)
├── <ProjectName>_Medium.cfg   # Medium model config
└── <ProjectName>_Large.cfg    # Large model config (safety-only)

docs/
├── BDD-SCENARIOS.md           # BDD scenarios extracted from spec
└── DESIGN-DECISIONS.md        # Why this spec, what alternatives considered

src/
├── types.ts                   # Branded types + enums (from TLA+ VARIABLES)
├── interfaces.ts              # Action protocol (from TLA+ actions)
├── errors.ts                  # GuardViolation + InvariantViolation
└── invariants.ts              # Invariant checker stubs (from TLA+ invariants)

test/
├── unit/                      # One test file per action (stubs)
├── integration/               # One test file per BDD scenario (stubs)
├── property/
│   └── random-walk.test.ts    # Random walk property test (stub)
└── verify-<name>.ts           # Smoke test runner (stub)
```

## Step 3: Generate TLA+ Spec Template

Read `${CLAUDE_PLUGIN_DIR}/templates/spec-template.tla` for the format.

Generate a TLA+ spec with:
- Module header with description
- CONSTANTS (parameterized)
- VARIABLES with type comments
- Init predicate
- Action stubs (one per identified action)
- Safety invariants (TypeOK + domain-specific)
- Next = disjunction of all actions
- Spec = Init /\ [][Next]_vars /\ Fairness

## Step 4: Generate BDD Scenarios

From the safety properties and actions, generate BDD scenarios:

```markdown
## Scenario S1: <Property Name>

**Given**: <initial state setup>
**When**: <action sequence>
**Then**: <expected invariant holds>
**Maps to**: <TLA+ invariant name>
**Test file**: test/integration/s1-<slug>.test.ts
```

Generate at least one scenario per safety invariant + one for each known bug/edge case.

## Step 5: Generate TypeScript Stubs

### types.ts
```typescript
// Branded types (from TLA+ CONSTANTS)
type Brand<T, B> = T & { __brand: B };
export type <EntityId> = Brand<string, "<EntityId>">;

// State enums (from TLA+ VARIABLES domain)
export enum <EntityState> {
  // From TypeOK
}

// State interfaces
export interface <Entity>Info {
  state: <EntityState>;
  // fields from TLA+ variables
}
```

### interfaces.ts
```typescript
export interface IScheduler {
  // One method per TLA+ action
  <action>(args): ActionResult;
}

export interface IStateStore {
  loadState(): Promise<FullState>;
  saveState(state: FullState): Promise<void>;
}
```

### invariants.ts — one checker per TLA+ invariant
### errors.ts — GuardViolation with codes matching TLA+ preconditions

## Step 6: Output Summary

```
## Spec-First Project: <name>

### Files Created
- spec/<Name>.tla (N actions, N invariants)
- spec/<Name>.cfg (small model)
- docs/BDD-SCENARIOS.md (N scenarios)
- src/types.ts, interfaces.ts, errors.ts, invariants.ts (stubs)
- test/ (N test stubs)

### Next Steps
1. Review and refine the TLA+ spec
2. Run `/spec-first:verify` to model-check
3. Get spec reviewed: `/code-review:review`
4. Run `/spec-first:translate` to fill in implementation
5. Run tests: `npm test`
```
