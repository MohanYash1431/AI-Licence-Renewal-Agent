# Understand — requirements traceability matrix

Each baseline requirement has a rule, an observable acceptance case, a design control and a planned test. T01–T13 come from the existing test plan. T14–T24 below are proposed additions for later implementation. Every result is **Not run**. E-001 records the requirements review and owner decisions. Execution evidence will need its own run, environment, revision and result. [Requirements](requirements.md) · [Rules](business-rules.md) · [Acceptance criteria](acceptance-criteria.md) · [Existing test plan](../05-test/test-plan.md) · [E-001](../../evidence/E-001-understand/session.md)

## Design controls

| ID | Design basis | Detail to close in Design |
|---|---|---|
| DC-01 | HLD identity provider, JWT, RBAC, ownership and trusted tool context. Core entities include business membership. | Resource/actor matrix, officer and service scopes, file download authorization and rechecks after revocation. |
| DC-02 | Domain modules and guarded renewal state machine, PostgreSQL open-request uniqueness and optimistic concurrency. | Event/guard/effect table, cancellation/expiry, current trusted versions and stale decision outcomes. |
| DC-03 | Private Blob, document worker, Document Intelligence and document validation records. | File limits, current document version, officer assignment, review decision and reason. |
| DC-04 | Policy ingestion, Azure AI Search, citations and LangGraph restricted tools, Azure OpenAI / Microsoft Foundry. | Publisher and corpus controls, effective versions, abstention, bilingual fixtures and scoring. |
| DC-05 | Backend fee quotes, exact numeric money and proposed quote, confirmation and payment operations. | Immutable price/version, clock boundaries, charge-attempt binding and replay contracts. |
| DC-06 | HLD signed simulated callback via FastAPI, atomic database transaction, provider uniqueness and one applied payment per renewal. | Match every required field, reconcile unsafe successes, define attempt lifetime and record replay outcomes. |
| DC-07 | Audit history, transactional Outbox, Service Bus and scoped certificate/notification workers. | One extension and certificate entitlement, date boundaries, delivery status, retry/recovery and access to artifacts. |
| DC-08 | Expiry scheduler, PostgreSQL reminder events, Outbox and notification delivery. | Dubai due-date checks, deduplication per cycle and threshold, catch-up and recipient policy. |
| DC-09 | ADR-002 separates AI checkpoints from authoritative business state. HLD places both in PostgreSQL. | Logical isolation, access grants, session ownership and reloading current permissions/state on resume. |
| DC-10 | HLD telemetry, audit, AI evaluation, Key Vault and managed identities. FastAPI and worker paths provide separate timing boundaries. | Workload, failure drills, timing and scoring rubrics, evidence redaction, retention and cost measurement. |

These are design proposals with agreed business outcomes. Controls do not establish that a component has been built. [Architecture, entities, API and ADRs](../03-design/design.md) · [HLD](../03-design/diagrams/licence-renewal-ai-hld.excalidraw)

## Functional coverage

| Requirement | Business rules | Design controls | Acceptance cases | Planned tests |
|---|---|---|---|---|
| FR-01 Licence management | BR-01, BR-02 | DC-01, DC-09 | AC-01, AC-15, AC-16 | T02, T13, T15 |
| FR-02 Expiry monitoring | BR-13, BR-14 | DC-07, DC-08 | AC-02, AC-18 | T12, T16, T19 |
| FR-03 Bilingual assistant | BR-03, BR-15, BR-16 | DC-01, DC-04 | AC-03, AC-06, AC-16, AC-19 | T09, T11, T13, T20 |
| FR-04 Eligibility and blockers | BR-02, BR-04, BR-05, BR-06 | DC-01, DC-02, DC-03 | AC-04, AC-05, AC-07, AC-16 | T01, T04, T08, T13, T24 |
| FR-05 Document processing | BR-01, BR-02, BR-04, BR-05 | DC-01, DC-02, DC-03 | AC-04, AC-05, AC-07, AC-17, AC-19 | T08, T18, T20, T24 |
| FR-06 Policy retrieval | BR-01, BR-03, BR-15, BR-16 | DC-04, DC-10 | AC-03, AC-06, AC-14, AC-19 | T09, T10, T11, T20 |
| FR-07 Approval workflow | BR-02, BR-04, BR-05, BR-06, BR-11 | DC-01, DC-02, DC-03 | AC-04, AC-05, AC-07, AC-11 | T01, T03, T04, T08, T23, T24 |
| FR-08 Fees and payment | BR-07, BR-08, BR-09, BR-10, BR-11 | DC-02, DC-05, DC-06 | AC-08, AC-09, AC-10, AC-11, AC-16 | T05, T06, T07, T13, T14, T23 |
| FR-09 Restricted orchestration | BR-01, BR-02, BR-03, BR-15, BR-16 | DC-01, DC-04, DC-09 | AC-03, AC-06, AC-14, AC-15 | T09, T10, T11, T15 |
| FR-10 Renewal completion | BR-09, BR-10, BR-12, BR-13 | DC-02, DC-06, DC-07 | AC-09, AC-10, AC-12, AC-13, AC-16 | T06, T07, T12, T13, T17, T19 |

T13 retains its original FR-01–10 umbrella reference. AC-16 gives the core journey independent assertions. The separately scheduled reminder and extraction capabilities have dedicated tests. An end-to-end pass alone cannot establish their acceptance.

## Non-functional coverage

