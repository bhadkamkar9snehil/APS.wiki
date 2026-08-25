Operational flexibility is the ability to preserve manufacturing identity while changing a still-valid physical execution assignment.

This is particularly important in steelmaking and casting, where plant reality changes faster than a long-range plan.

## Core lifecycle

The generic resource-assignment lifecycle is:

```text
Operation Requirement
        ↓
Eligible Physical Resources
        ↓
Planned Resource
        ↓
Commitment State
        ↓
Committed Resource
        ↓
Actual Resource
```

These are distinct concepts.

## LRF-to-CCM example

Initial plan:

```text
Heat H-1042
LRF-01 → CCM-01
```

Operational event:

```text
CCM-01 becomes unavailable
```

If the heat has not crossed the applicable commitment boundary, APS should be able to evaluate:

```text
Heat H-1042
LRF-01 → CCM-02
```

without changing the identity of:

- Heat H-1042;
- its Campaign;
- Production Order allocations;
- Sales Order lineage;
- material requirement.

## Redispatch is not a blind reassignment

The new resource must be revalidated for:

- route compatibility;
- grade/material capability;
- section/input format;
- transfer path;
- minimum/maximum queue;
- liquid-steel thermal feasibility;
- sequence/transition compatibility;
- resource calendar;
- resource operating state;
- finite capacity;
- downstream consequences;
- frozen/committed boundaries.

## Planned resource

The solver's selected assignment for the current Plan Version.

A planned resource can remain movable while alternatives are still allowed.

## Commitment state

Commitment determines how strongly an assignment is protected.

Commitment policy may depend on:

- operation type;
- time to execution;
- dispatch communication;
- material preparation;
- upstream completion;
- planner lock;
- plant operating rules.

## Committed resource

A committed resource should require stronger justification and an auditable repair path to change.

## Actual resource

Actual resource is physical execution truth.

After an operation executes on CCM-02, replanning must not pretend it ran on CCM-01 just because the baseline said so.

## Local repair versus broad replan

A useful operational system should distinguish:

### Bounded local redispatch

Change the smallest necessary assignment while preserving the rest of the plan where feasible.

### Broader replan

Recompute more of the horizon when local repair cannot satisfy hard constraints or service obligations.

Both should create auditable planning history.

## Child Plan Version

A validated redispatch or replan should produce a child Plan Version with evidence such as:

- previous planned resource;
- new planned/committed resource;
- reason;
- affected operations;
- preserved frozen work;
- changed service/material/capacity effects;
- diagnostic evidence.

## Generic architecture

This must not be implemented as a CCM-only exception framework.

The same lifecycle should apply to genuinely interchangeable resources in other configured process stages.

## Planner visibility

The workbench should distinguish:

- eligible resources;
- selected planned resource;
- current commitment state;
- committed resource;
- actual resource;
- excluded alternatives and reasons where available;
- redispatch history.

## Related pages

- [[Finite Scheduling]]
- [[Manufacturing Routes]]
- [[Thermal Planning]]
- [[Execution and Replanning]]
- [[Planner Workbench]]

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
