# Egyptian Real Estate Matching App — Project Brief

> Handover document for Claude Code. Read this first. This file is the source of truth for product, architecture, and scope decisions. If anything in code contradicts this, this wins — or the doc gets updated explicitly.
>
> **Companion files in this repo — Claude Code must consult them too:**
> - **`COSTS.md`** — hard cost guardrails. Read before adding any dependency, calling any external API, or suggesting infrastructure upgrades. Non-negotiable constraints live there.
> - **`FINANCIALS.md`** — business unit economics. Not for Claude Code to optimize, but useful context for understanding why the cost rules in COSTS.md exist.

---

## 1. What we're building

A **mobile-first web app** that lets Egyptian real estate sales agents and brokers describe a client's requirements in natural language (Arabic, English, or Franco-Arabic) and instantly receive the best-matching projects from a curated database of ~50 compounds.

The interface is **ChatGPT-like: single-column, conversation-first, simple, clean, RTL-aware**. Brokers type what their client wants — *"3 bedrooms in Fifth Settlement, budget 3M EGP, family with young kids"* — and get back 3–5 ranked project recommendations with explanations and citations to the source brochure.

This is a **RAG (retrieval-augmented generation) system**, not a fine-tuned model. Project data lives in PostgreSQL with pgvector; the LLM reasons over retrieved records at query time.

---

## 2. The pain point we're solving

Egyptian real estate sales agents and brokers must memorize hundreds of compounds and keep up with constant changes in pricing, payment plans, availability, and new launches. Human memory does not scale to this. When a client describes their needs, the broker can only recommend from what they personally remember, leading to missed matches and lost deals.

This app removes that bottleneck by serving as a domain-expert assistant the broker consults during or right after a client call.

---

## 3. Target users

- **Primary (MVP):** Individual real estate sales agents and freelance brokers in Egypt
- **Secondary (later):** Brokerage companies (B2B subscriptions)
- **Geographic focus (MVP):** Greater Cairo — New Cairo, Fifth Settlement, New Capital, Sheikh Zayed, 6th October
- **Language:** Native Arabic speakers; **mixed Arabic + English + Franco-Arabic input is the norm**, not the exception

---

## 4. Product principles (read before making any product call)

1. **Trust through transparency.** Every recommendation cites its source brochure section. Every project surfaces a `last_verified_at` date.
2. **Match quality beats coverage.** 50 well-structured projects beat 200 raw PDFs. Don't load more projects until the first 50 work flawlessly.
3. **The data is the moat, not the AI.** Curated, fresh, queryable project data is the value. The chat UI is just familiar packaging.
4. **No CRM, no lead tracking, no marketplace, no listings.** This is strictly a matching tool. Resist all scope creep.
5. **Brokers, not consumers.** Professional tool, professional tone. We are not Property Finder.
6. **Egyptian Arabic first, then English, then Franco-Arabic.** All three must work; Arabic is the default.

---

## 5. Architecture overview

Three pipelines:

```
┌─────────────────────────────────────────────────────────────────┐
│ 1. INGESTION (offline, run when adding/updating projects)       │
│                                                                  │
│   PDF brochure                                                   │
│       ↓                                                          │
│   Vision model (Claude Sonnet 4.6)  →  Structured JSON           │
│       ↓                                                          │
│   Human verification (admin UI)                                  │
│       ↓                                                          │
│   PostgreSQL (structured records)                                │
│       ↓                                                          │
│   Chunk PDF text → Voyage/Cohere embeddings → pgvector           │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ 2. QUERY (online, what brokers hit)                             │
│                                                                  │
│   Broker query (mixed Ar/En/Franco)                              │
│       ↓                                                          │
│   Query Understanding (Haiku 4.5)                                │
│     • Structured filters: bedrooms, location, budget, payment    │
│     • Semantic intent: lifestyle, vibe, must-haves               │
│       ↓                                                          │
│   Hybrid Retrieval                                               │
│     1. SQL filter on structured fields  (kills ~95% of candidates)│
│     2. Vector search within remaining candidates                 │
│     3. Top 10–15 candidates returned with metadata               │
│       ↓                                                          │
│   Reasoning Layer (Sonnet 4.6)                                   │
│     • Ranks final 3–5                                            │
│     • Generates explanations + citations                         │
│       ↓                                                          │
│   Formatted response: project cards inline in chat               │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ 3. FEEDBACK (continuous)                                        │
│                                                                  │
│   Broker hits "info was wrong" / "unit sold out" / "price changed"│
│       ↓                                                          │
│   Project flagged in admin dashboard                             │
│       ↓                                                          │
│   Admin verifies with developer → updates record + last_verified │
│       ↓                                                          │
│   Re-embed only that project's chunks if description changed     │
└─────────────────────────────────────────────────────────────────┘
```

**Critical:** in the Query pipeline, filter **before** you embed-search. Pure vector search will fail on `"3 bedrooms in Fifth Settlement under 3M EGP"` — those are filters, not semantic concepts. Always SQL-filter the candidate set first; use embeddings only to rank softer attributes (lifestyle, vibe, amenities) within that filtered set.

---

## 6. Tech stack (concrete picks)

