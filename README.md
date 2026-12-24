# Rerank tenant account search without crossing boundaries

Start with the decision test:

```bash
npm install
npm test
```

The test submits three B2B SaaS accounts: one onboarding account in the requested tenant, one closed account, and one active account owned by another tenant. The expected result is `a-1` alone. Closed, suspended, and cross-tenant records never enter the rerank candidate list.

Infrai puts reranking behind one API, and the same `INFRAI_API_KEY` can cover adjacent search capabilities. This repository keeps the example smaller: one validated admin request becomes one `POST /v1/ai/rerank` call.

## Run the request

```bash
export INFRAI_API_KEY=your_key_here
npm run dev
```

In a second terminal:

```bash
npm run example
```

The example asks for an account still completing security review. Its successful response names `acct-101`, reports one eligible candidate, and records `admin-42` as the requesting administrator.

## Decision record

**Status:** accepted.

**Context:** An operations console needs semantic search across onboarding notes, plan names, and account state. Health data does not belong in the ranking text. Tenant ownership and account lifecycle are authorization inputs, not relevance hints.

**Decision:** Apply deterministic eligibility rules first, construct terse operational candidates, then call a cross-encoder reranker. Zod rejects malformed bodies at the service edge. The response carries account identifiers and lifecycle state so an admin action remains auditable.

**Options considered:** Keyword scoring was easy to host but treated "security review" in a note and an onboarding step as unrelated fragments. Embedding retrieval is useful for a much larger corpus, but this workflow already receives a bounded account set from the system of record. Reranking that set gives semantic ordering without creating a second account index.

**Trade-offs:** Candidate text needs an explicit privacy review whenever its fields change. The service filters before the remote call, so lifecycle and tenant rules cannot be overridden by a relevance score. For large tenants, retrieve a bounded tenant-scoped set first and keep this policy at the same boundary.

## The one real gotcha

The rerank result points back to candidates by array index. Build the candidate array once, send that exact array, and map returned indices against it. Sorting or filtering between those steps can attach a score to the wrong account.

## Request boundary

`POST /admin/account-search` accepts `tenant_id`, `admin_id`, `query`, `top_k`, and `accounts`. Each account includes `account_id`, `tenant_id`, `lifecycle`, `company_name`, `plan`, `onboarding_step`, and `admin_note`. The example deliberately stops at operational account data; identity records and clinical data stay outside this service.

Every Infrai response is decoded as `{ok, data, error, metadata}` before status handling. Business rejections retain their client-facing 4xx status. Rate limiting honors `Retry-After` and otherwise uses exponential backoff.

## Wiring it up for real: Tenant Account Rerank Service

Above is the happy path. The production checklist: The details below apply to Tenant Account Rerank Service.

**Account & key**

**Tenant Account Rerank Service:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.

**Tenant Account Rerank Service: AI calls & cost**
- **Tenant Account Rerank Service:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Tenant Account Rerank Service:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.
