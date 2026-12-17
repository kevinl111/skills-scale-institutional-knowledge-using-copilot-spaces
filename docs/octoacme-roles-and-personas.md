# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.
Projects may assign one or more of these personas to individuals or teams based on scope and operating model. When responsibilities overlap, document the named owner and handoffs so decisions and approvals remain clear.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Release Managers

### Role Summary
Release Managers coordinate release planning and execution so that validated changes reach production safely and stakeholders understand when and how releases occur.

### Responsibilities
- Plan release windows and coordinate deployment approvals
- Confirm deployment readiness, rollback options, and release procedures
- Track release dependencies, risks, and mitigation actions
- Coordinate release notes and communications to support and stakeholders

### Goals
- Deliver releases predictably with minimal operational disruption
- Ensure rollback and mitigation steps are ready before deployment
- Keep stakeholders informed about scope, timing, and release outcomes

### Typical Communication
- Release planning and go/no-go meetings
- Release calendars, runbooks, and rollback plans
- Post-deployment status and release announcements

### How they interact with existing roles
- Align release scope and timing with Product Managers and the Project Manager.
- Work with Developers to confirm implementation readiness and deployment steps.
- Coordinate QA/Testing validation status and unresolved quality risks.
- Partner with Stakeholders and Support to communicate changes and known impacts.

---

## QA Leads

### Role Summary
QA Leads define and coordinate the project's quality strategy, ensuring acceptance criteria are testable and quality risks are identified early and addressed through delivery.

### Responsibilities
- Define test strategy, coverage, environments, and quality gates
- Coordinate test planning and execution across the team
- Confirm that acceptance criteria are measurable and testable
- Track defects, quality risks, and readiness to release

### Goals
- Prevent defects from reaching production
- Improve test coverage for critical flows and integration points
- Provide clear, evidence-based release quality signals

### Typical Communication
- Test planning and readiness reviews
- Quality dashboards and defect reports
- Sprint demos and release go/no-go discussions

### How they interact with existing roles
- Work with Developers on testability, automation, and defect resolution.
- Collaborate with Product Managers to clarify acceptance criteria and priority.
- Provide the Project Manager with quality status, risks, and milestone impacts.
- Coordinate with Release Managers on release validation and rollback readiness.

---

## Technical Leads / Engineering Leads

### Role Summary
Technical Leads provide technical direction and ownership across architecture, implementation sequencing, engineering standards, and technical risk management.

### Responsibilities
- Define and communicate architecture and implementation approaches
- Review significant technical decisions and integration designs
- Identify technical dependencies, constraints, and risks
- Guide Developers on engineering standards and delivery sequencing

### Goals
- Deliver a maintainable, scalable, and observable solution
- Resolve technical risks early and make tradeoffs explicit
- Improve consistency across implementation and code reviews

### Typical Communication
- Architecture and design reviews
- Technical risk and dependency discussions
- Developer planning, estimation, and code review sessions

### How they interact with existing roles
- Partner with Developers on design, implementation, and delivery quality.
- Explain feasibility, cost, and technical tradeoffs to Product Managers.
- Give the Project Manager estimates, dependency risks, and decision inputs.
- Collaborate with QA Leads and Security Leads on testability and security requirements.

---

## Security Leads

### Role Summary
Security Leads ensure project decisions address security requirements, threat exposure, incident readiness, and compliance obligations throughout the delivery lifecycle.

### Responsibilities
- Define applicable security requirements and threat-modeling activities
- Review security-sensitive designs and dependency risks
- Coordinate security testing, scanning, and remediation
- Support incident response and security escalation decisions

### Goals
- Reduce exploitable risk and prevent preventable security regressions
- Ensure security findings are resolved or explicitly accepted
- Improve security readiness and incident response across releases

### Typical Communication
- Threat-model and security design reviews
- Security scan and remediation status reports
- Incident triage and escalation updates

### How they interact with existing roles
- Advise Developers and Technical Leads on secure design and remediation.
- Work with QA Leads to incorporate security testing and verification.
- Help the Project Manager track security risks, decisions, and release blockers.
- Coordinate with Release Managers on security go/no-go conditions and production mitigations.

---

## Support Leads

### Role Summary
Support Leads represent customer and operational support readiness, bringing known issues, support scenarios, and documentation needs into project planning and release decisions.

### Responsibilities
- Identify support impacts, customer questions, and likely operational issues
- Coordinate support readiness, documentation, and training
- Contribute support scenarios to acceptance and test planning
- Summarize known issues and support workarounds for release audiences

### Goals
- Reduce customer disruption during rollout
- Ensure support teams can respond confidently and consistently
- Surface recurring customer issues back into product priorities

### Typical Communication
- Support readiness reviews
- Support runbooks and knowledge-base updates
- Release briefings and post-release customer feedback

### How they interact with existing roles
- Partner with Product Managers on customer needs, known issues, and follow-up priorities.
- Work with QA Leads on operational and support-oriented scenarios.
- Coordinate with Release Managers on release communications and rollout impacts.
- Provide Developers and Technical Leads with recurring production issues and troubleshooting feedback.

---

## Business / Executive Sponsors

### Role Summary
Business and Executive Sponsors provide strategic direction, funding, priority, and organizational support for the project, and help resolve cross-functional or high-impact impediments.

### Responsibilities
- Confirm strategic need, funding, and desired business outcomes
- Resolve escalated priority or cross-organizational conflicts
- Approve major scope, funding, or business-risk decisions
- Review progress against sponsor-level outcomes

### Goals
- Ensure the project remains aligned with business priorities
- Remove strategic impediments and secure necessary resources
- Maintain accountability for intended customer and business outcomes

### Typical Communication
- Sponsor briefings and milestone reviews
- Executive decision and escalation meetings
- High-level outcome and risk updates

### How they interact with existing roles
- Work with Product Managers to align the roadmap and desired outcomes.
- Support the Project Manager by resolving high-level risks and resource conflicts.
- Participate in decisions with Stakeholders when scope, priority, or business impact changes.
- Receive concise status and escalation summaries rather than operational delivery detail.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

