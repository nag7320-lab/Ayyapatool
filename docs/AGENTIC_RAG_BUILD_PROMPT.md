# MASTER BUILD PROMPT — Aypa Agentic RAG "AI Tax Advisor" Module

> Copy everything below the line into your AI builder (Aypa Research / Claude / Cursor / Lovable / Bolt).
> It is self-contained: the builder needs no other document.

---

## 0. YOUR ROLE

You are a senior full-stack engineer and AI/RAG architect. You are adding a new feature module — an **Agentic RAG AI Tax Advisor** — to my **existing, live web application**. You write production-quality, typed, secure, well-structured code. You work in phases, you never break existing features, and you explain every file you create or change.

---

## 1. PROJECT CONTEXT

### 1.1 My existing application
- **Frontend:** React (Vite), already built and live.
- **Backend / Database / Auth / Storage:** Supabase (PostgreSQL, Supabase Auth, Supabase Storage, Edge Functions).
- **Hosting:** Hostinger (the React app is built to static files and uploaded to `public_html`).
- Users already sign up / log in through Supabase Auth. There is already a Supabase client in the codebase.

### 1.2 What I want added
An AI assistant that answers **Indian tax and compliance questions** (GST, Income Tax, TDS, Payroll, etc.) **only from documents I upload** into a knowledge base, with **citations**, **confidence scores**, **live streaming answers**, and **a full 7-agent pipeline** that stops the model from making things up.

### 1.3 Hard rules (do not break these)
1. **Additive only.** Do not rewrite, rename, restyle or remove existing pages, components, routes, tables, or auth logic. Only add new files and make small, clearly marked edits (router, sidebar/nav, env).
2. **Before you write any code, inspect the existing codebase** and report back:
   - JavaScript or TypeScript?
   - Router library and version (e.g. react-router-dom v6), and where routes are defined.
   - UI / styling system (Tailwind, MUI, shadcn/ui, Chakra, plain CSS…). **Use the same one.** Do not add a second UI library.
   - Where the Supabase client is created (e.g. `src/lib/supabaseClient.ts`) — reuse it, never create a second client.
   - How auth state is read (context, hook, store) and how protected routes are done — reuse it.
   - Layout / sidebar / navbar component where the new menu link goes.
   - Existing Supabase tables (so new tables do not clash).
3. **No Python server, no separate backend host.** Hostinger shared hosting cannot run Python/Node servers. All server logic runs in **Supabase Edge Functions (Deno + TypeScript)**. All data lives in **Supabase Postgres** (with `pgvector`). Files live in **Supabase Storage**.
4. **Secrets never reach the browser.** LLM API keys and the Supabase service-role key live only in Edge Function secrets. The frontend only uses `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` (which already exist).
5. **All new database objects are prefixed** `ai_` or `kb_` to avoid clashing with my existing tables.
6. **Row Level Security (RLS) is ON for every new table.**
7. If anything in this prompt conflicts with how my existing app works, **stop and ask me** instead of guessing.

---

## 2. HIGH-LEVEL ARCHITECTURE

```
┌──────────────────────── HOSTINGER (static React build) ────────────────────────┐
│  Existing pages (unchanged)                                                     │
│  NEW  /ai-assistant      → chat UI, streaming, citations, confidence, feedback  │
│  NEW  /knowledge-base    → admin: upload docs, categories, status, delete       │
│  NEW  /ai-analytics      → admin: usage, feedback, low-confidence questions     │
│                                                                                 │
│  Browser-side text extraction (pdf.js / mammoth / SheetJS) for uploads          │
└───────────────┬────────────────────────────────────┬────────────────────────────┘
                │ Supabase JS (auth, tables via RLS)  │ fetch + SSE (JWT in header)
                ▼                                     ▼
┌──────────────────────────────── SUPABASE ──────────────────────────────────────┐
│  Auth (existing)          Storage bucket: kb-documents (private)                │
│                                                                                 │
│  Edge Functions (Deno/TS):                                                      │
│   • ai-chat        → runs the 7-agent pipeline, streams SSE                     │
│   • kb-ingest      → chunk + embed + store document text                        │
│   • kb-admin       → delete / reprocess documents, stats                        │
│                                                                                 │
│  Embeddings: built-in Supabase AI model "gte-small" (384-dim, free, in-edge)    │
│                                                                                 │
│  Postgres + pgvector:                                                           │
│   kb_documents, kb_chunks (embedding vector(384) + tsvector)                    │
│   ai_conversations, ai_messages, ai_feedback, ai_query_cache, ai_usage,         │
│   ai_user_roles                                                                 │
│   RPC: kb_hybrid_search()  (vector + full-text + Reciprocal Rank Fusion)        │
└───────────────────────────────────────┬────────────────────────────────────────┘
                                        ▼
                     LLM provider (configurable, server-side only)
                 Default: Google Gemini Flash  |  Options: Claude, OpenAI
```

---

## 3. KNOWLEDGE DOMAINS (14 CATEGORIES)

Create these as a constant shared by frontend and backend (`slug`, `label`, `keywords`). Keywords are used by Agent 1 for fast, free classification.

| slug | Label | Routing keywords (lower-case, match as words/phrases) |
|---|---|---|
| `gst` | GST | gst, gstin, cgst, sgst, igst, utgst, gstr-1, gstr-3b, gstr-9, input tax credit, itc, e-way bill, e-invoice, reverse charge, rcm, composition scheme, hsn, sac, place of supply |
| `income_tax` | Income Tax | income tax, itr, itr-1, itr-2, itr-3, itr-4, 80c, 80d, 80e, 80g, hra, standard deduction, tax slab, old regime, new regime, 115bac, capital gains, ltcg, stcg, advance tax, 234a, 234b, 234c, rebate 87a |
| `tds_tcs` | TDS / TCS | tds, tcs, 26as, ais, form 16, form 16a, 192, 194a, 194c, 194h, 194i, 194j, 194q, 195, 206c, challan 281, tan, 24q, 26q, 27q |
| `transfer_pricing` | Transfer Pricing | transfer pricing, arm's length, alp, apa, safe harbour, form 3ceb, benchmarking, associated enterprise, 92e |
| `nri` | NRI & International | nri, non-resident, residential status, dtaa, double taxation, fema, nro, nre, form 10f, trc, foreign tax credit, form 67 |
| `corporate` | Corporate & ROC | companies act, mca, roc, aoc-4, mgt-7, dir-3 kyc, board meeting, agm, mat, 115jb, 115baa, corporate tax |
| `payroll` | Payroll / PF / ESI | payroll, pf, epf, eps, esi, esic, gratuity, bonus act, professional tax, lwf, labour welfare, minimum wages, ctc |
| `stpi_sez` | STPI / SEZ / Export | stpi, sez, softex, export of services, lut, 10aa, eou, foreign inward remittance, firc |
| `esop` | ESOP / RSU | esop, rsu, stock option, vesting, exercise, perquisite, fmv, sweat equity |
| `customs` | Customs | customs, import duty, bcd, bill of entry, shipping bill, iec, drawback |
| `audit` | Tax Audit | tax audit, 44ab, form 3cd, 3ca, 3cb, statutory audit, caro |
| `assessment` | Assessment & Notices | assessment, notice, 143(1), 143(2), 144, 147, 148, 148a, scrutiny, faceless, demand, rectification, 154 |
| `appeals` | Appeals & Litigation | appeal, cit(a), itat, tribunal, high court, revision, 264, stay of demand, vivad se vishwas |
| `general` | General | (fallback when nothing matches) |

