The Wiki is the human-readable handbook. The `docs/` folder remains the detailed engineering/specification authority.

## Read first

- [Current APS documentation index](https://github.com/bhadkamkar9snehil/APS/blob/main/docs/current/README.md)
- [Current APS state — 23 Aug 2026](https://github.com/bhadkamkar9snehil/APS/blob/main/docs/current/APS_CURRENT_STATE_2026-08-23.md)
- [APS End-to-End Manufacturing Planning Flow](https://github.com/bhadkamkar9snehil/APS/blob/main/docs/APS_End_to_End_Manufacturing_Planning_Flow.md)
- [APS Backend Work Program](https://github.com/bhadkamkar9snehil/APS/blob/main/docs/APS_Backend_Work_Program.md)
- [APS Backend Canonical Path Inventory](https://github.com/bhadkamkar9snehil/APS/blob/main/docs/APS_Backend_Canonical_Path_Inventory.md)

## Domain and planning

- [Steel-Domain Architecture and Roadmap](https://github.com/bhadkamkar9snehil/APS/blob/main/docs/APS_Steel_Domain_Architecture_Roadmap.md)
- [Demand to Production Order and Due Date Model](https://github.com/bhadkamkar9snehil/APS/blob/main/docs/APS_Demand_to_Production_Order_and_Due_Date_Model.md)
- [Backend Visibility Contract](https://github.com/bhadkamkar9snehil/APS/blob/main/docs/APS_Backend_Visibility_Contract.md)

## UI and workbench

- [UI / UX Product Blueprint](https://github.com/bhadkamkar9snehil/APS/blob/main/docs/APS_UI_UX_Product_Blueprint.md)
- [UI Implementation Plan](https://github.com/bhadkamkar9snehil/APS/blob/main/docs/APS_UI_Implementation_Plan.md)
- [Gantt Workbench Overhaul Requirements](https://github.com/bhadkamkar9snehil/APS/blob/main/docs/APS_GANTT_WORKBENCH_OVERHAUL_REQUIREMENTS.md)
- [Current Gantt Implementation Status](https://github.com/bhadkamkar9snehil/APS/blob/main/docs/current/APS_GANTT_OVERHAUL_IMPLEMENTATION_STATUS.md)

## Verification

- [Testing Strategy](https://github.com/bhadkamkar9snehil/APS/blob/main/docs/APS_Testing_Strategy.md)
- [Windows CI Contract](https://github.com/bhadkamkar9snehil/APS/blob/main/docs/windows-ci.md)
- [Repository verify script](https://github.com/bhadkamkar9snehil/APS/blob/main/build/verify.ps1)

## Source tree

- [APS.Domain](https://github.com/bhadkamkar9snehil/APS/blob/main/src/APS.Domain)
- [APS.Application](https://github.com/bhadkamkar9snehil/APS/blob/main/src/APS.Application)
- [APS.Planning](https://github.com/bhadkamkar9snehil/APS/blob/main/src/APS.Planning)
- [APS.Infrastructure](https://github.com/bhadkamkar9snehil/APS/blob/main/src/APS.Infrastructure)
- [APS.Service](https://github.com/bhadkamkar9snehil/APS/blob/main/src/APS.Service)
- [APS.UI](https://github.com/bhadkamkar9snehil/APS/blob/main/src/APS.UI)
- [APS.DesktopHost](https://github.com/bhadkamkar9snehil/APS/blob/main/src/APS.DesktopHost)

## Historical material

Older audits, reconnaissance reports and implementation plans should be treated as historical evidence unless a current authority document explicitly promotes them.

The retired Python/workbook/Flask implementation is available through Git history/tag `v0.2.5` for deliberate comparison only.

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
