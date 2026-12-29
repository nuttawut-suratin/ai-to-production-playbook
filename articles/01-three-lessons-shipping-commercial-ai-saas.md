[English](./01-three-lessons-shipping-commercial-ai-saas.md) | [ภาษาไทย](./01-three-lessons-shipping-commercial-ai-saas.th.md)

# From Photographer to Solo AI SaaS Builder: 3 Production Lessons & How I Reject Risky AI Output

Anyone can generate a working demo with AI in an afternoon.

The real engineering work begins after launch: **reviewing AI output skeptically, protecting live customer data, measuring database scan behavior accurately, and managing cloud cost tradeoffs.**

I am a former photographer (**BOOM STUDIOs**). Using an AI-first engineering process, I designed, launched, and operate **StudioFlow Cloud** (a multi-product serverless SaaS platform on 16 Cloudflare Workers). **Launched in two months. Peak daily traffic reached 685K requests.**

Below are 3 practical lessons — including a concrete synthetic example of how I inspect, reject, and verify AI-generated SQL before it ever touches live users.

---

```mermaid
flowchart LR
    A["AI Draft"] --> B["Review & Reject Risky Output"]
    B --> C["Gate 1: Migration & Row Checks"]
    C --> D["Gate 2: Cache & Index Discipline"]
    D --> E["Gate 3: Cloud FinOps & Tradeoffs"]
    E --> F["Production Release"]
```

---

## Lesson 1 — Review & Reject Risky AI SQL (Synthetic Example)

AI coding tools optimize for passing the immediate prompt, not for protecting existing columns or historical rows. A classic example is `INSERT OR REPLACE`:

### Synthetic AI Proposal *(Rejected)*

```sql
-- AI proposed updating a user's display name like this:
INSERT OR REPLACE INTO user_profiles (user_id, display_name)
VALUES ('u-demo-1', 'Updated Name');
```

### Rejection Criteria
- **Why rejected:** On SQLite/D1, `INSERT OR REPLACE` deletes the existing row before inserting the new one. Any omitted columns (such as `plan_tier`, `created_at`, or `role`) are silently reset/lost, and `ON DELETE CASCADE` rules can wipe related child rows.

### Revised Additive Query *(Approved After Verification)*

```sql
INSERT INTO user_profiles (user_id, display_name)
VALUES ('u-demo-1', 'Updated Name')
ON CONFLICT(user_id) DO UPDATE SET
  display_name = excluded.display_name;
```

### Verification After Fix
1. Run **[d1-zero-downtime-guard](https://github.com/nuttawut-suratin/d1-zero-downtime-guard)** (`scan-sql`) → **exit `0`** (`NO_INSERT_OR_REPLACE` cleared).
2. Run a synthetic test asserting that `plan_tier` and `created_at` remain unchanged after the upsert.
3. Understand the tool's boundary: `d1-zero-downtime-guard` **flags selected risky SQL patterns and detects net row-count decreases or missing tracked tables** — it does **not** verify row identity, column contents, or uptime. Pair it with invariant tests for critical entities.

---

## Lesson 2 — Separate Caching, Indexing, and Row Width on D1

On Cloudflare D1, billed **`rows_read`** depends on **rows scanned**, not bytes returned. Each lever solves a different problem:

1. **Edge/KV Caching** reduces **total query volume** reaching D1.
2. **Selective Indexes (`SEARCH ... USING INDEX`)** reduce **rows scanned per query**.
3. **Hot/Cold Table Separation** reduces **row byte size and cache serialization overhead** *(shrinking row width alone does not cut billed `rows_read` without fewer scanned rows).*

**Measured impact (matched pre/post observation windows):**
- D1 rows read/day: **`2,292.4M → 46.5M`** (**`-97.97%`**)
- Average rows read/query: **`1,278 → 42`** (**`-96.71%`**)

Full sanitized breakdown + synthetic `EXPLAIN QUERY PLAN` check:
- **[case-study-d1-98pct-read-reduction](https://github.com/nuttawut-suratin/case-study-d1-98pct-read-reduction)**

---

## Lesson 3 — Control Hidden Cloud Costs & Document Tradeoffs

Small-to-medium SaaS deployments often accumulate avoidable cloud spend from **default Ops Agent telemetry ingestion** and **Tier 2 Cloud Run region pricing**.

By trimming noisy `INFO`/`DEBUG` telemetry (while keeping `WARNING`/`ERROR`/`CRITICAL` alerts) and migrating Cloud Run side-by-side to a **Tier 1** region (`--min-instances=0`, bounded `--max-instances`, `--cpu-throttling`), our **estimated GCP-only monthly cost index** dropped from **`100 → ~45`** (`~50%` estimated reduction; zero planned downtime).

**Tradeoffs considered explicitly:**
- `--min-instances=0` introduces cold-start latency on idle services.
- Aggressive log exclusions reduce diagnostic detail for rare incidents.
- **Budget alerts notify only** — they do not hard-cap spend automatically.

Full FinOps write-up & reusable checklist:
- **[case-study-gcp-cost-optimization](https://github.com/nuttawut-suratin/case-study-gcp-cost-optimization)**

---

## 5-Point Pre-Ship Checklist

- [ ] **Inspect AI diffs critically:** Reject destructive SQL shortcuts (`DROP`, `TRUNCATE`, unbounded `DELETE`, `INSERT OR REPLACE`).
- [ ] **Verify row counts AND invariants:** Net count parity alone cannot detect `A,B → A,C` replacements.
- [ ] **Verify query plans locally:** Run `EXPLAIN QUERY PLAN` on synthetic data to confirm `SEARCH ... USING INDEX`.
- [ ] **Document cloud cost tradeoffs:** Balance cold starts, log retention, and notification-only budget alerts.
- [ ] **Keep private IP private:** Never expose core business code, credentials, raw invoices, or customer data publicly.

---

**Author:** Nuttawut Suratin (Boom) — [nuttawut.com](https://nuttawut.com) · [GitHub Profile](https://github.com/nuttawut-suratin)

<sub>Notice: Core application source code and product-specific workflows remain strictly private. This article shares generic engineering lessons and synthetic examples only.</sub>
