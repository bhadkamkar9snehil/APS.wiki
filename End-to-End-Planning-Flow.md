This page connects the major APS concepts into one manufacturing-planning chain.

The central rule is:

> **Demand and material requirements create causality. Campaigns aggregate manufacturing. Resources are assignments. Work Orders are execution artifacts. Actuals close the loop.**

## 1. Demand enters APS

Demand originates from an authoritative source such as:

- SAP Sales Order items;
- MTS stock requirements;
- other qualified manufacturing requirements.

APS normalizes the planning identity: customer, product/material, grade/specification, section/product form, quantity, required date, priority and applicable restrictions.

## 2. Qualified finished-goods coverage

APS first checks whether finished-goods supply can cover some or all of the requirement.

```text
SO open quantity       100 MT
Qualified FG coverage   30 MT
-----------------------------
New MTO manufacture     70 MT
```

The covered portion remains traceable to the customer demand but does not cause unnecessary manufacturing.

## 3. Create or reconcile Production Orders

The uncovered finished-product requirement becomes a Production Order.

- MTO POs preserve customer-demand lineage.
- MTS POs represent stock-policy manufacturing.

The PO quantity is not reduced because upstream billet or raw material is currently unavailable.

## 4. Build recursive material requirements

APS projects the material causality needed to manufacture the PO.

Example:

```text
Finished wire rod
      ↓
Rolled input
      ↓
Billet
      ↓
Liquid steel
      ↓
Charge / alloy / flux
```

The recursive BOM can extend beyond the plant stages that APS finite-schedules.

## 5. Time-phase every material requirement

For each requirement APS evaluates supply available **by the need time**.

Conceptually:

```text
Gross requirement
 - qualified on-hand supply
 - known incoming supply available in time
 - released/running internal future supply
 - already planned internal future supply
 = uncovered requirement
```

This is why current inventory alone never defines the planning horizon.

## 6. Create upstream internal manufacturing where possible

If an uncovered intermediate can be manufactured inside the configured plant, APS creates an upstream Production Requirement and resolves its own material needs.

```text
Rolling needs 120 MT billet
Billet available now: 20 MT
Billet can be made internally

→ Keep 120 MT rolling requirement
→ Cover 20 MT from qualified stock
→ Create 100 MT upstream billet requirement
→ Schedule steelmaking/casting early enough to feed rolling
```

## 7. Keep true shortages explicit

If a requirement cannot be covered in time and the plant has no internal manufacturing path, APS records a material problem such as:

- Shortfall;
- LateSupply;
- NotManufacturableHere.

APS production mode does not invent BUY, TRANSFER or supplier recommendations.

## 8. Form campaign candidates

Schedulable internal production requirements become inputs to campaign optimization.

Candidate formation can consider:

- allocation-level service obligations;
- grade and sequence compatibility;
- route/section/caster compatibility;
- customer or quality segregation;
- transition prohibition/time/penalty;
- heat utilization;
- downstream feasibility;
- setup/campaign economics;
- MTO/MTS policy;
- baseline stability during replan.

Campaign is therefore an optimization result, not a new source of demand.

## 9. Build grade sequence and heats

The selected campaign is converted into furnace-feasible heat structure.

Heat generation must preserve the quantity and service obligations of the underlying PO allocations.

## 10. Project configured ManufacturingRoute operations

The configured route determines what operations exist.

APS must not assume one fixed topology.

Possible examples:

```text
Primary Steelmaking → LRF → CCM → HotRoll

Primary Steelmaking → LRF → VD → CCM → Reheat → HotRoll

Billet Inventory → Reheat → HotRoll

CCM → HotRoll → ColdRoll → Finish
```

Conditional operations such as VD or reheating are selected from effective route, grade, order, material and thermal rules.

## 11. Determine resource eligibility

Each operation is matched to explicitly eligible physical resources.

```text
Casting operation
   ├─ CCM-01
   └─ CCM-02
```

Eligibility is not inferred merely from resource naming.

## 12. Finite schedule operations

The finite scheduler assigns resource and time while checking the applicable constraints:

- resource capacity/scheduling mode;
- calendars and operating state;
- route precedence;
- material availability;
- transfer and queue limits;
- thermal feasibility;
- setup/transition sequence;
- service obligations;
- time fences;
- scenario overlays.

Parallel same-type resources remain independent physical timelines.

## 13. Persist an immutable Plan Version

The planning result is persisted as a Plan Version.

Historical Plan Versions remain readable from their persisted evidence rather than being silently reinterpreted using today's mutable masters.

## 14. Review feasibility and readiness

A solver-feasible plan is not automatically releasable.

Planner review should expose:

- material/supply evidence;
- service-date evidence;
- route/resource issues;
- diagnostics;
- plan delta;
- readiness findings.

## 15. Approve

A Plan Version becomes `Approved` only after the appropriate readiness/approval boundary is satisfied.

## 16. Release

Release is based on persisted Plan Version identity and truth.

```text
PlanVersionId
  ↓
Persisted snapshots and solved structure
  ↓
Readiness / approval policy
  ↓
Release service
  ↓
Work Orders + process operations
```

The UI must not reconstruct a second competing version of the schedule.

## 17. Execute

Execution creates actual facts:

- actual resource;
- actual start/end;
- actual quantity;
- operation/WO status;
- actual material state;
- produced/consumed material identity as implemented.

Actuals do not mutate history.

## 18. Replan from reality

When conditions change, APS uses:

- persisted baseline Plan Version;
- completed/running/protected operations;
- actual material and resource state;
- future committed supply;
- current authoritative masters;
- scenario/operating-state overlays.

It then creates a child Plan Version for the remaining work.

## Worked example

Assume:

```text
Customer requirement:
SAE 1080 wire rod
120 MT
Due 15-Sep
```

Qualified FG stock is 20 MT.

```text
Customer demand         120 MT
FG coverage              20 MT
New MTO manufacture     100 MT
```

Rolling requires 108 MT billet after configured yield/quantity logic.

Opening qualified billet stock is 8 MT. A released cast will produce 50 MT on 10-Sep. APS can internally manufacture the remaining 50 MT.

```text
Billet requirement      108 MT
Opening billet            8 MT
Known future cast        50 MT
New internal billet      50 MT
```

APS can therefore plan the 100 MT finished manufacture even though most required billet does not exist today.

The upstream requirement is campaigned into heats, projected through the configured steelmaking/casting route, and finite-scheduled before the rolling need. If CCM-01 later becomes unavailable before commitment, CCM-02 may be evaluated as a redispatch option if all route, thermal, queue, calendar and capacity constraints remain valid.

## Acceptance invariants

The end-to-end flow must preserve these rules:

1. FG-covered demand does not create unnecessary manufacture.
2. Partial FG coverage creates only the uncovered manufacturing quantity.
3. Missing current material does not delete manufacturing demand.
4. Future supply can cover future needs only when available in time.
5. Internally manufacturable uncovered demand creates upstream manufacturing.
6. True shortages remain explicit.
7. Campaigning does not destroy PO/SO service identity.
8. Same-type resources remain separate physical timelines.
9. Resource assignment remains separate from operation identity.
10. Actuals never rewrite historical plan truth.
11. Release cannot bypass approval/readiness.
12. Replan produces a child Plan Version.

## Related pages

- [[Demand Planning]]
- [[Material Planning]]
- [[Production Orders and Campaigns]]
- [[Manufacturing Routes]]
- [[Finite Scheduling]]
- [[Plan Versions and Release]]
- [[Execution and Replanning]]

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
