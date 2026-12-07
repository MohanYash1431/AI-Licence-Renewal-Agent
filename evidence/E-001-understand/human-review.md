# E-001 · Human review

**Reviewer:** Portfolio owner, in the E-001 chat, 6 December 2026.

**Decision:** The owner approved all 16 Understand-stage findings, U-01 through U-16, subject to the architecture and synthetic rules below. The owner authorized a documentation update and requested a second human review of the resulting files. That second review is pending. The original decision is preserved in the [documentation-update request](prompt.md).

## Architecture and delivery decisions

Retain Python, FastAPI, PostgreSQL, SQLAlchemy, Alembic, Pydantic, Azure OpenAI, Microsoft Foundry, Azure AI Search, Azure Document Intelligence, Azure Blob Storage, Azure Service Bus, LangGraph and Streamlit. Deliver a working backend and the core AI-assisted renewal journey first. Advanced capabilities remain in the project vision.

Preserve relevant existing requirements and diagrams. Carry outstanding decisions into Plan and Design. The authorized work covers documentation only and ends at human review, before implementation, dependency installation, commit or push.

## Synthetic business decisions supplied by the owner

| Subject | Decision |
|---|---|
| Renewal term | Add one calendar year to the later of the existing expiry date and the renewal date. Document calendar boundaries. |
| Eligibility | Expired tenancy contracts and outstanding penalties block renewal. Resolve and re-evaluate every blocker before approval. |
| Documents | Uncertain extraction requires an authorized officer's review. |
| Access | Enforce current business membership and authorization on every relevant operation, including resumed AI sessions. |
| Fees and consent | Calculate fees in the backend. Require explicit confirmation of a fee quotation within 30 minutes. |
| Payment application | Match the confirmed quotation, amount, currency and payment attempt. Duplicate callbacks must produce one renewal effect. Route unexpected or late successes to reconciliation whenever applying them would be unsafe. |
| Certificate delivery | Retry a failed certificate generation without renewing the licence again. |
| Reminders | Use thresholds of 30, 15 and 7 days in the Asia/Dubai business timezone. |
| RAG and data | Retrieve from approved, versioned synthetic policies. Use synthetic applicants and simulated payments. Official government policies, real applicant data and real payments are excluded. |

## Disposition of the analysis findings

The following entries describe the scope of the owner's approval. Detailed acceptance scenarios are planned checks. Their implementation, execution and results are separate activities. The sources are the [original findings](findings.md) and the [owner's decision](prompt.md).

| Finding | Severity at analysis | Decision and consequence |
|---|---|---|
| U-01 | Medium | Accepted. Judge the synthetic demo by observable applicant outcomes in English and Arabic. Real-world benefits remain unvalidated. |
| U-02 | High | Accepted. Specify responsibilities and an authorized officer decision path. Officer assignment and operational ownership details carry into Design. |
| U-03 | High | Accepted. Expired tenancy and outstanding penalties block approval until all blockers are resolved and re-evaluated. |
| U-04 | High | Accepted. Apply the approved one-calendar-year rule once. Retry certificate generation independently of the expiry update. |
| U-05 | Medium | Accepted. Give targets measurement conditions and record actual results when tests run. Sizing and availability remain design targets. |
| U-06 | Medium | Accepted. Use 30/15/7-day thresholds in Asia/Dubai and protect against duplicate or obsolete reminders. |
| U-07 | High | Accepted. Require authorized officer review for uncertain extraction and protect the current submission from stale results. |
| U-08 | High | Accepted. Specify guarded transitions and carry cancellation, expiry and conflicting-event handling into Design. |
| U-09 | High | Accepted. Ground bilingual answers in applicable approved, versioned synthetic policy, cite support and abstain when needed. |
| U-10 | Critical | Accepted. Recheck current scope and membership on relevant access, including resumed sessions. |
| U-11 | High | Accepted. Restrict the shared corpus to approved mock policies, enforce tool permissions independently of retrieved text, and test for private disclosure. |
| U-12 | Critical | Accepted. Backend fees, explicit confirmation within 30 minutes, a matching payment, one application per renewal and reconciliation of unsafe successes govern completion. |
| U-13 | High | Accepted. Specify idempotent request and payment-attempt behavior, including duplicate delivery and uncertain retries. Exact API replay contracts carry into Design. |
| U-14 | High | Accepted. Trace each functional and non-functional requirement to rules, controls, measurable acceptance criteria and planned tests. |
| U-15 | High | Accepted. Deliver the backend and core AI-assisted journey first and retain optional advanced integrations in the project vision. |
| U-16 | Low | Accepted. Specify checkpoint ownership, access and renewed authorization within the existing PostgreSQL and LangGraph architecture. |

## Review still required

The owner requested a review of the edited requirements, rules, acceptance criteria, traceability matrix and evidence pack. The exact leap-day convention, quotation cutoff instant and treatment of a payment received after a timely confirmation are examples of details the owner did not separately prescribe. Review the working conventions and dependencies in the [Understand baseline](../../docs/01-understand/requirements.md) before relying on them in implementation.
