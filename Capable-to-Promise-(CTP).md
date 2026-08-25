Capable-to-Promise (CTP) answers a commercial question using manufacturing truth:

> **If we accept this demand, what quantity and date can the plant realistically promise?**

CTP is not an inventory lookup and should not become a separate sidecar planning engine.

## Inputs

A production-grade CTP evaluation should consider:

- requested material/product;
- requested quantity;
- requested date;
- customer/order restrictions;
- qualified finished-goods supply;
- time-phased intermediate/raw-material supply;
- existing committed/released production;
- available manufacturing routes;
- finite physical-resource capacity;
- existing service obligations;
- current Plan Version / frozen work;
- applicable scenario/operating state.

## Same kernel principle

CTP must reuse the same semantics as normal planning:

```text
Demand
  ↓
FG coverage
  ↓
Material causality
  ↓
Internal manufacturing
  ↓
Configured routes
  ↓
Finite resource / material / thermal schedule
```

If CTP uses different material or scheduling rules, the system can promise dates that normal planning cannot reproduce.

## Typical outcomes

### Stock-only promise

Qualified FG supply can satisfy the requested quantity/date without new manufacture.

### Promise using existing committed production

A planned/released receipt can satisfy the request without disrupting other obligations.

### Promise by joining compatible manufacturing

The demand may fit an existing compatible campaign/production structure if service and technical constraints remain valid.

### Promise with new manufacturing

New manufacturing can be created and finite-scheduled to satisfy the request.

### Later date

Requested date is infeasible, but APS can identify an earliest achievable date.

### Partial / split quantity

Part of the demand can be satisfied earlier and the remainder later, when business policy allows.

### Cannot promise

Material, capacity, route, master-data or trust constraints prevent a reliable promise.

## Explainability

A CTP result should not be merely green/red.

Useful evidence includes:

- promise quantity;
- promise date;
- stock versus manufacturing basis;
- required upstream production;
- critical material assumptions;
- critical resource assumptions;
- existing commitments affected;
- earliest achievable alternative;
- blocker code/category when infeasible.

## CTP and material shortfalls

If the request depends on a material that has no qualified supply and is not internally manufacturable, CTP must expose that material blocker.

It must not invent supply merely to produce a promise.

## CTP and Plan Versions

A promise should be evaluated against the relevant committed plan state.

When the promise is accepted and converted into real demand, subsequent normal planning must preserve the same rules and service obligation.

## Related pages

- [[Demand Planning]]
- [[Material Planning]]
- [[Finite Scheduling]]
- [[Capacity Planning]]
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
