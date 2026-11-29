# Operational Card: Creignificent AI Agents (master registry)

**Repository:** `CreigT/Creignificent-ai-agents-`
**Sponsored by CREIGNIFICENT LLC.**
**Scope:** Agent-related and security-relevant (governs every Creignificent AI agent). This card is required by the November 7, 2026 standard and by the [card-as-gate rule](CARD_GATE.md).

## 1. Purpose

This repository is the master catalog and rulebook for all Creignificent AI agents. It records every agent in the [registry](../AGENTS.md), sets the maturity ladder and principles in the [README](../README.md), and defines the gate an agent must pass before its status can be promoted ([CARD_GATE.md](CARD_GATE.md)).

## 2. Trust boundaries

- **Governs and records only.** This repository holds documentation only (Markdown plus `LICENSE`, `.env.example` and `.gitignore`): the registry, standards, checklists, templates and audit notes. It does not execute agent code. Each agent's source code, CI and deployment live in that agent's own repository (for example, ScamShield lives in `CreigT/scamshield-ai`, NetSentinel in `Creignificent/netsentinel`).
- **Folder structure (what is actually here):**
  - `AGENTS.md`: the master registry.
  - `README.md`, `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `LICENSE`, `.env.example`, `.gitignore`: repository governance files.
  - `agents/`: registration notes and audits for agents (currently `agents/scamshield-ai/`). No application source.
  - `docs/`: architecture, setup, release checklist, card gate, this card, and the OpenWorks master plan.
  - `templates/`: starter files for new agents (README and operational card stubs).
- **Access.** Read access is public (the repository is public). Write access is Terrence-only by policy. As of this commit, the repository is owned by the personal account `CreigT` and `CreigT` is its only collaborator. The `main` branch is protected: a pull request is required before merging, force pushes and deletions are blocked, and admin enforcement is off.
- **Secrets and data (moved here from the README's former "Security Boundary" section).** Never commit API keys, passwords, tokens, customer data, private business data, production databases, signing secrets, or credentials. `.env.example` holds placeholders only.
- **Agent claims are not trusted by default.** A registry status is a record, not proof. Promotion depends on the evidence in each agent's own repository and on a verified operational card pinned to an exact commit.

## 3. Current enforcement

- The card-as-gate rule ([CARD_GATE.md](CARD_GATE.md)) is active as of the commit that added this card.
- 51 registry entries are tracked in [AGENTS.md](../AGENTS.md). Every entry carries the three required card fields: `CARD_PRESENT`, `CARD_MATCHES_CODE`, `ZERO_TRUST_PROTOCOL`. Three have `CARD_PRESENT: yes` (NetSentinel, ScamShield, and WardenAi).
- NetSentinel (#41) is verified: card present, card matches code, zero-trust enforced, `CARD_VERIFIED_AT` pinned to `89031676001a6680409ba5e4f16e3ad559b90404`. Production deploy `dpl_GC1rFEr55AKPs59EJj5BbGYzy2Tp` still serves application files from `ff7ad98fd03bb61839e8b01c2e4fa5fdadda1a25` (docs-only card refresh; no redeploy).
- ScamShield (#27) is flagged `DOWNGRADE_REVIEW`: it is labeled WORKING and has a security audit and an operational card at `CreigT/scamshield-ai` `docs/OPERATIONAL_CARD.md` (added in `2d638af37ccc8f56b637a6f2a76e198800a8c7e3` on 2026-11-07). The card was checked against current `main` `cd1577c34ac419717928d1fd5ed93986146537dc` on 2026-11-29 (`pytest`: 12 passed). `CARD_MATCHES_CODE` remains no: the card's claim that audit records only hash, verdict, and evidence codes does not fully hold (`POST /api/check` writes additional fields; `POST /api/check-upload` omits `evidence_codes` and writes `filename`). Raw bodies are not stored. Other card claims hold in code. Status is not auto-changed; the review window runs through December 29, 2026.
- There are 47 CONCEPT entries. 46 of them have no card on record; WardenAi (#51) is CONCEPT with `CARD_PRESENT: yes` and `CARD_MATCHES_CODE: no` (the card was not re-verified in the registration pass). Two entries are OUT_OF_SCOPE: Medi-Claim Checker (#43) and SNHU Python Labs (#50).
- Enforcement is manual. There is no CI or automated check in this repository; Terrence is the only approver for promotions and demotions.

## 4. Explicit non-goals

- Not a code host: agent source code does not live here.
- Not a CI system: no workflows, builds or automated tests run from this repository.
- Not a deployment target: nothing in this repository is deployed or served.
- Not proof of an agent's behavior: the registry records verified evidence; it does not replace verification in the agent's own repository.

## 5. Verification points

1. Open [AGENTS.md](../AGENTS.md). Every one of the 51 entries has `CARD_PRESENT`, `CARD_MATCHES_CODE` and `ZERO_TRUST_PROTOCOL` sub-bullets.
2. Any entry above CONCEPT has `CARD_PRESENT: yes`, `CARD_MATCHES_CODE: yes` and a `CARD_VERIFIED_AT` commit hash, or carries a `DOWNGRADE_REVIEW` flag.
3. This card's claims match the repository contents: the folder list in section 2 matches the actual top-level files and folders, there is no application source and no `.github/workflows/` directory, and the entry count in section 3 matches AGENTS.md.
4. Read access check: the repository is public. Write access check: `gh api repos/CreigT/Creignificent-ai-agents-/collaborators` lists only `CreigT`.
5. Every relative Markdown link in the repository resolves to a real file.

## 6. Next secure step

Correct ScamShield's operational card so the audit-log claim matches the code, then re-verify at that commit. The 2026-11-29 check at `cd1577c34ac419717928d1fd5ed93986146537dc` found that other card claims hold, but `CARD_MATCHES_CODE` stays no until the audit record description is accurate (and, preferably, a test asserts that the service does not request the user-supplied URL). Terrence approves the result before the `DOWNGRADE_REVIEW` flag is cleared.

## Related

- Unified security layer operational card: [docs/SECURITY_LAYER_CARD.md](SECURITY_LAYER_CARD.md) (WardenAi, IdMA, SAIEC, agentshield-ai, -hybridsecure-ai-systems, agentpassport, plus AetherMesh-Control-Plane as related).
