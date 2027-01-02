[English](./03-five-minute-ai-diff-review-six-red-flags.md) | [ภาษาไทย](./03-five-minute-ai-diff-review-six-red-flags.th.md)

# The 5-Minute AI Diff Review: 6 Red Flags I Always Reject Before Merging

AI coding tools make it effortless to generate a large pull request in minutes. The bottleneck is no longer writing code — it is **spotting subtle, production-breaking shortcuts hidden inside clean-looking diffs.**

Before merging any AI-generated change into a live web app, I run a fast **5-minute diff review** focused on 6 repeatable red flags. Every snippet below is **100% synthetic** and safe to adopt as a review habit in any JavaScript/TypeScript + SQL project.

---

```mermaid
flowchart LR
    A["AI Diff"] --> B["1. Destructive SQL & Overwrites"]
    B --> C["2. Silent Fallbacks & Swallowed Errors"]
    C --> D["3. Unbounded Queries & 4. N+1 Loops"]
    D --> E["5. Broad State Wipes & 6. Fake Tests"]
    E --> F["Merge or Reject"]
```

---

## Red Flag 1 — Destructive SQL Shortcuts

**Why AI writes it:** Replacing a row or clearing a table with one short statement passes the immediate prompt with minimal code.

**Rejected:**

```sql
INSERT OR REPLACE INTO user_profiles (user_id, display_name)
VALUES ('u-demo-1', 'Updated Name');
```

**Approved:**

```sql
INSERT INTO user_profiles (user_id, display_name)
VALUES ('u-demo-1', 'Updated Name')
ON CONFLICT(user_id) DO UPDATE SET
  display_name = excluded.display_name;
```

**Quick check:** Scan migrations with **[d1-zero-downtime-guard](https://github.com/nuttawut-suratin/d1-zero-downtime-guard)** (`scan-sql`) and reject `DROP`, `TRUNCATE`, unbounded `DELETE`, and `INSERT OR REPLACE` on persistent tables.

---

## Red Flag 2 — Silent Fallbacks & Swallowed Errors

**Why AI writes it:** Empty `catch` blocks and optimistic defaults hide runtime failures during quick testing.

**Rejected:**

```js
let planTier = "free";
try {
  const row = await getProfile(db, "u-demo-1");
  planTier = row?.plan_tier ?? "free";
} catch {
  // silently keep default and write it back!
}
await saveProfileField(db, "u-demo-1", { plan_tier: planTier });
```

**Approved:**

```js
const row = await getProfile(db, "u-demo-1");
if (!row) {
  throw new Error("Profile not found; refusing to overwrite plan_tier.");
}
await saveProfileField(db, "u-demo-1", { plan_tier: row.plan_tier });
```

**Quick check:** Never swallow database/API errors silently, and never persist a fallback default back into a source-of-truth column.

---

## Red Flag 3 — Unbounded Queries & Missing Limits

**Why AI writes it:** On a 10-row seed database, `SELECT *` feels instant and returns everything the UI needs.

**Rejected:**

```sql
SELECT * FROM activity_events ORDER BY created_at DESC;
```

**Approved:**

```sql
SELECT event_id, event_type, created_at
FROM activity_events
WHERE user_id = ?
ORDER BY created_at DESC
LIMIT 50;
```

**Quick check:** Select only needed columns, filter on an indexed column, enforce an explicit `LIMIT`, and inspect `EXPLAIN QUERY PLAN` on synthetic data.

---

## Red Flag 4 — Sequential `await` N+1 Loops

**Why AI writes it:** Looping over IDs with `await` reads linearly and passes small unit tests without revealing latency multipliers.

**Rejected:**

```js
const items = [];
for (const id of demoIds) {
  items.push(await fetchItemById(db, id));
}
```

**Approved:**

```js
const placeholders = demoIds.map(() => "?").join(", ");
const items = demoIds.length
  ? await db.all(`SELECT item_id, title FROM demo_items WHERE item_id IN (${placeholders})`, demoIds)
  : [];
```

**Quick check:** Whenever you see `await` inside a `for` loop, ask whether a single batched query or bounded concurrency (`Promise.all` in chunks) replaces N round trips with 1.

---

## Red Flag 5 — Over-Broad Client or Cache State Wipes

**Why AI writes it:** On error or sign-out, wiping the entire browser storage store or flushing a whole cache namespace guarantees a "clean slate" in one line.

**Rejected:**

```js
// Wiping the entire browser storage store on logout destroys unrelated user preferences
// (theme, language, saved drafts, accessibility settings)
function handleLogout(storage) {
  wipeAllStorageKeys(storage);
}
```

**Approved:**

```js
function handleLogout(storage) {
  storage.removeItem("demo_session");
  storage.removeItem("demo_csrf_token");
}
```

**Quick check:** Invalidate only the exact keys owned by the current feature or session — never wipe shared browser storage or global cache namespaces.

---

## Red Flag 6 — Tautological or Over-Mocked Tests

**Why AI writes it:** Mocking the function or database behavior under test guarantees green checkmarks without proving real behavior.

**Rejected:**

```js
test("preserves plan_tier on upsert", async () => {
  const mockUpsert = async () => ({ user_id: "u-demo-1", plan_tier: "pro" });
  const result = await mockUpsert();
  assert.equal(result.plan_tier, "pro"); // tests the mock, not the query!
});
```

**Approved:**

```js
test("preserves omitted columns and catches [A, B] -> [A, C] swap", async () => {
  // Run against a real in-memory SQLite instance or synthetic fixture
  const after = runSyntheticMigration(seedRows);
  assert.equal(after["u-demo-1"].plan_tier, "pro");
  assert.equal(checkInvariants(seedRows, after).passed, true);
});
```

**Quick check:** Ask one question: *"If I broke the real implementation on purpose, would this test actually fail?"*

---

## Copyable 5-Minute Pre-Merge Checklist

- [ ] **No destructive SQL shortcuts** (`DROP`, `TRUNCATE`, unbounded `DELETE`, `INSERT OR REPLACE` on persistent data).
- [ ] **No swallowed errors or persisted fallback defaults** overwriting real user state.
- [ ] **No unbounded `SELECT *` queries** missing indexed `WHERE` filters or explicit `LIMIT`.
- [ ] **No sequential `await` N+1 loops** hitting databases or external APIs per row.
- [ ] **No broad storage/cache wipes** — remove only feature-specific keys.
- [ ] **No tautological mock tests** — assertions fail when real behavior breaks.

---

**Author:** Nuttawut Suratin (Boom) — [nuttawut.com](https://nuttawut.com) · [GitHub Profile](https://github.com/nuttawut-suratin)

<sub>Notice: All examples in this article are 100% synthetic. Core application source code, internal schemas, and product-specific workflows remain strictly private. License: All Rights Reserved.</sub>
