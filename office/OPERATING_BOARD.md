# AI Office — Operating Board

**Status:** DRAFT OPERATING CONTROL  
**Last updated:** 2026-12-18  
**Execution model:** Tool-assisted, turn-based. No always-on agent or background worker is claimed.

## Current office-level decision
**DECISION: APPROVE** the use of GM-01 as the internal task router and decision owner for reversible office operations.  
**Boundary:** All external, paid, public, destructive, permission-changing, or real-world safety-critical actions remain approval-gated.

## Active work

| ID | Workstream | Accountable role | Supporting roles | Priority | Status | Acceptance condition |
|---|---|---|---|---|---|---|
| AO-001 | Establish bounded decision and escalation rules | GM-01 | HR-01, KM-01 | P0 | IN PROGRESS | Rules documented and committed |
| FS-001 | Build FSSC 22000 V7 implementation framework | FS-01 | PM-01, RA-01, KM-01 | P0 | IN PROGRESS | Draft framework, evidence register, site unknowns explicitly controlled |
| AO-002 | Define repeatable task execution and review loop | PM-01 | GM-01, ES-01 | P1 | DRAFT | Work intake, assignment, review, and closeout documented |
| AO-003 | Assess free operating/deployment options | RA-01 | PM-01 | P1 | NOT STARTED | Options checked against free-tier limits; no service enabled without approval |

## Current blockers / controls
- Site legal name, exact certification scope, food-chain subcategory, product/process list, shifts/lines, and site records are not verified.
- Do not infer site scope from the user's career experience.
- No independent background execution, scheduler, or deployed application is verified.
- Do not upload confidential plant records unless the user has authorization and sensitive details are redacted.

## Next actions
1. Finalize and review the GM decision protocol.
2. Produce the FSSC V7 implementation plan and controlled open-items register.
3. Build a practical document and evidence structure before drafting site-specific procedures.
4. Test each repository change by reading it back.

## Change control
Update this board only after a tool-confirmed action. A planned action is not a completed action.
