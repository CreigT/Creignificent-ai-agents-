# AI Agent Registry

**Sponsored by CREIGNIFICENT LLC.**

Working master inventory. Status starts at CONCEPT until repository evidence supports promotion.

Every entry carries the three required card fields: `CARD_PRESENT`, `CARD_MATCHES_CODE` and `ZERO_TRUST_PROTOCOL`. Status is capped by the [card-as-gate rule](docs/CARD_GATE.md): no verified matching card means CONCEPT at most. `CARD_PRESENT: no` means no verified operational card is recorded in this registry. This repository's own card is [docs/OPERATIONAL_CARD.md](docs/OPERATIONAL_CARD.md).

1. The Opportunity Scout Agent — Research — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
2. AI Industry Reporter — Research — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
3. CleanGuardian AI — Business — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
4. SOC Triage Agent — Cybersecurity — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
5. LeadForge AI — Business — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
6. ContractShield AI — Business — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
7. Contract Sentinel AI — Business — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
8. Wildlife Guardian AI — Public/Industry — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
9. Disaster Response Coordinator AI — Public/Industry — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
10. Museum Curator AI — Public/Industry — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
11. Precision Agriculture AI — Public/Industry — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
12. Marine Pollution Hunter AI — Public/Industry — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
13. Aviation Maintenance AI — Public/Industry — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
14. Court Research Assistant AI — Research — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
15. Water Infrastructure Inspector AI — Public/Industry — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
16. School Safety Coordinator AI — Public/Industry — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
17. Supply Chain Risk AI — Business — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
18. Space Debris Monitor AI — Public/Industry — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
19. BreachMap AI — Cybersecurity — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
20. SellSpark AI — Commerce — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
21. QuotePilot AI — Business — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
22. FollowCart AI — Commerce — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
23. CartRescue AI — Commerce — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
24. DepositFlow AI — Business — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
25. QuoteGuard AI — Business — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
26. HomeSafe AI — Life — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
27. [ScamShield AI](agents/scamshield-ai/README.md) — Cybersecurity — WORKING
    - CARD_PRESENT: yes · CARD_MATCHES_CODE: yes · ZERO_TRUST_PROTOCOL: unverified
    - CARD_VERIFIED_AT: dd9c3842725cafd765ff68cef1ec1d1b881ab832 (2026-11-29)
    - Card: https://github.com/CreigT/scamshield-ai/blob/dd9c3842725cafd765ff68cef1ec1d1b881ab832/docs/OPERATIONAL_CARD.md
    - Checked against current `main` `dd9c3842725cafd765ff68cef1ec1d1b881ab832` on 2026-11-29. Local `pytest`: 15 passed (the original 12 plus 3 new audit-record tests). GitHub Actions `ci` run 46323469692 also passed (`15 passed`). Audit records for `POST /api/check` (`app/main.py:57-61`) and `POST /api/check-upload` (`app/main.py:112-116`) now contain exactly the keys `{hash, verdict, evidence_codes}`. `write_event` in `app/audit.py` rejects any other keys and no longer appends a timestamp. Upload records include `evidence_codes` and do not store `filename`. API response shapes are unchanged (`check_id`, score, and the other response fields stay in the response, not the audit log). Tests in `tests/test_api.py` assert that exact key set and that no filename or raw body is stored. Raw bodies are not stored (`store_raw_content` remains unused). Other card claims hold in code: both check endpoints return LOW / CAUTION / HIGH / UNKNOWN; scoring is local and deterministic; Safe Browsing and VirusTotal are queried on the URL string only and skipped when keys are missing; httpx is used only against those provider APIs, not the user-supplied URL (`app/analysis/intel.py`); the household id is hashed for rate limiting; `/health` reports only `configured` or `off` for intel providers and does not expose secrets. There is still no test that asserts no outbound request to the user-supplied URL. Production `HOUSEHOLD_HASH_SALT` is not fail-closed (default `change-me-in-production`). `ZERO_TRUST_PROTOCOL` stays unverified.
    - DOWNGRADE_REVIEW: labeled WORKING. The card now matches code, but `ZERO_TRUST_PROTOCOL` remains unverified (WORKING requires `partial` or `enforced` under the card-as-gate rule). Status not auto-changed; review window through 2026-12-29; Terrence decides whether to clear the flag. Has a security audit: [AUDIT.md](agents/scamshield-ai/AUDIT.md).
