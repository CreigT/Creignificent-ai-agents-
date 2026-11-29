# Creignificent Unified Security Layer: Operational Card

> **DRAFT. Not yet canonical.** It becomes canonical only after Terrence Creig approves it as the layer's source of truth. The file is in the location in "Where this card lives".
>
> **Layer status:** CONCEPT. The six security repos aren't wired together, no shared layer is deployed, and no repo's card is verified against code under the card-as-gate rule.
> `CARD_PRESENT: yes (this draft)` · `CARD_MATCHES_CODE: n/a (layer has no code of its own yet)` · `ZERO_TRUST_PROTOCOL: unverified`
>
> Sponsored by **CREIGNIFICENT LLC** · Owner and sole approver: Terrence Creig · Drafted 2026-11-29 · Every code claim was re-checked against each repo's HEAD on 2026-11-29 (see "Truth Test" at the bottom)

**Repos covered** (all under `github.com/CreigT`, pinned to the HEAD commit that was checked):

| Repo | Visibility | HEAD checked | Tests (run locally) | CI at HEAD |
|---|---|---|---|---|
| WardenAi | public | `90599ac211050a407198b4b439b20ee5260167f0` | 12 passed (5 hybrid-crypto, 3 session-terminate, 4 JWT-secret) | no workflow |
| IdMA | public | `02e48ef1ee7fecfd9a2cd47ba8ab7c07aec61898` | 7 passed | `ci` success at this HEAD (2026-11-29 PT) |
| Secure-AI-Execution-Controller-SAIEC- | private | `5e48f5533432925df7fc7241fe478c4d2eaf7e35` | 8 passed | `SAIEC tests` success |
| agentshield-ai | public | `5dc9d2ce629a2114105e145001960723f550eadf` | 1 passed | no workflow |
| -hybridsecure-ai-systems | private | `3ca2dbca8c434f12ce4bd43fdc93e6f9739ff570` | 111 passed | no test workflow; Dependabot workflow failing |
| agentpassport | private | `41489cbaa3b4c22a3cf9e6c5112b6e2593ef37e8` | none exist | no workflow |
| AetherMesh-Control-Plane (related: governance and Warden freeze gate) | public | `64a4d5eeb01be86ad4e708e0987aace236f23561` | 3 passed | `ci` success |

---

## 1. Purpose

This card is the single source of truth for zero-trust rules across every Creignificent AI agent and repo. Any agent-related or security-relevant repo's own `docs/OPERATIONAL_CARD.md` must follow it. Where a repo's card and this card disagree, this card wins, and the repo is out of compliance until it's fixed.

It also records, honestly, how much of each rule is actually enforced in code today. The answer, for now: real controls exist, but they're spread across separate repos that don't talk to each other, and only two of those repos (SAIEC and IdMA) have passing CI that covers them.

## 2. The seven zero-trust principles

Status words:
- **enforced:** code plus a passing test.
- **partial:** in code, but only some repos or paths, untested, or with a known gap.
- **not enforced:** no mechanism found.

Every file:line below is at the HEAD listed above.