| Layer | Pick | Notes |
|---|---|---|
| Frontend | **Next.js 15 (App Router)** + Tailwind + shadcn/ui | RTL support is solid, mobile-friendly out of the box |
| i18n + RTL | **next-intl** | Handles Arabic RTL + mixed-direction text correctly |
| Backend | **Python + FastAPI** | LLM/vector ecosystem is Python-native |
| Database | **Supabase (Postgres + pgvector + Auth + Storage)** | Single service. pgvector included free. |
| Frontend hosting | **Cloudflare Pages** (free tier, commercial use allowed) | NOT Vercel — free tier prohibits commercial use; Cloudflare matches it on global performance |
| Backend hosting | **Fly.io** (free tier) or **Hetzner CPX11 VPS** ($5/mo) | Confirm payment works from Egypt before committing |
| LLM abstraction | **LiteLLM** or **OpenRouter** | Mandatory — see Section 10. Model swaps must be config changes, not rewrites. |
| Reasoning LLM (default) | **Claude Haiku 4.5** | `claude-haiku-4-5-20251001` — primary model. Subject to benchmark; see Section 10. |
| LLM escalation (selective) | **Claude Sonnet 4.6** | `claude-sonnet-4-6` — fires only on ~10-20% of queries flagged ambiguous by Haiku |
| Embeddings | **Voyage-3 multilingual** OR **Cohere embed-multilingual-v3** | Benchmark both on real broker queries before committing |
| Vision (brochure ingestion) | **Claude Sonnet 4.6** | Vision support in same model |
| Background jobs | Supabase Edge Functions OR Python worker on Fly.io | For ingestion + monthly verification reminders |
| Monitoring | **Sentry** (errors) + **PostHog** (product analytics) | Free tiers cover MVP |

**Anthropic API:** use the official Python SDK. Enable **prompt caching** from day one for the system prompt and reasoning instructions (cuts cached input cost by 90%).

---

## 7. Database schema (PostgreSQL)

