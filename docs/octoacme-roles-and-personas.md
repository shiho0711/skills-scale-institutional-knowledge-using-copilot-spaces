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

## Scrum Master / Delivery Lead

### Role Summary
Scrum Masters and Delivery Leads facilitate delivery ceremonies, remove team-level impediments, and help the team improve flow and continuously improve its practices.

### Responsibilities
- Facilitate sprint planning, standups, reviews, and retrospectives
- Identify and help remove impediments that block delivery
- Encourage sustainable pace, predictable flow, and team-level process improvement
- Help the team refine work and respect its agreed delivery practices
- Surface dependencies and escalate persistent blockers

### Goals
- Improve delivery predictability and team collaboration
- Reduce avoidable cycle time and recurring impediments
- Create a psychologically safe environment for feedback and improvement

### Interactions with Existing Roles
- Works with **Developers** and **QA/Testing Lead** to improve flow, testability, and delivery readiness.
- Partners with **Product Managers** on backlog refinement and ensuring work is ready for delivery.
- Coordinates with **Project Managers** on dependencies, risks, and escalations that extend beyond the team.

---

## QA/Testing Lead

### Role Summary
QA/Testing Leads define and maintain the quality strategy, ensuring that acceptance criteria are validated and that release decisions are based on appropriate test evidence.

### Responsibilities
- Define test scope, strategy, coverage, and acceptance-validation approaches
- Coordinate functional, integration, end-to-end, and regression testing
- Track defects and verify that fixes meet acceptance criteria
- Communicate quality risks and release readiness
- Promote testability and defect-prevention practices

### Goals
- Prevent defects from reaching production
- Provide clear, repeatable evidence of feature quality
- Make acceptance and release readiness observable

### Interactions with Existing Roles
- Works with **Developers** on testability, automated coverage, defect triage, and fix verification.
- Clarifies acceptance criteria and quality trade-offs with **Product Managers**.
- Provides quality status and risks to **Project Managers** and supports release readiness decisions.
- Coordinates with the **Release/Deployment Manager** on pre-release and post-deployment checks.

---

## Release / Deployment Manager

### Role Summary
Release and Deployment Managers coordinate release plans, readiness, deployment activities, rollback preparation, and stakeholder communications.

### Responsibilities
- Plan deployment windows and coordinate release sequencing
- Confirm that acceptance criteria, tests, security scans, and approvals are complete
- Maintain rollback and mitigation plans
- Coordinate deployment verification and stakeholder announcements
- Support incident response for release-related failures

### Goals
- Deliver releases safely and predictably
- Minimize deployment risk and recovery time
- Keep release status and operational readiness visible

### Interactions with Existing Roles
- Coordinates release candidates and technical readiness with **Developers**.
- Aligns release scope and timing with **Product Managers**.
- Works with **Project Managers** on schedules, dependencies, risk, and communications.
- Uses QA evidence and coordinates smoke testing with **QA/Testing Leads**.
- Partners with **Support/Operations Leads** on monitoring, handoff, and incident readiness.

---

## UX / Design Lead

### Role Summary
UX and Design Leads translate customer and business needs into usable, consistent product experiences and validate designs against real user needs.

### Responsibilities
- Research and synthesize customer needs and usability evidence
- Create interaction designs, prototypes, and design specifications
- Define and maintain interaction and accessibility standards
- Validate designs and implementations with users and stakeholders
- Identify design risks and trade-offs early

### Goals
- Improve usability, accessibility, and customer satisfaction
- Reduce rework caused by unclear or late design decisions
- Create consistent experiences across product capabilities

### Interactions with Existing Roles
- Partners with **Product Managers** to clarify user outcomes and validate solution hypotheses.
- Works with **Developers** on feasibility, implementation details, and design quality.
- Coordinates acceptance and usability validation with **QA/Testing Leads**.
- Provides design context and decision updates to **Project Managers** and stakeholders.

---

## Security Lead

### Role Summary
Security Leads provide security direction, review risks, and ensure that delivery work includes appropriate threat modeling, controls, testing, and response planning.

### Responsibilities
- Define and review security requirements and threat models
- Assess security risks and recommend proportionate mitigations
- Advise on secure design and implementation practices
- Coordinate security testing and remediation
- Support security incident and compliance activities

### Goals
- Reduce the likelihood and impact of security vulnerabilities
- Make security ownership and residual risk explicit
- Improve secure-by-default delivery practices

### Interactions with Existing Roles
- Advises **Developers** on secure design, vulnerabilities, and remediation.
- Coordinates security validation with **QA/Testing Leads**.
- Reports risk, timing, and mitigation options to **Project Managers** and stakeholders.
- Partners with **Product Managers** when security work changes scope or priorities.
- Coordinates release controls with **Release/Deployment Managers**.

---

## Data / Analytics Lead

### Role Summary
Data and Analytics Leads turn project outcomes into measurable hypotheses, ensure meaningful instrumentation and data quality, and interpret results to guide decisions.

### Responsibilities
- Define measurement plans and success-metric instrumentation
- Validate data sources, event definitions, and reporting quality
- Analyze outcomes and communicate findings and limitations
- Recommend adjustments based on evidence
- Support experiment design and milestone reporting

### Goals
- Make outcomes observable and decisions evidence-based
- Improve metric reliability and interpretation
- Shorten the feedback loop from release to learning

### Interactions with Existing Roles
- Works with **Product Managers** to define success metrics and evaluate outcomes.
- Partners with **Developers** on instrumentation and data collection.
- Coordinates data quality and validation with **QA/Testing Leads**.
- Provides analysis and status evidence to **Project Managers** and stakeholders.

---

## Support / Operations Lead

### Role Summary
Support and Operations Leads represent operational readiness and production support, turning customer and system feedback into delivery priorities and incident actions.

### Responsibilities
- Prepare support, monitoring, documentation, and escalation for releases
- Triage production issues and coordinate response
- Communicate known issues and customer impact
- Feed recurring support themes and operational risks into planning
- Verify that fixes and operational work are complete

### Goals
- Reduce production disruption and resolution time
- Improve operational readiness and customer communication
- Keep operational learning connected to delivery priorities

### Interactions with Existing Roles
- Coordinates monitoring, handoff, and incident response with **Developers**.
- Provides customer impact and quality evidence to **Product Managers** and **Project Managers**.
- Works with **QA/Testing Leads** on known issues and production validation.
- Partners with **Release/Deployment Managers** on rollout readiness and rollback.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

