# COSTS.md — Cost Discipline Guardrails

> **Claude Code: this file is a hard constraint, not advice. Read before:**
> - Adding any new dependency, service, or third-party API
> - Writing code that calls an external API or queries the database
> - Choosing model tiers, batch sizes, or polling intervals
> - Suggesting infrastructure upgrades
> - Implementing a feature that touches the LLM, database, storage, or payments
>
> **If a code change would break any rule below, do not write it. Surface the trade-off to Sayed first.**
>
> Companion to: `CLAUDE.md` (architecture) and `FINANCIALS.md` (unit economics). All cost decisions must reconcile with the contribution margin in `FINANCIALS.md` Section 3.

---

## Why this file exists

Every unnecessary 1,000 EGP/month committed to infrastructure delays break-even by ~5 paying users. Every 0.1 EGP added to per-query cost cuts ~6% off contribution margin. At MVP scale, cost discipline is what makes the business viable.

There are two ways product economics die: one big mistake (a $500/month service you forgot you signed up for) or a hundred small ones (Sonnet calls where Haiku would do, un-indexed queries, missing prompt caching, runaway bundle sizes). This file prevents both.

---

## Core principles (read before each session)

1. **The unit economics in `FINANCIALS.md` Section 3 are the source of truth.** Contribution margin per paying user = 223 EGP at planned costs. If a change would erode this below 200 EGP per user without explicit approval, do not ship it.
2. **Default to the cheapest thing that meets the quality bar.** Never use a heavier tool because it's "safer" or "easier" — those are user-side costs being absorbed by the business.
3. **Caching is not optional.** Anything stable across requests gets cached. Prompt caching, project records, location vocabularies, embeddings, HTTP responses. Cache invalidation is a real concern; absence of caching is a worse one.
4. **Every external API call costs money or rate-limit budget.** Treat them as expensive operations. Batch, cache, debounce, paginate.
5. **No new services or dependencies without justification.** If a free, existing tool can do the job at 80% quality, use it. Surfacing "we could add X" to Sayed must include the monthly cost and what it replaces.
6. **Anomalies must be caught before billing-end-of-month.** Daily monitoring + budget alerts are non-negotiable.

---

## Per-platform guardrails

### Anthropic API (the biggest cost lever — ~70% of variable cost)

**DO:**
- Use **Claude Haiku 4.5** (`claude-haiku-4-5-20251001`) as the default for both query understanding and reasoning. Per CLAUDE.md Section 10.
- Enable **prompt caching** on every request that includes a system prompt > 1000 tokens. Put cacheable content (system prompt, tool definitions, controlled vocabularies) at the START of the request, dynamic content at the end.
- Use **structured outputs / tool use** with strict schemas. No free-text parsing.
- Use the **Batch API** (50% discount) for any non-interactive workload: monthly brochure re-verification, bulk re-embedding triggers, project description regeneration.
- **Count tokens before sending.** Warn (or refuse) if a single request exceeds 15,000 input tokens.
- Set `max_tokens` conservatively per use case:
  - Query understanding: ≤ 500
  - Reasoning over candidates: ≤ 1500
  - Brochure extraction: ≤ 4000
  - Conversation title generation: ≤ 50

**DO NOT:**
- Use **Sonnet 4.6** unless the query understanding step has flagged the query as ambiguous OR confidence on the top match is below threshold. Sonnet is reserved for escalation; default-Sonnet doubles the bill.
- Use **Opus 4.7** for anything in this product. There is no use case here that justifies its cost.
- Send raw brochure text directly to the LLM. Always chunk and retrieve only relevant chunks.
- Re-process the same prompt repeatedly without caching the result. If a broker asks the same question twice, the answer comes from the messages table, not a new LLM call.
- Stream responses for MVP — streaming complicates server-side citation validation and isn't needed for broker UX.

**Hard rules:**
- Per-query input + output must average ≤ 8K tokens (with caching, this is ~$0.012)
- Daily Anthropic spend alerts: **warning at $20/day, alarm at $50/day, hard alert at $100/day**
- Any single user generating >500 queries in 24h triggers an admin notification (potential abuse or bug)

### Supabase (Postgres + pgvector + Auth + Storage)