```sql
-- Developers (real estate companies)
CREATE TABLE developers (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name          TEXT NOT NULL,
  name_ar       TEXT,
  reputation_notes TEXT,
  created_at    TIMESTAMPTZ DEFAULT NOW()
);

-- Projects (compounds)
CREATE TABLE projects (
  id                   UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name                 TEXT NOT NULL,
  name_ar              TEXT,
  developer_id         UUID REFERENCES developers(id),
  location_zone        TEXT NOT NULL,    -- canonical ID, e.g. "new_cairo"
  location_subarea     TEXT,             -- canonical ID, e.g. "fifth_settlement"
  location_lat         NUMERIC,
  location_lng         NUMERIC,
  delivery_year        INT,
  delivery_quarter     INT,
  starting_price_egp   BIGINT,
  max_price_egp        BIGINT,
  payment_years_min    INT,
  payment_years_max    INT,
  downpayment_pct_min  NUMERIC,
  description          TEXT,
  description_ar       TEXT,
  brochure_url         TEXT,
  brochure_text_hash   TEXT,             -- detect when re-ingest is needed
  last_verified_at     TIMESTAMPTZ NOT NULL,
  created_at           TIMESTAMPTZ DEFAULT NOW(),
  updated_at           TIMESTAMPTZ DEFAULT NOW()
);

-- Unit types within a project
CREATE TABLE units (
  id                   UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id           UUID REFERENCES projects(id) ON DELETE CASCADE,
  unit_type            TEXT NOT NULL,    -- "apartment" | "villa" | "townhouse" | "duplex" | "penthouse" | "studio"
  bedrooms             INT,
  bathrooms            INT,
  area_m2_min          NUMERIC,
  area_m2_max          NUMERIC,
  price_egp_min        BIGINT,
  price_egp_max        BIGINT,
  availability_status  TEXT DEFAULT 'unknown'  -- "available" | "limited" | "sold_out" | "unknown"
);

-- Amenities (normalized)
CREATE TABLE amenities (
  project_id    UUID REFERENCES projects(id) ON DELETE CASCADE,
  amenity_type  TEXT NOT NULL,           -- canonical ID: "pool" | "gym" | "international_school" | etc.
  PRIMARY KEY (project_id, amenity_type)
);

-- Vector chunks for semantic search (only soft attributes; structured data is in the tables above)
CREATE TABLE project_chunks (
  id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id   UUID REFERENCES projects(id) ON DELETE CASCADE,
  chunk_text   TEXT NOT NULL,
  embedding    VECTOR(1024),             -- Voyage-3 default dimension; adjust per chosen model
  source_page  INT,
  section_type TEXT                      -- "overview" | "location" | "units" | "amenities" | "payment"
);

CREATE INDEX project_chunks_embedding_idx
  ON project_chunks USING hnsw (embedding vector_cosine_ops);

CREATE INDEX projects_location_idx ON projects (location_zone, location_subarea);
CREATE INDEX units_lookup_idx ON units (project_id, bedrooms, price_egp_min);

-- Conversations (each broker has many; usually one per client lead)
CREATE TABLE conversations (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  broker_id   UUID NOT NULL,
  title       TEXT,                      -- auto-generated from first query, broker-editable
  archived    BOOLEAN DEFAULT FALSE,
  created_at  TIMESTAMPTZ DEFAULT NOW(),
  updated_at  TIMESTAMPTZ DEFAULT NOW()  -- bump on every new message (drives sort order in history list)
);
CREATE INDEX conversations_broker_idx ON conversations (broker_id, archived, updated_at DESC);

-- Messages (persistent chat history + product analytics in one table)
CREATE TABLE messages (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  conversation_id UUID REFERENCES conversations(id) ON DELETE CASCADE,
  role            TEXT NOT NULL,         -- "user" | "assistant"
  content         TEXT NOT NULL,         -- raw user text, or assistant intro paragraph
  metadata        JSONB,                 -- assistant: { extracted_filters, returned_project_ids, citations[] }
                                         -- user: { normalized_text, detected_language }
  feedback        TEXT,                  -- "helpful" | "wrong_info" | "missed_match" | null  (assistant messages only)
  feedback_note   TEXT,
  created_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX messages_conversation_idx ON messages (conversation_id, created_at);

-- Brokers (auth users)
CREATE TABLE brokers (
  id          UUID PRIMARY KEY,          -- matches auth.users.id
  full_name   TEXT,
  phone       TEXT,
  company     TEXT,
  is_admin    BOOLEAN DEFAULT FALSE,     -- gates access to /admin/* routes (MVP: only Sayed = true)
  trial_started_at      TIMESTAMPTZ,    -- set on first query; null until then
  trial_query_count     INT DEFAULT 0,  -- increment per query during trial
  created_at  TIMESTAMPTZ DEFAULT NOW()
);

-- Subscriptions (one active row per broker; historical rows kept for audit)
CREATE TABLE subscriptions (
  id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  broker_id               UUID REFERENCES brokers(id) ON DELETE CASCADE,
  status                  TEXT NOT NULL,    -- "trialing" | "active" | "past_due" | "expired" | "cancelled"
  plan                    TEXT NOT NULL,    -- "professional_monthly" | "professional_annual"
  current_period_start    TIMESTAMPTZ NOT NULL,
  current_period_end      TIMESTAMPTZ NOT NULL,
  paymob_token            TEXT,             -- card-on-file token for recurring
  paymob_subscription_id  TEXT,             -- Paymob's subscription reference
  cancel_at_period_end    BOOLEAN DEFAULT FALSE,
  cancelled_at            TIMESTAMPTZ,      -- when broker requested cancellation (NOT when access ends)
  cancellation_reason     TEXT,             -- "too_expensive" | "not_using_enough" | "missing_features" | "other"
  cancellation_note       TEXT,             -- free text if reason = "other"
  created_at              TIMESTAMPTZ DEFAULT NOW(),
  updated_at              TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX subscriptions_broker_idx ON subscriptions (broker_id, status);
CREATE INDEX subscriptions_period_end_idx ON subscriptions (current_period_end) WHERE status IN ('active', 'trialing');

-- Payment events (audit log from Paymob webhooks)
CREATE TABLE payment_events (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  broker_id       UUID REFERENCES brokers(id),
  subscription_id UUID REFERENCES subscriptions(id),
  event_type      TEXT NOT NULL,         -- "payment_success" | "payment_failed" | "refund" | "cancellation"
  amount_egp      NUMERIC,
  paymob_payload  JSONB,                 -- full webhook body for forensics
  created_at      TIMESTAMPTZ DEFAULT NOW()
);

-- System settings (admin-controlled runtime configuration; see Section 10 + 14)
-- Read on every API process with a 60-second in-memory TTL cache.
-- All values mutable from /admin/settings without redeploy.
CREATE TABLE system_settings (
  key           TEXT PRIMARY KEY,        -- e.g. "llm.reasoning_primary_model"
  value         JSONB NOT NULL,          -- typed value (string, number, boolean)
  value_type    TEXT NOT NULL,           -- "string" | "number" | "boolean" | "model_id"
  description   TEXT,                    -- human-readable explanation shown in admin UI
  category      TEXT NOT NULL,           -- "llm" | "trial" | "limits" | "billing"
  updated_by    UUID REFERENCES brokers(id),
  updated_at    TIMESTAMPTZ DEFAULT NOW()
);

-- Seeded values (run as migration):
-- INSERT INTO system_settings (key, value, value_type, description, category) VALUES
--   ('llm.query_understanding_model', '"claude-haiku-4-5-20251001"', 'model_id', 'Model used for extracting structured filters from broker queries', 'llm'),
--   ('llm.reasoning_primary_model',    '"claude-haiku-4-5-20251001"', 'model_id', 'Default model for ranking candidates and generating responses', 'llm'),
--   ('llm.reasoning_escalation_model', '"claude-sonnet-4-6"',         'model_id', 'Model used when Haiku confidence is low (see threshold)', 'llm'),
--   ('llm.escalation_confidence_threshold', '0.7',  'number',  'Below this Haiku confidence score, escalate to Sonnet', 'llm'),
--   ('llm.escalation_enabled',              'true', 'boolean', 'Master switch for Sonnet escalation. Set false in cost emergencies.', 'llm'),
--   ('llm.daily_spend_ceiling_usd',         '200',  'number',  'Hard daily Anthropic spend ceiling. Above this, new LLM calls fail.', 'llm'),
--   ('trial.duration_days', '14', 'number',  'Trial length in days', 'trial'),
--   ('trial.query_cap',     '30', 'number',  'Trial query limit', 'trial'),
--   ('limits.queries_per_user_per_month', '500', 'number', 'Paid user fair-use cap before throttling', 'limits');

-- Audit log for settings changes (debugging + compliance)
CREATE TABLE system_settings_audit (
  id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  setting_key  TEXT NOT NULL,
  old_value    JSONB,
  new_value    JSONB,
  changed_by   UUID REFERENCES brokers(id),
  changed_at   TIMESTAMPTZ DEFAULT NOW()
);
```

**Controlled vocabularies (define as enums or seed tables):**
- `location_zone`, `location_subarea`: canonical IDs only; map every input phrase ("Fifth Settlement," "5th settlement," "التجمع الخامس," "tagamo3 khames") to the same ID
- `unit_type`, `amenity_type`: same approach

---

## 8. Ingestion pipeline (detail)

For each new brochure:

1. **Upload** PDF to Supabase Storage. Record `brochure_url` and SHA-256 of text content as `brochure_text_hash`.
2. **Extract structured data**: send PDF pages (as images) to Claude Sonnet 4.6 with a strict JSON schema asking for: developer, project name (En + Ar), location zone/subarea, delivery quarter/year, unit breakdown (type, bedrooms, area range, price range), payment plan range, amenities, description. Use Anthropic structured output / tool use to enforce the schema.
3. **Human verification**: surface extracted JSON in an admin UI. Sayed (or data team) cross-checks against developer's official sales channel, edits, and approves. **Do not auto-ingest without this step.**
4. **Write** verified data to `projects`, `units`, `amenities`.
5. **Chunk + embed** the brochure text. Chunk by section (overview / location / units / amenities / payment), not by fixed token count. Embed each chunk with chosen embedding model, store in `project_chunks`.
6. **Set** `last_verified_at = NOW()`.

