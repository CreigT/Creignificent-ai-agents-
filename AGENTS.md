# AI Agent Registry

## CSADS v1.0 — mandatory SEO gate

For applicable public-facing projects, follow [SEO & AI Discoverability Standard](docs/SEO_STANDARD.md) before Agent-Proof approval or new production promotion. Preserve existing status labels until separately reviewed. Agents must implement and verify controls in each target repository; central policy is not proof of compliance.


**Sponsored by CREIGNIFICENT LLC.**

Working master inventory. Status starts at CONCEPT until repository evidence supports promotion.

Status legend: **PLANNED**: logged for later; not authorized to start; no code.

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
    - CARD_PRESENT: yes · CARD_MATCHES_CODE: yes · ZERO_TRUST_PROTOCOL: partial
    - CARD_VERIFIED_AT: 94066603959b061d1ec9bdba67fa5da580fc3d76 (2026-11-29)
    - Card: https://github.com/CreigT/scamshield-ai/blob/94066603959b061d1ec9bdba67fa5da580fc3d76/docs/OPERATIONAL_CARD.md
    - Checked claim by claim against current `main` `94066603959b061d1ec9bdba67fa5da580fc3d76` on 2026-11-29 (its parent `a7c72c82906eeaf274871f9e1e4e7d1128bf394c` holds the code changes; `9406660` only moves CI to Node 24 actions). Local `pytest`: 29 passed; GitHub Actions `ci` run 46360497794: 29 passed. Changes approved by Terrence (t110u, 2026-11-29): audit records now hold exactly `day` (UTC date, no time), `hash`, `verdict`, `evidence_codes`; `write_event` sets `day` itself and refuses any other key; `prune()` drops records older than `AUDIT_RETAIN_DAYS` (default 30) and runs at most once per UTC day per audit file (`app/audit.py`). With `APP_ENV=production` the app refuses to start when `HOUSEHOLD_HASH_SALT` is empty, a repo placeholder, or under 16 characters (`app/config.py`, `assert_safe_for_startup`). `tests/test_zero_trust.py` (14 tests) records every outbound httpx request and blocks sockets and DNS: with intel keys set, the only hosts contacted are `safebrowsing.googleapis.com` and `www.virustotal.com`, never the submitted URL; without keys nothing goes out. A deliberate fetch of the submitted URL made 3 of those tests fail, so they detect it. The UI text now says the household ID is salted and hashed only for rate limiting and never written to the audit log (`app/static/index.html`). Other claims re-read in code: LOW / CAUTION / HIGH / UNKNOWN verdicts, local deterministic scoring, URL-string-only lookups skipped without keys, `/health` shows only `configured` or `off`.
    - ZERO_TRUST_PROTOCOL `partial`: no-fetch, outbound allow-list, audit minimization, retention and fail-closed salt are enforced and tested. Not enforced: caller authentication (a public checker by design), and rate-limit identity trusts a client-supplied `X-Forwarded-For`. The content hash is unsalted SHA-256. These gaps are listed on the card.
    - DOWNGRADE_REVIEW cleared on 2026-11-29 under Terrence's t110u approval ("Yes. Please fix the remaining problems."): the card matches code and zero-trust is now `partial`, which the card-as-gate rule requires for WORKING. Has a security audit: [AUDIT.md](agents/scamshield-ai/AUDIT.md).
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
    - CARD_PRESENT: yes · CARD_MATCHES_CODE: yes · ZERO_TRUST_PROTOCOL: partial
    - CARD_VERIFIED_AT: 88b06c947d5b5e670ac527dab578be25c2ae4854 (2026-11-29)
    - Card: https://github.com/CreigT/WardenAi/blob/88b06c947d5b5e670ac527dab578be25c2ae4854/docs/OPERATIONAL_CARD.md
    - Public repository. Card verified claim by claim at current `main` `14e1d11b280b0f84a4389ed47834001b3cbaed87` on 2026-11-29 (Terrence's t110u approval). Where the card's rule held, the code was fixed: an organization becomes the caller's context only if they are a member (`server/auth.ts`), and the session list/read/create, legacy `/v1/review` and audit-log routes are scoped to the caller's organization (`scopedOrgId`, `server/routes.ts`). Where the code was the truth, the card was corrected: Gmail is the only live provider, REVIEW comes from a fixed verb list (the policy's `review_*` fields are unused), the audit log keeps the newest 2,000 entries, a production Vercel deploy refuses to start, and WardenAI does not intercept agents that bypass it. `server/cardClaims.test.ts` (7 tests) proves all four card verification points: the Gmail token never appears in the checked responses, `gmail.send` is always REVIEW and can't execute before an owner/admin approves, an API key can't approve or kill, and kill terminates, audits and blocks execution. `npm test`: 30 passed locally and in CI run 46360917108. Two of the new tests fail on the previous code. At `88b06c947d5b5e670ac527dab578be25c2ae4854` (Terrence's t112u: "neon") the Neon/Postgres backend was added: selected by `DATABASE_URL`, one row per entity with versioned, field-merged writes and an append-only audit log (`server/pgStore.ts`); production without `DATABASE_URL` refuses to start unless `WARDEN_STORE=sqlite`. The card's database line was updated to match. `npm test`: 39 passed locally against Postgres 17 and in CI run 46363394797 (Postgres 17 service container, 0 skipped).
    - ZERO_TRUST_PROTOCOL `partial`: credential isolation, REVIEW gating, role checks and core tenant scoping are tested. Not verified: tenant isolation on the remaining legacy routes (projects, policies, organizations, members, API keys, usage, billing, test runner). Hosted database: **code ready, not provisioned**. No Neon project exists and no deployment has `DATABASE_URL`; until then it runs on single-instance local SQLite (`docs/HOSTED_DATABASE.md`). Not load-tested or run against Neon itself. Stays CONCEPT: promotion is Terrence's decision.

52. [Creignificent AI OS](https://github.com/CreigT/Creignificent-ai-os) — Business — WORKING
    - Purpose: the operating system for Creignificent LLC's own service workflow. The charter's core loop is Lead → Intake → Quote → Human Approval → Customer → Contract → Payment → Job → Evidence → Memory/Audit. It also has an agent layer: agent identities, rules kept apart from instructions, and a living agent registry.
    - CARD_PRESENT: yes · CARD_MATCHES_CODE: yes · ZERO_TRUST_PROTOCOL: partial
    - CARD_VERIFIED_AT: 4638bee64411e6c2c540d90734f5f31da58eed39 (2026-11-30)
    - Card: https://github.com/CreigT/Creignificent-ai-os/blob/390c757e21a6471d1b618dc8cb9dd5fc139bb829/docs/OPERATIONAL_CARD.md
    - **Promoted to WORKING by Terrence 2026-11-30** (t139u, sole approver). He chose to record the remaining gaps as known issues rather than blockers: see the card's [Known Issues](https://github.com/CreigT/Creignificent-ai-os/blob/390c757e21a6471d1b618dc8cb9dd5fc139bb829/docs/OPERATIONAL_CARD.md#known-issues). The promotion PR is #5, merge commit `390c757e21a6471d1b618dc8cb9dd5fc139bb829`. The `promotion-gate` check ran ON (stage CONCEPT → WORKING) and passed.
    - Private repository. The card was re-checked against `main` at `4638bee64411e6c2c540d90734f5f31da58eed39`. That commit holds the v1 engine (PR #2), the agent layer (PR #3) and the enforcing approver-identity workflow for `creigaios` (PR #4). Since then `390c757` changes only the stage, the card, the README, the architecture page and a gate-test fixture.
    - Tests at `4638bee` and at `390c757`: 61 core and 30 governance-script tests pass, plus a CLI smoke run of the full loop and the agent layer on throwaway data. CI on `390c757`: Tests run 46502876040 and Promotion Gate run 46502876116 passed. `agent-compare --github main --against files` was in sync with this registry before this change. The AI OS registry copy is refreshed separately.
    - Branch protection on `main`: PR required (0 approvals), required checks `promotion-gate` and `tests` (strict), rules enforced on admins, no force pushes or deletion. `approver-identity` runs with `--enforce` but isn't required, and it fails on PRs authored by `CreigT` (PR #5 included).
    - ZERO_TRUST_PROTOCOL `partial`: role-based authorization is enforced. Least privilege, validation, credential protection, audit, tenant isolation and human approval are partial.
    - Known issues (not blockers, per Terrence):
      - Zero-trust is partial.
      - Agents push as `CreigT` until `creigaios` is active, and approval inside AI OS is only "owner token".
      - Agent roles are unverified, including all chat-agent roles.
      - No approved real prices, and no real customer run (the charter's Definition of Done isn't met).
      - The stack choice against draft PR #1 (Next.js/Prisma) is pending.
      - Not deployed, and no hosted database.
      - The component reuse audits haven't started.
      - Payments are signature verification only.
      - Tested only on Python 3.12 and 3.13.
      - Whether the "Creignificent Ai OS" chat agent drives this repo is unverified.

53. [AppFoundry](https://github.com/CreigT/appfoundry) — Commerce — CONCEPT
    - Purpose: planned local app factory that runs on Terrence's laptop with local Qwen models via Ollama, with six stations in order: Scout, Builder, Red Team, Publisher (required social media metadata card: OG meta block and `og-image.svg`), Monetize (freemium, free-first: the landing page leads with a fully working free tier, then a "Pro — {{PRICE}}/mo" upgrade placeholder; no Stripe, no real checkout) and Promote (distribution last mile: drafts an X thread, a LinkedIn-style blurb and a 30-second demo script for each shipped app and hands them to PatchPost and Mr. Intell as draft cards only; logs each shipped app in the "AppFoundry Promo Log" Google Sheet; drafts only, the human publishes; no scheduling, no auto-publish).
    - Private repository. Scaffold at `3e07127a90bec7c32b6cb215f9dc33cbae54c715` (2026-12-07; first scaffold commit `9a79898d7a854f252a735374b62150020310ca3e`): station READMEs, placeholder templates, top-level `README.md` and `docs/OPERATIONAL_CARD.md`; no code, no station implemented.
    - CARD_PRESENT: yes · CARD_MATCHES_CODE: yes · ZERO_TRUST_PROTOCOL: unverified
    - CARD_VERIFIED_AT: 3e07127a90bec7c32b6cb215f9dc33cbae54c715 (2026-12-07)
    - Card: https://github.com/CreigT/appfoundry/blob/3e07127a90bec7c32b6cb215f9dc33cbae54c715/docs/OPERATIONAL_CARD.md

54. [Music Farm](https://github.com/Creignificent/music-farm) — Commerce — PLANNED
    - Priority: App Foundry (#53) takes precedence; do not implement, scaffold, or deploy until Terrence authorizes.
    - Purpose: planned automation-farm architecture for Terrence's existing AI music generation app.
    - Planned agents (eight): Style Keeper, Track Generator, Curator, Visual Forge, Content Drafter, Distribution, Listener Intel, Ops Ledger.
    - Revenue: selling instrumentals on marketplaces such as BeatStars and Airbit (non-exclusive leases and exclusives). Distribution via DistroKid or TuneCore.
    - Recorded specs (for later; nothing built):
      - Desktop launcher: Target: Terrence's Windows 11 laptop (not the Mac Mini); a `.bat` or PowerShell launcher with a Desktop shortcut (`.lnk`) on Windows. This is Music Farm's own future launcher (what it starts is not decided), separate from the AI Music Studio LMMS Controller; the AI Music Studio is off limits. Custom icon later. Build only when this project is authorized to start.
      - Operational card template addition: a sales-readiness section so every track is born storefront-ready: title, genre tags, BPM, key, preview clip, price tier, and licensing terms (non-exclusive lease vs exclusive).
      - Build order when authorized: Style Keeper and Track Generator first, prove the loop with one real track, then Curator and Visual Forge, then the rest.
      - Stack preference: zero-dollar. Local models on the laptop lab (VS Code, Continue.dev, Ollama/Qwen) for the reasoning agents; Paperclip as orchestrator; free student credits (Google AI Studio, Groq) for heavy generation; Vercel for public-facing pieces; GitHub under Creignificent with the standard operational card (purpose, trust boundaries, non-goals, verification point, SECURE/VERIFY/DOCUMENT sections).
    - Private repository `Creignificent/music-farm` (created 2026-12-08). Docs only at `d302a984ccd1b8ac08e2880d4300cdd78986528f`: `README.md` and `docs/OPERATIONAL_CARD.md`; no code, no agent scaffold, no workflows.
    - CARD_PRESENT: yes · CARD_MATCHES_CODE: yes · ZERO_TRUST_PROTOCOL: unverified
    - CARD_VERIFIED_AT: d302a984ccd1b8ac08e2880d4300cdd78986528f (2026-12-08)
    - Card: https://github.com/Creignificent/music-farm/blob/d302a984ccd1b8ac08e2880d4300cdd78986528f/docs/OPERATIONAL_CARD.md

## Card-as-gate rule

The hard gate is defined in [docs/CARD_GATE.md](docs/CARD_GATE.md). In short:

- `CARD_PRESENT`, `CARD_MATCHES_CODE` and `ZERO_TRUST_PROTOCOL` are required fields on every entry.
- Missing card or failed match check: capped at CONCEPT. WORKING requires a verified matching card with at least `partial` enforcement. PRODUCTION requires `enforced`.
- New repositories enter as CONCEPT. Existing WORKING/PRODUCTION labels without a valid card are flagged `DOWNGRADE_REVIEW`, not auto-changed. Thirty-day window through December 29, 2026.
- `CARD_VERIFIED_AT` pins to an exact full commit hash. `OUT_OF_SCOPE` marks non-agent, non-security repositories.
- Terrence is the only approver for promotions and demotions.

## Promotion rule

Do not promote status because a landing page exists. Promotion requires evidence appropriate to the level: working code, tests, security review, and deployment/operations documentation where required.