**DO:**
- Use **HNSW index** on `project_chunks.embedding` (already in schema). NOT flat / linear scan.
- Use **database functions / RPC** for multi-step queries instead of multiple round-trips from the API.
- Use the **connection pooler** (`pgbouncer` via Supabase), not direct connections.
- **Paginate everything.** No endpoint may return more than 50 rows. Use cursor pagination, not OFFSET.
- Cap retrieval candidate set at **30 projects max** before sending to LLM reasoning step.
- Compress Storage uploads (PDFs are already compressed; don't re-encode).

**DO NOT:**
- Run `SELECT *` in production code paths. Name columns explicitly.
- Query inside a loop. Always batch with `WHERE id IN (...)` or a join.
- Use Supabase Realtime subscriptions in MVP. Polling every 30s in admin is fine and doesn't burn connection budget.
- Store large binary blobs (PDFs, images) in Postgres columns — use Storage with a URL reference in the row.
- Upgrade the Supabase compute tier without first running `EXPLAIN ANALYZE` on slow queries. Bad queries are almost always the culprit, not insufficient compute.

**Hard rules:**
- Supabase Pro plan ($25/month) until you cross 100 paying users OR see sustained CPU > 70%
- Egress monitor: Supabase Pro includes 250GB/month. Alert at 200GB usage; investigate any spike.
- Database size: alert at 6GB of 8GB Pro tier limit.

### Cloudflare Pages (frontend hosting)

**DO:**
- Deploy from `main` branch only. Use preview deploys for PRs but not on every commit.
- Use Cloudflare's built-in caching headers (`Cache-Control: public, max-age=...`) for all static assets.
- Use **Cloudflare Images** or direct R2 URLs for any user-uploaded images — never proxy through Workers.
- Use `next/image` for the marketing pages (image optimization is free on Pages).
- Set up `_headers` and `_redirects` files for production-grade caching and SEO.

**DO NOT:**
- Add Cloudflare Workers for things Pages can serve directly. Workers have a free tier but invocations add up if misused.
- Use Vercel-specific features (ISR, edge runtime) that don't translate cleanly to Cloudflare. Stick to standard Next.js features.

**Hard rules:**
- Stay on free tier. 500 builds/month is plenty; if approaching the limit, deployment frequency is the problem, not the plan.
- JS bundle size: warn at 250KB gzipped per page, hard-fail at 400KB.

### Fly.io OR Hetzner VPS (backend hosting)

**Default: Fly.io free tier.** 3 shared-cpu-1x machines with 256MB RAM each.

**DO:**
- Use **autostop machines** on Fly.io — instances suspend after inactivity, wake on first request. Cold-start latency is ~500ms, acceptable for MVP.
- Run a single Python FastAPI instance with multiple workers (Uvicorn `--workers 2`) instead of multiple smaller machines.
- Use Fly's free 3GB persistent volume for any local state (cached embeddings, computed indexes).

**DO NOT:**
- Scale to multiple regions until you have users in those regions actually complaining about latency.
- Run separate worker processes for background jobs in MVP — use Supabase Edge Functions or scheduled GitHub Actions for cron work.
- Provision more RAM than measured peak + 20% headroom.

**Hard rules:**
- Fly free tier covers MVP up to ~100 concurrent users. If usage exceeds free tier, evaluate Hetzner CPX11 ($5/month) before paying Fly.
- Memory usage alert at 80% of allocated RAM.

### Paymob (payment gateway)

**DO:**
- Use card tokenization for recurring billing (already in CLAUDE.md Section 20). Mobile wallets handled as manual renewal.
- **Implement webhook idempotency**. Paymob retries webhooks; processing a payment twice double-charges or double-credits the broker.
- Encourage annual subscriptions in UX copy ("Save 17% with annual billing") — fewer transactions, lower aggregate Paymob fees.

**DO NOT:**
- Charge the card on cancel-with-period-remaining. `cancel_at_period_end = TRUE` means access continues until `current_period_end`, no charge happens at that point.
- Add additional payment methods (Apple Pay, Google Pay, BNPL providers) in MVP. Each integration is a new failure surface.

**Hard rules:**
- Paymob fee per transaction: 2.75% + ~3 EGP. Every monthly subscriber costs ~11 EGP/month in fees. Annual subscribers cost ~85 EGP/year (saves 47 EGP vs 12 monthly charges).

### Voyage AI / Cohere (embeddings)

**DO:**
- Cache embeddings by content hash. The same text chunk must never be embedded twice.
- Batch embedding requests when ingesting new brochures (Voyage supports batch input).
- Embed only the **soft / semantic** parts of project data (descriptions, amenities, lifestyle). Structured fields (bedrooms, location, price) live in SQL, not vectors.

**DO NOT:**
- Re-embed all chunks when a single field changes. Hash each chunk's source text; re-embed only if hash changed.
- Embed user queries via the same paid endpoint if a cheaper one suffices. Voyage offers `voyage-3-lite` at lower cost than `voyage-3` — benchmark both for query embedding (not just corpus embedding).

**Hard rules:**
- Embedding cost should remain < $5/month at MVP scale. If it exceeds $10, something is re-embedding when it shouldn't.

### SMS OTP

**DO:**
- Use Paymob's SMS provider if available (consolidates billing) or Vonage/MessageBird for Egypt.
- **Rate limit per phone number:** max 3 OTPs per hour, 10 per day. Returns 429 to client.
- **60-second cooldown** between OTP requests for the same number.

**DO NOT:**
- Send SMS for actions where the user is already authenticated.
- Resend OTP automatically on UI errors; require a user-initiated retry.
- Use SMS for admin notifications — use email.

**Hard rules:**
- Egypt SMS cost: ~0.05 USD = ~2.5 EGP per message. Alert if monthly SMS spend exceeds 1,000 EGP (signals abuse or bug).

### Vision API (brochure ingestion via Claude Sonnet 4.6)

**DO:**
- Process brochures in batch using the Batch API (50% discount).
- Cache extracted JSON by `brochure_text_hash`. Same brochure never re-extracted.
- Use the smallest viable image resolution that retains text legibility (typically 1024px wide).

**DO NOT:**
- Re-extract a brochure on every admin view. Extract once at upload; re-extract only when the source PDF changes (detected by hash mismatch).
- Process pages one at a time when a multi-page request would work.

**Hard rules:**
- Vision cost should remain < $20/month total at MVP scale. Spike alert at $30.

---

## Universal code patterns

### Caching hierarchy (use the cheapest tier that works)

1. **In-memory** (per-request, dies with the request) — for computed values used multiple times in one handler
2. **HTTP cache headers** (`Cache-Control`) — for static or slowly-changing data the browser can hold
3. **Next.js / FastAPI in-process cache** — for hot data like the controlled vocabulary lists (location IDs, amenity types). Refresh on a TTL.
4. **Postgres materialized views or denormalized tables** — for expensive aggregations
5. **Anthropic prompt caching** — for system prompts and tool definitions
6. **NEVER add Redis at MVP scale.** If you think you need it, you almost certainly don't.

### Database queries

- Use `EXPLAIN ANALYZE` on any query that runs more than 100x/day. Index what's slow.
- Always include `LIMIT` clauses. No exceptions.
- Prefer joins to multiple round-trips. Prefer one round-trip with computed columns to N+1.
- Use partial indexes for filtered queries (e.g., `WHERE status = 'active'` queries should hit a partial index, not scan the full table).

### Bundle and performance

- Lazy-load components below the fold.
- Don't import entire libraries when a single function is needed (e.g., `import { format } from 'date-fns/format'`, not `import * from 'date-fns'`).
- Use dynamic imports for admin routes (`/admin/*`) so brokers never download admin code.
- Run `next build --profile` before each release. Investigate any page that adds > 50KB to the route bundle.

### External API calls (general)

- Every external call wrapped in a timeout (5s default, 30s for LLM, never unbounded).
- Every external call has a circuit breaker — N consecutive failures opens the circuit for M minutes.
- Every external call logs: provider, endpoint, latency, status, estimated cost.
- Failed calls retry with exponential backoff: 1s, 2s, 4s. Max 3 retries. Then surface error to user.

---

## Anti-patterns Claude Code must refuse

Below are patterns that look reasonable in isolation but compound into cost regressions. If a feature request seems to require any of these, surface the trade-off to Sayed.

| Anti-pattern | Why it's banned | Alternative |
|---|---|---|
| "Let me use Sonnet for this simple classification" | Sonnet costs 3x Haiku; classifications don't need it | Use Haiku 4.5 |
| "Let me re-embed all chunks for this small change" | Wastes API budget and time | Hash-detect changed chunks, re-embed only those |
| "Let me cache responses in Redis" | Operational complexity, ongoing cost, not needed at MVP scale | Use in-process cache or Postgres |
| "Let me add Realtime subscriptions for this admin update" | Burns Supabase connection budget, locks scaling | Poll every 30s |
| "Let me upgrade to Sentry Team plan" | Free tier covers MVP easily | Stay on free tier |
| "Let me upgrade Supabase compute to fix this slow query" | Throws money at a code problem | Run `EXPLAIN ANALYZE`, add an index |
| "Let me install [shiny new dependency]" | New dependencies = new attack surfaces, new build time, new license risk | Check if existing tools (Next.js / FastAPI / Supabase) can do it |
| "Let me add another LLM call to validate the previous LLM's output" | Doubles cost per query | Validate with deterministic code (schema check, citation existence check) |
| "Let me run the full RAG pipeline for every keystroke for autocomplete" | LLM cost explosion | Debounce 500ms, use cached candidate list |
| "Let me proxy images through a Cloudflare Worker" | Worker invocations add up | Direct R2/Cloudflare Images URLs |
| "Let me deploy to Vercel since the team is more familiar" | Vercel free tier prohibits commercial use; Pro is $20/mo | Cloudflare Pages, free for commercial |
| "Let me add separate dev/staging/prod Supabase projects" | Triple cost. Not needed at MVP | One Supabase project with seed data scripts for dev |

---

## Monitoring requirements (build these on day one, not later)

### Daily (Sayed reviews each morning, 5 min)
- Anthropic spend (yesterday) — must be < $5/day at MVP scale
- Supabase compute usage — must be < 50% sustained
- Fly.io machine hours — should match expected usage
- Number of new trial signups
- Number of queries processed
- Largest single user's query count yesterday (anomaly check)

### Weekly (Sayed reviews each Monday, 15 min)
- Cost per active paying user (target: < 80 EGP, breaks below 100 EGP)
- Cost per query (target: < 1.0 EGP, alarm > 1.5 EGP)
- Top 10 most-expensive queries (by token count) — investigate any > 20K tokens
- Conversion rate (rolling 30-day)
- Churn rate (rolling 30-day)
- Cancellation reason distribution

### Monthly (Sayed reviews end of month, 30 min)
- Total OPEX vs FINANCIALS.md projection
- Per-platform breakdown vs budget
- Sayed updates the actuals section at the bottom of FINANCIALS.md

---

## Hard cost ceilings (auto-enforced in code, tunable from `/admin/settings`)

Several of these ceilings read their threshold from `system_settings` (see CLAUDE.md Section 7) rather than being hardcoded. Sayed can adjust them at runtime without a redeploy. **Defaults below are conservative — tighten them if costs run hot, never loosen them silently.**

| Ceiling | Default | Source | Action when hit |
|---|---|---|---|
| Per-query input + output tokens | 16,000 | hardcoded | Reject request; log; investigate |
| Per-user daily queries (any plan) | 200 | hardcoded | Throttle to 1 query/30s; notify admin |
| Per-user monthly queries (Professional plan) | 500 | `limits.queries_per_user_per_month` | Soft-cap; overage charged at 0.5 EGP/query OR throttle (Sayed to decide) |
| Per-trial queries | 30 | `trial.query_cap` | Hard-cap |
| Trial duration | 14 days | `trial.duration_days` | Hard-cap |
| Sonnet escalation enabled | true | `llm.escalation_enabled` | Off → Haiku handles everything (use in cost emergencies) |
| Sonnet escalation threshold | 0.7 | `llm.escalation_confidence_threshold` | Tune up = less Sonnet usage = lower cost |
| Daily Anthropic spend system-wide (alarm) | $50 | hardcoded | Alert |
| Daily Anthropic spend system-wide (alert) | $100 | hardcoded | Page Sayed; consider disabling Sonnet escalation via admin |
| Daily Anthropic spend system-wide (kill) | $200 | `llm.daily_spend_ceiling_usd` | **Kill switch — refuse new LLM calls, return cached responses or 503**. Admin can adjust ceiling but should not exceed $500 without explicit decision. |
| Monthly Anthropic spend total | $300 | monitor only | Investigate; expected ceiling at planned scale is ~$150 |
| Database size | 6GB / 8GB Pro tier | monitor only | Audit large tables; clean up unused data |
| Supabase egress | 200GB / 250GB included | monitor only | Audit response sizes; investigate large queries |

The $200/day kill switch is the most important rule in this file. A runaway bug at 3am costing 50,000 EGP overnight has killed otherwise-healthy SaaS businesses. Better to serve degraded responses for a few hours than wake up to a 5,000 USD bill.

**Emergency procedure for cost spikes (in priority order):**
1. Flip `llm.escalation_enabled = false` in `/admin/settings` — instantly stops all Sonnet usage
2. Tighten `llm.escalation_confidence_threshold` upward (0.7 → 0.9 means almost no escalation)
3. Tighten `limits.queries_per_user_per_month` downward to throttle heavy users
4. As last resort, lower `llm.daily_spend_ceiling_usd` to trigger the kill switch sooner

---

## When Claude Code must escalate to Sayed (don't just decide)

Surface a decision instead of making it silently when:

1. A code change would push contribution margin per user below 200 EGP
2. A feature request implies a new paid service or subscription
3. A bug investigation suggests the issue is fixable only by upgrading a platform tier
4. Monthly cost projections deviate > 20% from FINANCIALS.md baseline
5. A model swap (e.g., DeepSeek wins the benchmark) is being considered
6. Any of the hard ceilings in the table above is hit

Frame the escalation with three things: (a) what changed, (b) the cost delta, (c) one alternative if you can think of one.

---

## When to revisit this file

- After running the LLM benchmark (CLAUDE.md Section 21 item 2) — if DeepSeek or Gemini wins, per-query cost numbers in this file all drop by 5-10x
- At Month 6 (mid-MVP) — costs will diverge from projection in ways worth codifying
- At Month 12 (post-PMF) — some constraints will relax (Realtime subscriptions become reasonable, Redis becomes reasonable), others tighten

When you update this file, update the *Last updated* line below.

---

*Last updated: 17 May 2026 (Lean stack baseline)*
