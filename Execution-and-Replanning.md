Execution closes the gap between what APS planned and what the plant actually did.

The central rule is:

> **Actual execution adds new truth. It does not rewrite historical planning truth.**

## Execution artifacts

After release, APS works with execution concepts such as:

- Work Orders;
- process operations;
- heat/cast/strand identities where applicable;
- planned and committed resource assignment;
- operation status.

## Actual facts

Execution can add:

- actual resource;
- actual start;
- actual end;
- actual quantity;
- actual status;
- actual material input/output;
- measured material/thermal state;
- correction/provenance history.

## Planned versus actual

Example:

```text
Plan Version:
CCM operation → CCM-01
10:35 → 11:25

Actual:
CCM operation → CCM-02
10:48 → 11:41
```

The baseline remains visible. The actual becomes the new execution fact.

## Commercial lineage versus physical genealogy

These are related but different.

Commercial:

```text
SO item → PO → Campaign allocation → Heat/operation allocation
```

Physical:

```text
Heat/cast/strand → billet/material lot → rolling/finishing → FG
```

A robust APS must preserve both.

## Replanning inputs

Replanning should consider:

- baseline Plan Version;
- completed operations;
- running operations;
- committed/frozen operations;
- actual resources and times;
- actual material state;
- remaining customer/MTS demand;
- future committed internal output;
- current authoritative masters;
- current resource operating state;
- scenario/time-fence policy.

## Frozen/protected work

Completed and running work is not a free optimization variable.

Committed/frozen future work may also need protection.

## Local repair

Small operational disruption can sometimes be solved by bounded repair, such as moving one operation to another eligible resource.

## Broad replan

Larger disruption may require campaign, heat, route or downstream changes across more of the horizon.

## Child Plan Version

The recovery solution becomes a child Plan Version.

This preserves:

- before/after comparison;
- audit trail;
- reason for change;
- actual-versus-planned history.

## Material reconciliation

Replanning must avoid double counting actual output and still-planned future supply.

Example:

```text
Original planned billet output 100 MT
Actual completed               40 MT
Remaining planned              60 MT
```

The next plan must not treat 140 MT as supply.

## Thermal actuals

Measured billet state can alter downstream route selection during replan.

A stale “hot” assumption from the baseline cannot override current authoritative temperature/state.

## Related pages

- [[Operational Flexibility and Redispatch]]
- [[Thermal Planning]]
- [[Plan Versions and Release]]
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