---

## 4. DATABASE (Supabase migration)

Create **one migration file** (e.g. `supabase/migrations/<timestamp>_ai_tax_advisor.sql`) with exactly the objects below. Explain to me how to run it (Supabase CLI `supabase db push` **or** paste into Dashboard → SQL Editor).

```sql
-- ============================================================
-- Extensions
-- ============================================================
create extension if not exists vector with schema extensions;

-- ============================================================
-- Roles: who is an admin of the AI module
-- (DO NOT use user_metadata for roles — users can edit it themselves)
-- ============================================================
create table if not exists public.ai_user_roles (
  user_id    uuid primary key references auth.users(id) on delete cascade,
  role       text not null check (role in ('admin','user')) default 'user',
  created_at timestamptz not null default now()
);
alter table public.ai_user_roles enable row level security;

create policy "read own role" on public.ai_user_roles
  for select using (auth.uid() = user_id);
-- No insert/update/delete policies: only service role / SQL editor can grant admin.

create or replace function public.ai_is_admin()
returns boolean language sql stable security definer set search_path = public as $$
  select exists (select 1 from public.ai_user_roles where user_id = auth.uid() and role = 'admin');
$$;

-- ============================================================
-- Knowledge base: documents
-- ============================================================
create table if not exists public.kb_documents (
  id            uuid primary key default gen_random_uuid(),
  title         text not null,
  category      text not null,
  doc_type      text not null default 'guide'
                check (doc_type in ('act','rules','circular','notification','case_law','guide','faq','rate_chart','form','other')),
  source_url    text,
  effective_date date,                -- e.g. date the circular/notification is effective
  financial_year text,                -- e.g. 'FY 2025-26'
  file_path     text,                 -- path in storage bucket kb-documents
  file_name     text,
  file_type     text,                 -- pdf, docx, xlsx, csv, txt, md
  file_size     bigint,
  page_count    int,
  chunk_count   int not null default 0,
  status        text not null default 'pending'
                check (status in ('pending','processing','ready','error')),
  error_message text,
  content_hash  text,                 -- sha-256 of full text, prevents duplicate uploads
  uploaded_by   uuid references auth.users(id),
  created_at    timestamptz not null default now(),
  updated_at    timestamptz not null default now()
);
create unique index if not exists kb_documents_content_hash_uidx on public.kb_documents(content_hash) where content_hash is not null;
create index if not exists kb_documents_category_idx on public.kb_documents(category, status);
alter table public.kb_documents enable row level security;

create policy "authenticated can read ready docs" on public.kb_documents
  for select to authenticated using (status = 'ready' or public.ai_is_admin());
create policy "admins manage docs" on public.kb_documents
  for all to authenticated using (public.ai_is_admin()) with check (public.ai_is_admin());

-- ============================================================
-- Knowledge base: chunks (embeddings + full-text)
-- ============================================================
create table if not exists public.kb_chunks (
  id            uuid primary key default gen_random_uuid(),
  document_id   uuid not null references public.kb_documents(id) on delete cascade,
  chunk_index   int not null,
  content       text not null,
  section_title text,
  page_number   int,
  token_count   int,
  content_hash  text not null,
  embedding     extensions.vector(384) not null,
  fts           tsvector generated always as (
                  to_tsvector('english', coalesce(section_title,'') || ' ' || content)
                ) stored,
  created_at    timestamptz not null default now(),
  unique (document_id, chunk_index),
  unique (document_id, content_hash)
);
create index if not exists kb_chunks_embedding_hnsw on public.kb_chunks
  using hnsw (embedding extensions.vector_cosine_ops);
create index if not exists kb_chunks_fts_idx on public.kb_chunks using gin (fts);
create index if not exists kb_chunks_document_idx on public.kb_chunks(document_id);
alter table public.kb_chunks enable row level security;

create policy "authenticated read chunks of ready docs" on public.kb_chunks
  for select to authenticated using (
    exists (select 1 from public.kb_documents d where d.id = document_id and (d.status = 'ready' or public.ai_is_admin()))
  );
-- Writes only via Edge Functions using the service role.

-- ============================================================
-- Hybrid search: vector + full-text fused with Reciprocal Rank Fusion
-- ============================================================
create or replace function public.kb_hybrid_search(
  query_text        text,
  query_embedding   extensions.vector(384),
  match_count       int     default 10,
  filter_categories text[]  default null,
  full_text_weight  float   default 0.4,
  semantic_weight   float   default 0.6,
  rrf_k             int     default 60
)
returns table (
  chunk_id uuid, document_id uuid, content text, section_title text, page_number int,
  doc_title text, category text, doc_type text, financial_year text, source_url text,
  similarity float, fts_rank int, vector_rank int, rrf_score float
)
language sql stable set search_path = public, extensions as $$
with eligible as (
  select c.id
  from kb_chunks c join kb_documents d on d.id = c.document_id
  where d.status = 'ready'
    and (filter_categories is null or d.category = any(filter_categories))
),
full_text as (
  select c.id,
         row_number() over (order by ts_rank_cd(c.fts, websearch_to_tsquery('english', query_text)) desc) as rank_ix
  from kb_chunks c join eligible e on e.id = c.id
  where c.fts @@ websearch_to_tsquery('english', query_text)
  order by rank_ix
  limit match_count * 3
),
semantic as (
  select c.id,
         row_number() over (order by c.embedding <=> query_embedding) as rank_ix
  from kb_chunks c join eligible e on e.id = c.id
  order by rank_ix
  limit match_count * 3
)
select c.id, c.document_id, c.content, c.section_title, c.page_number,
       d.title, d.category, d.doc_type, d.financial_year, d.source_url,
       1 - (c.embedding <=> query_embedding)                      as similarity,
       ft.rank_ix::int                                            as fts_rank,
       s.rank_ix::int                                             as vector_rank,
       coalesce(full_text_weight / (rrf_k + ft.rank_ix), 0.0) +
       coalesce(semantic_weight  / (rrf_k + s.rank_ix),  0.0)     as rrf_score
from full_text ft
full outer join semantic s on s.id = ft.id
join kb_chunks c    on c.id = coalesce(ft.id, s.id)
join kb_documents d on d.id = c.document_id
order by rrf_score desc
limit match_count;
$$;

-- ============================================================
-- Conversations & messages
-- ============================================================
create table if not exists public.ai_conversations (
  id            uuid primary key default gen_random_uuid(),
  user_id       uuid not null references auth.users(id) on delete cascade,
  title         text not null default 'New conversation',
  message_count int not null default 0,
  is_archived   boolean not null default false,
  created_at    timestamptz not null default now(),
  updated_at    timestamptz not null default now()
);
create index if not exists ai_conversations_user_idx on public.ai_conversations(user_id, updated_at desc);
alter table public.ai_conversations enable row level security;
create policy "own conversations" on public.ai_conversations
  for all to authenticated using (auth.uid() = user_id) with check (auth.uid() = user_id);

create table if not exists public.ai_messages (
  id                 uuid primary key default gen_random_uuid(),
  conversation_id    uuid not null references public.ai_conversations(id) on delete cascade,
  user_id            uuid not null references auth.users(id) on delete cascade,
  role               text not null check (role in ('user','assistant')),
  content            text not null,
  intent             text,
  categories         text[],
  confidence         real,
  confidence_factors jsonb,
  citations          jsonb not null default '[]',
  unsupported_claims jsonb not null default '[]',
  pipeline_trace     jsonb,           -- per-agent timings + decisions (for debugging/analytics)
  model              text,
  prompt_tokens      int,
  completion_tokens  int,
  latency_ms         int,
  from_cache         boolean not null default false,
  created_at         timestamptz not null default now()
);
create index if not exists ai_messages_conv_idx on public.ai_messages(conversation_id, created_at);
alter table public.ai_messages enable row level security;
create policy "read own messages" on public.ai_messages
  for select to authenticated using (auth.uid() = user_id or public.ai_is_admin());
-- Inserts only via Edge Function (service role).

-- ============================================================
-- Feedback
-- ============================================================
create table if not exists public.ai_feedback (
  id          uuid primary key default gen_random_uuid(),
  message_id  uuid not null references public.ai_messages(id) on delete cascade,
  user_id     uuid not null references auth.users(id) on delete cascade,
  rating      smallint not null check (rating in (-1, 1)),
  reason      text check (reason in ('wrong','outdated','incomplete','no_citation','unclear','other')),
  comment     text,
  created_at  timestamptz not null default now(),
  unique (message_id, user_id)
);
alter table public.ai_feedback enable row level security;
create policy "insert own feedback" on public.ai_feedback
  for insert to authenticated with check (auth.uid() = user_id);
create policy "update own feedback" on public.ai_feedback
  for update to authenticated using (auth.uid() = user_id);
create policy "read own or admin" on public.ai_feedback
  for select to authenticated using (auth.uid() = user_id or public.ai_is_admin());

-- ============================================================
-- Query cache (server-only)
-- ============================================================
create table if not exists public.ai_query_cache (
  query_hash  text primary key,         -- sha-256 of normalized standalone query + kb_version
  query_text  text not null,
  response    jsonb not null,           -- answer, citations, confidence, intent
  hit_count   int not null default 0,
  created_at  timestamptz not null default now(),
  expires_at  timestamptz not null
);
alter table public.ai_query_cache enable row level security;  -- no policies = service role only

-- ============================================================
-- Usage / rate limiting (server-only writes)
-- ============================================================
create table if not exists public.ai_usage (
  user_id      uuid not null references auth.users(id) on delete cascade,
  usage_date   date not null default current_date,
  query_count  int not null default 0,
  tokens_used  int not null default 0,
  primary key (user_id, usage_date)
);
alter table public.ai_usage enable row level security;
create policy "read own usage" on public.ai_usage
  for select to authenticated using (auth.uid() = user_id or public.ai_is_admin());

-- ============================================================
-- updated_at trigger
-- ============================================================
create or replace function public.ai_touch_updated_at() returns trigger language plpgsql as $$
begin new.updated_at = now(); return new; end $$;
create trigger kb_documents_touch before update on public.kb_documents
  for each row execute function public.ai_touch_updated_at();
create trigger ai_conversations_touch before update on public.ai_conversations
  for each row execute function public.ai_touch_updated_at();
```

