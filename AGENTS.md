# Repository instructions for coding agents

## Project boundaries
- Python/FastAPI modular monolith; PostgreSQL, SQLAlchemy, Alembic, Pydantic; Streamlit UI. Add Azure OpenAI, Azure AI Search, Document Intelligence, Blob Storage, Service Bus and LangGraph incrementally.
- Use only synthetic data, mock policies and mock payments. Never include employer files, real applicant information, credentials or proprietary implementation.
- AI assists; backend enforces authorization, eligibility, state transitions, amount calculations and verified payment.
- Do not expose approval, arbitrary SQL or direct renewal tools to the applicant agent.

## Working rules
- Read relevant requirements and architecture before changes. Propose a small plan and identify assumptions.
- Keep modules cohesive; domain logic independent of external providers. Use typed interfaces and validate inputs.
- Add focused tests for business logic, authorization, invalid transitions, idempotency and concurrency. Do not claim tests passed without running them.
- Never add secrets to Git. Use environment variables and a sanitized .env.example.
- Update requirements traceability and documentation when behavior changes.
- Keep changes focused; summarize files changed, commands run, actual results and remaining risks. Human owner reviews before committing or deploying.
- Evidence logs must describe actual Codex sessions and actual model/reasoning settings; do not fabricate evidence.
