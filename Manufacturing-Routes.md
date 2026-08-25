`ManufacturingRoute` is the authoritative description of process topology in APS.

The system must not hard-code one universal steelmaking chain.

## Why route-driven planning matters

Different products, grades, plants and thermal states can require different operations.

Valid configured examples can include:

```text
Primary Steelmaking → LRF → CCM → HotRoll
```

```text
Primary Steelmaking → LRF → VD → CCM → Reheat → HotRoll
```

```text
Billet Inventory → Reheat → HotRoll
```

```text
CCM → HotRoll → ColdRoll → Finish
```

## Process operation versus physical resource

A route step represents a **process requirement**.

A Resource is a **physical equipment instance** capable of performing that step.

```text
Route operation: Continuous Casting
Eligible resources:
  - CCM-01
  - CCM-02
```

The route therefore must not contain accidental assumptions such as “all casting means CCM-01.”

## Required, optional and forbidden operations

An operation can be:

- required;
- optional under effective conditions;
- forbidden.

Examples:

- VD may be required for a grade;
- reheating may be optional when direct hot charge remains eligible;
- direct hot rolling may be forbidden when billet thermal state is insufficient.

## Route conditions

Effective route decisions can depend on:

- material/product;
- grade/specification;
- section/product form;
- order requirements;
- thermal state;
- quality policy;
- manufacturing capability;
- configured plant topology.

## Transfer and queue semantics

Routes can contain constraints between consecutive operations:

- transfer duration;
- minimum queue;
- maximum queue;
- thermal continuity;
- inventory/decoupling point.

These are planning constraints, not display-only metadata.

## Inventory decoupling

A configured buffer/inventory point can intentionally break direct process continuity.

Example:

```text
CCM → Billet Inventory → Reheat → HotRoll
```

Once billet enters an inventory/yard state, later hot eligibility must be re-evaluated. The billet remains material supply even if direct hot continuity has been lost.

## VD and secondary metallurgy

APS should not infer VD from a hard-coded grade list in UI logic.

The effective route/master model should decide whether VD or another treatment is required, optional or forbidden.

## Reheat decision

Reheating is conditional.

Direct hot charge is valid only when:

- route permits it;
- thermal state supports it;
- order/grade policy permits it;
- physical transfer path is valid;
- downstream schedule fits the thermal window.

When reheating is required and no configured eligible reheat path exists, the plan should be infeasible with a named cause.

## Route evidence in Plan Versions

Historical Plan Versions should retain enough route decision evidence to explain:

- which route was selected;
- which optional operations were included or skipped;
- why;
- what assumptions applied at the time.

## UI rule

The planner UI should render the configured route returned by backend planning truth.

It must not visually force all work through an assumed `EAF → LRF → VD → CCM → RHF → RM` diagram.

## Related pages

- [[Thermal Planning]]
- [[Finite Scheduling]]
- [[Operational Flexibility and Redispatch]]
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