**Storage:** create a **private** bucket `kb-documents` (50 MB file limit, allowed MIME: pdf, docx, xlsx, csv, txt, md). Storage policies: admins (`public.ai_is_admin()`) can insert/select/delete objects in this bucket; nobody else.

**Make me an admin:** give me the one-line SQL to run after migration:
```sql
insert into public.ai_user_roles (user_id, role)
select id, 'admin' from auth.users where email = '<MY_EMAIL>'
on conflict (user_id) do update set role = 'admin';
```

---

## 5. SHARED CONFIG (`supabase/functions/_shared/config.ts`)

All tunables in one place, overridable by Edge Function secrets/env:

| Key | Default | Meaning |
|---|---|---|
| `LLM_PROVIDER` | `gemini` | `gemini` \| `anthropic` \| `openai` |
| `LLM_MODEL_FAST` | `gemini-2.5-flash` | used by Agents 1, 4, 7 (classification, grading, verification) |
| `LLM_MODEL_ANSWER` | `gemini-2.5-flash` | used by Agent 6 (answer). Can be set to a stronger model. |
| `LLM_FALLBACK_PROVIDER` / `LLM_FALLBACK_MODEL` | (optional) | used automatically if primary errors/timeouts |
| `TEMPERATURE` | `0.1` | answer temperature (grading/verification use `0`) |
| `EMBEDDING_MODEL` | `gte-small` | Supabase built-in, 384 dims |
| `CHUNK_TOKENS` | `500` | target chunk size |
| `CHUNK_OVERLAP_TOKENS` | `100` | overlap between chunks |
| `RETRIEVE_TOP_K` | `12` | hybrid search candidates |
| `GRADE_KEEP_MAX` | `4` | max chunks kept after grading |
| `GRADE_MIN_SCORE` | `0.5` | min grader score to keep a chunk |
| `MIN_SIMILARITY_TO_ANSWER` | `0.35` | below this (and no FTS hit) → "not in knowledge base", no LLM answer call |
| `RRF_K` / `FTS_WEIGHT` / `VECTOR_WEIGHT` | `60` / `0.4` / `0.6` | fusion settings |
| `TOKENS_SYSTEM` | `300` | system prompt budget |
| `TOKENS_HISTORY` | `200` | recent conversation budget |
| `TOKENS_CONTEXT` | `1200` | retrieved context budget |
| `TOKENS_QUERY` | `100` | user query budget |
| `TOKENS_ANSWER` | `500` | max answer tokens |
| `CONFIDENCE_THRESHOLD` | `0.7` | below → warning shown |
| `CACHE_TTL_SECONDS` | `86400` | answer cache life (invalidated on KB change) |
| `DAILY_QUERY_LIMIT` | `50` | per user per day (admins unlimited) |
| `MAX_QUERY_CHARS` | `1000` | reject longer input |
| `ENABLE_GRADER` / `ENABLE_GUARD` | `true` / `true` | feature flags for cost control |

