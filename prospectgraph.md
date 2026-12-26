# ProspectGraph — Evidence-First Lead Discovery *(Private Repository)*

> **Note:** ProspectGraph is a standalone **TypeScript / Zod / PostgreSQL / MCP** commercial-intelligence engine. It is **completely separate** from Brain Bridge (my desktop multi-agent workflow tool). Source stays private to protect workflows and evaluation corpora; all client and third-party names are anonymized.

## Blind Real-World Validation

When run cold against the public web with **no pre-seeded customer list**, ProspectGraph independently rediscovered **most of a real client's existing customers** organically from web discovery — validating real commercial signal recall before we ran the frozen 35-seed regression suites below.

![ProspectGraph Offline Evaluation & Blind Client-Match Results](linkedin/01_validation_metrics.png)

## Evidence-First Workflow (Not Scraped Guesses)

Every record must pass a strict lineage before entering the verified commercial graph:

![How ProspectGraph Tracks Evidence](linkedin/02_architecture_flow.png)

## Measured Benchmark Summary (35-Seed Frozen Corpus)

| Metric | Baseline | After Remediation | Notes |
| :--- | :---: | :---: | :--- |
| Verified people (unique accounts) | `19%` | **`54%`** | Overnight dual-agent post-R4 (`10fb2a4` → `a26c950`) |
| Verified decision makers | `19%` | **`38%`** | Status-gated `CURRENT` operating edges |
| Verified commercial person | `7%` | **`42%`** | Policy `v0.2` |
| Contact-path coverage (rows) | `81%` | **`90%`** | Deduplicated usable channels |
| READY accounts (audit-PASS) | `17%` | **`24%`** | `10/10` mechanical audit PASS |
| Backup coverage (rows) | `29%` | **`75%`** | Org-channel backup tracking |
| Arabic positive name matrix | — | **`69/69 (100%)`** | Zero regressions on attested EN/AR names |
| Semantic fake-person violations | — | **`0 / 8`** | Zero leaked UI labels / CTAs / headings |
| Automated checks | `983` | **`1,610 unit`** | `+ 64 integration + 94 offline evals` |

- **Interfaces:** Exposes **9 `prospect.*` MCP tools** over stdio JSON-RPC 2.0 with deterministic offline fixtures.
- **Honest failure states:** `AUTH_REQUIRED`, `CHALLENGE_DETECTED`, `PEOPLE_PROBE_FAILED`, `UNRESOLVED`, and `REJECT` — no bypassed access controls or invented verification.

[← Back to Profile Overview](README.md)
