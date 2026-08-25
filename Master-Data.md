Master data tells APS what the configured plant **is capable of doing**.

Planning quality is limited by master-data quality. Missing or ambiguous master data should produce explicit validation/diagnostic evidence rather than silent fallbacks in production.

## Major master-data families

### Materials / products

Examples of attributes:

- material identity;
- product family;
- grade/specification;
- section/product form;
- units;
- quality/segregation attributes.

### BOM / material relationships

Defines recursive material inputs and quantities/yields.

### Manufacturing routes

Defines operation sequence and applicability.

### Resources

Each physical resource needs stable identity and properties such as:

- process capability;
- scheduling mode;
- capacity basis;
- default/qualified durations where applicable;
- calendar;
- operating state.

### Capabilities / eligibility

Explicit rules that determine whether a physical resource can perform an operation for a given material/grade/section/context.

### Calendars

Operating and unavailable intervals.

### Transition / changeover rules

Sequence-dependent compatibility, time and penalty.

### Thermal / metallurgy rules

Applicable temperature, holding, queue, grade/order constraints.

### Campaign / heat rules

Heat envelope, campaign compatibility, utilization and sequence economics.

### Planning policy

Examples:

- horizon;
- time fences;
- commitment policy;
- objective weights;
- MTO/MTS rules;
- effective date/time.

## Effective values

A planner needs the **effective rule**, not merely a raw table row.

Where configuration can be inherited or overridden, the system should explain:

- source rule;
- effective value;
- scope;
- activation/effective date;
- conflict/validation result.

## Resource type is not resource identity

```text
CCM = process/resource family
CCM-01 = physical resource
CCM-02 = physical resource
```

Eligibility and calendars belong to the physical instances.

## Data-driven topology

Adding or changing process topology should be primarily a master/configuration action where the architecture supports it, not a rewrite of hard-coded routing assumptions.

## Validation

Planning-critical master changes should validate:

- required references exist;
- numeric bounds are valid;
- units are coherent;
- routes are traversable;
- capability references exist;
- forbidden/required combinations are consistent;
- calendars are valid;
- history/retirement rules are respected.

## Authoring safety

Production authoring should use typed validated application commands rather than unrestricted direct database editing.

High-impact changes should expose their likely planning impact where feasible.

## Historical Plan Versions

Current live master data must not silently reinterpret old Plan Versions.

Important effective assumptions should be snapshotted/persisted where needed for historical readback.

## Related pages

- [[Manufacturing Routes]]
- [[Finite Scheduling]]
- [[Architecture]]
- [[Testing and Verification]]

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
