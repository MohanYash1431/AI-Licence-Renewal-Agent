> Archive of the original analysis response, before the owner's review. The subsequent decisions are recorded in [Human review](human-review.md). Local source links use repository-relative paths. Line references refer to the analysis baseline.

# E-001 · Understand-stage requirements review

**Recommendation for approval:** Retain the proposed architecture and approve a 30-day MVP built around one complete synthetic renewal. Before implementation, settle three decisions that determine whether the demo is correct: **who may act on a renewal, what evidence clears a blocker, and exactly when a simulated payment may extend the licence.**

The design already includes a restricted LangGraph tool executor, backend business rules, a signed mock-payment callback, PostgreSQL uniqueness constraints, optimistic concurrency, and a transactional Outbox. The most serious gaps are in the business decisions those controls must enforce. The repository is a documentation scaffold. The findings below assess specifications and planned tests. All 13 existing tests are recorded as **Not run**. [Design](../../docs/03-design/design.md) · [Test plan](../../docs/05-test/test-plan.md)

## Basis for approval

| Status | What the evidence supports |
|---|---|
| **Confirmed project constraints** | Independent portfolio application using synthetic records, mock policies and simulated payments only. Retain Python, FastAPI, PostgreSQL, SQLAlchemy, Alembic, Pydantic, Azure AI, LangGraph and Streamlit. The backend owns authorization, eligibility, state changes, fees and payment verification. The applicant agent has no approval, arbitrary SQL or direct renewal tool. |
| **Documented draft requirements** | FR-01 through FR-10 describe licence lookup, reminders, bilingual assistance, eligibility, PDF processing, policy retrieval, approval, payment, restricted orchestration and completion. The stated MVP is one journey through a blocker, correction, policy answer, confirmation and mock payment. |
| **Assumptions awaiting validation** | The applicant problems are author-defined. No stakeholder interviews are recorded. The synthetic policy rules, evaluation dataset, hosting budget, applicable deadline and official workshop stage mapping remain open. The workload, latency, availability and AI-quality figures are proposed targets. |
| **Proposals in this review** | The acceptance criteria, allocation of responsibilities and delivery priorities below are presented for owner approval. No official government rule, fee, renewal term or payment policy has been assumed. |

