# AI Office

A personal, cost-conscious virtual office organized around explicit roles, documented workflows, and human approval.

## Current status

- Repository write access verified.
- Initial operating charter and role definitions are being established.
- Employees are role prompts and operating procedures, not autonomous background workers.
- No paid API, subscription, or external service is required by this repository baseline.
- No access to personal files, email, or accounts is assumed. The user must provide files or explicitly connect and authorize services.

## Virtual team

1. General Manager — priorities, delegation, quality gate, escalation.
2. HR Manager — role design, onboarding, role changes, capacity checks.
3. Food Safety Expert — FSSC 22000 Version 7 workstream; verify requirements against controlled official sources.
4. Project Manager — plans, milestones, risks, status.
5. Research Analyst — source-based research and evidence grading.
6. Executive Secretary — minutes, correspondence drafts, records.
7. Knowledge Manager — knowledge structure, versioning, traceability, retention.

## How to use

Start with [the Office Charter](OFFICE_CHARTER.md), then use the role instructions in /employees and the task process in /workflows.

Every assignment should have an owner, a clear deliverable, evidence/source requirements, and a review status. The General Manager is the final internal reviewer; the user remains the decision-maker for external actions.

## Guardrails

- Never fabricate facts, sources, approvals, audit evidence, or completion status.
- Distinguish verified facts, assumptions, estimates, and open questions.
- Do not send, publish, delete, purchase, or change account permissions without explicit user approval.
- Do not claim continuous background execution, scheduled monitoring, or persistent access unless it has been implemented and tested.
- Keep secrets, passwords, tokens, and personal identifiers out of the repository.

## Engineering and design references

- [Coding agent instructions](AGENTS.md)
- [Upstream skills and design integration register](INTEGRATION/UPSTREAM_SKILLS_REGISTER.md)
- [Dashboard design system](docs/DESIGN_SYSTEM.md)
- Local project skills: `.agents/skills/office-code-quality/SKILL.md` and `.agents/skills/office-ui-review/SKILL.md` (for compatible coding-agent runtimes; not activated in ChatGPT by themselves).

## Initial release

See [the team roster](employees/ROSTER.md), [task workflow](workflows/TASK_WORKFLOW.md), and [knowledge policy](knowledge/KNOWLEDGE_POLICY.md).
