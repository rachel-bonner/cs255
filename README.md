DriverPass – Summary & Design Rationale

- Project overview

Client: DriverPass (a small training company launching a scheduling platform for behind-the-wheel lessons).
Ask: Design a system that lets students schedule, modify, or cancel lessons; instructors manage availability; and the business handle payments and notifications—plus a basic maintenance/issue-reporting flow.

- What I did particularly well

Clear user flows: My UML activity diagram funnels schedule/modify/cancel through a single confirm/save step, which simplifies both implementation and testing.

Traceable documentation: Requirements → user stories → acceptance criteria are linked to the relevant UML and tickets, so dev/QA can pick up work without guesswork.

Testability in mind: I defined obvious unit/integration test points (e.g., availability lookup, conflict checks, and payment confirmation) and noted stubs/mocks for third-party services.

- If I revised one part

I’d expand the error/exception paths across diagrams (e.g., payment declined, session timeout, double-booking race). Concretely, I’d add alt frames in the sequence diagram and a visible incident/status step in the activity flow, then tie each branch to acceptance tests and observable logs/metrics.

- Interpreting user needs (and why it matters)

I translated stakeholder goals into personas (Student, Instructor, Admin), user stories (“As a student, I can reschedule a lesson without losing my spot”), and non-functional needs (availability within 2s, WCAG-compliant UI, audit logs). Those became acceptance criteria and service contracts. Centering users like this reduces rework, improves adoption, and makes maintenance tickets actionable (“repro steps,” “expected vs. actual,” severity/SLA).

- My approach to designing software (going forward)

Iterative + test-first: small slices, Definition of Done with unit/integration tests.

Model the system: use lightweight domain models and UML (activity + sequence + class) only where they add clarity.

Operational thinking early: logging, metrics, and a simple in-app “Report an issue” that opens a triage ticket (priority, owner, SLA).

Collaboration habits: readable docs, API contracts, code reviews, and CI that runs lint/tests on every PR.
