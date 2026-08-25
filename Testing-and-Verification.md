APS testing protects an end-to-end manufacturing-planning chain, not merely a raw test count.

## What must remain correct

```text
Demand
  ↓
Material / BOM
  ↓
Campaigns / Heats
  ↓
Configured Routes
  ↓
Finite Resource / Material / Thermal Schedule
  ↓
Plan Version
  ↓
Readiness / Approval / Release
  ↓
Execution Actuals / Material State
  ↓
Replan
  ↓
Read Model
  ↓
Planner UI
```

## Test projects

| Layer | Project |
|---|---|
| Architecture / repository contracts | `APS.Architecture.Tests` |
| Domain / application / planning | `APS.Planning.Tests` |
| Infrastructure / persistence | `APS.Infrastructure.Tests` |
| UI models/components | `APS.UI.Tests` |

## Principles

### Test behavior, not implementation trivia

Prefer business invariants and observable contracts.

Examples:

- missing material never silently shrinks demand;
- future internal supply can cover a later need;
- physical parallel resources remain independent;
- delayed billet can force configured reheating;
- actual thermal state overrides stale planned state;
- frozen/running work cannot be freely moved;
- historical readback does not change because live masters changed;
- Feasible cannot bypass Approved for release.

### Lowest useful layer first

Protect the business rule near its source and add integration/workflow coverage when the defect crosses layers.

### Relational fidelity matters

Use relational provider tests for behavior that in-memory abstractions cannot prove, such as constraints, transactions and SQL/provider semantics.

### Deterministic time and identity

Planning tests should use controlled time and stable IDs where ordering matters.

## Authoritative Windows verification

APS verification is Windows-authoritative.

The repository-owned:

```text
build/verify.ps1
```

runs on the shared self-hosted Azure DevOps Windows agent (`EOS`, pool `Default`) and performs:

1. solution restore;
2. full Release build;
3. every solution-registered test project;
4. self-contained `win-x64` DesktopHost publish smoke.

GitHub-hosted CI is not a substitute for this APS Windows gate.

A green result belongs only to the exact SHA that was verified.

## Recorded baseline evidence

The canonical 23-Aug-2026 status documentation records for baseline commit `71e456d2fe124173cdd1f0bfeac82e18f53dc45f`:

- 0 build warnings / 0 errors;
- 336/336 tests passed;
- self-contained Windows publish produced;
- SQLite quick check OK;
- released-baseline desktop loaded;
- Gantt/inspector/resource-load/capacity exercised.

Do not project this evidence onto later commits without rerunning verification.

## High-value acceptance invariants

Testing should continue to protect:

1. FG coverage avoids unnecessary manufacture.
2. Partial coverage creates only uncovered manufacture.
3. Missing current material does not erase demand.
4. Future supply is time-phased.
5. Deep shortfalls stay explicit.
6. Parallel resources remain physical timelines.
7. Resource assignment remains separate from operation identity.
8. Service dates survive campaign aggregation.
9. Actual + future supply do not double count.
10. Thermal aging can change route choice.
11. Route topology remains configured.
12. Release requires persisted approval/readiness.
13. UI proposals cannot bypass backend validation.
14. Scenario/CTP/capacity semantics converge on canonical rules.

## Browser/desktop workbench evidence

Some behaviors need real browser/desktop testing beyond model/component tests:

- pointer drag geometry;
- autoscroll;
- focus/virtualization;
- long-open-session Now marker behavior;
- fullscreen/local storage;
- deterministic visual regression;
- realistic-density responsiveness.

## Related pages

- [[Architecture]]
- [[Plan Versions and Release]]
- [[Planner Workbench]]
- [[Current Status and Roadmap]]

---

## Documentation authority

This Wiki explains APS concepts and planner workflows. It is not the implementation-state authority.

When Wiki text conflicts with current implementation, use the following order:

1. current `main` code and persisted contracts;
2. exact-sha Windows verification evidence;
3. [https://github.com/bhadkamkar9snehil/APS/blob/main/docs/current/README.md](current APS documentation index);
4. current canonical specifications under `docs/`;
5. dated audits and implementation plans as historical evidence.

The production APS is the .NET solution under `src/`. The retired Python/workbook/Flask implementation is historical only.