Monthly re-verification cycle: list projects ordered by oldest `last_verified_at`, run through quick re-check (no full re-ingest unless brochure changed — compare `brochure_text_hash`).

---

## 9. Query pipeline (detail)

```
async def handle_query(broker_id: UUID, query_text: str) -> Response:
    # Step 1: Normalize input
    normalized = normalize_arabic_franco(query_text)
    # - Strip diacritics
    # - Map Franco-Arabic digits (3→ع, 7→ح, 2→ء, etc.) where they appear in words
    # - Expand known abbreviations to canonical form

    # Step 2: Query understanding (Haiku 4.5, structured output)
    parsed = await haiku_extract({
        "bedrooms_min": int|null, "bedrooms_max": int|null,
        "location_zone": str|null, "location_subarea": str|null,
        "budget_max_egp": int|null, "budget_min_egp": int|null,
        "unit_types": str[]|null,
        "delivery_year_max": int|null,
        "payment_years_min": int|null,
        "amenities_required": str[]|null,
        "semantic_intent": str  # free text — vibe, lifestyle, must-haves
    })

    # Step 3: SQL filter — kills ~95% of candidates instantly
    candidates = sql_filter(parsed)        # returns up to ~30 project_ids

    if not candidates:
        return clarify_with_user(parsed)   # ask broker to relax a constraint

    # Step 4: Vector search within candidates
    intent_embedding = embed(parsed.semantic_intent)
    ranked = vector_search(
        candidate_ids=candidates,
        query_embedding=intent_embedding,
        top_k=15
    )

    # Step 5: Reasoning (Sonnet 4.6, prompt-cached system prompt)
    response = await sonnet_reason(
        broker_query=query_text,
        parsed_filters=parsed,
        candidates=ranked  # full project records + relevant chunks
    )
    # Returns: top 3–5 picks with per-pick reasoning + citations

    # Step 6: Persist + return
    # - Append user message to conversation (creates conversation if new)
    # - Append assistant message with metadata (filters, project_ids, citations) and feedback fields
    await append_messages(broker_id, conversation_id, query_text, parsed, response)
    return response
```

**Important details:**
- Every recommendation must include a citation: `project_id`, `source_page`, `section_type`, and a short excerpt
- If filter eliminates everything, do not fall back to "best guess" — ask the broker which constraint to relax
- Return `last_verified_at` for every project in the response

---

## 10. LLM strategy