28. ProofCart AI — Commerce — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
29. ClaimReady AI — Business — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
30. ReturnGuard AI — Commerce — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
31. InvoiceChase AI — Business — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
32. ScopeGuard AI — Business — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
33. LeadRescue AI — Business — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
34. DepositDesk AI — Business — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
35. RenewalWatch AI — Business — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
36. ChangeOrder AI — Business — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
37. ProspectLoop AI — Business — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
38. RecallWatch AI — Consumer Safety — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
39. FoodRescue AI — Public/Industry — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
40. DayMate AI — Life — CONCEPT
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
41. [NetSentinel](https://github.com/Creignificent/netsentinel) — Cybersecurity — PRODUCTION
    - Purpose: free, read-only home network device inventory; nothing leaves your home network.
    - Live: https://netsentinel-five.vercel.app (production deploy dpl_GC1rFEr55AKPs59EJj5BbGYzy2Tp still serves application files from ff7ad98fd03bb61839e8b01c2e4fa5fdadda1a25; docs-only card refresh, no redeploy).
    - CARD_PRESENT: yes · CARD_MATCHES_CODE: yes · ZERO_TRUST_PROTOCOL: enforced
    - CARD_VERIFIED_AT: 89031676001a6680409ba5e4f16e3ad559b90404 (2026-11-29)
    - Card: https://github.com/Creignificent/netsentinel/blob/89031676001a6680409ba5e4f16e3ad559b90404/docs/OPERATIONAL_CARD.md
42. [TerraSwarm](https://github.com/Creignificent/terra-swarm) — Public/Industry — CONCEPT
    - Purpose: multi-agent scaffold for custom microbial consortia bioremediation kits.
    - Inspected at 5304aee53bba10b3f641a429efde0eaa94ae73c1: `agents/` contains base, diagnostics, design, and orchestrator only; no tests and no `docs/OPERATIONAL_CARD.md`.
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
43. [Medi-Claim Checker](https://github.com/Creignificent/medi-claim-checker) — Life — OUT_OF_SCOPE
    - OUT_OF_SCOPE: static educational Medicare claims checklist for seniors (HTML and printables only, inspected at bdcdda93aacdd2e6c86f00f9ac9253fd903ae03a). Not an AI agent and not security-relevant, so the card-as-gate rule does not apply.
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
44. [SlotRescue AI](https://github.com/Creignificent/slotrescue-ai) — Commerce — CONCEPT
    - Purpose: appointment recovery command center for service businesses.
    - Inspected at 04464197f6bc7e088039ede2ee9012b426b89f59: README describes an implementation-in-progress Next.js/Supabase scaffold; no tests and no `docs/OPERATIONAL_CARD.md`.
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
45. [SlotRescue AI production](https://github.com/Creignificent/slotrescue-ai-production) — Commerce — CONCEPT
    - Purpose: production-named variant of SlotRescue AI with auth, a claim-lock test, billing hooks, and optional Gemini drafting.
    - Inspected at 9cf569a68fb848170c28468f529b0a774be29c65: one test (`tests/claim-lock.test.mjs`), no `docs/OPERATIONAL_CARD.md`. No verified card, so status is capped at CONCEPT despite the repository name.
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
46. [CyberGuard AI](https://github.com/CreigT/cyberguard-ai) — Cybersecurity — CONCEPT
    - Purpose: local-first defensive source and log scanner with deterministic checks, optional local Ollama review, and a human approval gate.
    - Private repository. Inspected at `c6abe8fd67d5248a8439927a3fb7e027b6ced8a2`: `server.py`, `app.js`, and `test_scanner.py` are present; no `docs/OPERATIONAL_CARD.md`.
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
47. [God's Eye CyberOps](https://github.com/CreigT/gods-eye-view-cyberops) — Cybersecurity — CONCEPT
    - Purpose: defensive cyber and infrastructure intelligence dashboard with an explainable risk engine and a human approval gate.
    - Private repository. Inspected at `3cae339d38cb0c64623399f0fea3ff639b35bfb8`: API routes, tests, and docs are present; no `docs/OPERATIONAL_CARD.md`. The README still lists connecting a real database and proving tenant isolation as open P0 work.
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
48. [Secure Stack AI](https://github.com/CreigT/secure-stack-ai-v1) — Cybersecurity — CONCEPT
    - Purpose: planned AI-assisted security event explainer.
    - Private repository. Inspected at `cb859663a52b11d5abfde134b01c79392dcc4ca2`: the tree contains only `README.md`; no application source, tests, or `docs/OPERATIONAL_CARD.md`.
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
49. [AgentPassport](https://github.com/CreigT/agentpassport) — Commerce — CONCEPT (demo-only, non-enforcing)
    - Purpose: local browser demo that approves or denies a requested amount against a spending limit; it does not move money.
    - DEMO-ONLY / NON-ENFORCING: the limit, the decision and the history run in browser JavaScript and `localStorage` (`app.js:9-12`), so anyone with the browser can change them and no server checks anything. It is not a security control. Stays CONCEPT; it cannot be promoted while it enforces nothing on a server.
    - Private repository. Inspected at `77de3e86b927943b733c034b30e01038d4410925` (2026-11-29; parent `41489cbaa3b4c22a3cf9e6c5112b6e2593ef37e8`). That commit adds a page banner and README notice saying it is a browser-only demo that enforces nothing, plus `tests/demo-notice.test.mjs` (4 tests: banner, README, client-only logic, styles) and a `test` workflow; CI `test` succeeded at that commit. Decision logic is unchanged. No `docs/OPERATIONAL_CARD.md`.
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
50. [SNHU Python Labs](https://github.com/CreigT/SNHU-IT140-Python-Labs) — Life — OUT_OF_SCOPE
    - OUT_OF_SCOPE: SNHU IT-140 coursework scripts (Module 1 variables, input, and type conversion), inspected at `6d67ab9705347e1a94863d29310fe4290b97f8aa`. Not an AI agent and not a security product, so the card-as-gate rule does not apply.
    - Private repository.
    - CARD_PRESENT: no · CARD_MATCHES_CODE: n/a · ZERO_TRUST_PROTOCOL: unverified
51. [WardenAi](https://github.com/CreigT/WardenAi) — Cybersecurity — CONCEPT
    - Purpose: AI workflow authorization and policy gate; the live provider example is the Gmail send path.
    - Public repository. Re-inspected at `eaaffa4421ad6df17ff6ffdac60060256e13a255` (current `main` as of 2026-11-29; parent `b94993c4041ddb5015ad4a28087c0281a9434bf0`, which added the `test` workflow). `eaaffa4` moves the store from `/tmp` to a durable local SQLite file (`WARDEN_DB_PATH`) and makes production refuse a `/tmp` or unwritable path; `npm test` 23 passed locally and in CI. `docs/OPERATIONAL_CARD.md` is present but was not re-verified claim-by-claim, so `CARD_MATCHES_CODE` is no and status is capped at CONCEPT.
    - CARD_PRESENT: yes · CARD_MATCHES_CODE: no · ZERO_TRUST_PROTOCOL: unverified

## Card-as-gate rule

The hard gate is defined in [docs/CARD_GATE.md](docs/CARD_GATE.md). In short:

- `CARD_PRESENT`, `CARD_MATCHES_CODE` and `ZERO_TRUST_PROTOCOL` are required fields on every entry.
- Missing card or failed match check: capped at CONCEPT. WORKING requires a verified matching card with at least `partial` enforcement. PRODUCTION requires `enforced`.
- New repositories enter as CONCEPT. Existing WORKING/PRODUCTION labels without a valid card are flagged `DOWNGRADE_REVIEW`, not auto-changed. Thirty-day window through December 29, 2026.
- `CARD_VERIFIED_AT` pins to an exact full commit hash. `OUT_OF_SCOPE` marks non-agent, non-security repositories.
- Terrence is the only approver for promotions and demotions.

## Promotion rule

Do not promote status because a landing page exists. Promotion requires evidence appropriate to the level: working code, tests, security review, and deployment/operations documentation where required.
