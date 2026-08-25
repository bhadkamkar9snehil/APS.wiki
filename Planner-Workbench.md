The Planner Workbench is the operational surface through which planners inspect, understand and safely change APS planning truth.

The UI should behave as a **precision industrial planning instrument**, not a generic dashboard.

## Planner journey

```text
Review demand
  ↓
Inspect coverage and material
  ↓
Review Production Orders
  ↓
Inspect campaigns and heats
  ↓
Review finite schedule
  ↓
Investigate diagnostics
  ↓
Compare alternatives / baseline
  ↓
Approve
  ↓
Release
  ↓
Monitor execution
  ↓
Repair / replan
```

## Control / home

Primary questions:

- Which Plan Version is active?
- Is it feasible?
- Is it release-ready?
- What is late or blocked?
- What changed?
- Where are the critical material/resource risks?

Summary values should drill to their sources.

## Demand and supply view

Expose:

- SO/MTS identity;
- PO manufacturing need;
- quantity/date/priority;
- FG coverage;
- known/planned internal supply;
- shortfall;
- projected service.

## Campaign Studio

Explain:

- member PO allocations;
- grade sequence;
- heat structure;
- transition impacts;
- service implications;
- route/section/caster compatibility;
- reasons and diagnostics.

## Steelmaking / casting

Render configured route truth, not a hard-coded plant diagram.

For each operation expose, as backend contracts permit:

- eligible resources;
- planned/committed/actual resource;
- planned/actual timing;
- queue/transfer/thermal evidence;
- execution state.

## Rolling / finishing

Expose billet/material source and route decision, including:

- direct hot charge;
- buffered/hot path;
- reheat-required path;
- thermal basis;
- downstream resource assignment.

## Gantt workbench

The Gantt is the central finite-schedule surface.

Current product behavior includes major foundations such as:

- hierarchical physical-resource rows;
- synchronized UTC timeline;
- row/time virtualization;
- resource calendars/unavailability;
- operation blocks;
- baselines;
- campaign spans;
- dependencies;
- execution actual overlays;
- reference/Now/frozen-fence markers;
- zoom/pan/fit/reset;
- multi-selection;
- staged move and bulk-move proposals;
- operation inspector;
- analysis/capacity surfaces;
- released-plan edit protection.

## Dragging is a proposal

A drag/drop action must not directly mutate planning truth.

The intended pattern is:

```text
User proposes move
   ↓
Preview
   ↓
Authoritative validation
   ↓
Apply through planning/replan path
   ↓
Child Plan Version
```

## Inspector

Selecting an entity should expose identity and reason, not just raw columns.

Useful inspector content:

- SO/PO/Campaign/Heat/Operation/Resource identity;
- timing and quantity;
- source demand;
- route;
- material basis;
- eligible/planned/committed/actual resource;
- constraints;
- diagnostics;
- Plan Version provenance.

## Material flow

Show opening inventory, known future receipts, internal planned/committed supply, reservations/coverage, projected availability and shortfalls.

Do not reconstruct availability in browser code.

## Plan compare

Prioritize delta rather than two independent giant plans.

## Diagnostics

Planner-grade diagnostics should have stable backend-coded:

- severity;
- category/code;
- affected entities;
- evidence;
- consequence;
- restoration guidance.

## Interaction safety

1. Never silently relax a hard constraint.
2. Never let a UI move bypass planning validation.
3. Never present Feasible as Released.
4. Never hide stale/incorrect context.
5. Never merge planned pegging with actual genealogy.
6. Never present rough-cut capacity as finite occupancy.
7. Never infer interchangeability from resource type/name.

## Visual language

Recommended principles:

- dense but calm;
- strong hierarchy;
- legible operational typography;
- tabular numerals;
- restrained depth;
- continuous work surfaces;
- status meaning separate from equipment/process color;
- no critical meaning conveyed only by color;
- avoid large generic rounded-card grids.

## Related pages

- [[Finite Scheduling]]
- [[Capacity Planning]]
- [[Plan Versions and Release]]
- [[Execution and Replanning]]
- [[Master Data]]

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