- **Haiku 4.5 primary, Sonnet 4.6 as selective escalation.** Haiku handles both query understanding AND reasoning over candidates. Sonnet only fires on the ~10-20% of queries flagged as ambiguous or low-confidence by the Haiku reasoning step (e.g., when the top candidate's confidence score is below threshold, or when the broker explicitly asks for comparison/explanation depth). Sonnet-primary doubles your LLM bill for marginal quality gain; don't default to it.
- **Build with a model abstraction layer.** Use **LiteLLM** or **OpenRouter** — model swaps must be config changes, not code rewrites. This is non-negotiable. The cost of locking into a single provider's API is higher than the cost of the abstraction layer.
- **Model selection lives in the database, not in environment variables.** The abstraction layer reads `system_settings` (see Section 7 schema) at startup and on a 60-second TTL refresh. This means Sayed can swap models, adjust the escalation threshold, or kill Sonnet escalation entirely from `/admin/settings` without a redeploy. Environment variables hold only API keys and infrastructure secrets, never model choices or thresholds. See Section 14 for the admin UI surface.
- **Benchmark before committing in production.** Build a fixed test set of ~30 Arabic + English + Franco-Arabic broker queries with known correct project matches. Run all four candidates: **Claude Haiku 4.5, GPT-4o-mini, Gemini 2.5 Flash, DeepSeek V4 Flash**. Score each on: correct top match, correct citation (no hallucinated projects), response quality and naturalness in Arabic. The cheapest model that hits ≥95% of Haiku's quality wins. Re-benchmark every 6 months as models improve. Default to Haiku 4.5 if scores are within 5% of each other.
- **Prompt caching is mandatory.** System prompt + tool definitions + reasoning instructions get cached on Anthropic; equivalent caching APIs exist on other providers. Build the request structure to support caching from day one — retrofitting is painful.
- **Structured outputs everywhere.** Tool use / function calling for both query understanding and the reasoning layer's final response. No free-text parsing.
- **No streaming for MVP.** Brokers want correct answers, not fast-feeling ones. Stream later if needed.
- **Hard guardrail (provider-agnostic):** the reasoning model must only cite from the candidate set passed to it. If it can't find a good match, it says so — never invents projects. Validate this server-side regardless of which model is in use: every cited `project_id` must exist in the candidates array, or the response is rejected and regenerated.

---

## 11. Arabic + Franco-Arabic handling

This is the highest hidden-risk area. Plan for it explicitly.

**Inputs to expect (all should return similar results):**
- Egyptian Arabic: `شقة 3 غرف في التجمع الخامس تحت 3 مليون`
- English: `3 bedroom apartment in Fifth Settlement under 3 million`
- Franco-Arabic: `sha22a 3 ghoraf fel tagamo3 ta7t 3 million`
- Code-switched: `apartment 3 bedrooms في التجمع budget 3M`

**Normalization layer (before embedding + filtering):**
1. Strip Arabic diacritics (tashkeel)
2. Normalize alef variants (أ إ آ ا → ا), ya/alef-maksura (ى → ي), ta-marbouta (ة → ه where appropriate)
3. Map Franco-Arabic numerals appearing inside Arabic words (3, 7, 2, 5, 6, 9, 8) to their Arabic-letter equivalents
4. Detect language per token; allow mixed-language input
5. Run a location/amenity/unit-type lookup pass to replace recognized phrases with canonical IDs

**Embedding model choice:** benchmark Voyage-3 multilingual and Cohere embed-multilingual-v3 on 30 hand-crafted Arabic/Franco/English query pairs that should return the same project. Pick whichever has higher recall.

---

## 12. UI / UX requirements

**The user wants ChatGPT-like: simple, clean, conversation-first.** Do not over-design.

### Layout
- **Single column, full-width on mobile, max ~720px on desktop**
- **RTL by default** (Arabic UI); LTR fallback when user switches language
- **Top bar:** minimal — hamburger menu icon (opens conversation history drawer), app name (text wordmark, no logo flourish), "New chat" icon (pencil-on-paper), language toggle (ع / En), profile menu
- **Conversation area:** message bubbles, user messages right-aligned in RTL (left in LTR), assistant messages flow naturally on the opposite side
- **Input area:** sticky at bottom, auto-growing textarea, send button (paper-plane icon), supports Enter to send / Shift+Enter for newline

### Conversation history
Persistent from day one. Each broker conversation typically maps to one client lead, so history is part of the workflow, not a nice-to-have.

- **Access pattern:** hamburger menu in the top bar opens a left drawer (on mobile) or a collapsible left sidebar (on desktop ≥ 1024px). Same component, just docked vs overlaid based on viewport.
- **Drawer contents:**
  - "New chat" button at the top
  - List of conversations sorted by `updated_at` desc, each showing: auto-generated title + relative timestamp ("today", "yesterday", "3 days ago")
  - Profile / settings at the bottom
- **Conversation title:** auto-generated by Haiku from the first user message (e.g. *"3BR · Fifth Settlement · 3M EGP"*). Broker can rename inline.
- **Per-conversation actions** (long-press on mobile, hover menu on desktop): Rename, Archive, Delete.
- **Empty state** (no conversations yet): a centered hint with a sample query to try, in the broker's language.
- **Search:** not in MVP. Add only once history exceeds ~30 conversations per broker.

### Message types
- **User message:** plain text bubble
- **Assistant message:** brief intro paragraph (1–2 sentences) + project cards inline (see below) + optional clarifying question at the end
- **Loading state:** typing indicator (three dots), not a full skeleton screen

### Project card (the core visual element)
Each recommended project renders as a card inline in the assistant's message:

```
┌──────────────────────────────────────────┐
│ [Project Name]            [Developer]    │
│ Fifth Settlement · New Cairo             │
│                                          │
│ ✓ 3-bedroom apartments, 140–180 m²       │
│ ✓ Starting 2.8M EGP · 8-year payment    │
│ ✓ Pool, gym, international school nearby │
│                                          │
│ Why this matches: [1-2 sentence reason]  │
│                                          │
│ Verified: 12 May 2026 · [View brochure]  │
│ [👍 Helpful]  [👎 Info was wrong]         │
└──────────────────────────────────────────┘
```

- **Checkmarks** indicate which of the broker's stated criteria this project hits
- `Verified: <date>` is **always visible**, never hidden behind a hover
- `View brochure` opens the source PDF at the cited page
- Feedback buttons feed the feedback pipeline (Section 5, pipeline 3)

### Color and tone
- **Light theme default.** Dark mode optional, post-MVP.
- Neutral palette: white background, dark text, one accent color for buttons and links. Pick something professional — deep blue or muted green. Not flashy.
- **Sans-serif typography** with Arabic-supporting font. Use `IBM Plex Sans Arabic`, `Noto Sans Arabic`, or `Cairo` — all good. Avoid decorative fonts.
- Generous white space. Cards have soft shadows or thin borders, not both.

### PWA setup (ship as a Progressive Web App from day one)

The web app ships as a proper PWA from the first deploy. This is **not optional** — it's what makes the future Capacitor wrapper trivial instead of a small rewrite, and it's how brokers will "install" the app to their home screen and use it like a native app on iOS and Android.

Required:
- **Web App Manifest** (`manifest.json`): `name`, `short_name`, `start_url`, `display: "standalone"`, `theme_color`, `background_color`, icons in 192x192 and 512x512 plus maskable variants for Android adaptive icons
- **iOS-specific tags** (iOS Safari does NOT read manifest.json for these): `<link rel="apple-touch-icon">` at 180x180, plus meta tags `apple-mobile-web-app-capable`, `apple-mobile-web-app-status-bar-style`, `apple-mobile-web-app-title`
- **Service worker** that caches the app shell (HTML/JS/CSS), the broker's recent conversations and their project cards, and falls back gracefully when offline — composer is disabled with a clear "no connection" message, but past conversations remain fully readable
- **Splash screens** auto-generated from manifest, or hand-crafted for the major iPhone and Android device sizes
- **"Add to Home Screen" prompt**: show after the broker's 3rd successful query (real engagement signal), not on first visit. Dismissible. Never shown again if dismissed twice.
- **Viewport meta** configured for full-screen mobile feel: `width=device-width, initial-scale=1, viewport-fit=cover`
- **Tested on real iOS Safari and Android Chrome** before launch — desktop DevTools alone is not enough; iOS Safari has its own PWA quirks (e.g., navigation gestures in standalone mode, status bar styling)

When installed to home screen, the app opens in standalone mode (no browser chrome), shows its own splash and icon, and works offline for past conversations. Skipping any of this is the kind of shortcut that costs more later than building it now.

### What NOT to build in MVP
- No light/dark theme toggle (light only)
- No animations beyond the typing indicator
- No avatars
- No multi-chat tabs (open one conversation at a time)
- No conversation search (until brokers exceed ~30 conversations each)
- No project comparison view (brokers will ask for it eventually — note it, don't build it)
- No favorites/saves (same)
- No file uploads
- No voice input (nice future feature)

---

## 13. Auth

- Supabase Auth, **phone OTP** primary (Egyptian brokers are phone-first)
- Email OTP fallback for users with phone-verification issues
- No public sign-up in MVP — Sayed manually approves brokers from a waitlist via admin UI
- JWT-based sessions handled by Supabase client

---

## 14. Admin interface (build alongside, not after)

Minimal but real. Sayed needs this to operate the app.

**Architecture: same Next.js app, role-gated `/admin/*` routes — NOT a separate codebase or deployment.** Reasoning: single admin user at MVP (Sayed), shared data model with the user-facing app, shared auth and types, faster to build, easy to extract later if needed. A simple `is_admin BOOLEAN DEFAULT FALSE` on the `brokers` table plus Next.js middleware that blocks `/admin/*` for non-admins is sufficient access control for MVP.

**Routes:**
- `/admin` — dashboard: recent activity, projects with stale `last_verified_at`, pending broker approvals, open feedback flags
- `/admin/projects` — list, sortable by `last_verified_at` (oldest first), filterable
- `/admin/projects/[id]` — edit project, mark verified (one-click bump of `last_verified_at`)
- `/admin/projects/new` — ingestion wizard: upload brochure → trigger vision extraction → review extracted JSON → edit fields → save
- `/admin/brokers` — approve/reject waitlist signups, deactivate accounts
- `/admin/feedback` — broker-flagged stale info queue, mark resolved/unresolved
- `/admin/messages` — query log viewer: assistant messages with extracted filters, returned project IDs, broker feedback. **Most useful tool you'll have for product iteration** — review this weekly.
- `/admin/settings` — runtime configuration. Reads from `system_settings` (schema in Section 7). Lets Sayed:
  - Swap reasoning / query-understanding / escalation models (dropdown of supported model IDs from the abstraction layer)
  - Adjust escalation confidence threshold (slider 0.0-1.0)
  - Toggle escalation master switch (off = Haiku handles everything; useful in cost emergencies)
  - Adjust daily Anthropic spend ceiling
  - Adjust trial duration days, trial query cap, paid-user fair-use cap
  - Every change writes to `system_settings_audit` for forensics. Changes propagate to running processes within 60 seconds (TTL cache).
  - **What this page intentionally does NOT expose:** the system prompt, tool definitions, retrieval pipeline, citation validation. Those are code-level concerns and require a deploy.

**Bootstrap fallback:** for ad-hoc data corrections before/while the custom admin is being built, use **Supabase Studio** (the built-in dashboard at supabase.com) directly against the database. It's free, schema-aware, and Sayed knows SQL. Do not block ingestion on having a polished admin UI for tasks that take one SQL update.

Admin auth: same Supabase Auth, role-gated via the `is_admin` flag. Single admin user (Sayed) for MVP.

---

## 15. Out of scope (do not build, do not start)

- CRM / lead tracking / client notes
- In-app messaging / WhatsApp integration
- Lead handoff to developers (this comes much later when we have leverage)
- Public consumer-facing listings
- Map view
- Mortgage calculator
- Multi-language beyond Arabic + English
- Native mobile app (iOS/Android) — web only for MVP
- Payment / subscription billing — pilot is free
- Multi-tenant / brokerage accounts — only individual brokers in MVP

If a broker requests any of the above, **note it in `/docs/feature-requests.md` and move on**.

---

## 16. Critical implementation decisions (will bite if wrong)

1. **Filter before embed.** Pure vector search on filterable attributes (bedrooms, location, price) will silently produce wrong results. Always SQL-filter first.
2. **Controlled vocabularies for locations, amenities, unit types.** Map every input variant to a canonical ID. Don't let free-text variants pollute the data.
3. **Prompt caching from day one.** Restructure your request payload to put cacheable content (system prompt, tool defs) at the start. Adding this later is annoying.
4. **Citations are mandatory in every response.** Recommendations without `source_page` + excerpt should fail the response validator and not be returned.
5. **The reasoning LLM must only cite the candidate set passed to it.** Include a guardrail in the system prompt and a server-side check that every cited `project_id` exists in the candidates.
6. **`last_verified_at` always surfaces.** Never hide it. Brokers will check it.
7. **Human verification step in ingestion is non-negotiable.** Auto-ingested data without a human review will destroy trust the first time it's wrong.

---

## 17. Build order

| Week | Milestone |
|---|---|
| 1–2 | Ingestion pipeline + schema. Get 5 projects end-to-end with manual verification. No UI yet — use scripts and the database. |
| 3 | Query understanding + hybrid retrieval. Test via curl/Postman with hand-crafted queries in Ar/En/Franco. |
| 4 | Reasoning layer with citation enforcement. Validate response quality on a fixed test query set (~30 queries). |
| 5–6 | Frontend (chat UI + project cards) + auth + feedback button. Admin interface for ingestion + broker approval. |
| 7 | Ship to first 5 brokers (pilot). Heavy logging. Daily review of `query_logs`. |
| 8+ | Iterate on what brokers actually do. Expand to 20–50 projects based on demand. |

**Do not skip Week 1–2 to start the frontend.** The data layer is the entire product.

---

## 18. MVP success criteria

Before claiming the MVP is done:

- [ ] 20–30 projects fully ingested, verified, and queryable
- [ ] 5 active broker pilots using the app at least 3x/week
- [ ] At least 70% of broker feedback marked "helpful"
- [ ] Median end-to-end query latency under 5 seconds
- [ ] Zero hallucinated projects in 100 sampled responses (every recommendation cites a real project + brochure section)
- [ ] Arabic, English, and Franco-Arabic versions of the same query return the same top result on a 20-query test set
- [ ] At least 1 broker says, unprompted, that they'd pay for this

---

## 19. Cost expectations (operational, monthly)

Assuming the **Lean stack** (Haiku 4.5 primary, Cloudflare Pages frontend, Fly.io free tier or Hetzner backend, prompt caching, 50 active brokers, ~20,000 queries/month):

- LLM API (Haiku-primary with selective Sonnet ~10-20% of queries): ~$60-120
- Embeddings: <$3
- Vision (ongoing ingest): ~$5-10
- Supabase Pro: $25
- Backend hosting (Fly.io free tier or Hetzner CPX11): $0-10
- Frontend hosting (Cloudflare Pages free tier): $0
- SMS OTP: $5-15
- Monitoring (Sentry + PostHog free tiers): $0
- Domain + misc: $2
- **Total: ~$100-185/month** (~5,000-9,250 EGP at current rates)

If DeepSeek V4 Flash or Gemini 2.5 Flash wins the LLM benchmark with comparable Arabic quality, the LLM line could drop to **$10-30/month**, taking total monthly OPEX to **~$50-90 (~2,500-4,500 EGP)**. Re-benchmark every 6 months.

Scale up to ~$250-400/month at 200+ active users (Supabase compute upgrade, more SMS, more LLM volume).

---

## 20. Pricing & monetization

### Plan structure (MVP)

One paid plan, one trial. No tiers, no team plans, no free-forever bucket — add complexity only after the funnel is proven.

| Plan | Price | Includes |
|---|---|---|
| **Free Trial** | 0 EGP | All features, **14 days OR 30 queries** (whichever hits first), no card required upfront |
| **Professional** | **299 EGP/month** or **2,990 EGP/year** (~17% off) | Unlimited matching, full conversation history, all features |

Rationale:
- 299 EGP sits below the 300 EGP psychological threshold and is well below the value of one extra closed deal (commission on a 3M EGP unit is typically 30K–90K EGP)
- Comfortable margin over per-user cost (~$6–15/month)
- No card required for trial: gating with a card cuts early-funnel signups by 60–70% in this market, for negligible abuse protection at MVP scale
- Hybrid trial (time OR queries) forces a decision while workflow is still warm — pure time trials lose low-engagement users; pure query trials let users sit on it for months

You can raise the price to 499 EGP/month later once you have conversion data and testimonials. Do not start there.

### Trial state machine

A broker's access is determined by their `subscriptions` row's `status` and `current_period_end`:

- **No subscription row yet:** broker just signed up. On first query, create a `subscriptions` row with `status = 'trialing'`, `plan = 'free_trial'`, `current_period_end = NOW() + 14 days`. Also set `brokers.trial_started_at = NOW()`.
- **`trialing`:** allow queries. Increment `brokers.trial_query_count` on each query. If `trial_query_count >= 30` OR `NOW() > current_period_end`, transition `status` to `expired`.
- **`active`:** allow queries. Standard paid state.
- **`past_due`:** allow queries for a 3-day grace period (Paymob retries the charge), then transition to `expired`.
- **`expired` / `cancelled`:** **block new queries**, but allow viewing of all past conversations. Show paywall on attempted new query.

A daily cron (Supabase Edge Function on schedule) sweeps subscriptions where `current_period_end < NOW()` AND `status IN ('trialing', 'active', 'past_due')` and moves them to `expired`.

### Lock-out UX — three states, not one cliff

1. **Active trial (days 1–10 / queries 1–25):** no friction, no mention of payment
2. **Trial ending (days 11–13 / queries 26–29):** soft banner — *"3 days / 4 queries left in your trial. Subscribe to keep your matching assistant."* No popups, no dark patterns.
3. **Trial expired (or paid subscription lapsed):** **soft lock**. All past conversations remain fully viewable (they're working memory for the broker — never take that away). Composer is disabled; tapping it opens the paywall in-place, with the previous conversation visible behind it.

Critical UX rules:
- **Never delete or hide existing conversations on expiry.** Lock creation, preserve viewing.
- **No interstitial paywalls on app open.** Paywall appears only at the exact moment they try to create new value (send a query). That's the strongest conversion trigger.
- **Allow a one-time 7-day extension on request.** A button on the paywall: *"Need more time?"* — extends the trial once, no card required. Soft conversion lever for users who haven't fully engaged.

### Cancellation flow

Cancellation must be easy to find, easy to complete, and never punitive. Egyptian consumer-protection norms (and basic trust) expect this. **Do not hide the cancel button. Do not add dark patterns.**

**Broker-initiated cancel (main path):**

1. **Settings → Manage subscription → Cancel subscription**
2. Light confirmation modal with a single-question reason picker: *"too expensive" / "not using enough" / "missing features" / "other"* (free text if "other"). No multi-step exit survey, no upsell, no guilt.
3. On confirm: set `cancel_at_period_end = TRUE`, `cancelled_at = NOW()`, store reason. **No immediate cutoff** — broker paid through the end of the period and keeps full access until `current_period_end`.
4. UI immediately reflects state: a calm banner — *"Your subscription ends on [date]. You'll keep full access until then. Resubscribe anytime."*
5. At `current_period_end`, daily cron transitions `status` to `cancelled`, calls Paymob to stop recurring charges, writes a `payment_event` of type `cancellation`.
6. After expiry: soft-lock — past conversations remain viewable, composer disabled, paywall on new query attempt.

**Annual subscriber cancels mid-year:** same flow. Access continues through the full year they paid for. **No prorated refund** (per our refund policy).

**Reactivation (cancelled broker returns):**
- Paywall appears on next query attempt
- One-tap subscribe → new `subscriptions` row, immediate access
- All past conversations still there — never destroyed

**Admin-initiated cancellation (abuse, support edge cases):**
- Admin can force `status = cancelled` or `cancel_at_period_end = TRUE` from `/admin/brokers/[id]` with an internal note
- Manual refunds (rare, case-by-case) handled in Paymob's dashboard, logged as a `payment_event` of type `refund`

**Failed payment is NOT cancellation. Keep these states distinct:**
- Card declined → Paymob auto-retries → 3-day grace period as `past_due` → still unpaid → transition to `expired`
- `expired` (involuntary) and `cancelled` (voluntary) have different downstream messaging, analytics, and recovery paths

**Notifications:**
- On cancellation request: confirmation email with exact end date
- 3 days before `current_period_end` (whether cancelled or still active): reminder
- On expiry: *"Your access has ended. Reactivate anytime — your conversations are saved."*
- On failed payment: alert with retry timing

**Mining cancellation reasons:** Sayed should review `subscriptions WHERE status = 'cancelled'` weekly in the admin. The reason picker output is one of the highest-signal product feedback sources you'll get. A spike in "missing features" or "too expensive" tells you exactly where to act.

**Explicitly out of scope for MVP:**
- Pause subscription (complex, rarely used)
- Win-back discount offers shown at cancellation time (do this once you have churn data, not before)
- Self-serve account deletion (cancellation ≠ account deletion; support manual delete on email request for MVP)

### Payment gateway: Paymob

**Stripe does not operate in Egypt for merchants** — you cannot legally accept payments through Stripe with an Egyptian entity. Paymob is the practical pick for B2C subscriptions in Egypt.

Paymob capabilities relevant here:
- Cards (Visa / Mastercard / Meeza local cards)
- Mobile wallets (Vodafone Cash, Orange Money, e& Cash)
- Fawry + kiosk payments (Aman, Masary) for unbanked users
- Card tokenization for recurring billing
- Webhooks for payment events
- REST API + iframe checkout + Hosted Payment Page options
- Fee: 2.75% + ~$0.06/transaction, no setup or monthly fees, T+1 settlement to Egyptian bank account

Subscription mechanics:
- **Card users:** tokenize the card on first payment, charge automatically each period via the saved token. True auto-recurring.
- **Mobile wallet users:** wallets in Egypt do not cleanly support auto-recurring yet. Treat as **manual renewal** — send a reminder 3 days before `current_period_end`, broker re-authorizes through the app. Do not try to force recurring on a payment method that doesn't support it.
- **Fawry / kiosk users:** same as wallets — manual renewal, with a reference number generated each cycle.

Integration shape:
1. On checkout, call Paymob to create a payment intent. Show their iframe or Hosted Payment Page inside our app.
2. On success, Paymob webhook hits `/api/webhooks/paymob` — verify signature, create/update the broker's `subscriptions` row, write a `payment_events` row.
3. Daily cron sweeps `subscriptions` for expirations and renewals.
4. Query endpoint (and every gated action) reads from `subscriptions` to decide allow/block.

**Do NOT store card numbers, CVVs, or any raw card data in our DB.** Paymob holds the token; we only ever see the token.

### Pilot brokers — special handling

The first 5–10 pilot brokers (Section 17, Week 7) get free access for 3 months as grandfathered users, then convert at **50% discount for the first year** of paid subscription (149 EGP/month) as thanks for early feedback. Hard-coded in the admin: a `pilot_status` flag on `brokers` that maps to a `subscriptions` row with extended `current_period_end` and a discounted `plan`.

### Open monetization questions (decide before pricing goes live, not before launch)

1. **Annual discount depth:** 17% (current recommendation) or 25%? Start at 17%; only deepen if monthly→annual conversion is weak.
2. **Refund policy:** Recommendation — **no refunds, but a one-time 7-day grace extension on request, no questions asked**. Cleaner than refunds, retains the relationship.
3. **Egyptian VAT (14%):** mandatory registration only above 500K EGP/year revenue. At 299 EGP/month that's ~140 paying users. Defer registration until then; advertise prices as VAT-inclusive when you do register.
4. **Failed payment retry strategy:** Paymob retries automatically. Decide grace period (recommend 3 days) before forcing soft-lock.

---

## 21. Open decisions Sayed still needs to commit to

Before/during build, these need answers:

1. **Embedding model:** benchmark Voyage-3 multilingual vs Cohere embed-multilingual-v3 on a 30-query Arabic/Franco/English test set. Decide by benchmark, not by gut.
2. **Reasoning LLM:** benchmark Haiku 4.5 vs GPT-4o-mini vs Gemini 2.5 Flash vs DeepSeek V4 Flash on the same 30-query set. The cheapest model within 5% of Haiku's Arabic quality wins. Default to Haiku 4.5 if scores are close.
3. **Backend hosting:** Fly.io free tier (preferred — included with the Anthropic/payment account he's already set up) vs Hetzner CPX11 VPS ($5/mo). Confirm payment works from Egypt before committing.
4. **Brand:** app name, logo wordmark, accent color. Keep it simple.
5. **Pilot broker list:** which 5 brokers go first? Pick people who'll give honest feedback, not just supporters.
6. **Paymob account:** start KYC immediately (1–2 weeks). Don't block launch on this.

---

## 22. Glossary (for clarity)

- **RAG:** retrieval-augmented generation. LLM reads relevant data at query time instead of being fine-tuned on it.
- **Franco-Arabic / Arabizi:** Arabic written in Latin letters with numerals replacing Arabic-specific sounds (3 = ع, 7 = ح, 2 = ء, 5 = خ, etc.)
- **Compound:** in Egyptian real estate, a gated residential development with shared amenities. The unit of recommendation in this app.
- **Fifth Settlement / التجمع الخامس / Tagamo3 Khames:** the same neighborhood, written three ways. Your controlled vocabulary must collapse all three to one ID.

---

*End of brief. When in doubt, re-read Section 4 (Product principles) and Section 15 (Out of scope).*