| # | Principle | Rule | Where it's enforced today | Layer status |
|---|---|---|---|---|
| 1 | Least-privilege access | Agents get only the access a single action needs, never standing production credentials. | **SAIEC:** tools are registered per tenant, and unregistered tools are denied (`saiec.py:133-134`, tested). **HybridSecure:** caller allow-list, required permission and capability-scope checks (`src/security/controls.py:36-48`). **IdMA:** issues scoped JWTs with a default TTL of 1 h and a max of 24 h (`src/idma/app.py:33-34,73-74`), but there's no allow-list on which scopes can be issued (O-3). **agentshield-ai:** default-deny for unknown agents, disabled agents and unmatched policies (`app/main.py:70-72`, tested). **WardenAi:** agents never receive the Gmail token. The server reads it (`server/controlPlaneRoutes.ts:257`), and the integrations and credentials endpoints return only booleans (`:421,433`). | **partial** |
| 2 | Role-based authorization | Every privileged endpoint checks the caller's role, not just whether they're authenticated. | **SAIEC:** roles come from persisted per-tenant policies (`saiec.py:137-138`). Approving needs the `reviewer` role (`:153`), and halting or resuming needs `operator` (`:202,214`). Tested. **WardenAi:** `requireRole(['owner','admin'])` on review approval (`server/controlPlaneRoutes.ts:209`), agent kill (`:392`), credentials (`:431`) and session terminate (`server/routes.ts:819`, plus a same-org check, tested at `b7f851b82797f5133896d5eb47590af551e98053`). **HybridSecure:** permission-based `authorize` (`controls.py:42`). **agentshield-ai:** one shared admin key, no roles (`app/main.py:11-14`). **AetherMesh:** no authentication on any endpoint (O-6). | **partial**: SAIEC remains the most thoroughly tested; WardenAi's session-terminate role and org checks are tested, but its other privileged routes are not |
| 3 | Input validation | Every external input is validated, and anything unrecognized is denied. | **SAIEC:** exact-key, strict-type schema checked before role and approval checks (`saiec.py:135`, tested by `test_schema_and_malformed_identity`). **IdMA / agentshield-ai / AetherMesh:** Pydantic request models. **HybridSecure:** `src/security/validation.py` exists, but it wasn't individually traced. **WardenAi:** hard-deny list and REVIEW keyword list (`server/controlPlaneRoutes.ts:28-39`). There's no general schema validation. | **partial** |
| 4 | Credential protection | Secrets come only from environment or secret stores. They're never hardcoded, never returned to agents, and missing secrets fail closed. | **agentshield-ai:** fails closed when `AGENTSHIELD_ADMIN_KEY` is unset (`app/main.py:12-13`). **SAIEC:** the signing key has to be at least 32 bytes and is never given to the agent (`saiec.py:37`). **WardenAi:** `JWT_SECRET` is required in production and is checked at server startup (`server/auth.ts:14-15`, `server.ts` calling `getJwtSecret()`, tested at `90599ac211050a407198b4b439b20ee5260167f0`). Outside production it still uses a labeled dev-only default (`server/auth.ts:17`). Demo account password defaults in non-production were not changed (`server/db.ts`). The Gmail token stays server-side. **IdMA:** refuses to start if `IDMA_JWT_SECRET` (or `PAMF_JWT_SECRET`) or `IDMA_BOOTSTRAP_TOKEN` is unset (`src/idma/app.py`, tested at `02e48ef1ee7fecfd9a2cd47ba8ab7c07aec61898`, 7 passed). | **partial** |
| 5 | Audit logging | Every admit, review, credential access, execution and kill is logged durably and can't be tampered with. | **SAIEC:** audits allowed, denied, pending, approved, completed, failed, halt and resume events. With `fail_closed=True` (the default), an audit failure denies execution (`saiec.py:89-100`, tested by `test_audit_fail_closed`). Its local SQLite store is non-authoritative per its README. **agentshield-ai:** writes a SQLite audit row for every gateway check (`app/main.py:75`). **WardenAi:** `logAuditEvent` on terminate, kill and review. Its store is file-backed and lives in `/tmp` on Vercel (`server/db.ts:38`), so it isn't durable. **HybridSecure:** an audit writer with secret redaction (`src/security/audit.py:15-21`). None of these is tamper-evident. | **partial** |
| 6 | Tenant data isolation | One tenant's data, credentials and audit trail can never reach another tenant. | **SAIEC:** tool lookup and approvals are keyed by tenant (`saiec.py:133,156`), tested by `test_tenant_isolation`. **WardenAi:** org checks on execute (`server/controlPlaneRoutes.ts:300-301`), `requireOrgAccess` (`server/auth.ts:219-244`), and session terminate (`server/routes.ts:834-846`, 403 on a foreign org, tested at `b7f851b82797f5133896d5eb47590af551e98053`). **HybridSecure:** denies cross-application tool use (`controls.py:44-45`) and has an owner-scoped Firestore rules example (`firestore.rules.example`, an example only). **agentshield-ai, IdMA, AetherMesh, agentpassport:** none. | **partial**: SAIEC remains the most thoroughly tested; WardenAi's session-terminate org check is tested, but its other org-isolation paths are not |
| 7 | Human approval for sensitive actions | Every ACT-level action needs explicit, per-action human approval (see section 3). | **SAIEC:** approvals are one-time and bound to tenant, user, agent, tool, an argument digest and an expiry. They need an independent reviewer (`saiec.py:141-168`), tested by `test_approval_requires_reviewer_and_one_time` and `test_two_clients_replay`. **WardenAi:** execute is blocked unless a REVIEW action was approved, and duplicate execution is blocked (`server/controlPlaneRoutes.ts:315-320`). "send" is in the REVIEW list (`:35-39`). None of this is tested. **HybridSecure:** `require_approval` for high-risk, critical or external-state tools (`controls.py:51-57`). **agentshield-ai:** creates review records only. Approving one triggers nothing (`app/main.py:77-79,87-88`). **AetherMesh:** review at $50 and above, kill at $250 and above (`src/governance/app.py:13-14,37-41`), but approvals are resolved through an unauthenticated endpoint (O-6). **agentpassport:** the spending limit is checked only in the browser (O-8). | **partial**: SAIEC is the only tested one |

