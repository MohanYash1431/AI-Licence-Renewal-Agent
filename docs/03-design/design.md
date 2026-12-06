# Design — consolidated architecture draft

## Architecture
```mermaid
flowchart TD
  U[Applicant / Officer Streamlit] --> API[FastAPI: auth and REST/chat]
  API --> B[Business modules and State Machine]
  API --> A[LangGraph restricted tools]
  A --> B
  A --> L[Azure OpenAI / Foundry]
  A --> R[RAG service]
  R --> S[Azure AI Search]
  B --> P[(PostgreSQL)]
  B --> F[Private Blob Storage]
  B --> G[Mock payment gateway]
  P --> O[Outbox publisher]
  O --> Q[Service Bus]
  Q --> W[Document / notification / certificate workers]
  W --> P
  W --> F
  W --> D[Document Intelligence]
  J[Expiry scheduler] --> P
```

## Core entities
users, businesses, business_members, licences, tenancy_contracts, penalties, renewal_requests, documents, document_validations, fee_quotes, payments, renewal_status_history, outbox_events. Add idempotency_requests during implementation. Internal UUIDs, human-readable references, exact numeric money and timestamps. Partial unique index: one open renewal per licence; unique provider/transaction ID; one applied payment per renewal. Version-based optimistic concurrency; audit and Outbox committed with business state.

## Renewal states
Draft → UnderValidation → Approved → AwaitingConfirmation → AwaitingPayment → Completed. Invalid documents → AwaitingCorrection → UnderValidation. Uncertain cases → ManualReview → Approved / AwaitingCorrection / Rejected. Failed payment → PaymentFailed → AwaitingPayment. Guard cancellation/expiry and reconcile late payments. Separate licence, document and payment states.

## API contracts (proposed)
GET /api/v1/licences/{id}; GET /licences/{id}/eligibility; POST /renewals; POST /renewals/{id}/documents (202); POST /renewals/{id}/submit; POST /renewals/{id}/fee-quotes; POST /renewals/{id}/confirm; POST /renewals/{id}/payments; POST /webhooks/payments; GET /renewals/{id}; POST /chat/sessions/{id}/messages; POST /knowledge/search. All relative paths use /api/v1. Authentication, ownership, idempotency and guarded transitions apply as appropriate.

## RAG and AI
Policy PDFs → extraction → chunking + metadata → embeddings → Azure AI Search. Agent selects eligibility or policy search tools, combines authoritative SQL results with retrieved citations. Applicant files are not automatically part of a public/shared policy index. Low-confidence extraction goes to review. LLM cannot authorize or calculate authoritative payments.

## Architecture decisions
ADR-001: modular monolith plus workers, not premature microservices. ADR-002: PostgreSQL authoritative business state, AI checkpoints separate. ADR-003: backend-enforced business rules and restricted tools. ADR-004: mock payment and synthetic documents. ADR-005: asynchronous workers and transactional Outbox. All proposed, pending implementation validation.

TODO: Add full ERD, API examples, sequence diagrams and LLD as reviewed files. Record alternative designs and decisions.
