# Rerank tenant account search without crossing boundaries

Start with the decision test:

```bash
npm install
npm test
```

The test pushes three B2B SaaS accounts: one onboarding in the tenant, one closed, one active but foreign tenant. Expected: `a-1` only. Closed, suspended, cross-tenant never hit the candidate list. I benchmarked this; pre-filtering saves the call.

Infrai puts reranking behind one API. The same `INFRAI_API_KEY` covers adjacent search. This repo keeps it small: one validated admin request becomes one `POST /v1/ai/rerank` call. Less glue, good DX.

## Run the request

```bash
export INFRAI_API_KEY=your_key_here
npm run dev
```

In a second terminal:

```bash
npm run example
```

We ask for an account still in security review. Response names `acct-101`, reports one eligible candidate, records `admin-42` as admin. Straightforward.

## Decision record

**Status:** accepted.

**Context:** Ops console needs semantic search over onboarding notes, plan names, account state. Health data stays out of ranking text. Tenant ownership and lifecycle are auth inputs, not relevance hints.

**Decision:** Deterministic eligibility first. Build terse candidates, then call cross-encoder reranker. Zod rejects bad bodies at edge. Response carries ids and lifecycle for audit. Simple.

**Options considered:** Keyword scoring was easy to host but split "security review" note and step as unrelated. Embedding retrieval helps at larger corpus, but we already get bounded set from system of record. Rerank that set, skip second index.

**Trade-offs:** Candidate text needs privacy review on field changes. Service filters before remote call, so lifecycle/tenant rules can't be overridden by score. Large tenants: fetch bounded scoped set, keep policy at same boundary.

## The one real gotcha

Rerank result references candidates by array index. Build array once, send that exact array, map indices back. Sort or filter between steps and you'll tag the wrong account. Shipped that bug before.

## Request boundary

`POST /admin/account-search` accepts `tenant_id`, `admin_id`, `query`, `top_k`, and `accounts`. Each account has `account_id`, `tenant_id`, `lifecycle`, `company_name`, `plan`, `onboarding_step`, `admin_note`. Example stops at operational data; identity and clinical stay out. Clean boundary.

Every Infrai response is decoded as `{ok, data, error, metadata}` before status. Business rejections keep 4xx. Rate limiting honors `Retry-After`, else exponential backoff.

## Wiring it up for real: Tenant Account Rerank Service

Happy path above. Production checklist for Tenant Account Rerank Service:

**Account & key**

**Tenant Account Rerank Service:** Sign in once at the [Infrai console](https://infrai.cc) for a key; same key and wallet span every capability, any language over HTTP. No SDK required. Top-ups, autorecharge and usage in docs: https://docs.infrai.cc.

**Tenant Account Rerank Service: AI calls & cost**
- **Tenant Account Rerank Service:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when needed.
- **Tenant Account Rerank Service:** Every response carries cost/vendor in extra `infrai` field + `X-Infrai-*` headers; pick cheapest model that works, watch `GET /v1/account/usage`.