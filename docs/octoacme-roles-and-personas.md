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

## Release Manager / Release Coordinator

### Role Summary
Release Managers coordinate release readiness and deployment activities. They provide a clear owner for release planning, execution, verification, and rollback decisions.

### Responsibilities
- Confirm that acceptance criteria, CI checks, security scans, and release notes are complete
- Schedule deployment windows and coordinate staging and production activities
- Coordinate rollback or mitigation actions with the incident team
- Communicate release status, known issues, and handoffs to stakeholders and Support

### Goals
- Deliver releases predictably and with minimal customer impact
- Ensure required checks and operational approvals are complete before deployment
- Maintain clear ownership during launch and rollback decisions

### Interactions with Existing Roles
- Works with the Project Manager on release plans, timelines, risks, and stakeholder updates
- Works with Developers and QA to confirm implementation and acceptance readiness
- Works with Product Managers to confirm scope and prioritize unresolved release risks
- Coordinates with Support and Operations for monitoring, communications, and handoff readiness

---

## Security Lead

### Role Summary
Security Leads provide security guidance and coordinate risk decisions throughout delivery. They help teams identify, prioritize, and mitigate security threats without slowing delivery unnecessarily.

### Responsibilities
- Define relevant security requirements and validate threat mitigations
- Review security risks, scanning findings, and release evidence
- Coordinate security incident response and recommend remediation priorities
- Advise on accepted risk and required follow-up actions

### Goals
- Reduce security exposure across project delivery and operations
- Make security risks and acceptance decisions visible
- Improve readiness for security incidents and audits

### Interactions with Existing Roles
- Advises Developers on secure implementation and remediation
- Partners with Product Managers to assess security trade-offs and customer impact
- Works with the Project Manager to track security risks, dependencies, and escalations
- Supports Release Managers and QA with release evidence and validation
- Coordinates with Support and Operations during security incidents

---

## Support Lead / Operations

### Role Summary
Support Leads represent operational readiness and the voice of production users. They ensure teams have monitoring, support processes, and learning feedback needed to operate a successful release.

### Responsibilities
- Validate monitoring, alerts, runbooks, escalation paths, and support capacity
- Define operational acceptance criteria and readiness checks
- Coordinate incident triage and communicate customer impact
- Feed production issues and usage patterns back into planning

### Goals
- Reduce time to detect and resolve production issues
- Improve operational readiness and customer support
- Turn operational feedback into prioritized improvements

### Interactions with Existing Roles
- Works with Developers and QA on observability, testing, and incident resolution
- Works with the Project Manager on operational risks, dependencies, and launch planning
- Partners with Product Managers to prioritize customer-impacting issues and outcome data
- Coordinates with Release Managers on launch verification and rollback readiness

---

## UX / Design Lead

### Role Summary
UX and Design Leads make customer needs, usability, and accessibility explicit during discovery and delivery. They ensure proposed solutions are understandable, consistent, and usable.

### Responsibilities
- Translate customer and stakeholder needs into flows, prototypes, and design guidance
- Define interaction, visual, content, and accessibility expectations
- Participate in discovery, solution reviews, and acceptance validation
- Identify usability risks and proposed mitigations

### Goals
- Improve usability, accessibility, and consistency
- Reduce rework caused by unclear or late design decisions
- Increase customer confidence in delivered features

### Interactions with Existing Roles
- Partners with Product Managers on customer needs, scope, and acceptance criteria
- Works with Developers on feasibility, implementation details, and design reviews
- Works with QA on usability and accessibility acceptance checks
- Advises the Project Manager and stakeholders on design decisions that affect delivery or risk

---

## Data / Analytics Lead

### Role Summary
Data and Analytics Leads define how project outcomes will be measured and observed. They ensure plans, releases, and retrospectives use reliable evidence.

### Responsibilities
- Define success metrics and reporting requirements
- Validate instrumentation, data quality, and measurement readiness
- Analyze delivery and customer outcomes
- Recommend metric-based adjustments and follow-up experiments

### Goals
- Provide trustworthy evidence for product and delivery decisions
- Ensure success metrics are measurable before delivery begins
- Connect project activity to customer and business outcomes

### Interactions with Existing Roles
- Partners with Product Managers to define success metrics and interpret results
- Works with Developers on instrumentation and data quality requirements
- Supports the Project Manager with delivery and outcome reporting
- Shares findings with QA, UX, Support, and stakeholders for validation and follow-up

---

## Technical Lead / Architect

### Role Summary
Technical Leads guide technical design and cross-system coherence. They provide ownership for architectural decisions, while Developers retain responsibility for implementation.

### Responsibilities
- Define and document key technical approaches and constraints
- Identify cross-team dependencies, integration risks, and architectural trade-offs
- Support estimates, technical planning, and implementation decisions
- Promote maintainable, testable, and observable solutions

### Goals
- Improve system reliability and maintainability
- Surface architectural and integration risks early
- Keep technical decisions aligned across teams

### Interactions with Existing Roles
- Collaborates with Developers on design, code reviews, and implementation approaches
- Works with Product Managers and the Project Manager to explain trade-offs and delivery impacts
- Advises QA on testability and on integration or performance risks
- Coordinates with Security, Data, and Operations leads on relevant requirements and constraints

---

## Scrum Master / Delivery Facilitator

### Role Summary
Scrum Masters or Delivery Facilitators improve team flow and effective delivery practices. This role complements the Project Manager by supporting team ceremonies and impediment removal.

### Responsibilities
- Facilitate planning, standups, reviews, retrospectives, and improvement follow-through
- Identify and remove team-level impediments
- Encourage transparent progress, backlog readiness, and realistic commitments
- Reinforce psychological safety and continuous improvement

### Goals
- Improve team flow and predictability
- Reduce recurring blockers and unplanned work
- Create an effective environment for feedback and collaboration

### Interactions with Existing Roles
- Works with Developers and the Project Manager to maintain realistic plans and clear delivery commitments
- Partners with Product Managers on backlog readiness and stakeholder priorities
- Supports QA and cross-functional leads with timely dependency and risk resolution
- Escalates persistent resource, organizational, or cross-team blockers to the Project Manager

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

