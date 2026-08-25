Production Orders and Campaigns solve different problems.

> **Production Order = manufacturing requirement and lineage.**  
> **Campaign = manufacturing aggregation and optimization.**

Keeping those identities separate is essential for service-date truth, traceability and replanning.

## Production Order role

A PO carries the quantity that must be manufactured after demand coverage.

It should retain:

- MTO or MTS origin;
- product/material;
- grade/specification;
- quantity;
- required completion date;
- priority;
- source demand allocations;
- manufacturing lineage.

## Campaign role

A campaign groups compatible manufacturing requirements to improve physical production.

Campaign optimization can consider:

- grade compatibility;
- forbidden/expensive transitions;
- section/product compatibility;
- route compatibility;
- caster/input-format compatibility;
- customer/quality segregation;
- furnace-feasible heat quantities;
- heat utilization;
- setup/changeover economics;
- downstream feasibility;
- service-date cost;
- early-production cost;
- MTO/MTS policy;
- baseline stability during replan.

## Allocation survives aggregation

Example:

```text
PO-A  40 MT  due 10-Sep
PO-B  60 MT  due 18-Sep
        │
        └──── Shared Campaign C-17
```

Campaign C-17 can be one physical manufacturing sequence while both PO service obligations remain individually measurable.

## Campaign is not authoritative demand

Changing campaign structure must not create or delete customer demand.

If a campaign is split during replan, PO/SO identity remains.

If two campaigns are merged, allocation identity remains.

## Heat structure

Campaign manufacturing is converted into furnace-feasible heats.

A simple quantity example:

```text
Campaign requirement     235 MT
Nominal heat target       50 MT
Possible heat count        5
```

Actual heat quantities and residual strategy must follow the effective furnace, quality and planning rules rather than a universal `ceil(qty / heat_size)` assumption.

## Grade sequence

Sequence can be as important as grouping.

APS can value:

- acceptable grade transitions;
- forbidden transitions;
- transition time;
- transition penalty;
- campaign continuity;
- service consequences.

The optimized sequence is part of planning evidence.

## Downstream implications

A campaign that looks efficient at furnace level can still be poor if it causes:

- caster conflict;
- invalid route choice;
- excessive queue wait;
- thermal failure;
- rolling overload;
- late customer service.

Campaign optimization therefore belongs inside the wider planning kernel rather than being an isolated “sort and group” step.

## Manual planner intervention

A planner should not directly edit solved campaign truth in the UI.

Useful interventions are better expressed as validated constraints/preferences, for example:

- force separation;
- force compatibility group;
- protect a sequence;
- raise priority;
- exclude a resource;
- freeze an allocation.

The planning engine should then recalculate and persist a new Plan Version.

## Campaign readback

A planner should be able to inspect:

- campaign identity;
- member POs/allocations;
- grade sequence;
- heat structure;
- earliest/latest service dates;
- route compatibility;
- reasons for grouping;
- transition/setup implications;
- planned resource implications;
- diagnostics/rejected alternatives where exposed.

## Replanning stability

Campaign stability can be a soft objective.

APS should prefer not to churn previously accepted campaign structures unnecessarily, but hard technical or service constraints can override stability.

## Relationship summary

```text
Sales Order / MTS
       ↓
Production Order
       ↓
Campaign allocation
       ↓
Heat / physical batch
       ↓
Route operations
       ↓
Resource + time
```

## Related pages

- [[Demand Planning]]
- [[Material Planning]]
- [[Manufacturing Routes]]
- [[Finite Scheduling]]
- [[Plan Versions and Release]]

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
