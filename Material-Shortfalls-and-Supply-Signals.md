A good APS system does not hide missing material. It turns material gaps into **explicit, time-phased planning evidence**.

## Why this matters

A naive scheduler often makes one of two mistakes:

1. refuses to plan any work whose material is not in stock now; or
2. schedules work as if missing material will somehow appear.

APS must do neither.

## Material resolution states

Useful conceptual states include:

### CoveredNow

Qualified material is available at or before need time.

### CoveredByKnownReceipt

Material is not available now, but a trustworthy receipt will arrive before the need time.

### PlannedInternalProduction

The material is absent now, but APS can create and schedule the upstream internal manufacturing needed to supply it.

### LateInternalSupply / LateSupply

A supply path exists, but it becomes available after the requirement needs it.

### Shortfall

The requirement remains uncovered after all qualified supply and feasible internal manufacturing are considered.

### NotManufacturableHere

The plant configuration contains no internal manufacturing route for the material.

## Example

```text
Required FeSi             18 MT
Qualified stock            7 MT
Firm incoming by need      3 MT
-------------------------------
Uncovered                  8 MT
```

If FeSi is not internally manufacturable, the 8 MT remains an explicit shortfall.

APS should not reduce the parent finished-product demand from the plan just to make material arithmetic balance.

## Supply signal versus supply action

APS can expose:

- quantity short;
- required-at date/time;
- impacted PO/campaign/operation;
- earliest known supply date;
- affected service quantity;
- severity and consequence.

That is a **supply signal**.

In the current manufacturing-only product boundary, APS does not convert that signal into invented procurement or transfer recommendations.

## Future material can still be valid

```text
Billet requirement:     60 MT at 10-Sep 18:00
Opening stock:           0 MT
Planned cast receipt:   65 MT at 10-Sep 12:00
```

This is not a shortfall.

```text
Planned cast receipt:   65 MT at 11-Sep 02:00
```

Now the supply is late for that requirement.

## Impact propagation

A material issue should be traceable upward:

```text
Raw-material shortfall
    ↓
Upstream operation at risk
    ↓
Billet receipt late
    ↓
Rolling operation late
    ↓
PO service risk
    ↓
SO service risk
```

The planner should be able to navigate both directions.

## Shortfall handling in release readiness

Material evidence participates in persisted readiness.

A plan that is solver-feasible in resource terms may still be blocked from approval/release because required material evidence is unresolved, late or unsourced.

## Recommended planner presentation

For each material problem show:

| Field | Meaning |
|---|---|
| Material | What is required |
| Required quantity | Gross need |
| Required-at | Latest useful availability |
| Qualified coverage | Supply available in time |
| Uncovered quantity | Remaining gap |
| State | Shortfall, LateSupply, NotManufacturableHere, etc. |
| Impacted demand | PO/SO/campaign/operation |
| Earliest known supply | If one exists |
| Planning consequence | Delay, infeasible, release blocker |
| Provenance | Which supply/requirement facts produced the result |

## Related pages

- [[Material Planning]]
- [[Demand Planning]]
- [[Plan Versions and Release]]
- [[Capable-to-Promise (CTP)]]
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