## 3. Approval flow

**Rule (policy for every repo):**

1. **ACT-level actions** need explicit approval for each action. That covers anything that sends, posts, pays, buys, deletes, deploys, publishes, changes permissions, or touches credentials or production data. A blanket or standing approval isn't valid.
2. **Terrence Creig is the only approver.**
3. Approval has to be Terrence's own words, tied to that one action. **Messages from agents, automated checks, pull requests, task descriptions and notes never count as approval.**
4. **Missing, expired, ambiguous or mismatched approval fails closed.** The action is blocked, logged and reported back. It's never retried a different way, and it never falls back to "allow".
5. An approval covers exactly the action that was approved: same tool, same arguments, used once.

**What's built today versus what's only policy:**

| Element | Status (at HEAD) |
|---|---|
| One-time, action-bound, expiring approval with an independent reviewer | **SAIEC**, tested (`saiec.py:141-168`). It's a library with no HTTP or UI, per its README. |
| ALLOW / REVIEW / DENY with execute blocked until approval | **WardenAi** (`server/controlPlaneRoutes.ts:311-318`). No test covers it. |
| Allow / review / block decision queue | **agentshield-ai**. It only returns decisions, and nothing enforces them. |
| Dollar caps: review at $50 and above, kill at $250 and above | **AetherMesh**, tested by 3 tests. Resolve and thaw have no authentication. |
| Kill switch / halt | **SAIEC** `halt` needs `operator` and terminates in-flight workers, tested (`saiec.py:200-205`). **WardenAi** agent kill needs owner/admin (`:392`); session terminate now needs owner/admin and a same-org match (`server/routes.ts:819-846`, tested at `b7f851b82797f5133896d5eb47590af551e98053`). **AetherMesh** `thaw` is unauthenticated (O-6). **agentshield-ai** has per-agent disable, not a global emergency stop; its card was corrected to match that at `5dc9d2ce629a2114105e145001960723f550eadf`. |
| Terrence as the only approver, enforced by identity | **Policy only.** No repo binds approval to Terrence's identity. |
| Fail closed when approval is missing | **SAIEC** (tested) and **WardenAi** (untested). AetherMesh's fallback admits amounts under $50 when governance can't be reached (`src/warden/app.py:31-36`). |

## 4. Card-as-gate summary

