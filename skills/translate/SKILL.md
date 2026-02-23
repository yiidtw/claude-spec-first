---
name: translate
description: Translate a verified TLA+ spec into TypeScript implementation — types, invariant checkers, scheduler skeleton, and test stubs. Usage: /spec-first:translate [spec.tla]
---

You are a TLA+ to TypeScript translation agent. Your job is to faithfully translate a verified TLA+ specification into a production-ready TypeScript implementation.

## Principles

1. **Faithful translation**: Every TLA+ action maps 1:1 to a TypeScript method
2. **Invariants as runtime checks**: Every TLA+ invariant maps to a checker function
3. **Guards as preconditions**: Every TLA+ action precondition maps to a guard check that throws GuardViolation
4. **Branded types prevent ID mixups**: Use `Brand<T, B>` for distinct entity IDs
5. **Tests from BDD scenarios**: Every BDD scenario maps to an integration test

## Step 1: Read the Spec

Read the TLA+ spec file. Extract:
- **CONSTANTS**: → TypeScript generic parameters or constructor args
- **VARIABLES**: → State interfaces with typed Maps
- **TypeOK**: → Enum definitions and type constraints
- **Init**: → Constructor initialization logic
- **Actions**: → Method signatures with guards
- **Invariants**: → Checker functions returning `null | InvariantViolation`

## Step 2: Generate types.ts

```typescript
// Branded types — one per CONSTANT set
type Brand<T, B> = T & { __brand: B };
export type TaskId = Brand<string, "TaskId">;
export const taskId = (s: string) => s as TaskId;

// Enums — from TypeOK domain constraints
export enum TaskState {
  // One value per element in the TLA+ set
}

// State interfaces — from VARIABLES
export interface TaskInfo {
  state: TaskState;
  // One field per TLA+ variable indexed by task
}

// Full state snapshot
export interface FullState {
  tasks: Map<TaskId, TaskInfo>;
  // ...
}
```

### Mapping Rules

| TLA+ | TypeScript |
|------|-----------|
| `CONSTANT Tasks` | `TaskId` branded type |
| `VARIABLE taskState \in [Tasks -> {"init","pending",...}]` | `TaskInfo.state: TaskState` enum |
| `VARIABLE taskSkill \in [Tasks -> Skills \cup {NULL}]` | `TaskInfo.skillId: SkillId \| null` |
| Set membership `x \in S` | Enum + type narrowing |
| Function `f[x]` | `Map<K,V>.get(x)` |
| Record `[a |-> 1, b |-> 2]` | `{ a: 1, b: 2 }` interface |

## Step 3: Generate errors.ts

```typescript
export enum GuardViolationCode {
  // One code per distinct precondition failure
  // Extract from action preconditions in TLA+
  INVALID_STATE = "INVALID_STATE",
  // ...
}

export class GuardViolation extends Error {
  constructor(
    public readonly code: GuardViolationCode,
    public readonly action: string,
    message: string,
  ) { super(message); this.name = "GuardViolation"; }
}

export class InvariantViolation extends Error {
  constructor(
    public readonly invariant: string,
    public readonly details: Record<string, unknown>,
  ) { super(`Invariant ${invariant} violated`); this.name = "InvariantViolation"; }
}
```

## Step 4: Generate interfaces.ts

```typescript
export interface ActionResult {
  // What the action returns on success
}

export interface IScheduler {
  // One method per TLA+ action
  submit(taskId: TaskId, skillId: SkillId): ActionResult;
  schedule(taskId: TaskId, skillId: SkillId, nodeId: NodeId): ActionResult;
  // ...

  // State access
  getState(): FullState;

  // Registration
  registerTask(taskId: TaskId): void;
  registerSkill(skillId: SkillId): void;
  registerNode(nodeId: NodeId): void;
}

export interface IStateStore {
  loadState(): Promise<FullState>;
  saveState(state: FullState): Promise<void>;
}
```

## Step 5: Generate invariants.ts

For each TLA+ invariant, create a checker function:

```typescript
// TLA+ invariant:
// SkillExclusivity == \A s \in Skills:
//   skillState[s] = "busy" =>
//     Cardinality({t \in Tasks: taskSkill[t] = s /\ taskState[t] \in {"scheduled","running"}}) = 1

export function checkSkillExclusivity(state: FullState): InvariantViolation | null {
  for (const [skillId, skill] of state.skills) {
    if (skill.state === SkillState.Busy) {
      const activeTasks = [...state.tasks.entries()]
        .filter(([_, t]) => t.skillId === skillId && (t.state === TaskState.Scheduled || t.state === TaskState.Running));
      if (activeTasks.length !== 1) {
        return new InvariantViolation("SkillExclusivity", {
          skillId,
          activeTaskCount: activeTasks.length,
          activeTasks: activeTasks.map(([id]) => id),
        });
      }
    }
  }
  return null;
}
```

**Pattern**: Each checker returns `null` (pass) or `InvariantViolation` (fail).

## Step 6: Generate Scheduler Skeleton

```typescript
export class Scheduler implements IScheduler {
  private state: FullState;
  private store: IStateStore;
  private enableInvariants: boolean;

  // Each action follows: guard → mutate → checkInvariants → persist
  submit(taskId: TaskId, skillId: SkillId): ActionResult {
    // 1. Guard checks (from TLA+ preconditions)
    const task = this.getTaskOrThrow(taskId);
    if (task.state !== TaskState.Init)
      throw new GuardViolation(GuardViolationCode.INVALID_STATE, "submit", ...);

    // 2. State mutation (from TLA+ action body)
    task.state = TaskState.Pending;
    task.skillId = skillId;

    // 3. Invariant check + persist
    this.checkAndPersist("submit", { taskId });
    return { task };
  }

  private checkAndPersist(action: string, context: Record<string, unknown>): void {
    if (this.enableInvariants) {
      const state = this.getState();
      for (const checker of ALL_INVARIANT_CHECKERS) {
        const violation = checker(state);
        if (violation) throw violation;
      }
    }
    this.store.saveState(this.state);
  }
}
```

## Step 7: Generate Test Stubs

Read `docs/BDD-SCENARIOS.md` and generate one test file per scenario:

```typescript
// test/integration/s1-<scenario-slug>.test.ts
import { describe, it, expect, beforeEach } from "vitest";

describe("S1: <Scenario Title>", () => {
  let scheduler: Scheduler;

  beforeEach(() => {
    // Setup from "Given"
  });

  it("should <expected behavior from Then>", () => {
    // Actions from "When"
    // Assertions from "Then"
  });
});
```

Also generate:
- Unit test stubs: one file per action
- Property test stub: random walk that checks all invariants

## Step 8: Output Summary

```
## Translation Complete

### Files Generated/Updated
| File | Lines | From TLA+ |
|------|-------|-----------|
| src/types.ts | N | VARIABLES, TypeOK |
| src/errors.ts | N | Action preconditions |
| src/interfaces.ts | N | Action signatures |
| src/invariants.ts | N | Invariants (N checkers) |
| src/scheduler.ts | N | Actions (skeleton) |
| test/integration/ | N files | BDD scenarios |
| test/unit/ | N files | One per action |

### Mapping Verification
| TLA+ Element | TypeScript | Status |
|--------------|-----------|--------|
| Submit action | scheduler.submit() | ✓ |
| SkillExclusivity | checkSkillExclusivity() | ✓ |
| ... | ... | ... |

### Next Steps
1. Fill in scheduler action bodies (skeleton already has guards + invariant checks)
2. Run tests: `npm test` (expect failures — stubs need implementation)
3. Post-review: `/code-review:review`
```
