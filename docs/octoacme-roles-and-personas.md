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

## QA/Testing Lead

### Role Summary
QA and Testing Leads define quality strategy, design test plans, and validate that deliverables meet acceptance criteria and quality standards. They partner with developers and product leads to ensure testability and comprehensive coverage.

### Responsibilities
- Define testing strategy and test plan aligned with project scope
- Create acceptance test cases and automated test suites
- Validate features against acceptance criteria before release
- Identify and triage quality issues, working with developers to resolve
- Recommend improvements to development and testing processes

### Goals
- Catch defects early and prevent regressions
- Ensure user-facing quality and reliability
- Reduce time spent on manual testing through automation

### Typical Communication
- Sprint planning and backlog review (testing scope)
- Daily standups (blockers, test results)
- PR reviews (testability and test coverage)
- Pre-release verification

### Interaction with Other Roles
- **Developers**: Collaborate on test coverage, testability of design, and quality issue triage
- **Product Managers**: Align on acceptance criteria and quality expectations
- **Project Managers**: Report quality metrics and escalate blockers

---

## Tech Lead / Architect

### Role Summary
Tech Leads and Architects design solutions at the system and component level, mentor developers, identify and mitigate technical risks, and ensure long-term maintainability and scalability.

### Responsibilities
- Design system architecture and component interfaces
- Conduct technical design reviews and code reviews
- Identify technical risks and propose mitigation strategies
- Mentor developers on best practices and design patterns
- Advocate for technical excellence and sustainability

### Goals
- Build scalable, maintainable systems
- Reduce technical debt and future rework
- Foster a culture of engineering excellence

### Typical Communication
- Technical design discussions and RFCs
- Architecture reviews and code reviews
- Risk identification in planning meetings
- Mentoring and design guidance

### Interaction with Other Roles
- **Developers**: Provide architectural guidance, design reviews, and mentoring
- **Project Managers**: Identify and communicate technical risks and dependencies
- **QA/Testing Lead**: Ensure designs support comprehensive testing strategies

---

## Sponsor / Executive Stakeholder

### Role Summary
Sponsors provide business authority, secure resources and funding, resolve priority conflicts, and champion project success at the leadership level. They are the ultimate decision-maker and advocate for the project.

### Responsibilities
- Approve project initiation, scope, and major changes
- Secure budget and resource allocation
- Resolve cross-functional and priority conflicts
- Ensure alignment with organizational strategy
- Communicate project importance and success to leadership

### Goals
- Ensure project delivers strategic business value
- Remove organizational blockers
- Maintain executive visibility and support

### Typical Communication
- Project initiation and go/no-go decisions
- Monthly stakeholder updates
- Escalation of business-level risks and decisions

### Interaction with Other Roles
- **Project Managers**: Escalation point for critical blockers and decisions
- **Product Managers**: Alignment on strategic priorities and resource trade-offs
- **All Roles**: Provides authority and removes organizational barriers

---

## Release / DevOps Engineer

### Role Summary
Release and DevOps Engineers manage continuous integration and deployment pipelines, automate release processes, maintain infrastructure, and coordinate release activities. They ensure efficient, safe, and repeatable deployments.

### Responsibilities
- Design and maintain CI/CD pipelines
- Automate build, test, and deployment processes
- Manage production and staging infrastructure
- Create and maintain deployment runbooks and rollback procedures
- Coordinate deployments and monitor post-release health

### Goals
- Enable fast, safe, repeatable deployments
- Minimize deployment errors and rollback time
- Reduce manual toil and human error

### Typical Communication
- Release planning and pre-deployment checklists
- Incident response (deployment failures)
- Infrastructure and tooling improvements
- Post-release verification and monitoring

### Interaction with Other Roles
- **Developers**: Ensure code is deployment-ready; support troubleshooting production issues
- **QA/Testing Lead**: Coordinate smoke tests and pre-release verification
- **Project Managers**: Provide release readiness status and deployment timelines

---

## Design / UX Lead

### Role Summary
Design and UX Leads translate customer needs into user-centered experiences. They create design specifications, conduct usability testing, and ensure solutions are intuitive and delightful.

### Responsibilities
- Conduct user research and create user personas
- Design user interfaces and user journeys
- Create design specifications and prototypes
- Conduct usability testing and gather feedback
- Ensure design consistency and accessibility standards

### Goals
- Build products that users love and find easy to use
- Reduce support burden through intuitive design
- Maintain brand consistency and user trust

### Typical Communication
- Design reviews and feedback sessions
- User research findings and insights
- Design spec collaboration with developers
- Usability testing and iteration cycles

### Interaction with Other Roles
- **Developers**: Collaborate on design implementation and feasibility
- **Product Managers**: Align on user needs and feature priorities based on research
- **QA/Testing Lead**: Include design acceptance criteria and usability test cases

---

## Security Lead

### Role Summary
Security Leads establish security requirements, conduct threat assessments, ensure compliance, and lead incident response. They embed security thinking into all phases of project delivery.

### Responsibilities
- Define security requirements and compliance needs
- Conduct threat modeling and security assessments
- Review code and architecture for security risks
- Establish secure development practices
- Lead security incident response and post-mortems

### Goals
- Prevent security breaches and data loss
- Ensure compliance with regulations and standards
- Build secure systems by default

### Typical Communication
- Security requirements in planning
- Threat assessments and design reviews
- Security scanning results and code review
- Incident response and post-incident communications

### Interaction with Other Roles
- **Tech Lead / Architect**: Participate in design reviews and threat modeling
- **Developers**: Review code for security risks; enforce secure development practices
- **Project Managers**: Escalate security risks and compliance requirements
- **Release / DevOps Engineer**: Ensure production security controls and monitoring

---

## Business Analyst

### Role Summary
Business Analysts bridge business stakeholders and technical teams by gathering requirements, clarifying needs, and validating that solutions address the business problem. They ensure shared understanding across the project.

### Responsibilities
- Gather and document business requirements
- Clarify ambiguous requirements and resolve conflicts
- Define acceptance criteria with stakeholders and developers
- Validate that delivered features meet business needs
- Identify process improvements and dependencies

### Goals
- Ensure the team builds the right solution
- Reduce rework due to misunderstood requirements
- Improve collaboration between business and technical teams

### Typical Communication
- Stakeholder interviews and requirements workshops
- Backlog refinement and acceptance criteria definition
- UAT and acceptance testing
- Requirements clarification and scope discussions

### Interaction with Other Roles
- **Product Managers**: Translate business vision into detailed requirements
- **Developers**: Clarify acceptance criteria and validate technical feasibility
- **QA/Testing Lead**: Define test scenarios aligned with business requirements
- **Project Managers**: Identify scope changes and dependencies early

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- When new roles are introduced, describe their responsibilities and how they interact with existing roles to ensure clarity and collaboration.
