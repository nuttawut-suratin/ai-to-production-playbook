[English](./02-why-row-count-checks-miss-silent-data-corruption.md) | [ภาษาไทย](./02-why-row-count-checks-miss-silent-data-corruption.th.md)

# Why Row-Count Checks Miss Silent Data Corruption (`[A, B] -> [A, C]`)

A common first safety check after a database migration is simple: **check that the table did not shrink.**

If `user_profiles` had `2` rows before deployment and `2` rows after deployment, the check turns green. That catches mass deletions — such as an accidental `DROP TABLE` or an unbounded `DELETE` — but it creates a dangerous blind spot for **silent data corruption**.

When I shipped `v1.0.0` of **[d1-zero-downtime-guard](https://github.com/nuttawut-suratin/d1-zero-downtime-guard)**, I documented that exact limitation explicitly. In `v1.1.0`, I added targeted **tracked row-key and column invariant checks** to close the gap for critical rows without pretending to scan an entire database.

---

```mermaid
flowchart LR
    A["Pre-Deploy Snapshot"] --> B["Migration / Deploy"]
    B --> C["Check 1: Net Row Count (2 == 2 PASS)"]
    B --> D["Check 2: Tracked Invariants (MISSING_ROW_KEY + COLUMN_CHANGED FAIL)"]
    C --> E["Block or Investigate"]
    D --> E
```

---

## 1. The Blind Spot in `v1.0.0` (Honest Self-Audit)

Row-count parity (`afterCount >= beforeCount`) only answers one question: *"Is the total number of rows at least as high as before?"*

It **passes** even when critical data is silently broken in two common ways during buggy upserts, migrations, or backfills:

1. **Equal-count row substitution (`[A, B] -> [A, C]`):** Row `B` is deleted and an unrelated row `C` is inserted. Total count is still `2`, so a count-only check reports `PASS`.
2. **Silent column reset:** Row `A` still exists, so total count is still `2`, yet an omitted column (for example, `plan_tier`) was silently overwritten from `"pro"` back to a default value like `"free"`.

Calling a count-only check "zero data loss" would be misleading. Good engineering starts by naming what a guardrail **cannot** see — and then adding the smallest targeted check that covers the real risk.

---

## 2. A Synthetic Example (`[A, B] -> [A, C]` + Column Reset)

The repository ships with a 100% synthetic fixture (`user_profiles`, keys `u-demo-1` and `u-demo-2`) representing two active paid accounts before deployment:

- **Before (`examples/invariants-before.json`):**
  - `u-demo-1`: `{ plan_tier: "pro", status: "active" }`
  - `u-demo-2`: `{ plan_tier: "pro", status: "active" }`
  - Net row count: **`2`**

- **After (`examples/invariants-after-substitution.json`):**
  - `u-demo-1`: `{ plan_tier: "free", status: "active" }` *(silent column reset)*
  - `u-demo-3`: `{ plan_tier: "pro", status: "active" }` *(`u-demo-2` replaced by `u-demo-3`)*
  - Net row count: **`2`** *(count-only `verify` still passes!)*

---

## 3. Reproducible CLI Check (`d1-zero-downtime-guard v1.1.0`)

You can reproduce the failure locally with zero runtime dependencies and Node.js `>= 18`:

```bash
node bin/d1-guard.mjs check-invariants \
  --before examples/invariants-before.json \
  --after examples/invariants-after-substitution.json
```

Output (exit code **`1`**):

```text
[COLUMN_CHANGED] user_profiles key="u-demo-1" col="plan_tier": "pro" -> "free"
[MISSING_ROW_KEY] user_profiles key="u-demo-2" — tracked row missing

FAIL: 1 table(s), 2 tracked row(s) checked, 2 violation(s).
```

Extra newly inserted rows (for example, a new signup `u-demo-9` added during deployment) are **allowed** and do not trigger false failures — the check only enforces that previously tracked keys remain present and their configured columns match.

---

## 4. Privacy-by-Design & Safe Identifier Handling

When teams run invariant checks inside CI/CD, storing raw production values inside JSON artifacts creates unnecessary data exposure risk. Two lightweight safeguards keep the utility practical:

- **Hashed snapshots (`--hash`):** Uses Node's built-in `node:crypto` to store deterministic `sha256:<hex>` digests instead of plaintext column values. Post-deploy raw values are hashed on the fly before comparison, so diffs catch changes without leaking field values into CI logs or snapshot files.
- **Strict identifier validation:** Every table, key-column, and tracked column name is validated against `^[A-Za-z_][A-Za-z0-9_]*$`, and string key literals are safely escaped without shell interpolation before passing queries to Wrangler via argument arrays.

---

## 5. Honest Scope Boundaries

`d1-zero-downtime-guard v1.1.0` is a **targeted pre/post-deploy guardrail**, not a proof of total database integrity:

- `check-invariants` verifies **only** the explicit tracked row keys and columns configured in the snapshot.
- It does **not** verify untracked rows, full table contents, query latency, or ongoing uptime.
- Always pair it with `EXPLAIN QUERY PLAN` review for changed queries, automated tests on synthetic data, and verified backups stored outside the live database.

---

**Author:** Nuttawut Suratin (Boom) — [nuttawut.com](https://nuttawut.com) · [GitHub Profile](https://github.com/nuttawut-suratin)

<sub>Notice: All examples in this article are synthetic. Core application source code, internal schemas, and product-specific workflows remain strictly private. License: All Rights Reserved.</sub>