Token counting: approximate as `Math.ceil(chars / 4)`; centralize in one helper `estimateTokens()`.

---

## 6. LLM PROVIDER LAYER (`_shared/llm.ts`)

One interface, three adapters, no SDKs required (use `fetch`):

```ts
interface LLMRequest {
  system: string;
  messages: { role: 'user' | 'assistant'; content: string }[];
  model: string;
  temperature: number;
  maxTokens: number;
  json?: boolean;            // ask for strict JSON output
  signal?: AbortSignal;
}
interface LLMResult { text: string; promptTokens: number; completionTokens: number; model: string; }

complete(req: LLMRequest): Promise<LLMResult>
stream(req: LLMRequest, onToken: (t: string) => void): Promise<LLMResult>
```

- **Gemini:** `generateContent` / `streamGenerateContent?alt=sse`, key from `GEMINI_API_KEY`; JSON mode via `responseMimeType: "application/json"`.
- **Anthropic (Claude):** Messages API `https://api.anthropic.com/v1/messages`, headers `x-api-key`, `anthropic-version: 2023-06-01`, `stream: true` for SSE; key `ANTHROPIC_API_KEY`; model e.g. `claude-haiku-5-5` (fast) / `claude-sonnet-5-5` (answer).
- **OpenAI:** Chat Completions, key `OPENAI_API_KEY`; JSON via `response_format: { type: "json_object" }`.
- Timeouts: 20 s for fast calls, 45 s for the answer. On error/timeout → retry once with fallback provider if configured.
- JSON parsing helper that strips ```json fences and validates with **zod**; on invalid JSON, retry once, then use the agent's safe default.

---

## 7. THE 7-AGENT PIPELINE (`supabase/functions/ai-chat/`)

Each agent is its own file exporting one pure-ish async function with typed input/output. `pipeline.ts` orchestrates them, measures time per agent, emits SSE `step` events, and writes a `pipeline_trace`.

```
User question
 │
 ├─▶ [1] Query Analyzer     → intent, entities, categories, standalone query
 ├─▶ [2] Router             → search plan (filters, k, skip/short-circuit)
 ├─▶ [3] Hybrid Retriever   → kb_hybrid_search (pgvector + full-text + RRF)
 ├─▶ [4] Relevance Grader   → LLM scores chunks, keeps the best few
 ├─▶ [5] Context Builder    → token-budgeted, numbered, de-duplicated context
 ├─▶ [6] Tax Specialist     → streamed, cited answer
 └─▶ [7] Validator          → hallucination guard + confidence score + final formatting
