This page intentionally avoids becoming a second implementation-status database.

The live repository and canonical `docs/current` material are the source for current state.

## Current authority

Use:

- [Current APS Documentation](https://github.com/bhadkamkar9snehil/APS/blob/main/docs/current/README.md)
- [Current State Snapshot](https://github.com/bhadkamkar9snehil/APS/blob/main/docs/current/APS_CURRENT_STATE_2026-08-23.md)
- [Backend Work Program](https://github.com/bhadkamkar9snehil/APS/blob/main/docs/APS_Backend_Work_Program.md)
- [Steel-Domain Architecture and Roadmap](https://github.com/bhadkamkar9snehil/APS/blob/main/docs/APS_Steel_Domain_Architecture_Roadmap.md)
- [Testing Strategy](https://github.com/bhadkamkar9snehil/APS/blob/main/docs/APS_Testing_Strategy.md)

## Baseline captured by the current status documents

The 23-Aug-2026 rebaseline records that the canonical product already has major integrated foundations for:

- SO → FG coverage → MTO PO;
- MTO + MTS;
- recursive BOM/material causality;
- time-phased supply/reservations;
- campaign/grade-sequence/heat optimization;
- route-driven pre-CCM and downstream operations;
- independent physical CCM/RM resources;
- liquid-steel and billet thermal foundations;
- hot-charge/reheat decision;
- resource operating-state/scenario overlays;
- immutable Plan Versions;
- approval/readiness/release lifecycle;
- Work Orders/process operations;
- production Blazor UI;
- major Gantt workbench overhaul;
- Windows verification pipeline.

## Work-program principle

Do not reopen work from dated audits simply because an old document called it incomplete.

Before starting an issue:

1. inspect current `main`;
2. inspect the current-state document;
3. inspect the live issue;
4. check exact-sha Windows verification;
5. distinguish current gap from historical implementation plan.

## Current primary area in the 23-Aug baseline

The current-state documents identify late-bound resource assignment, commitment and operational redispatch as the next major backend program area.

Because this is a status fact rather than a permanent product concept, consult the live repository before relying on the issue number or completion state.

## Roadmap themes

The rebaselined work program proceeds broadly through:

- late-bound dispatch / local repair;
- execution and material genealogy closure;
- diagnostics/explanation;
- scenario/material contingency and richer Plan Version comparison;
- CTP/scenario/capacity convergence;
- complete typed backend read/command exposure;
- validated master-data authoring;
- deterministic integrated reference dataset;
- final end-to-end manufacturing acceptance.

## Verification rule

Never say a newer commit is green using an older Windows verification result.

Use the exact-sha EOS Windows `build/verify.ps1` evidence.

## Historical documents

Dated audits, reconnaissance and superpowers plans can be useful implementation history, but are not live truth when they disagree with current `main`.

## Related pages

- [[Architecture]]
- [[Testing and Verification]]
- [[Further Reading]]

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
