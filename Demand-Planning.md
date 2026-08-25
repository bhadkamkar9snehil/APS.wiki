Demand planning is the front of the APS causal chain. Its purpose is to determine **what the plant must manufacture, in what quantity, and by what service date**.

## Demand sources

The canonical demand model supports at least:

- Sales Order item demand for MTO;
- stock-policy/replenishment demand for MTS.

Demand should come from authoritative integration or controlled planning input. APS should not create fictitious customer demand merely to drive manufacturing.

## Sales Order item as commercial truth

A customer demand item should retain:

- SO and item identity;
- customer;
- material/product;
- grade/specification;
- section/product form;
- open quantity;
- customer-required/confirmed date;
- priority;
- applicable customer/order restrictions.

The SO item remains commercial truth even after physical production is shared with other demand.

## Finished-goods qualification

Not all visible stock is necessarily usable.

FG coverage should use qualified supply that is:

- the correct material/specification;
- eligible for the customer/order requirements;
- not blocked or held;
- available by the service need time.

The outcome is coverage, not disappearance of demand.

```text
SO demand              80 MT
Qualified FG           25 MT
Uncovered demand       55 MT
MTO manufacturing PO   55 MT
```

## MTO Production Orders

The new MTO PO represents the finished-product quantity that still must be made internally after qualified FG coverage.

Upstream shortages must not shrink this PO.

If billet is unavailable today, that is a material-planning problem, not a reason to pretend the customer only needs the quantity currently possible.

## MTS Production Orders

MTS manufacturing originates from stock policy.

Typical logic may compare target stock, projected stock and qualified future supply to determine replenishment need.

MTS should remain distinguishable from MTO because its service economics, prioritization and allocation behavior can differ.

## Service dates

APS must avoid collapsing all date semantics into one field.

Useful distinctions include:

- customer requested/confirmed date;
- production required-by date;
- downstream quality/packing/dispatch allowance;
- operation-level latest completion;
- actual projected completion;
- allocation-level service performance.

A campaign can contain several allocations with different service dates.

## Quantity-aware service

Shared production should preserve independent quantity/date obligations.

```text
PO-A  40 MT  due 10-Sep
PO-B  60 MT  due 18-Sep
```

If both share a campaign, the campaign may display earliest/latest summary dates, but APS should not pretend all 100 MT is due on 10-Sep.

## Priority

Priority influences planning economics and service weighting, but should not automatically override hard technical feasibility.

A typical hierarchy may include urgent/high/normal/low, but the effective model belongs in configuration and persisted planning evidence.

## Demand reconciliation

Demand can change between planning runs.

APS should reconcile:

- quantity changes;
- cancellations;
- date changes;
- priority changes;
- newly qualified FG coverage;
- already released/completed production;
- allocations from prior Plan Versions.

Reconciliation must avoid duplicating manufacturing for demand already satisfied or committed.

## Demand visibility

The planner should be able to answer:

- Which demand is fully covered?
- Which is partially covered?
- Which requires new manufacturing?
- What is the MTO/MTS source?
- What completion date is currently projected?
- What material or capacity issue threatens service?
- Which campaign/heat/operations serve this demand?
- Which actual output eventually satisfied it?

## Demand does not own physical equipment

Demand should never be modeled as “SO-123 on RM-02.”

The chain is:

```text
SO item
  ↓
Production Order
  ↓
Manufacturing operations
  ↓
Eligible physical resources
  ↓
Planned / committed / actual resource
```

This separation supports alternate resources and replanning without losing commercial identity.

## Planner checks

Before accepting a demand plan, review:

- demand source validity;
- quantity and unit;
- grade/product/section resolution;
- required date;
- priority;
- qualified FG coverage;
- derived MTO/MTS manufacturing quantity;
- allocation identity;
- unresolved master-data gaps.

## Related pages

- [[APS Concepts]]
- [[End-to-End Planning Flow]]
- [[Material Planning]]
- [[Production Orders and Campaigns]]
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