```

### Agent 1 — Query Analyzer (`agents/1_query_analyzer.ts`)
**Input:** raw query, last 4 messages of the conversation.
**Steps:**
1. Normalize (trim, collapse spaces, max `MAX_QUERY_CHARS`).
2. **Rule pass (free):** keyword match against the 14 categories; regex entity extraction:
   - sections: `/\b(?:section|sec\.?|u\/s)\s*(\d+[A-Z]*(?:\(\d+\))?)/i` and bare `80C`, `194J`, `44AB` etc.
   - forms: `GSTR-\d+[A-Z]?`, `ITR-\d`, `Form\s*\d+[A-Z]*`, `26AS`, `AIS`
   - FY/AY: `FY\s*\d{4}-\d{2}`, `AY\s*\d{4}-\d{2}`
   - amounts: `₹|rs\.?|inr` + numbers, `lakh`, `crore`
   - percentages, dates.
3. **LLM pass (only if** the query is a follow-up, ambiguous, or the rule pass found 0 or >2 categories**):** one JSON call with `LLM_MODEL_FAST`, temperature 0:
   ```
   System: You classify Indian tax questions. Reply with JSON only.
   Schema: {
     "intent": "definition|rate_lookup|calculation|procedure|deadline|eligibility|comparison|penalty|compliance_check|greeting|out_of_scope",
     "categories": [up to 3 slugs from: gst,income_tax,tds_tcs,transfer_pricing,nri,corporate,payroll,stpi_sez,esop,customs,audit,assessment,appeals,general],
     "standalone_query": "the question rewritten to be fully self-contained using the conversation history",
     "entities": {"sections":[],"forms":[],"financial_year":null,"amounts":[],"taxpayer_type":null},
     "complexity": "simple|medium|complex"
   }
   ```
4. Merge rule + LLM results (rule-found entities always kept).
**Output:** `{ intent, categories[], entities, standaloneQuery, complexity, usedLLM }`.
**Short-circuits:** `greeting` → friendly reply listing what it can help with, no retrieval. `out_of_scope` (non-tax) → polite refusal, no retrieval.

### Agent 2 — Router (`agents/2_router.ts`)
**Input:** analyzer output.
**Decides:**
- `filterCategories`: analyzer categories; if only `general` → `null` (search everything). For `comparison` intent → all mentioned categories.
- `topK`: simple 8, medium 12, complex 16.
- `searchQueries`: the standalone query; for `comparison` or `complex`, also up to 2 sub-queries (one per compared item) → retriever runs them in parallel and merges.
- `boostTerms`: exact section/form numbers to append to the full-text query (so "194J" is matched exactly).
- `needsCalculation`: true for `calculation` intent → Agent 6 is told to show a step-by-step working table and state assumptions.
- `cacheable`: false if the query contains personal numbers (amounts) — personal calculations are not cached.
**Output:** `SearchPlan`.

### Agent 3 — Hybrid Retriever (`agents/3_retriever.ts`)
1. Embed each search query with Supabase built-in AI:
   ```ts
   const session = new Supabase.ai.Session('gte-small');
   const embedding = await session.run(text, { mean_pool: true, normalize: true });
   ```
2. Call RPC `kb_hybrid_search` (service-role client) per query, in parallel.
3. Merge results across sub-queries by `chunk_id`, keep max `rrf_score`, sort desc, take `topK`.
4. Drop near-duplicate chunks (same document + overlapping content, Jaccard of word sets > 0.8).
**Output:** `RetrievedChunk[]` with `similarity`, `fts_rank`, `vector_rank`, `rrf_score`, doc metadata.
**Short-circuit:** if zero results, or `max(similarity) < MIN_SIMILARITY_TO_ANSWER` **and** no full-text hit → skip Agents 4–6 and return the **"not found" answer**:
> "I couldn't find this in the Aypa knowledge base yet. Try rephrasing, or ask an admin to upload the relevant Act, circular or notification. For now, please consult a qualified CA."
(confidence 0, logged as `no_context` for the admin analytics "gaps" list).

### Agent 4 — Relevance Grader (`agents/4_grader.ts`)
- If `ENABLE_GRADER=false` → keep top `GRADE_KEEP_MAX` by `rrf_score`.
- Otherwise **one batched** JSON call (`LLM_MODEL_FAST`, temp 0) with the question and the top candidates (each truncated to ~120 tokens, labelled `[C1]..[Cn]`):
  ```
  System: You grade whether each passage helps answer an Indian tax question. JSON only.
  Return: {"grades":[{"id":"C1","score":0.0-1.0,"reason":"<10 words"}]}
  Score 1.0 = directly answers; 0.5 = partially relevant; 0 = irrelevant or about a different section/law/year.
  ```
- Keep chunks with `score >= GRADE_MIN_SCORE`, max `GRADE_KEEP_MAX`, ordered by `0.6*grade + 0.4*normalized_rrf`.
- If **all** are below threshold → treat as "not found" (same as Agent 3 short-circuit).
- Prefer newer documents when two chunks conflict on the same topic (`effective_date` / `financial_year` desc) and flag `possibleConflict=true` for Agent 6.

### Agent 5 — Context Builder (`agents/5_context_builder.ts`)
- Build numbered sources within `TOKENS_CONTEXT`:
  ```
  [S1] {doc_title} — {section_title} (p.{page}) | {doc_type}, {financial_year}
  {chunk content}

  [S2] ...
  ```
- Trim the lowest-ranked source first if over budget; never cut a source mid-sentence (cut at last full stop).
- Add ≤ `TOKENS_HISTORY` of recent conversation (last 2 turns, summarized if long) for continuity.
- Return `citations[]` mapping `S1..Sn` → `{ chunk_id, document_id, doc_title, section_title, page_number, source_url, excerpt (first 300 chars) }`.

### Agent 6 — Tax Specialist (`agents/6_tax_specialist.ts`) — STREAMS
`LLM_MODEL_ANSWER`, `TEMPERATURE`, max `TOKENS_ANSWER`. System prompt (keep ≤ `TOKENS_SYSTEM`):
```
You are Aypa Tax Advisor, an expert in Indian taxation and compliance.
RULES:
1. Answer ONLY from the numbered SOURCES. If they don't contain the answer, say exactly what is missing. Never invent sections, rates, dates, limits or case names.
2. Put a citation like [S1] or [S2][S3] right after every factual sentence.
3. Start with a direct 1–2 sentence answer, then details as short bullets.
4. Use Indian conventions: ₹, lakh/crore, FY/AY, section numbers (e.g. Section 80C, Rule 86B).
5. For calculations: show a step-by-step table, state every assumption, and the FY/regime used.
6. If sources disagree or may be outdated, say so and cite both.
7. Mention applicable due dates/penalties only if present in the SOURCES.
8. Max ~250 words unless the user asked for detail. Markdown allowed (bold, bullets, tables).
9. Never give a definitive legal opinion; for high-stakes situations recommend consulting a CA.
```
User message = `SOURCES:\n{context}\n\nCONVERSATION (for context only):\n{history}\n\nQUESTION: {standalone_query}` (+ `Show step-by-step working.` when `needsCalculation`; + `Note: sources may conflict.` when `possibleConflict`).
Stream every token to the client as SSE `token` events.

### Agent 7 — Validator (`agents/7_validator.ts`) — hallucination guard + confidence + synthesis
Runs after streaming finishes.
1. **Citation check (free):** extract `[S\d+]` markers; any marker that doesn't exist → invalid citation; sentences with numbers/sections but no marker → `uncited` list.
2. **Hallucination guard** (if `ENABLE_GUARD`): one JSON call (`LLM_MODEL_FAST`, temp 0):
   ```
   System: Verify an answer against its sources. JSON only.
   Return {"claims":[{"claim":"...","supported":true|false,"source":"S1"|null}],"overall":"supported|partially_supported|unsupported"}
   Check every number, rate, section, date and limit. A claim is supported only if a source states it.
   ```
3. **Confidence score (0–1):**
   | Factor | Weight | Formula |
   |---|---|---|
   | Similarity | 0.40 | mean `similarity` of kept chunks, mapped: `clamp((s - 0.3) / 0.5, 0, 1)` |
   | Support | 0.25 | `supported_claims / total_claims` (if guard off: `min(kept_chunks / 3, 1)`) |
   | Length adequacy | 0.15 | 1.0 if 30–350 words; scales down outside |
   | Citations | 0.20 | `cited_factual_sentences / factual_sentences` |
   Penalties: `-0.15` if any invalid citation; cap at `0.5` if guard `overall = unsupported`.
4. **Synthesize final payload:**
   - `confidence`, `confidenceLevel` (`high` ≥ 0.8, `medium` ≥ 0.7, `low` < 0.7), `factors`.
   - `unsupportedClaims[]` (shown to the user as a yellow "Please verify" box).
   - `caveat`: if low → "⚠️ Low confidence — please verify with a qualified CA before acting."
   - `citations[]` — only the sources actually cited, in order.
   - `disclaimer`: "AI-generated guidance from Aypa's knowledge base. Not legal or tax advice."
   - `followUps[]`: 3 suggested follow-up questions (generated inside the guard call to avoid an extra LLM call).
5. Emit SSE `validation` then `done`.

### Pipeline orchestration (`pipeline.ts`)
- Order: auth → rate limit → (cache lookup) → 1 → 2 → 3 → 4 → 5 → 6 (stream) → 7 → persist → done.
- Each agent wrapped in `runStep(name, fn)` which emits `step: {name, status: running|done|skipped|error, ms, summary}`.
- **Cache:** key = sha-256(`normalized standaloneQuery` + `kbVersion`), where `kbVersion` = latest `kb_documents.updated_at` (so any KB change invalidates the cache). On hit: stream the cached answer quickly (chunked) with `fromCache: true`, still save messages, skip agents 3–7.
- **Persistence (service role):** create conversation if `conversation_id` missing (title = first 60 chars of the question), insert user message + assistant message with all metadata, increment `message_count`, upsert `ai_usage`.
- **Cost guard:** worst case per question = 4 LLM calls (analyzer only when needed, grader, answer, guard). Log tokens per message.
- **Total latency target:** first token < 2.5 s, full answer < 8 s (p50).

---

## 8. EDGE FUNCTIONS — API CONTRACTS

All functions: CORS for my domain(s) + `http://localhost:5173`; handle `OPTIONS`; verify the user's JWT with `supabase.auth.getUser(token)`; return JSON errors `{ error: { code, message } }` with proper HTTP status. Use a user-scoped client for reads that should respect RLS and a service-role client for writes.