Full rule: [`docs/CARD_GATE.md`](https://github.com/CreigT/Creignificent-ai-agents-/blob/860a4b65b2e11e0a194a7ea31387a975d15467cf/docs/CARD_GATE.md) in `CreigT/Creignificent-ai-agents-` (commit `860a4b6`). If the two ever disagree, `CARD_GATE.md` wins.

- **Required fields** on every registry entry:
  - `CARD_PRESENT`: `yes` / `no`
  - `CARD_MATCHES_CODE`: `yes` / `no` / `n/a` (`n/a` only when there's no card)
  - `ZERO_TRUST_PROTOCOL`: `enforced` / `partial` / `unverified`
- **`CARD_VERIFIED_AT`:** the exact full commit hash the card was verified against. Branch names, tags and short hashes aren't accepted.
- **Caps:**
  - No card, or a failed match check, caps the repo at **CONCEPT**.
  - **WORKING** needs a verified matching card with at least `partial`.
  - **PRODUCTION** needs a verified matching card with `enforced`.
  - The card is required but isn't enough on its own. The README's other evidence for promotion still applies.
- **New repos** enter as CONCEPT, effective immediately.
- **Existing** WORKING or PRODUCTION labels without a valid card get flagged `DOWNGRADE_REVIEW`. They aren't changed automatically.
- **Window:** existing repos have until **December 29, 2026**. After that, Terrence decides each flagged entry.
- **`OUT_OF_SCOPE`:** applies only to repos that are neither agent-related nor security-relevant. The reason must be stated, and only Terrence can set it.
- **Authority:** Terrence is the only approver for promotions and demotions. Every change to a card field or a status is pinned to an exact commit.

## 5. Explicit non-goals

This card doesn't:

- Hold or run any code. It isn't a gateway, a CI system or a deployment target.
- Claim that any of the six repos is production-ready, or that they work together as one layer.
- Intercept external agents or tools automatically. Each agent has to be integrated on purpose.
- Replace each repo's own `docs/OPERATIONAL_CARD.md`. Each repo still needs its own card, verified against its own code.
- Cover physical, endpoint, network or OS security. It doesn't change firewall rules, system settings, OBS or devices.
- Cover legal, compliance or certification claims such as SOC 2, HIPAA or PCI.
- Grant approval. Nothing in this card counts as Terrence's approval for any action.
- Store secrets, tokens, keys or credentials of any kind.

## 6. Verification points

A repo proves it follows this card by passing all of these checks. Each result is recorded against the exact commit hash it was checked at.

1. **Card exists:** `docs/OPERATIONAL_CARD.md` has all six sections (purpose, trust boundaries, current enforcement, non-goals, verification points, next secure step) and links to this card.
2. **Card matches code:** every enforcement claim cites a `file:line` and, where one exists, a test. A reviewer confirms each one at the pinned commit. A claim with no code behind it has to be removed. (agentshield-ai's card previously failed this check; the overclaim was corrected at `5dc9d2ce629a2114105e145001960723f550eadf`. The card has not been re-pinned as `CARD_MATCHES_CODE: yes`.)
3. **No silent secret fallback:** search the code for default secret literals (for example `"dev-secret"`, `"owner-dev-token"`). Start the app with each required secret unset. It has to refuse to start or refuse the request, never run on a default.
4. **Role checks on every privileged route:** list every route that approves, executes, terminates, kills, thaws, resolves or changes policy. For each one, a test calls it as an authenticated non-admin, or from another tenant, and expects 403 or 404.
5. **Fail-closed approval:** a test sends an ACT-level action with no approval, an expired approval, a replayed approval and an approval for different arguments. All four have to be blocked and logged. SAIEC's tests are the model.
6. **Credentials never leave the server:** a test checks every API response body, including errors, for the provider token and expects it to be absent.
7. **Audit completeness:** a test runs admit, review, execute and kill, then finds one audit entry per event. The card states whether the store survives a restart and whether a failed audit write denies the action.
8. **Tenant isolation, if claimed:** a test uses tenant A's credentials against tenant B's records and expects a deny. If the repo has no such test, the card has to say "no tenant isolation".
9. **Tests run in CI:** checks 3 to 8 run automatically on every push, and `gh run list` shows success for the pinned commit.
10. **Registry entry:** `AGENTS.md` shows the three fields plus `CARD_VERIFIED_AT`, and the status follows the caps in section 4.

## 7. Next secure step

**Put WardenAi's policy gate under CI tests.** Today WardenAi has 12 tests: 5 for hybrid crypto, 3 for session terminate (including a non-admin 403 and an other-org 403, added in `b7f851b82797f5133896d5eb47590af551e98053`), and 4 for JWT secret startup (`90599ac211050a407198b4b439b20ee5260167f0`). It still has no CI workflow, and the policy-gate paths remain untested. Add a workflow that runs on every push and tests:

- the hard-deny list → DENY
- a "send" action → REVIEW
- execute blocked until a REVIEW action is approved
- duplicate execution blocked
- an API key unable to approve

Then verify WardenAi's card against that commit and pin `CARD_VERIFIED_AT`.

This is the narrowest step that turns the layer's only live provider gate (Gmail) from something claimed into something proven. It needs Terrence's approval before anything is pushed.

## Open items

| ID | Repo | Weakness (at HEAD) | Required fix | Status |
|---|---|---|---|---|
| O-1 | IdMA | Previously `src/idma/app.py:15-16` fell back to `"dev-secret"` and `"owner-dev-token"`. At `02e48ef1ee7fecfd9a2cd47ba8ab7c07aec61898`, `_required_secret` raises at import if `IDMA_JWT_SECRET` (or `PAMF_JWT_SECRET`) or `IDMA_BOOTSTRAP_TOKEN` is unset. No built-in default remains. Local `pytest`: **7 passed**. CI `ci` succeeded at this commit (2026-11-29 PT). The bootstrap bypass for a valid token and the `sub == "owner"` path still exist (O-3). | Remove the defaults. Refuse to start when a secret is missing. Add a test. | **RESOLVED** |
| O-2 | WardenAi | Previously `POST /v1/sessions/:sessionId/terminate` had only router-level `authenticate`. At `b7f851b82797f5133896d5eb47590af551e98053`, the route uses `requireAuth`, `requireRole(['owner','admin'])`, and a same-org check that returns 403 for a foreign session. Tests cover allowed, wrong role (403), and other org (403). `npm test` at later HEAD `90599ac211050a407198b4b439b20ee5260167f0`: **12 passed**, including those 3. | Add `requireRole(['owner','admin'])` and an org-match check. Add 403/404 tests. | **RESOLVED** |
| O-3 | IdMA | There's no allow-list on which scopes can be issued (`app.py:33,79,86`). A token whose `sub` is `"owner"` passes the issuer check (`:57`), so an issuer can mint further issuer-level tokens. Revocations are kept in memory and lost on restart (`:27`). | Use a scope allow-list per caller, remove the `sub == "owner"` bypass, and persist revocations. | **UNRESOLVED** |
| O-4 | WardenAi | At `90599ac211050a407198b4b439b20ee5260167f0`, `getJwtSecret()` is called at server startup. Production throws if `JWT_SECRET` is missing or shorter than 32 characters (4 tests). Non-production keeps the labeled dev-only default `warden-local-development-secret-change-me-2026` by design. Demo account password defaults in non-production were not changed (`server/db.ts`); they already throw in production. `npm test`: **12 passed**. This does not fail closed in every environment. | Fail closed in every environment, or block non-production builds from deploying. | **RESOLVED** (production JWT startup; dev default kept) |
| O-5 | agentshield-ai | The card previously claimed an "emergency stop" that did not exist as a global kill switch. At `5dc9d2ce629a2114105e145001960723f550eadf`, the card was corrected to describe per-agent disable (`PUT /api/agents/{id}/enabled`), which already existed in `app/main.py:51-55` and is covered by the existing test (`tests/test_gateway.py`). No new stop feature was added. A protected executor was not added; approving a review still triggers nothing; one shared admin key remains. `pytest`: **1 passed**. | Remove the claim from the card or implement the stop. Add a protected executor. | **RESOLVED** (card claim only) |
| O-6 | AetherMesh-Control-Plane | No endpoint is authenticated. That includes queue resolve (`src/governance/app.py:58`) and thaw (`src/warden/app.py:66`). When governance can't be reached, the fallback admits amounts under $50 (`src/warden/app.py:36`). | Require authentication and a role on resolve and thaw. Decide whether the fallback should deny. | **UNRESOLVED** |
| O-7 | WardenAi | The store is file-backed and lives in `/tmp` on Vercel (`server/db.ts:38`), so its audit trail and kill state are lost on restart. | Move to a durable database before any real tenant use. | **UNRESOLVED** |
| O-8 | agentpassport | A static browser app (5 files, no tests). The spending limit and history live only in client JS and `localStorage` (`app.js:9-12`). It enforces nothing on a server. | Archive it, or fold the idea into a server-side gate. | **UNRESOLVED** |
| O-9 | -hybridsecure-ai-systems, WardenAi, agentshield-ai, agentpassport | No CI test workflow. HybridSecure's 111 tests pass locally but never run in CI, and its Dependabot workflow is failing. | Add CI test workflows. | **UNRESOLVED** |
| O-10 | Layer-wide | No repo binds approval to Terrence's identity, and none of the six has `CARD_MATCHES_CODE: yes`. | Choose one approver-identity owner. Verify each card and pin `CARD_VERIFIED_AT`. | **UNRESOLVED** |

## Recommendation: consolidation (not done)

- **Fold -hybridsecure-ai-systems into the layer.** It has the broadest tested control set (111 passing tests): permission and scope authorization, cross-application deny, an approval gate and redacted audit. Fold those patterns into this card's rules and the active repos rather than keeping it as a separate product.
- **Archive agentpassport.** It's a client-only demo that enforces nothing on a server (O-8).

This is only a recommendation. No repo has been merged, archived or changed, and either step needs Terrence's explicit approval.

## Where this card lives

The proposed canonical location is `docs/SECURITY_LAYER_CARD.md` in the public registry repo `CreigT/Creignificent-ai-agents-`:
https://github.com/CreigT/Creignificent-ai-agents-/blob/main/docs/SECURITY_LAYER_CARD.md
The file is on `main` (added in `79f910f6e8019b55ea0c5560f70bb7b1cb6e35be`).

## Truth Test

**Run on:** 2026-11-29, roughly 11:46–11:51 AM PST, with an update pass at 12:28–12:29 PM PT (America/Los_Angeles) that re-checked O-1, O-2, O-4 and O-5 against current HEADs, re-ran those repos' tests, and re-read the four fix commits.

**How it was run:**
- Each repo was cloned read-only into a temporary folder on the box (`/workspace/truthtest-tmp`), and the folder was deleted afterward.
- Each repo's tests were run in a throwaway environment.
- Code was read at the HEAD commits below.
- CI was checked with `gh run list`.
- Links were checked with HTTP requests, and the commit with `gh api`.
- Nothing was pushed, edited or published, and no secret values were printed.

**Verified, per repo, at HEAD:**

| Repo | HEAD | What was verified |
|---|---|---|
| WardenAi | `90599ac211050a407198b4b439b20ee5260167f0` (was `6c34e65` at the morning pass) | Re-run `npm test` on 2026-11-29 at 12:28 PM PT: **12 passed** (5 hybrid-crypto, 3 session-terminate, 4 JWT-secret). No GitHub Actions workflow. Read at this HEAD: terminate uses `requireAuth` and `requireRole(['owner','admin'])` with a same-org 403 (`server/routes.ts:819-846`); `getJwtSecret()` is called at startup (`server.ts`) and throws in production if the secret is missing or short (`server/auth.ts:11-17`). Policy-gate paths (deny/review/execute) remain untested. The `/tmp` store is unchanged (O-7). |
| IdMA | `02e48ef1ee7fecfd9a2cd47ba8ab7c07aec61898` (was `2bb1d1a` at the morning pass) | Re-run `pytest` on 2026-11-29 at 12:28 PM PT: **7 passed**. CI `ci` succeeded at this commit. Read: `_required_secret` raises at import (`src/idma/app.py`); no `"dev-secret"` or `"owner-dev-token"` fallback. Bootstrap bypass, `sub == "owner"` and in-memory revocations remain (O-3). |
| SAIEC | `5e48f5533432925df7fc7241fe478c4d2eaf7e35` | `unittest`: **8 passed**. CI `SAIEC tests`: success at HEAD (2026-11-01 PST). The README lists **12 numbered items** (`README.md:55-66`). Items 8 (threat-model pointer) and 12 (the hostile-test list) are documentation, not controls, so there are 10 control mechanisms. Read: `saiec.py` lines cited above. |
| agentshield-ai | `5dc9d2ce629a2114105e145001960723f550eadf` (was `2283508` at the morning pass) | Re-run `pytest` on 2026-11-29 at 12:28 PM PT: **1 passed**. No GitHub Actions workflow. Read: admin-key fail-closed (`app/main.py:11-14`), default-deny including disabled agents (`:70-72`), per-agent enable/disable (`:51-55`). The card at this commit describes that per-agent disable; it no longer claims a global emergency stop. A protected executor was not added. |
| -hybridsecure-ai-systems | `3ca2dbca8c434f12ce4bd43fdc93e6f9739ff570` | `pytest`: **111 passed** across 12 test files (16 in `applications/securequote_lite`, 95 in `tests/`). Installed from `requirements.txt` plus pytest; the hashed dev lock file wouldn't install. No test workflow. Its only workflow runs, Dependabot Updates, are failing (latest 2026-11-07 PST). Read: `src/security/controls.py:31-57`, `src/security/audit.py:15-21`, `firestore.rules.example`. |
| agentpassport | `41489cbaa3b4c22a3cf9e6c5112b6e2593ef37e8` | 5 files, no tests, no workflow. Read: client-only `localStorage` logic (`app.js:9-12`) and the README's own boundary statement. |
| AetherMesh-Control-Plane | `64a4d5eeb01be86ad4e708e0987aace236f23561` | `pytest`: **3 passed**. CI `ci`: success at HEAD (2026-11-07 PST). **$50 review and $250 freeze caps confirmed** as env defaults (`src/governance/app.py:13-14`) and as the hardcoded fallback (`src/warden/app.py:32-35`). No authentication on any endpoint. |
| Creignificent-ai-agents- | `860a4b65b2e11e0a194a7ea31387a975d15467cf` (current `main` at the morning pass) | The commit exists (`gh api`). The pinned `CARD_GATE.md` link returns HTTP 200 (a first attempt got a transient 503; the retry and raw file returned 200). Section 4 matches that file. |

**Links checked:**
- Return 200: the pinned `CARD_GATE.md` link, the registry's `docs/OPERATIONAL_CARD.md`, and the public repos WardenAi, IdMA, agentshield-ai and AetherMesh-Control-Plane.
- The morning pass recorded `docs/SECURITY_LAYER_CARD.md` as 404 because it had not been pushed yet. The file is now on `main` (added in `79f910f6e8019b55ea0c5560f70bb7b1cb6e35be`).
- The private repos (SAIEC, -hybridsecure-ai-systems, agentpassport) were reached only through authenticated `gh`. They won't resolve publicly.

**NOT verified:**
- Live deployments of any repo, such as WardenAi on Vercel. Only code was read; nothing was called at runtime.
- That the Gmail token never appears in any response. That's inferred from code reading, not a test.
- `src/security/validation.py`, `workspace_scopes.py`, `bounded_execution.py` and the Firebase and Stripe modules in HybridSecure, beyond confirming they exist and their tests pass.
- Whether the CI runs used the same Python and Node versions used here (Python 3.13.5, Node 24.22.1).
- Branch protection on any of the seven repos.
- PAMF. The registry card lists it as part of the layer, but it wasn't in scope and wasn't inspected.
