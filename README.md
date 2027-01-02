# AI-to-Production Playbook

**Practical field notes on reviewing AI-generated code and operating reliable, cost-controlled serverless systems.**

Written by **Nuttawut Suratin (Boom)** — Cloud & Applied AI Engineer and founder of [StudioFlow Cloud](https://studioflowcloud.com) · [nuttawut.com](https://nuttawut.com).

---

## Articles

| # | Title | Languages | Core Focus |
| :---: | :--- | :---: | :--- |
| **01** | **From Photographer to Solo AI SaaS Builder: 3 Production Lessons & How I Reject Risky AI Output** | [EN](./articles/01-three-lessons-shipping-commercial-ai-saas.md) · [TH](./articles/01-three-lessons-shipping-commercial-ai-saas.th.md) | SQL review & rejection example, D1 caching vs indexing, estimated GCP FinOps tradeoffs |
| **02** | **Why Row-Count Checks Miss Silent Data Corruption (`[A, B] -> [A, C]`)** | [EN](./articles/02-why-row-count-checks-miss-silent-data-corruption.md) · [TH](./articles/02-why-row-count-checks-miss-silent-data-corruption.th.md) | Equal-count swap blind spots, tracked row-key & column invariants (`v1.1.0`), hashed snapshots |
| **03** | **The 5-Minute AI Diff Review: 6 Red Flags I Always Reject Before Merging** | [EN](./articles/03-five-minute-ai-diff-review-six-red-flags.md) · [TH](./articles/03-five-minute-ai-diff-review-six-red-flags.th.md) | Destructive SQL, silent fallbacks, unbounded queries, N+1 loops, broad wipes, fake tests |

---

## Companion Public Repositories

- **[d1-zero-downtime-guard](https://github.com/nuttawut-suratin/d1-zero-downtime-guard)** — Zero-dependency MIT CLI (`v1.1.0`) that flags selected risky SQL patterns, detects net row-count decreases, and verifies tracked row keys/column invariants.
- **[case-study-d1-98pct-read-reduction](https://github.com/nuttawut-suratin/case-study-d1-98pct-read-reduction)** — Architecture case study: cutting Cloudflare D1 rows read by `~98%` (`-97.97%`).
- **[case-study-gcp-cost-optimization](https://github.com/nuttawut-suratin/case-study-gcp-cost-optimization)** — FinOps case study: cutting estimated monthly GCP costs by `~50%` (Base-100 Index `100 → ~45`).
- **[GitHub Profile](https://github.com/nuttawut-suratin)** — Overview of engineering focus and availability for full-time Cloud & Applied AI roles.

---

## Security & IP Notice

All articles share **generic engineering discipline and synthetic examples only**. Core business source code, product-specific workflows, raw invoices, credentials, and customer data remain strictly private.

License: [All Rights Reserved](./LICENSE)