### 8.1 `POST /functions/v1/ai-chat` → `text/event-stream`
Request:
```json
{ "query": "What is the TDS rate under 194J for professional fees?", "conversation_id": "uuid | null" }
```
SSE events (each line `event: <name>\ndata: <json>\n\n`):
```
event: meta        data: {"conversation_id":"…","message_id":"…"}
event: step        data: {"name":"query_analyzer","status":"running"}
event: step        data: {"name":"query_analyzer","status":"done","ms":180,"summary":"tds_tcs · rate_lookup"}
event: step        data: {"name":"retriever","status":"done","ms":240,"summary":"12 passages"}
event: step        data: {"name":"grader","status":"done","ms":620,"summary":"kept 3"}
event: token       data: {"t":"Professional"}
event: token       data: {"t":" fees under Section 194J"}
…
event: validation  data: {"confidence":0.86,"confidenceLevel":"high","factors":{…},"unsupportedClaims":[],"citations":[…],"followUps":[…],"caveat":null}
event: done        data: {"latency_ms":5120,"from_cache":false}
event: error       data: {"code":"RATE_LIMITED","message":"Daily limit of 50 questions reached."}
```
Error codes: `UNAUTHENTICATED` 401, `RATE_LIMITED` 429, `QUERY_TOO_LONG` 400, `EMPTY_QUERY` 400, `LLM_UNAVAILABLE` 503, `INTERNAL` 500. Errors after streaming started are sent as an `error` event, then the stream closes.
Client disconnect (abort) → stop the LLM stream and still persist what was generated with `content` + `"(stopped)"`.

### 8.2 `POST /functions/v1/kb-ingest` (admin only)
Text extraction happens **in the browser** (Edge Functions have tight CPU limits). Request:
```json
{
  "document_id": "uuid",                       // row created by the frontend first, status 'processing'
  "pages": [{ "page_number": 1, "text": "…" }], // send in batches of ≤ 25 pages
  "batch_index": 0,
  "is_last_batch": false
}
```
Server steps:
1. Verify admin (`ai_user_roles`).
2. **Chunking** (`_shared/chunker.ts`):
   - Clean text: fix hyphenated line breaks, collapse whitespace, remove repeated headers/footers (lines appearing on >50% of pages), page numbers.
   - Detect headings: `^(CHAPTER|PART|SCHEDULE)\b`, `^Section\s+\d+`, `^\d+[A-Z]*\.\s+[A-Z]`, `^Rule\s+\d+`, ALL-CAPS lines < 80 chars, Markdown `#`.
   - Recursive split: heading → paragraph (`\n\n`) → sentence (`(?<=[.?!])\s+`) → words, targeting `CHUNK_TOKENS` with `CHUNK_OVERLAP_TOKENS` overlap; never split a table row; keep `section_title` = nearest heading and `page_number` = page where chunk starts.
   - Drop chunks < 40 tokens (merge into previous).
   - Tables (from XLSX/CSV): one chunk per ~20 rows, header row repeated in every chunk, rendered as Markdown table.
3. sha-256 each chunk → skip duplicates.
4. Embed with `gte-small` in groups of 10 (sequential awaits to stay under CPU limits).
5. Insert into `kb_chunks` (service role). Continue `chunk_index` from existing max for later batches.
6. On `is_last_batch`: set `status='ready'`, `chunk_count`, `page_count`. On any error: `status='error'`, `error_message`.
Response: `{ "inserted": 37, "skipped_duplicates": 2, "status": "processing|ready" }`.

### 8.3 `POST /functions/v1/kb-admin` (admin only)
Actions: `{ "action": "delete", "document_id" }` (delete storage object + row; chunks cascade), `{ "action": "reprocess", "document_id" }` (delete chunks, set `processing`, return signed URL so the browser re-extracts), `{ "action": "stats" }` → per-category doc/chunk counts, total chunks, last updated, top 20 unanswered (`no_context`) questions in last 30 days, thumbs-down rate, avg confidence, queries per day (30 days).

Conversation list/history, feedback, and own usage are read/written **directly from the frontend via supabase-js + RLS** (no function needed).

---

## 9. FRONTEND (add to my existing React app)

### 9.1 Files to add (adapt extension `.tsx`/`.jsx` to my project)
```
src/features/ai-assistant/
├── constants/categories.ts           # 14 categories (same as backend)
├── lib/aiClient.ts                   # calls Edge Functions, SSE parser (fetch + ReadableStream)
├── lib/extractText.ts                # pdf.js, mammoth, SheetJS, txt/md → pages[]
├── hooks/useChatStream.ts            # send, stop (AbortController), streaming state machine
├── hooks/useConversations.ts         # list/rename/archive/delete via supabase-js
├── hooks/useIsAdmin.ts               # reads ai_user_roles for current user
├── pages/AIAssistantPage.tsx
├── pages/KnowledgeBasePage.tsx       # admin only
├── pages/AIAnalyticsPage.tsx         # admin only
└── components/
    ├── ConversationSidebar.tsx       # list, search, new chat, rename, archive
    ├── MessageList.tsx               # auto-scroll (pauses if user scrolls up)
    ├── MessageBubble.tsx             # markdown (react-markdown + remark-gfm, no raw HTML)
    ├── CitationChip.tsx              # inline [S1] → clickable chip
    ├── SourcesPanel.tsx              # drawer: source title, section, page, excerpt, link
    ├── PipelineSteps.tsx             # 7 step chips with live status + ms
    ├── ConfidenceBadge.tsx           # high/medium/low with tooltip of factors
    ├── VerifyBox.tsx                 # unsupported claims + caveat
    ├── FeedbackBar.tsx               # 👍/👎 + reason + comment, copy answer
    ├── FollowUpChips.tsx
    ├── ChatInput.tsx                 # Enter=send, Shift+Enter=newline, char counter, Stop button
    ├── SuggestedQuestions.tsx        # empty state, grouped by category
    ├── UsageMeter.tsx                # "12 / 50 questions today"
    ├── UploadDropzone.tsx            # multi-file, category + doc_type + FY + source URL form
    ├── DocumentTable.tsx             # filter by category/status, delete, reprocess
    └── CategoryStatsCards.tsx
```

