The canonical APS product is the .NET solution under `src/`.

The retired Python/workbook/Flask prototype is historical and is not an active runtime/build dependency.

## Solution structure

```text
APS.Domain
APS.Application
APS.Planning
APS.Infrastructure
APS.Service
APS.UI
APS.DesktopHost
```

## APS.Domain

Owns core manufacturing/planning domain concepts and invariants.

Examples include identity and business semantics for demand, Production Orders, campaigns/heats, routes/resources, Plan Versions, execution and material relationships.

## APS.Application

Owns application-level contracts and orchestration boundaries.

It coordinates use cases without embedding infrastructure/UI concerns into the domain/planning kernel.

## APS.Planning

Owns the planning kernel, including major logic for:

- demand/manufacturing orchestration;
- recursive material planning;
- campaign/heat optimization;
- route projection;
- finite scheduling;
- thermal/resource constraints;
- planning/replan behavior.

The finite scheduler uses OR-Tools CP-SAT for constrained scheduling/optimization.

## APS.Infrastructure

Owns persistence, providers, integration/read models and infrastructure services.

Current canonical persistence uses SQLite in the .NET product and supports persisted Plan Versions and lifecycle/readback contracts.

## APS.Service

ASP.NET Core service/host boundary for application/API behavior.

## APS.UI

Production Blazor UI including planning workbenches and Gantt.

The UI must consume backend planning truth rather than re-implementing planning algorithms in Razor/JavaScript.

## APS.DesktopHost

Windows desktop host for the production application.

## Dependency principle

Higher layers should not cause domain/planning truth to depend on UI or ad-hoc persistence behavior.

Typical direction:

```text
Domain
  ↑
Application / Planning
  ↑
Infrastructure / Service
  ↑
UI / Desktop Host
```

Actual project references should be governed by architecture tests rather than this simplified drawing.

## Canonical lifecycle

```text
Demand
  ↓
Planning kernel
  ↓
Persisted Plan Version
  ↓
Readiness / approval / release
  ↓
Execution services
  ↓
Actual state
  ↓
Replan through same kernel
```

## No hidden demo fallback

Production mode must not silently use an old demo/sandbox planner as a fallback.

Reference/demo paths must remain explicitly separated from the canonical production lifecycle.

## Repository structure

Key locations:

- `APS.slnx` — solution;
- `src/APS.Domain`;
- `src/APS.Application`;
- `src/APS.Planning`;
- `src/APS.Infrastructure`;
- `src/APS.Service`;
- `src/APS.UI`;
- `src/APS.DesktopHost`;
- `tests/APS.Architecture.Tests`;
- `tests/APS.Infrastructure.Tests`;
- `tests/APS.Planning.Tests`;
- `tests/APS.UI.Tests`;
- `docs/` — canonical engineering documentation;
- `build/verify.ps1` — authoritative repository-owned verification contract.

## Historical prototype

The old Python/workbook/Flask implementation is retained only for deliberate historical comparison via Git history/tag `v0.2.5`.

It should not be documented as current architecture.

## Related pages

- [[Testing and Verification]]
- [[Current Status and Roadmap]]
- [[Master Data]]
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