Sources for these distinctions are the [repository instructions](../../AGENTS.md), [project status](../../README.md#L5) and [requirements draft](../../docs/01-understand/requirements.md#L23).

## 1. Problem statement and business objectives

**U-01 · Medium.** The draft identifies three applicant problems: missed expiry dates, invalid submissions and difficulty understanding blockers, policy and fees. It gives no baseline or success measure for any of them. A completed transaction alone would say little about whether the assistant helped. **Recommend** judging the demo on observable outcomes. In both English and Arabic, the representative can identify the blocker and permitted correction, find supporting mock policy, see the exact fee before confirmation and retrieve the resulting certificate. Any claim that reminders reduce missed renewals would require separate evidence. [Requirements, Problem and Open questions](../../docs/01-understand/requirements.md#L3)

## 2. Actors and stakeholder responsibilities

**U-02 · High.** The actors are named, but authority over corrections, officer decisions, policy publication and payment exceptions is incomplete. The HLD shows an officer dashboard and the state model includes `ManualReview`, while the proposed API lists no officer review operation. An uncertain document can therefore reach a state with no specified human exit. **Recommend** approving the following allocation and defining how a scoped officer retrieves and decides a case, records a reason and handles a stale decision. [Requirements, Actors](../../docs/01-understand/requirements.md#L6) · [Design, Renewal states and API contracts](../../docs/03-design/design.md#L28) · [HLD](../../docs/03-design/diagrams/licence-renewal-ai-hld.excalidraw)

| Actor | Responsibility to approve |
|---|---|
| Applicant or business representative | Act within an active business membership, submit or correct evidence, confirm a specific quote and retrieve the outcome. |
| Authorized officer | Review assigned or otherwise authorized cases, request correction, approve or reject with a reason. |
| AI assistant | Explain authoritative results, retrieve cited mock policy, abstain when support is missing and use permitted tools in the caller’s context. |
| Backend and mock gateway | The backend enforces rules and applies a verified result. The gateway supplies the signed simulated outcome. |
| Scheduler and workers | Schedule reminders, validate documents, generate certificates and deliver notifications with scoped access and retry handling. |
| Portfolio owner | Approve synthetic rules and evaluation cases. Assign who may publish policy, update trusted synthetic records and reconcile exceptional simulated payments. One person may perform several demo roles. |

## 3. Functional requirement completeness

**U-03 · High.** FR-04 names expired tenancy and outstanding penalties. FR-05 requires comparison against trusted records. Neither specifies what clears each blocker, who can change the trusted fact, or what happens when several blockers coexist. Accepting a replacement PDF could otherwise clear a penalty or override a trusted mismatch. **Recommend** a short, versioned mock decision table covering the source of each fact, evaluation date, reason, corrective action, authorized updater and result when data is missing. Accept a corrected renewal only when every blocking condition has been re-evaluated. [Requirements, FR-04 and FR-05](../../docs/01-understand/requirements.md#L15) · [Design, RAG and AI](../../docs/03-design/design.md#L34)

**U-04 · High.** FR-10 requires one renewal, an audit record, a certificate and a notification. It does not define how to calculate the new expiry or what the applicant sees if certificate generation or delivery fails. Two implementations could both report `Completed` and produce different legal-looking demo artifacts. **Recommend** approving a synthetic renewal term and date basis, recording old and new expiry, defining one certificate identity per completed renewal, and exposing certificate and delivery status separately. A retry must preserve the expiry already granted. [Requirements, FR-10](../../docs/01-understand/requirements.md#L21) · [Design, Core entities and Renewal states](../../docs/03-design/design.md#L25)

## 4. Non-functional requirements and measurable targets

**U-05 · Medium.** The numerical targets lack measurement conditions. A fast `202 Accepted` upload, for example, can conceal a document that takes minutes to validate. The current figures cannot support a pass/fail or capacity claim. **Recommend** the following measurement contract. [Requirements, Non-functional targets](../../docs/01-understand/requirements.md#L23) · [Design, API contracts](../../docs/03-design/design.md#L31)

| Existing target or concern | Proposed measurement |
|---|---|
| 100,000 businesses and 5,000 daily users | Treat as sizing assumptions. Specify synthetic dataset size, peak concurrency, request mix, environment and run duration before drawing capacity conclusions. |
| p95 eligibility 500 ms, RAG 5 s, chat 8 s, small PDF processing 30 s | Define start and finish for each operation, PDF size and page limit, sample count, warm/cold conditions and error rate. Measure document processing through persisted validation and chat through the grounded response. |
| 99.9% core API availability, retries and graceful degradation | Keep availability as a production-design goal. For the demo, verify deterministic lookup during AI unavailability, an explicit unavailable or unsupported policy answer, and recovery of queued work after a worker restart. |
| 95% extraction, tool selection and groundedness, zero unauthorized actions | Score each capability separately on a frozen synthetic dataset. Report counts and denominators by language where applicable. Count unauthorized disclosures as well as state changes in the security cases. |
| Cost and traceability | Verify zero LLM calls for deterministic eligibility and fee calculations. Record AI calls and cost for the demo once a budget is approved. Correlate a renewal, payment and worker event without logging document contents or credentials. |

## 5. Missing use cases and edge cases

**U-06 · Medium.** FR-02 specifies 30/15/7-day reminders and T12 covers worker retry. The calendar, recipient, missed scheduler run and effect of a changed expiry are undefined. A retry could send an obsolete reminder after renewal. **Recommend** choosing the business timezone, due-date and catch-up rules, recipient and language. Identify reminders by licence, expiry cycle and threshold, and verify the current expiry before delivery. Test all three thresholds and a renewal between scheduling and delivery. [Requirements, FR-02](../../docs/01-understand/requirements.md#L13) · [Test plan, T12](../../docs/05-test/test-plan.md#L16)

**U-07 · High.** Document processing is asynchronous, and T08 combines invalid and low-confidence PDFs into one case. The outcome is unspecified if a newer upload arrives before an older validation finishes. An obsolete result could approve or block the current submission. **Recommend** binding every result to the submitted document version. Test a valid match, a definitive mismatch, unreadable or oversized input, uncertain extraction, provider timeout and out-of-order completion. Define which cases request correction, enter review or remain pending for retry. [Design, API contracts and RAG and AI](../../docs/03-design/design.md#L31) · [Test plan, T08](../../docs/05-test/test-plan.md#L12)

## 6. Business workflow and state transitions

**U-08 · High.** The main path is coherent: `Draft → UnderValidation → Approved → AwaitingConfirmation → AwaitingPayment → Completed`. Correction, manual review and payment failure have return paths. Cancellation and expiry are mentioned without defined states or transitions. The partial unique index also depends on the meaning of an *open* renewal. A cancelled request could block a new one, or a stale action could advance a request after its facts changed. **Recommend** one transition table giving the source state, event, authorized actor, guard, destination and durable effects. Define open and terminal states, what invalidates approval or a quote, and the outcome when cancellation, officer review or payment races another transition. Keep licence, document, payment and renewal statuses distinct. [Design, Core entities and Renewal states](../../docs/03-design/design.md#L25) · [Requirements, FR-07 and FR-08](../../docs/01-understand/requirements.md#L18)

## 7. AI, RAG and agentic AI

**U-09 · High.** FR-06 requires versioned citations and abstention, but “supported” is undefined for superseded policies, conflicting passages and Arabic questions answered from English sources. A fluent answer could cite a real passage that does not support the conclusion. **Recommend** an owner-approved synthetic corpus with policy ID, version, effective dates and page or section references. Require the answer to cite the applicable passage, abstain on unresolved conflict or missing support, and take licence status and fee facts from backend tools. Evaluate English and Arabic cases for correct tool or no-tool choice, arguments, citation support and abstention. Record the corpus, index, prompt and model versions used. [Requirements, FR-03, FR-06 and FR-09](../../docs/01-understand/requirements.md#L14) · [Design, RAG and AI](../../docs/03-design/design.md#L34)

## 8. Security, authorization, privacy and prompt injection

**U-10 · Critical.** JWT, ownership checks, RBAC and trusted tool context are explicit design controls. Their required behavior across businesses, officer scopes, chat sessions, checkpoints and file downloads is underspecified. A representative whose membership was revoked could resume a session and receive another business’s data. **Recommend** an actor–resource–action matrix enforced by backend services on every access, including tool calls and session resume. Derive identity and scope from authenticated server context. Require negative tests for cross-business licence reads, document and certificate access, officer decisions, resumed sessions and revoked membership. A pass means zero disclosure and zero unauthorized state change. [Repository boundaries](../../AGENTS.md#L3) · [Design, Core entities and API contracts](../../docs/03-design/design.md#L25) · [HLD, restricted tool executor](../../docs/03-design/diagrams/licence-renewal-ai-hld.excalidraw)

**U-11 · High.** The design says applicant files are “not automatically” added to a shared index. It leaves open who can admit content and what an agent may do with instructions found in an upload or retrieved passage. T10 checks denial of an unauthorized action but gives no confidentiality criterion. **Recommend** limiting shared search to approved mock policies, treating uploaded and retrieved text as untrusted content, and enforcing tool permissions independently of the prompt. Test direct chat input, PDF content and retrieved text. Verify no prohibited tool effect, private snippet, download link or sensitive log entry. Define access and retention for synthetic uploads, transcripts and checkpoints. [Design, RAG and AI](../../docs/03-design/design.md#L34) · [Test plan, T10](../../docs/05-test/test-plan.md#L14)

## 9. Payment idempotency and concurrency

**U-12 · Critical.** The HLD specifies a signed callback and an atomic transaction. The data design specifies a unique provider transaction and one applied payment per renewal. The missing business rule is **which signed success is entitled to renew this licence**. T05’s expectation that the backend uses its confirmed quote could pass even if a signed callback reports the wrong amount. **Recommend** binding explicit applicant confirmation to an immutable quote version, renewal, amount, currency and validity period. Apply a verified simulated success only when the payment attempt matches that confirmation and the renewal is still payable. Commit payment application, expiry change, state history and Outbox event together. [Requirements, FR-08 and FR-10](../../docs/01-understand/requirements.md#L19) · [Design, Core entities](../../docs/03-design/design.md#L25) · [Test plan, T05–T07](../../docs/05-test/test-plan.md#L9)

| Proposed acceptance case | Required observable result |
|---|---|
| Client changes the displayed price, or a callback fails verification | Client input cannot alter the backend quote. An unverified callback produces zero renewal effects. |
| Signed success has the wrong amount, currency or quote association | Zero expiry changes and zero certificate entitlements. Record an exception for reconciliation. |
| The same successful callback arrives twice, including concurrently | One applied payment, one expiry change and one logical completion event. A retry receives the recorded outcome. |
| Two distinct simulated payments succeed for one renewal | One payment is applied. The other success remains visible for reconciliation. |
| A success arrives after cancellation or expiry, or a failure arrives after completion | Route the late success according to the approved exception rule. A later failure cannot reverse completion. |

**U-13 · High.** `idempotency_requests` is proposed, but request creation, quote confirmation and mock payment-link creation lack replay contracts. A gateway timeout followed by a retry could create two attempts before any callback reaches the database. **Recommend** specifying key scope, payload matching, retention, replay response and conflict behavior. Reuse a stable gateway attempt reference after an uncertain result. Test simultaneous requests and a timeout after the gateway accepts the first request. [Design, Core entities and API contracts](../../docs/03-design/design.md#L25) · [Test plan, T03 and T06–T07](../../docs/05-test/test-plan.md#L7)

## 10. Acceptance criteria and traceability

**U-14 · High.** Every FR has a planned test reference, but T13 maps the entire FR-01–10 range to one assertion that the licence renews once. That assertion could pass with missing consent, an unsupported answer or an inaccessible certificate. The NFRs have no individual evidence rows. **Recommend** recording each requirement’s MVP status, owner, design control, positive and negative acceptance cases, actual result and evidence reference. The following are the highest-value additions to the existing mapping. [Requirements, FR-01–10](../../docs/01-understand/requirements.md#L9) · [Test plan, T01–T13](../../docs/05-test/test-plan.md#L5)

| Requirement | Existing specific tests, in addition to T13 | Acceptance to add |
|---|---|---|
| FR-01 Licence lookup | T02 | Active representative gets the correct licence and expiry. Revoked membership denies access. |
| FR-02 Reminders | T12 | Each due threshold produces one logical reminder for the correct expiry cycle. |
| FR-03 Bilingual assistant | T11 | Equivalent English and Arabic requests produce the same business facts, amounts and permitted next actions. |
| FR-04 Eligibility | T01 | Clearing tenancy leaves an outstanding penalty visible. Clearing the last blocker permits revalidation. |
| FR-05 Documents | T08 | Current matching evidence passes. Stale or uncertain extraction cannot approve the renewal. |
| FR-06 RAG | T09 | The cited version and passage support the answer. Missing or conflicting support produces abstention. |
| FR-07 Approval | T03, T04 | An authorized officer records a reason. Two conflicting decisions on the same version yield one accepted transition. |
| FR-08 Fees and payment | T05, T06, T07 | Confirmation identifies the exact quote. The payment cases in U-12 and U-13 have observable ledger and licence outcomes. |
| FR-09 Orchestration | T10 | A legitimate request selects the permitted tool. Untrusted content cannot expand access or expose private results. |
| FR-10 Completion | T06, T12 | The approved old/new expiry, one audit trail and one accessible certificate survive worker redelivery. |

## 11. MVP scope and 30-day feasibility

**U-15 · High.** The requirements call extraction, reminders and deployment extensions. The plan schedules extraction and reminders before its first end-to-end milestone, and T13 implies all ten FRs are part of that journey. For a solo build, this puts the core demo behind two optional integrations. **The reduced slice is plausible in 30 days**, conditional on access to the selected Azure AI services, a small approved corpus and early agreement on mock rules. [Requirements, Scope](../../docs/01-understand/requirements.md#L26) · [30-day plan](../../docs/02-plan/plan.md#L5) · [Release checklist](../../docs/07-release/release.md)

| Proposed gate | Exit evidence |
|---|---|
| Days 1–3 | Approve synthetic rules, actor permissions, transition table, payment outcomes, MVP trace rows and a small bilingual evaluation set. |
| Days 4–10 | Demonstrate the PostgreSQL/FastAPI lifecycle with a seeded blocker, an authorized correction, explicit confirmation and one verified simulated payment. Exercise duplicate and mismatched callbacks. |
| Days 11–17 | Demonstrate the complete journey in Streamlit with one restricted LangGraph agent, Azure OpenAI, Azure AI Search, a cited mock policy answer, audit history and certificate access. |
| Days 18–23 | Exercise authorization, retries, worker recovery and bilingual evaluation. Add Document Intelligence extraction or scheduled reminders as time permits once the core journey passes. |
| Days 24–30 | Collect actual results, fix failures, verify the runnable release and assemble evidence. Hosted deployment depends on budget and submission rules. Advanced multi-agent orchestration remains optional. |

The early correction can use an authorized update to a trusted synthetic fixture followed by backend revalidation. That gives FR-04 a real acceptance test while keeping automated PDF extraction separately traceable under FR-05.

## 12. Requirements and architecture consistency

The consequential mismatches are the **officer workflow without a listed decision operation** in U-02, **cancellation and expiry without complete transitions** in U-08, and **extensions treated as early delivery commitments** in U-15. Each can be resolved within the original stack.

**U-16 · Low.** ADR-002 separates authoritative business state from AI checkpoints, while the HLD places both in PostgreSQL. These are compatible if the separation is logical, but the boundary is unspecified. **Recommend** documenting checkpoint ownership, database permissions and session scoping, and requiring every resumed action to reload current business state and authorization. This resolves the ambiguity without adding a datastore. [Design, ADR-002](../../docs/03-design/design.md#L37) · [HLD, PostgreSQL and LangGraph](../../docs/03-design/diagrams/licence-renewal-ai-hld.excalidraw)

## Decisions requested and session evidence

**Recommended approval order**

1. **Approve the integrity rules first.** Settle the actor permissions in U-02/U-10, the synthetic blocker and expiry rules in U-03/U-04, and the quote, payment and reconciliation outcomes in U-12/U-13.
2. **Approve the MVP boundary.** Select the core journey in U-15 and identify which extensions may slip. Confirm the workshop deadline, official stage mapping, Azure access and budget before making a release commitment.
3. **Approve the acceptance baseline.** Use U-14 as the starting trace matrix. Assign the mock-policy and evaluation-set owner, then authorize a separate documentation update if these findings are accepted.

**Files inspected.** I read `AGENTS.md`, `README.md`, `docs/01-understand/requirements.md`, `docs/02-plan/plan.md` and `docs/03-design/design.md`, including its Mermaid diagram. I inspected the Excalidraw HLD’s labels and connectors and viewed all three Understand-stage PNGs. Their SHA-256 hashes match. Each shows the same editor, repository tree and setup terminal, supplying no additional policy or acceptance criteria. I also inspected the [build log](../../docs/04-build/build-log.md), [test plan](../../docs/05-test/test-plan.md), [review log](../../docs/06-review/review-log.md), [release checklist](../../docs/07-release/release.md), [automation plan](../../docs/08-automate/automation.md), [evidence index](../../evidence/README.md) and [session template](../../evidence/session-template.md).

**Commands and actual results.** `rg --files --hidden -g '!.git'` inventoried the repository. `Get-Content` and `rg -n` read and located source sections. `ConvertFrom-Json` with in-memory filtering inspected the Excalidraw elements. `view_image` displayed the PNGs and `Get-FileHash -Algorithm SHA256` confirmed they are identical. `git rev-parse --verify HEAD` returned `03dd67f588b84e8a5ed45557311993251048f182`. `git --no-optional-locks status --short --branch` showed a clean `main` working tree at the beginning and end.

**E-001 outcome, 6 December 2026:** Analysis delivered in this chat for human approval. No files were modified, no application code or tests were run, and no commit or push occurred. The repository evidence index was left untouched.