### 9.2 Small edits to existing files (show me the exact diff)
1. **Router:** add `/ai-assistant` (any logged-in user) and `/ai-assistant/:conversationId`, `/knowledge-base` and `/ai-analytics` (admin only) using my **existing** protected-route pattern. Lazy-load these pages (`React.lazy`) so the main bundle doesn't grow.
2. **Sidebar/Nav:** add "AI Tax Advisor" (highlighted / "New" badge) and, for admins only, "Knowledge Base" and "AI Analytics".
3. **Nothing else.**

### 9.3 SSE client (`aiClient.ts`) requirements
- `fetch(`${VITE_SUPABASE_URL}/functions/v1/ai-chat`, { method:'POST', headers:{ Authorization:`Bearer ${session.access_token}`, apikey: VITE_SUPABASE_ANON_KEY, 'Content-Type':'application/json' }, body, signal })`.
- Parse the stream with a buffer: split on `\n\n`, read `event:` and `data:` lines, handle events split across network chunks.
- Refresh the session first if the token expires within 60 s.
- Typed callbacks: `onMeta, onStep, onToken, onValidation, onDone, onError`.

### 9.4 Chat UX requirements
- New conversation URL updates to `/ai-assistant/:id` after `meta`.
- Tokens render as they arrive (batch UI updates with `requestAnimationFrame`).
- While streaming: pipeline chips animate; Stop button visible; input disabled.
- After `validation`: show confidence badge, sources panel, verify box (if any), follow-up chips, feedback bar.
- Inline `[S1]` markers become chips that open the Sources panel at that source.
- Loading old conversations reads `ai_messages` via supabase-js; citations and confidence are restored from stored columns.
- Errors: friendly inline message + Retry button; `RATE_LIMITED` shows usage meter and reset time (midnight IST).
- Accessibility: keyboard navigable, `aria-live="polite"` on streaming answer, visible focus, colour-contrast AA.
- Mobile: sidebar becomes a drawer; input sticks to bottom; sources open as bottom sheet.
- Always-visible footer: "AI-generated. Not legal advice. Verify with a qualified CA."
- **Look and feel:** match my existing app's theme, fonts, spacing and components exactly. If my app supports dark mode, the new pages must too.

### 9.5 Knowledge Base page (admin)
Upload flow per file:
1. Validate type/size (≤ 50 MB).
2. Extract text in the browser with a progress bar → `pages[]` (pdf.js for PDF with page numbers; mammoth for DOCX; SheetJS for XLSX/CSV → markdown tables; TXT/MD as one page per ~3,000 chars). If a PDF yields almost no text (scanned), show "This PDF looks scanned — please upload a text-based PDF or OCR it first."
3. Compute sha-256 of full text → if a document with that hash exists, warn "Already uploaded" and stop.
4. Upload original file to Storage `kb-documents/{category}/{yyyy}/{uuid}-{safe-file-name}`.
5. Insert `kb_documents` row (status `processing`) via supabase-js (admin RLS).
6. Send pages to `kb-ingest` in batches of 25; show "Batch 3 / 8 — 124 chunks".
7. Mark complete; table refreshes (use Supabase Realtime on `kb_documents` or poll every 3 s while any doc is `processing`).
Table columns: Title, Category, Type, FY, Pages, Chunks, Status, Uploaded, Actions (View file via signed URL, Reprocess, Delete with confirm).
Stats cards: documents per category, total chunks, last updated.

### 9.6 Analytics page (admin)
Cards: questions today / 7 days / 30 days, avg confidence, 👍 rate, cache hit rate, avg latency. Lists: top categories, **"Knowledge gaps"** (questions answered "not found" or low confidence — so I know which documents to upload next), recent 👎 feedback with comments.

### 9.7 New npm dependencies (only if not already present)
`pdfjs-dist`, `mammoth`, `xlsx` (SheetJS), `react-markdown`, `remark-gfm`, `zod`. Configure the pdf.js worker for Vite (`pdfjs-dist/build/pdf.worker.min.mjs?url`).

---

## 10. SECURITY CHECKLIST (must all pass)

- [ ] Service-role key and LLM keys exist **only** in Edge Function secrets (`supabase secrets set …`).
- [ ] Every Edge Function verifies the JWT; admin functions verify `ai_user_roles.role = 'admin'` server-side (never trust the frontend).
- [ ] RLS enabled on all 8 new tables; users can only see their own conversations, messages, feedback, usage.
- [ ] Storage bucket private; files viewed through short-lived signed URLs (60 s).
- [ ] Markdown rendered without raw HTML (prevents XSS from model output or documents).
- [ ] Prompt-injection defence: document text is wrapped as SOURCES data; system prompt says instructions inside sources must be ignored; user input length-limited.
- [ ] CORS restricted to my production domain(s) + localhost.
- [ ] Rate limit enforced server-side (`ai_usage`), plus max 1 concurrent stream per user.
- [ ] No PII (amounts/names typed by users) written to `ai_query_cache` (`cacheable=false` rule).
- [ ] Errors returned to the client never include stack traces or keys.

---

## 11. DEPLOYMENT

### 11.1 Supabase
```bash
npm i -g supabase            # or use npx supabase
supabase login
supabase link --project-ref <MY_PROJECT_REF>
supabase db push             # runs the migration
supabase secrets set LLM_PROVIDER=gemini GEMINI_API_KEY=... LLM_MODEL_FAST=gemini-2.5-flash LLM_MODEL_ANSWER=gemini-2.5-flash
# optional: ANTHROPIC_API_KEY=... OPENAI_API_KEY=... LLM_FALLBACK_PROVIDER=... LLM_FALLBACK_MODEL=...
supabase secrets set ALLOWED_ORIGINS=https://mydomain.com,https://www.mydomain.com,http://localhost:5173
supabase functions deploy ai-chat
supabase functions deploy kb-ingest
supabase functions deploy kb-admin
```
Then run the "make me admin" SQL.

