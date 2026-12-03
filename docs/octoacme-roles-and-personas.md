# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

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

## UX/UI Designers and User Researchers

### Role Summary
UX/UI Designers and User Researchers represent customer needs throughout discovery, design, and delivery. They turn research insights and usability findings into clear experience requirements.

### Responsibilities
- Conduct user research, usability testing, and experience analysis
- Create user flows, prototypes, interaction designs, and validation plans
- Maintain accessibility and usability standards
- Surface customer insights, assumptions, and unresolved experience risks

### Interactions with Existing Roles
- Work with Product Managers to frame problems, validate priorities, and define measurable outcomes
- Partner with Developers on feasibility, implementation details, and design validation
- Coordinate with Project Managers on research schedules, design dependencies, and milestone readiness

### When and How to Apply
A dedicated persona may be useful for user-facing work or complex experiences. On smaller projects, the Product Manager or a Developer may perform limited research or design duties; ownership should still be explicit.

---

## Technical Leads and Architects

### Role Summary
Technical Leads and Architects provide technical direction, make architecture decisions, and help the delivery team manage engineering risk and complexity.

### Responsibilities
- Guide system design, technical standards, integrations, and implementation patterns
- Identify technical risks, dependencies, security concerns, and scalability needs
- Facilitate architecture and code reviews
- Support estimation and sequencing of technically complex work

### Interactions with Existing Roles
- Guide Developers on implementation approaches and review critical technical changes
- Collaborate with Product Managers on technical trade-offs, feasibility, and customer impact
- Work with Project Managers to identify dependencies, escalation needs, and delivery risks

### When and How to Apply
Use this role for projects with significant architecture, integration, or platform risk. Responsibilities may be shared by a senior Developer when a separate role is not warranted.

---

## QA and Test Leads

### Role Summary
QA and Test Leads own the quality strategy and coordinate validation that the delivered increment meets acceptance criteria and is ready for release.

### Responsibilities
- Define test approaches, coverage needs, and quality gates
- Coordinate unit, integration, end-to-end, exploratory, and manual testing
- Track defects and validate resolutions
- Communicate quality risks and release readiness

### Interactions with Existing Roles
- Partner with Developers on testability, automated coverage, and defect triage
- Clarify acceptance criteria and quality outcomes with Product Managers
- Provide status and blockers to Project Managers for risk tracking and release planning

### When and How to Apply
A dedicated role is helpful for complex or regulated releases. On smaller projects, Developers and the Project Manager or Product Manager may share QA responsibilities, but test ownership must remain unambiguous.

---

## Security and Privacy Representatives

### Role Summary
Security and Privacy Representatives help projects identify requirements, control risks, and meet applicable security and privacy obligations.

### Responsibilities
- Review designs and implementations for security and privacy risk
- Identify required controls, compliance activities, and mitigations
- Coordinate threat modeling and relevant incident or escalation procedures
- Advise on residual risks and readiness decisions

### Interactions with Existing Roles
- Work with Developers to implement controls and remediate findings
- Help Product Managers assess trade-offs involving customer trust, data use, and compliance
- Support Project Managers by maintaining security risks, dependencies, and escalation plans

### When and How to Apply
Assign this role whenever a project handles sensitive data, introduces significant attack surfaces, or changes regulated processes. It may be shared with an organization-level specialist or a designated team representative.

---

## Release and Operations Leads

### Role Summary
Release and Operations Leads coordinate deployment readiness, operational monitoring, rollback planning, and the handoff to production support.

### Responsibilities
- Define deployment and rollback procedures
- Coordinate environment readiness and release windows
- Establish operational checks, alerts, and post-release monitoring
- Facilitate incident triage and operational handoffs

### Interactions with Existing Roles
- Partner with Developers and QA Leads on deployment checks and verification
- Coordinate release timing and customer impact with Product Managers
- Communicate dependencies, milestones, and risks to Project Managers

### When and How to Apply
Use a dedicated role for major, high-risk, or frequently deployed services. For smaller projects, a Developer or Technical Lead may assume these duties while retaining explicit handoff accountability.

---

## Customer Support and Success Representatives

### Role Summary
Customer Support and Success Representatives bring operational customer experience and feedback into planning and delivery, and prepare customers for change.

### Responsibilities
- Capture recurring customer issues, feedback, and support trends
- Prepare support documentation, training, and release readiness
- Triage customer-impacting defects and communicate known issues
- Feed validated findings into backlog prioritization and retrospective improvements

### Interactions with Existing Roles
- Provide customer evidence to Product Managers for prioritization and outcome measurement
- Coordinate reproduction, triage, and fixes with Developers
- Work with Project Managers on stakeholder communications, training, and release handoffs

### When and How to Apply
This role is valuable for customer-facing releases, significant migrations, or products with high support volume. A designated stakeholder or Product Manager may represent the role on smaller projects.

---

## Shared Accountability and Role Assignment

One persona does not require a separate person on every project. Teams should assign a named owner for each responsibility, document whether roles are combined, and review handoffs at each project gate:

- **Initiation:** align on needs, success measures, stakeholders, and initial role ownership
- **Planning:** confirm decision boundaries, dependencies, estimates, test strategy, and delivery risks
- **Execution:** maintain clear ownership for design, implementation, quality, security, and operational work
- **Release:** complete readiness checks and transfer operational, support, and customer knowledge
- **Retrospective:** review outcomes and assign improvements to a named role with a due date

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance
- Adapt role assignments to project scope without leaving responsibilities unowned
