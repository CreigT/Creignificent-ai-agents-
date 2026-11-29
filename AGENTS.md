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
    - CARD_PRESENT: yes · CARD_MATCHES_CODE: no · ZERO_TRUST_PROTOCOL: unverified
    - Card: https://github.com/CreigT/scamshield-ai/blob/cd1577c34ac419717928d1fd5ed93986146537dc/docs/OPERATIONAL_CARD.md
    - Checked against current `main` `cd1577c34ac419717928d1fd5ed93986146537dc` on 2026-11-29. Local `pytest`: 12 passed. `CARD_MATCHES_CODE` stays no because the audit claim does not fully hold. The card says audit records only hash, verdict, and evidence codes. `POST /api/check` also writes `check_id`, household hash, score, `source_hint`, `indicator_kinds`, intel provider/status, and an injection flag (`app/main.py:57-70`). `POST /api/check-upload` writes `filename` and omits `evidence_codes` (`app/main.py:120-129`). Raw bodies are not stored (content is SHA-256 fingerprinted; `store_raw_content` is unused). Other card claims hold in code: both check endpoints return LOW / CAUTION / HIGH / UNKNOWN; scoring is local and deterministic; Safe Browsing and VirusTotal are queried on the URL string only and skipped when keys are missing; httpx is used only against those provider APIs, not the user-supplied URL (`app/analysis/intel.py`); the household id is hashed; `/health` does not expose secrets. There is still no test that asserts no outbound request to the user-supplied URL. Production `HOUSEHOLD_HASH_SALT` is not fail-closed (default `change-me-in-production`).
    - DOWNGRADE_REVIEW: labeled WORKING; card is present but does not fully match code. Status not auto-changed; review window through 2026-12-29; Terrence decides whether to clear the flag after the card is corrected. Has a security audit: [AUDIT.md](agents/scamshield-ai/AUDIT.md).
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

## Card-as-gate rule

The hard gate is defined in [docs/CARD_GATE.md](docs/CARD_GATE.md). In short:

- `CARD_PRESENT`, `CARD_MATCHES_CODE` and `ZERO_TRUST_PROTOCOL` are required fields on every entry.
- Missing card or failed match check: capped at CONCEPT. WORKING requires a verified matching card with at least `partial` enforcement. PRODUCTION requires `enforced`.
- New repositories enter as CONCEPT. Existing WORKING/PRODUCTION labels without a valid card are flagged `DOWNGRADE_REVIEW`, not auto-changed. Thirty-day window through December 29, 2026.
- `CARD_VERIFIED_AT` pins to an exact full commit hash. `OUT_OF_SCOPE` marks non-agent, non-security repositories.
- Terrence is the only approver for promotions and demotions.

## Promotion rule

Do not promote status because a landing page exists. Promotion requires evidence appropriate to the level: working code, tests, security review, and deployment/operations documentation where required.
