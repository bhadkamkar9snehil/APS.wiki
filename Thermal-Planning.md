Thermal planning treats temperature/time state as a manufacturing constraint rather than background metallurgy.

APS currently distinguishes liquid-steel thermal continuity and billet thermal aging/downstream hot-charge decisions.

## Liquid-steel constraints

Between steelmaking/refining/treatment/casting operations, timing can be constrained by:

- transfer duration;
- minimum/maximum queue;
- superheat/temperature requirements;
- resource-pair feasibility;
- casting start conditions.

A schedule can have free equipment capacity and still be thermally infeasible.

## Billet thermal state

After casting, billet eligibility for downstream processing can change with:

- source-exit state;
- elapsed time;
- transfer time;
- waiting/holding loss;
- yard/inventory state;
- measured temperature/state;
- grade/order restrictions.

## Direct hot charge

Direct hot charge is valid only when:

- the configured route allows it;
- the billet has adequate thermal evidence;
- grade/order policy permits it;
- physical transfer is valid;
- downstream timing preserves eligibility.

## Hot-buffered path

A billet can remain suitable for a hot path after some controlled waiting if the effective thermal model still supports downstream entry.

## Reheat-required path

If direct hot eligibility is lost and the configured route permits/needs reheating, APS can project a reheat operation.

```text
CCM
 ↓
Billet cools / delay
 ↓
RHF
 ↓
HotRoll
```

Reheating consumes real resource capacity and time.

## Unknown or yard material

Unknown thermal state must be handled conservatively.

A billet present in inventory remains material supply, but APS should not automatically assume it is hot enough for direct charging.

## Actual measured state

During replanning, current measured material state should take precedence over stale planned assumptions where authoritative evidence exists.

Example:

```text
Baseline plan:
Direct hot charge

Actual measured billet state after delay:
Below hot-entry threshold

Replan:
Configured reheat path required
```

The billet is not deleted. Only its valid downstream route changes.

## Downstream outage

If rolling becomes unavailable, valid upstream billet production does not necessarily disappear.

Where an inventory decoupling path is legitimate, APS can continue to represent upstream billet production and later re-evaluate thermal route from actual state.

## Evidence and explainability

A planner should be able to see:

- billet source;
- planned/actual thermal basis;
- elapsed/transfer/wait assumptions;
- hot-direct eligibility;
- reheat requirement;
- why direct hot was rejected;
- historical decision evidence in the Plan Version.

## Related pages

- [[Manufacturing Routes]]
- [[Finite Scheduling]]
- [[Operational Flexibility and Redispatch]]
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
