Material planning determines **what material is required, when it is required, which qualified supply can cover it, and what must be manufactured upstream**.

It is one of the most important APS capabilities because a useful planning horizon cannot be limited to today's inventory.

## Material causality

Manufacturing demand creates recursive material requirements.

```text
Finished product
   ↓
Rolled intermediate
   ↓
Billet
   ↓
Liquid steel
   ↓
Charge / alloy / flux
```

The configured BOM defines this material causality.

## Requirement identity

Every requirement needs at least:

- material identity;
- quantity;
- required-at time;
- source/parent requirement;
- planning lineage;
- applicable qualification constraints.

A requirement is not equivalent to a stock balance.

## Supply classes

### Qualified on-hand inventory

Material physically available and eligible for the requirement.

Held, rejected or otherwise unqualified material may remain visible physical inventory without being usable supply.

### Authoritative known incoming

Future material whose arrival is a trusted external fact.

APS can consume this fact, but production mode does not decide that a purchase or transfer should occur.

### Released/running internal WIP

Future internal output from production already committed or executing.

### APS-planned internal production

Future material produced by the current planning solution.

This is fundamental to integrated planning: downstream operations can depend on material that APS will manufacture earlier in the same Plan Version.

## Time-phased netting

Conceptually:

```text
Gross requirement
 - on-hand supply available by need time
 - known incoming supply available by need time
 - committed internal receipts available by need time
 - planned internal receipts available by need time
 = uncovered requirement
```

The exact implementation can persist richer reservation and ledger facts, but the causal rule remains.

## Opening inventory is not the horizon limit

Example:

```text
01-Sep opening billet           0 MT
04-Sep planned internal cast   65 MT
09-Sep planned internal cast   65 MT
15-Sep planned internal cast   65 MT

Rolling needs:
05-Sep                         60 MT
10-Sep                         60 MT
16-Sep                         60 MT
```

The month-long plan is possible because supply becomes available progressively.

Requiring all 180 MT to exist on 01-Sep would be incorrect APS behavior.

## Recursive internal manufacturing

At every uncovered requirement:

```text
Can qualified supply cover it in time?
  ├─ Yes → reserve/peg supply
  └─ No
      ↓
Can configured plant manufacture it?
  ├─ Yes → create upstream manufacturing requirement
  └─ No  → Shortfall / NotManufacturableHere
```

The upstream requirement can itself explode into deeper material requirements.

## Example: billet absent today

```text
Finished product manufacture      100 MT
Billet required                   108 MT

Opening billet                      8 MT
Known future billet receipt        50 MT
Uncovered billet                    50 MT
```

If billet is internally manufacturable, APS creates a 50 MT upstream production requirement and schedules it before downstream consumption.

The 100 MT finished manufacturing requirement remains intact.

## Inventory decoupling

A configured inventory/buffer point can intentionally break guaranteed hot continuity.

Material remains valid supply, but later thermal eligibility must be evaluated from the actual or estimated state at consumption time.

This allows valid upstream billet production to remain useful even when downstream timing changes.

## Reservations and double counting

A robust material plan must prevent the same supply quantity from covering multiple requirements simultaneously.

Replanning must also avoid double counting:

- completed actual production;
- remaining future planned supply;
- released WIP;
- current inventory.

Actual material state becomes authoritative for the next plan.

## Deep BOM leaves

Some BOM leaves may be outside APS finite-scheduling scope.

For these, APS can still expose a time-phased requirement and shortage without creating a Work Order.

If a future plant configuration adds an internal route for that material, the same requirement model can produce upstream work.

## Material-plan outputs

Planner-grade visibility should expose:

- material;
- gross requirement;
- required-at time;
- qualified on-hand coverage;
- known incoming coverage;
- committed internal coverage;
- planned internal coverage;
- uncovered quantity;
- shortfall/late/non-manufacturable state;
- source demand/PO/campaign/operation;
- supply provenance.

## What APS does not do in current production scope

APS does not fabricate speculative:

- BUY actions;
- TRANSFER actions;
- supplier recommendations;
- manual supply.

Authoritative purchased/transferred supply already known to the plant can be consumed as supply.

## Related pages

- [[Material Shortfalls and Supply Signals]]
- [[Production Orders and Campaigns]]
- [[Manufacturing Routes]]
- [[Finite Scheduling]]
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
