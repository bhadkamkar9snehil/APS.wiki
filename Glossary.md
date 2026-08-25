This glossary provides the short-form vocabulary used throughout the APS Wiki.

| Term | Meaning |
|---|---|
| APS | Advanced Planning & Scheduling |
| SO | Sales Order |
| MTO | Make-to-Order manufacturing tied to identified customer demand |
| MTS | Make-to-Stock replenishment manufacturing |
| PO | Production Order; manufacturable requirement preserving demand lineage |
| FG | Finished Goods |
| BOM | Bill of Materials; material causality |
| Campaign | Manufacturing aggregation/optimization of compatible requirements |
| Heat | Physical liquid-steel batch |
| ManufacturingRoute | Configured ordered manufacturing operations |
| Operation | One process requirement in a route |
| Resource | One physical independently constrained equipment instance |
| Eligible Resource | Physical resource technically permitted for an operation |
| Planned Resource | Resource selected in a planning solution |
| Committed Resource | Resource assignment protected by operational commitment policy |
| Actual Resource | Equipment on which the operation actually executed |
| EAF | Electric Arc Furnace / primary steelmaking equipment where applicable |
| LRF / LF | Ladle Refining Furnace / secondary metallurgy |
| VD | Vacuum Degassing |
| CCM | Continuous Casting Machine |
| RHF | Reheating Furnace |
| RM | Rolling Mill |
| WIP | Work in Progress |
| Qualified Supply | Supply eligible to satisfy a specific requirement |
| Known Incoming | Authoritative future supply fact |
| Planned Internal Supply | Future material APS plans to manufacture |
| Shortfall | Uncovered requirement after qualified supply/internal manufacturing |
| NotManufacturableHere | No configured internal manufacturing path for the material |
| Required-at | Time by which material must be available for consumption |
| Allocation | Quantity relationship from physical/planned production to demand |
| Commercial Lineage | SO/PO/allocation relationship |
| Physical Genealogy | Material transformation lineage from heat/cast/billet to downstream FG |
| Queue Time | Permitted wait between operations |
| Transfer Time | Physical/required time between operations |
| Setup | Preparation occupancy before/around production |
| Changeover | Transition occupancy/cost between different manufacturing states |
| Thermal State | Time/temperature condition affecting route feasibility |
| Hot Charge | Downstream processing without unnecessary reheating while thermal eligibility is valid |
| Reheat | Configured reheating operation when required |
| Finite Schedule | Resource/time assignment respecting actual constraints |
| Rough-Cut Capacity | Approximate demand-versus-capacity screening |
| Finite Occupancy | Capacity consumed by solved scheduled operations |
| Frozen Work | Work protected from ordinary rescheduling |
| Planning Horizon | Future period considered by the planning run |
| Plan Version | Immutable persisted planning result |
| Baseline | Reference Plan Version for comparison |
| Draft | Plan Version under evaluation |
| Feasible | Plan Version that satisfies planning feasibility checks |
| Approved | Plan Version accepted through approval/readiness boundary |
| Released | Plan Version committed into execution artifacts |
| Replan | Recalculate remaining work from current actual state |
| Redispatch | Reassign still-valid operation to another eligible physical resource |
| Local Repair | Bounded change to recover from disruption |
| Scenario | Alternative planning assumption |
| CTP | Capable-to-Promise |
| Release Readiness | Persisted evidence that an Approved plan can be released |
| CP-SAT | Constraint Programming SAT solver used by the finite planning kernel |
| EOS | Shared self-hosted Windows Azure DevOps verification agent/environment referenced by APS docs |

## Key semantic distinction

```text
Demand / material requirement = why work exists
Campaign                  = how compatible work is grouped
Operation                 = what process step is required
Resource                  = where the step can run
Plan Version              = what APS planned
Actual                    = what really happened
```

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
