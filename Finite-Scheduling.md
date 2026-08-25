Finite scheduling answers a harder question than “do we have enough total hours?”

> **Can every required operation actually be placed on an eligible physical resource at a valid time while satisfying all applicable constraints?**

## Rough-cut versus finite

Rough-cut capacity may show:

```text
Required EAF hours: 180
Available EAF hours: 200
```

That is useful screening, but not proof of schedule feasibility.

A finite schedule must place each actual operation.

## Resource assignment

For each operation the scheduler considers eligible physical resources.

```text
Casting operation
   ├─ CCM-01
   └─ CCM-02
```

Same-type resources remain independent timelines.

## Core constraint families

Finite scheduling can enforce:

### Resource capacity

Unary equipment cannot process overlapping work.

Configured cumulative/shared resources can support overlapping work only within their capacity basis.

### Resource calendars

Unavailable or derated periods reduce usable capacity.

### Route precedence

Downstream operations cannot begin before required predecessors and transfers permit them.

### Material availability

An operation cannot consume material before qualified supply exists.

### Queue limits

Some operation pairs have minimum/maximum waits.

### Thermal constraints

Liquid steel and billet paths can have temperature/time-dependent feasibility.

### Setup and transition

Sequence-dependent changeover or setup occupancy consumes resource time and can influence order.

### Service obligations

The schedule must account for allocation-level required dates and priorities.

### Time fences and protected work

Running, completed, committed or frozen work cannot be treated as freely movable.

### Scenario overlays

Resource outage/derating or other scenario facts modify the applicable finite problem.

## Example schedule

```text
HEAT-1001

EAF-01   08:00 → 09:30
LRF-02   09:42 → 10:22
CCM-01   10:35 → 11:25
```

The gaps are meaningful because transfer, queue and thermal rules can constrain them.

## Parallel resources

Two CCMs should not be represented as one artificial “CCM lane.”

```text
CCM-01  independent timeline
CCM-02  independent timeline
```

They may have different capability, calendars, current state and transition history.

## Planned alternatives

The optimal solution may select one resource while other resources remain technically eligible.

Retaining this alternative evidence is important for operational redispatch.

## Solver infeasibility

“Infeasible” by itself is not planner-grade explanation.

Diagnostics should identify domain causes such as:

- no eligible resource;
- calendar conflict;
- material late;
- queue maximum violated;
- thermal window violated;
- forbidden transition;
- service constraint impossible;
- frozen work blocks recovery.

## Move proposals

In the Gantt, drag/drop should propose a change. It must be validated against authoritative constraints before becoming planning truth.

Atomic multi-operation moves should be evaluated using the final proposed arrangement, not one moved operation at a time against stale positions.

## Schedule persistence

The finite solution belongs to an immutable Plan Version.

If a planner applies a validated change or a replan occurs, the result should create new planning history rather than rewrite the old Plan Version.

## Related pages

- [[Capacity Planning]]
- [[Manufacturing Routes]]
- [[Thermal Planning]]
- [[Operational Flexibility and Redispatch]]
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
