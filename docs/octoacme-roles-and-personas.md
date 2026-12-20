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

## UX/Design Leads

### Role Summary
UX/Design Leads represent users throughout discovery and delivery. They own user research, interaction design, visual design, and design quality.

### Responsibilities
- Translate user needs and evidence into design requirements
- Create and validate prototypes, workflows, and visual specifications
- Define usability criteria and participate in acceptance reviews
- Identify usability risks and accessibility gaps
- Maintain shared design patterns and design system guidance

### Goals
- Improve task success, usability, and accessibility
- Deliver coherent experiences across product surfaces
- Resolve design trade-offs early in delivery

### Typical Communication
- Work with Product Managers to define problems and validate priorities
- Work with Developers on feasibility, implementation details, and design reviews
- Work with QA/Test Leads on usability expectations and acceptance evidence
- Present research findings and design decisions during planning and stakeholder reviews

---

## QA/Test Leads

### Role Summary
QA/Test Leads own test strategy and quality assurance activities. They coordinate test coverage, defect triage, and evidence of release readiness.

### Responsibilities
- Define test plans, quality gates, and acceptance-testing approaches
- Coordinate functional, integration, regression, usability, and release testing
- Facilitate defect triage and track verification of fixes
- Report quality risks and release readiness
- Promote testability and maintainable automated test coverage

### Goals
- Detect defects before they reach customers
- Provide consistent, evidence-based release decisions
- Increase confidence and reduce rework

### Typical Communication
- Work with Developers on testability, reproducible defects, and fixes
- Work with Product Managers to clarify acceptance criteria and quality expectations
- Work with Project Managers on test timelines, quality risks, and release decisions
- Coordinate with UX/Design, Security/Compliance, and Release/Deployment Leads on specialist validation

---

## Technical/Engineering Leads

### Role Summary
Technical/Engineering Leads provide technical direction and delivery feasibility guidance. They help teams make architecture and implementation decisions that remain maintainable and aligned with project goals.

### Responsibilities
- Define architecture, technical standards, and design approaches
- Assess implementation effort and technical dependencies
- Review critical designs and significant code changes
- Identify technical debt and delivery risks
- Guide Developer and Operations practices across the project

### Goals
- Build reliable, maintainable, and scalable solutions
- Surface technical constraints early
- Keep implementation aligned with long-term product and system needs

### Typical Communication
- Work with Developers on technical design, implementation quality, and mentoring
- Work with Product Managers on technical trade-offs and feasibility
- Work with Project Managers on estimates, dependencies, and technical risks
- Coordinate with Security/Compliance and QA/Test Leads on controls and validation

---

## Release/Deployment Managers

### Role Summary
Release/Deployment Managers coordinate safe and predictable delivery of approved changes. They own release planning, environment readiness, deployment activities, rollback readiness, and release communications.

### Responsibilities
- Maintain release plans and deployment schedules
- Coordinate environment, data, feature-flag, and operational readiness
- Facilitate go/no-go decisions and rollback planning
- Track release dependencies and communications
- Collect and share release outcomes and follow-up actions

### Goals
- Deliver changes predictably with minimal customer disruption
- Ensure required approvals, validation, and rollback plans are complete
- Improve release repeatability and observability

### Typical Communication
- Work with Developers and Technical Leads on build, deployment, and rollback readiness
- Work with QA/Test Leads on validation evidence and go/no-go criteria
- Work with Project Managers on schedules, dependencies, stakeholder updates, and escalations
- Coordinate release announcements with Product Managers and Customer Success/Stakeholder Representatives

---

## Security/Compliance Leads

### Role Summary
Security/Compliance Leads ensure that delivery work meets applicable security, privacy, and regulatory requirements. They translate controls and risk expectations into actionable project guidance.

### Responsibilities
- Identify security and compliance requirements and constraints
- Perform or coordinate threat, privacy, or compliance reviews
- Track required controls, exceptions, evidence, and remediation
- Recommend mitigations and verify that critical risks are addressed
- Advise on release gates and escalation of unresolved risks

### Goals
- Reduce security, privacy, and compliance exposure
- Make required controls visible and testable
- Avoid late-stage exceptions that delay delivery

### Typical Communication
- Work with Developers and Technical Leads on secure design and mitigations
- Work with QA/Test Leads on security validation and evidence
- Work with Product Managers on risk acceptance and regulatory priorities
- Work with Project Managers on dependencies, release gates, and escalations

---

## Data/Analytics Leads

### Role Summary
Data/Analytics Leads define how project outcomes and user behavior will be measured. They ensure instrumented data is accurate, usable, and connected to decisions.

### Responsibilities
- Define measurement plans and success-metric specifications
- Validate event design, instrumentation, and data quality
- Produce reports, dashboards, and outcome analyses
- Identify gaps or anomalies in available data
- Interpret findings for prioritization and continuous improvement

### Goals
- Establish reliable, decision-ready evidence
- Close the loop from product outcomes to roadmap decisions
- Identify unexpected impacts early

### Typical Communication
- Work with Product Managers to refine success metrics and evaluate outcomes
- Work with Developers on instrumentation, events, and data dependencies
- Work with UX/Design Leads on experiment design and usability evidence
- Work with Customer Success/Stakeholder Representatives to share findings and gather context
- Provide reporting and decision updates to Project Managers

---

## Customer Success/Stakeholder Representatives

### Role Summary
Customer Success/Stakeholder Representatives provide customer and operational context. They gather feedback, communicate planned changes, and help the team understand adoption and support impacts.

### Responsibilities
- Represent customer needs, operational constraints, and feedback
- Communicate rollout expectations and collect readiness information
- Surface adoption, support, and training risks
- Coordinate feedback and validation with affected stakeholders
- Close the loop with customers after delivery

### Goals
- Improve customer readiness and adoption
- Keep delivery decisions grounded in real usage and operational needs
- Minimize support surprises during rollout

### Typical Communication
- Work with Product Managers to communicate needs and evaluate solution fit
- Work with Project Managers on stakeholder updates, rollout readiness, and escalation
- Work with UX/Design Leads and QA/Test Leads on usability and support scenarios
- Work with Release/Deployment Managers on announcements and rollout coordination
- Share customer evidence with Data/Analytics Leads

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

