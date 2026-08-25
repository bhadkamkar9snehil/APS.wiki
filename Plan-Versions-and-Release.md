Plan Versions make APS planning auditable and safe.

A Plan Version is immutable persisted planning truth for one calculation or replan outcome.

## Why immutable versions matter

Without Plan Versions, a planner cannot reliably answer:

- What was the baseline?
- What changed?
- Why did a resource assignment move?
- Which material evidence supported release?
- Which rules were in force?
- What did the planner approve?
- What happened later in execution?

## Lifecycle

Current persisted lifecycle includes:

```text
Draft → Feasible → Approved → Released
```

Additional states such as `Superseded` and `Failed` apply where appropriate.

## Draft

Planning output under evaluation.

It is not yet an approved production commitment.

## Feasible

The applicable planning engine has found a feasible solution.

Feasibility alone is not release authority.

## Approved

The active Plan Version has passed the configured review/readiness boundary and has been explicitly accepted.

## Released

The approved plan has crossed into production commitment.

Work Orders and process operations derive from persisted Plan Version truth.

## Readiness

Release readiness can evaluate persisted evidence including:

- active Plan Version state;
- material requirements;
- material shortfall/late/unsourced/non-manufacturable findings;
- qualified supply evidence;
- MTO allocations;
- scheduled production operations;
- production completion versus required dates.

The exact contract evolves with backend capability, but the key rule is stable:

> **A resource-feasible schedule is not automatically release-ready.**

## Identity-only release

Release should use:

```text
PlanVersionId
  ↓
Persisted planning snapshots
  ↓
Readiness + approval policy
  ↓
Release service
  ↓
Execution artifacts
```

The client must not reconstruct campaigns/routes/schedules and submit a second version of planning truth.

## Historical interpretation

A historical Plan Version should retain enough snapshots/assumptions to remain explainable even if live master data later changes.

Examples:

- resource/calendar assumptions;
- route decisions;
- material evidence;
- thermal decision basis;
- service obligations.

## Parent/child lineage

Replanning should create a child Plan Version.

```text
Plan V12
  ↓ execution event / delay
Plan V13
```

The relationship explains how the plan evolved.

## Baseline versus candidate

A useful comparison focuses on delta:

- changed operation times;
- changed resources;
- changed campaigns/heats;
- changed material status;
- changed service outcome;
- changed diagnostics;
- changed capacity.

## Released-plan protection

The workbench should protect released baseline truth from ordinary direct editing.

Future change should occur through validated repair/replan pathways.

## Related pages

- [[Execution and Replanning]]
- [[Planner Workbench]]
- [[Testing and Verification]]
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