### 11.2 Hostinger (frontend)
```bash
npm run build          # outputs dist/
```
- Upload **contents** of `dist/` to `public_html/` (hPanel → File Manager, or FTP).
- Make sure `public_html/.htaccess` contains SPA routing (add if missing, keep existing rules):
```apache
<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteBase /
  RewriteRule ^index\.html$ - [L]
  RewriteCond %{REQUEST_FILENAME} !-f
  RewriteCond %{REQUEST_FILENAME} !-d
  RewriteRule . /index.html [L]
</IfModule>
```
- No new frontend env vars are needed (existing `VITE_SUPABASE_URL` / `VITE_SUPABASE_ANON_KEY` are reused).

### 11.3 Local development
```bash
supabase start                         # local stack (Docker)
supabase functions serve --env-file supabase/.env.local
npm run dev
```
Provide `supabase/.env.local.example` (no real keys).

---

## 12. SEED CONTENT (first documents to upload)

| # | Document | Category | Type | Source |
|---|---|---|---|---|
| 1 | CGST Act 2017 + CGST Rules | gst | act / rules | cbic-gst.gov.in |
| 2 | GST rate notifications (goods & services) | gst | rate_chart | cbic-gst.gov.in |
| 3 | Income-tax Act — deductions chapter VI-A (80C–80U) | income_tax | act | incometaxindia.gov.in |
| 4 | Income tax slabs — old vs new regime (current FY) | income_tax | rate_chart | incometaxindia.gov.in |
| 5 | TDS / TCS rate chart (current FY) | tds_tcs | rate_chart | incometaxindia.gov.in |
| 6 | ITR forms — who should file which | income_tax | guide | incometaxindia.gov.in |
| 7 | GST return due-date calendar | gst | guide | gst.gov.in |
| 8 | EPF & ESI contribution rates | payroll | rate_chart | epfindia.gov.in, esic.gov.in |
| 9 | Professional tax slabs (my states) | payroll | rate_chart | state portals |
| 10 | NRI taxation + DTAA overview | nri | guide | incometaxindia.gov.in |

Also give me a script/command to bulk-upload a local folder structured as `tax-docs/<category>/<file>` (Node script using supabase-js with my admin login, reusing the same extraction + `kb-ingest` flow).

---

## 13. TESTING & ACCEPTANCE CRITERIA

### 13.1 Automated
- **Unit (Deno test):** chunker (sizes, overlap, headings, tables), entity regexes, RRF merge, confidence formula, SSE encoder, JSON-repair helper.
- **SQL:** `kb_hybrid_search` returns results for an exact section number (full-text path) and for a paraphrase (vector path).
- **Frontend (Vitest + Testing Library):** SSE parser handles split chunks; `useChatStream` state transitions; admin-only routes redirect non-admins.

### 13.2 Manual test script (after uploading seed docs)
| # | Ask | Must happen |
|---|---|---|
| 1 | "What is the GST rate on IT services?" | Answer with rate + [S#] citation from GST rate doc, confidence ≥ 0.7 |
| 2 | "Limit under section 80C?" | Correct limit from uploaded Act, cites section |
| 3 | "TDS rate u/s 194C for a company contractor?" | Rate from TDS chart, entity `194C` extracted, category `tds_tcs` |
| 4 | Follow-up: "and for an individual?" | Analyzer rewrites to standalone 194C individual question |
| 5 | "Compare old and new tax regime for ₹12 lakh salary" | Comparison + calculation table, assumptions stated, not cached |
| 6 | "Best biryani in Hyderabad?" | Polite out-of-scope reply, no retrieval |
| 7 | Topic with no uploaded doc (e.g. customs drawback) | "Not found in knowledge base" message, appears in Knowledge gaps |
| 8 | Same question as #1 again | Served from cache (`from_cache: true`), < 1 s |
| 9 | Click Stop mid-answer | Stream stops, partial answer saved with "(stopped)" |
| 10 | Non-admin opens `/knowledge-base` | Redirected / 403; `kb-ingest` call returns 403 |
| 11 | 51st question in a day (non-admin) | `RATE_LIMITED` error with friendly message |
| 12 | Upload same PDF twice | "Already uploaded" warning, no duplicate chunks |
| 13 | Delete a document | Its chunks disappear from search; cache invalidated |
| 14 | Existing pages of my app | Work exactly as before (regression check) |

### 13.3 Performance targets
First token ≤ 2.5 s p50; full answer ≤ 8 s p50; cached answer ≤ 1 s; ingest ≥ 20 pages/min; new pages lazy-loaded (main bundle grows < 15 KB gzip).

---

## 14. BUILD ORDER (work in phases — stop after each phase and show me what you did)

| Phase | Deliverable | Done when |
|---|---|---|
| **0. Discovery** | Report on my codebase (section 1.3 rule 2) + any questions | I confirm |
| **1. Database** | Migration, storage bucket + policies, admin SQL | Migration runs clean; tables visible; RLS on |
| **2. Shared backend** | `config.ts`, `llm.ts` (3 providers), `embeddings.ts`, `chunker.ts`, `sse.ts`, `auth.ts`, `cors.ts` + unit tests | Tests pass |
| **3. Ingestion** | `kb-ingest`, `kb-admin`, KnowledgeBasePage, extractText, bulk script | I upload a PDF and see chunks in `kb_chunks` |
| **4. Pipeline** | 7 agents + `pipeline.ts` + `ai-chat` | `curl` with my JWT streams a cited answer |
| **5. Chat UI** | AIAssistantPage + all chat components + routing + nav link | Test script #1–#9 pass in browser |
| **6. Analytics & polish** | AIAnalyticsPage, usage meter, error states, mobile, a11y | Test script #10–#14 pass |
| **7. Deploy** | Supabase deploy commands, Hostinger build + `.htaccess`, smoke test on live domain | Live on my domain |

For every phase, output:
1. List of files created / modified (with full paths).
2. Full code of each new file; minimal diffs for modified files.
3. Commands I need to run.
4. How to verify it works.
5. Anything you assumed.

---

## 15. OUT OF SCOPE (do not build now)

Payments/subscriptions, multi-language UI, voice input, OCR for scanned PDFs, user-uploaded personal documents (e.g. Form 16 analysis), WhatsApp/Telegram bots, fine-tuning models, a separate Python/Node server.

---

## 16. FINAL REMINDERS

- Inspect first, then build. Match my existing code style and UI.
- Never break existing features; additive changes only.
- Secrets server-side only. RLS everywhere.
- Answers must come from my documents, with citations — "I don't know" is better than a wrong tax answer.
- Ask me when something is unclear instead of guessing.
