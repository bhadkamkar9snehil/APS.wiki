Capacity planning measures resource pressure, bottlenecks and available operating headroom.

APS must distinguish **rough-cut capacity** from **finite scheduled occupancy**.

## Rough-cut capacity

Rough-cut analysis estimates demand against available capacity.

Typical questions:

- How many EAF hours are required?
- How heavily loaded is each CCM?
- Which rolling resource is likely to bottleneck?
- Is the horizon broadly overloaded?

It is useful for screening and management visibility.

## Finite occupancy

Finite occupancy comes from the solved schedule.

It reflects actual operation placement on physical resources with calendars, capacity modes and constraints.

A resource can look acceptable in rough-cut totals while the finite schedule is infeasible because required work cannot be placed in the correct sequence or time windows.

## Physical-resource truth

Capacity belongs to physical resources.

```text
CCM-01
CCM-02
```

must remain independently measurable even though both perform continuous casting.

## Unary capacity

A unary resource generally performs one operation at a time.

## Cumulative/shared capacity

Some resources are configured to permit overlapping tasks up to a capacity limit.

These require cumulative scheduling semantics rather than universal `NoOverlap`.

## Available capacity

Available capacity can depend on:

- calendar;
- planned operating hours;
- downtime;
- derating;
- operating-state scenario;
- resource scheduling mode;
- configured throughput/capacity basis.

## Capacity status

Useful measures include:

- available hours;
- scheduled/demand hours;
- setup/changeover occupancy;
- utilization;
- idle hours;
- overload;
- task count;
- peak/congested periods;
- service exposure.

## Bottleneck

A bottleneck is not necessarily permanent.

It can move when:

- grade sequence changes;
- campaigns change;
- resource availability changes;
- material timing changes;
- alternative resources are selected;
- service priorities change.

## Historical capacity

A historical Plan Version should be interpreted using persisted assumptions where available.

Later changes to current resource/calendar masters should not silently rewrite what an old Plan Version meant.

## Workbench integration

The Gantt/resource-load region should help the planner connect:

```text
Capacity pressure
  ↓
Specific resource
  ↓
Specific scheduled operations
  ↓
Campaign / PO / service impact
```

## Related pages

- [[Finite Scheduling]]
- [[Planner Workbench]]
- [[Current Status and Roadmap]]
- [[Capable-to-Promise (CTP)]]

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