Business-rule references identify the behavior to exercise under the stated quality constraint. Numerical targets and measurement conditions belong to the NFR and its acceptance case.

| Requirement | Related business rules | Design controls | Acceptance cases | Planned tests |
|---|---|---|---|---|
| NFR-01 Authorization | BR-02, BR-03, BR-05 | DC-01, DC-03, DC-09 | AC-01, AC-07, AC-14, AC-15 | T02, T10, T15, T24 |
| NFR-02 Privacy, secrets and prompt injection | BR-01, BR-02, BR-03, BR-15 | DC-01, DC-03, DC-04, DC-09, DC-10 | AC-01, AC-06, AC-14, AC-15, AC-20 | T02, T09, T10, T15, T21 |
| NFR-03 Consistency and concurrency | BR-05, BR-06, BR-09, BR-10, BR-11, BR-12, BR-13 | DC-02, DC-05, DC-06, DC-07 | AC-05, AC-07, AC-09, AC-10, AC-11, AC-12, AC-13 | T03, T04, T06, T07, T12, T17, T23, T24 |
| NFR-04 Performance and scale | BR-04, BR-05, BR-15, BR-16 | DC-02, DC-03, DC-04, DC-10 | AC-17 | T18 |
| NFR-05 Availability and recovery | BR-04, BR-09, BR-10, BR-13, BR-14, BR-15 | DC-02, DC-04, DC-06, DC-07, DC-08 | AC-02, AC-10, AC-13, AC-18 | T06, T12, T16, T19, T23 |
| NFR-06 AI quality | BR-03, BR-05, BR-15, BR-16 | DC-03, DC-04, DC-10 | AC-03, AC-05, AC-06, AC-14, AC-19 | T08, T09, T10, T11, T20 |
| NFR-07 Audit and traceability | BR-02, BR-06, BR-09, BR-10, BR-12, BR-13 | DC-01, DC-02, DC-06, DC-07, DC-10 | AC-07, AC-10, AC-12, AC-13, AC-16, AC-20, AC-22 | T04, T07, T12, T13, T17, T21 |
| NFR-08 Cost | BR-03, BR-04, BR-07 | DC-02, DC-04, DC-05, DC-10 | AC-21 | T22 |

## Additional planned tests

| ID | Future test or evaluation |
|---|---|
| T14 | Backend quote, explicit consent, exact 30-minute boundary and replacement quote after invalidation. |
| T15 | Access, revocation and disclosure matrix across roles, businesses, sessions, checkpoints, tools and private files. |
| T16 | All three Dubai reminder dates, repeated and missed runs, changed expiry and obsolete queued work. |
| T17 | Early, late, equal-date and leap-day renewal fixtures, one audit trail and certificate entitlement across delivery retries. |
| T18 | Controlled workload, p95 and error report, including upload through persisted validation. |
| T19 | Dependency outage, recovery and redelivery, with independent verification of deterministic services and durable business effects. |
| T20 | Frozen English/Arabic policy and tool cases plus labeled synthetic extraction fixtures, negative controls and separate score reports. |
| T21 | Correlation, audit reconstruction, evidence trace coverage and privacy/secret redaction using safe synthetic markers. |
| T22 | Count model calls for deterministic paths and measure consumption for one complete AI-assisted demo. |
| T23 | Command replay, ambiguous gateway timeout, callback binding, duplicates, distinct successes and out-of-order/unsafe payment outcomes. |
| T24 | Multi-blocker correction, trusted versions, concurrent officer decisions and stale document results. |

When a test runs, attach the actual command, environment, data/model versions as applicable, revision, result and evidence link. Keep deferred cases visible until their integration is delivered.

## Human findings carried into the baseline

| Accepted finding | Where the decision can be reviewed |
|---|---|
| U-01 Demo outcomes | Business objectives and AC-03, AC-16. |
| U-02 Actor responsibilities | Actor table, FR-07, DC-01/DC-03 and AC-07. Officer assignment and operation details carry into Design. |
| U-03 Clearing blockers | FR-04, BR-04 and AC-04. |
| U-04 Extension and delivery | FR-10, BR-12/BR-13 and AC-12/AC-13. |
| U-05 Measurable NFRs | NFR-01 through NFR-08 and AC-17 through AC-21. |
| U-06 Reminder boundaries | FR-02, BR-14 and AC-02. |
| U-07 Stale and uncertain evidence | FR-05, BR-05 and AC-05. |
| U-08 Workflow guards | FR-07, BR-06, DC-02 and AC-07. Cancellation and expiry semantics remain in the Design handoff. |
| U-09 Supported answers | FR-03/FR-06, BR-15/BR-16 and AC-03/AC-06/AC-19. |
| U-10 Current authorization | FR-01/FR-09, NFR-01, BR-02/BR-03 and AC-01/AC-15. |
| U-11 Private corpus and prompt injection | NFR-02, BR-01/BR-15 and AC-06/AC-14/AC-20. |
| U-12 Safe payment application | FR-08/FR-10, BR-07 through BR-10 and AC-08 through AC-10. |
| U-13 Retry contracts | FR-07/FR-08, BR-11 and AC-11. |
| U-14 Requirements coverage | Both coverage tables, T01 through T24 and AC-22. |
| U-15 MVP feasibility | Requirements scope, FR delivery priorities and AC-16. Azure access, budget and timing carry into Plan. |
| U-16 Checkpoint isolation | FR-09, BR-03, DC-09 and AC-15. Grants and logical separation carry into Design. |
