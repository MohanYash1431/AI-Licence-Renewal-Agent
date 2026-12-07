# Understand — requirements (draft, reconstructed from design discussions)

## Problem
Applicants may miss licence expiry dates, submit invalid documents or struggle to understand renewal blockers, policy requirements and fees. A bilingual assistant should guide the applicant while backend rules retain control.

## Actors
Applicant/business representative, authorized officer, AI assistant, scheduler, payment gateway and notification service.

## Functional requirements
| ID | Requirement | Acceptance example |
|---|---|---|
| FR-01 | Licence management | Authorized user retrieves licence details and expiry. |
| FR-02 | Expiry monitoring | 30/15/7-day reminders without duplicate business effects. |
| FR-03 | Bilingual AI assistant | Arabic/English requests produce appropriate tool calls and explanations. |
| FR-04 | Eligibility and blockers | Expired tenancy or outstanding penalties block renewal with corrective actions. |
| FR-05 | Document processing | Upload PDF, extract fields, compare trusted records, flag uncertain cases. |
| FR-06 | RAG | Retrieve versioned policy evidence and cite sources; abstain when unsupported. |
| FR-07 | Approval workflow | Rule-based approval or officer review, guarded transitions. |
| FR-08 | Fees and payment | Backend quote, explicit confirmation, mock payment link, verified callback. |
| FR-09 | Agent orchestration | Restricted tools and dynamic retrieval; multi-agent only if justified. |
| FR-10 | Completion | Renew once, audit changes, issue certificate and notify. |

## Non-functional targets (proposed, not measured)
Scalability: hypothetical 100,000 businesses, 5,000 daily users. Performance: p95 eligibility 500 ms, RAG 5 s, chat 8 s, small document processing 30 s. Availability goal: core APIs 99.9% in a production-like design, not a demonstrated SLA. Security: JWT, ownership/RBAC, private files, prompt-injection defense, secret management. Consistency: PostgreSQL uniqueness, atomic updates, Outbox. Reliability: retries, graceful degradation, traceability. AI quality targets: 95% field extraction, tool selection and groundedness on defined evaluation sets; zero unauthorized actions in security tests. Cost: avoid LLM calls for deterministic operations.

## Scope
MVP: one complete synthetic renewal journey with blocker, correction, policy answer, confirmation and mock payment. Extend with extraction, reminders and deployment; advanced multi-agent orchestration is optional if schedule permits.

## Open questions![alt text](image.png)
Official contest stage names; applicable workshop deadline; hosting budget; exact demo policy rules; evaluation dataset. No stakeholder interviews have been conducted; requirements are author-defined assumptions.
![alt text](image-1.png)![alt text](image-2.png)