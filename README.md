# Creignificent AI Agents

**Open-source AI systems for real-world problems.**  
**Sponsored by CREIGNIFICENT LLC.**

This repository is the master catalog and engineering standard for the AI Agent Spotlight ecosystem.

## Principles

- Solve a specific real-world problem.
- Require human approval for consequential actions.
- Use least-privilege access to tools and data.
- Validate untrusted inputs and AI outputs.
- Keep secrets and customer data out of source control.
- Maintain auditability where appropriate.
- Clearly label project maturity.
- Never present a concept as production-ready.

## Maturity

CONCEPT -> PROTOTYPE -> MVP -> WORKING -> PRODUCTION

A landing page alone does not advance maturity.

## Standard Repository Contract

Every released agent should include README.md, LICENSE, SECURITY.md, CONTRIBUTING.md, CODE_OF_CONDUCT.md, .env.example, architecture/setup documentation, appropriate tests, an explicit maturity status, documented human-approval boundaries, and dependency/license review.

Every agent-related or security-relevant repository must also include, from its first commit:

- A one-page operational card at `docs/OPERATIONAL_CARD.md` with six sections: purpose, trust boundaries, current enforcement, explicit non-goals, verification points, and next secure step. Start from [templates/OPERATIONAL_CARD-TEMPLATE.md](templates/OPERATIONAL_CARD-TEMPLATE.md).
- A README with explicit SECURE, VERIFY and DOCUMENT sections that link to the operational card and include at least one concrete verification walkthrough. Start from [templates/AGENT-README-TEMPLATE.md](templates/AGENT-README-TEMPLATE.md).
- Registry fields `CARD_PRESENT`, `CARD_MATCHES_CODE` and `ZERO_TRUST_PROTOCOL` in [AGENTS.md](AGENTS.md), governed by the [card-as-gate rule](docs/CARD_GATE.md).

See [AGENTS.md](AGENTS.md) for the master registry and [docs/OPEN-SOURCE-CHECKLIST.md](docs/OPEN-SOURCE-CHECKLIST.md) before releasing an agent.

## SECURE

This repository governs and records; it does not execute agent code. Its trust boundaries, access model and secrets rules (formerly the README's Security Boundary section) are in the [operational card](docs/OPERATIONAL_CARD.md#2-trust-boundaries). The status any agent may claim is capped by the [card-as-gate rule](docs/CARD_GATE.md).

Walkthrough:

1. Open [docs/OPERATIONAL_CARD.md](docs/OPERATIONAL_CARD.md) and read section 2, Trust boundaries.
2. Confirm the repository contains only documentation and governance files (Markdown, `LICENSE`, `.env.example`, `.gitignore`, `docs/CODEOWNERS`) plus the folders `agents/`, `docs/` and `templates/`, with no application source and no `.github/workflows/`.
3. Run `gh api repos/CreigT/Creignificent-ai-agents-/collaborators --jq '.[].login'` and confirm the only login is `CreigT`.

## VERIFY

Every claim in the [operational card](docs/OPERATIONAL_CARD.md#5-verification-points) must match the repository contents.

Walkthrough:

1. Open [AGENTS.md](AGENTS.md) and confirm every one of the 51 entries has `CARD_PRESENT`, `CARD_MATCHES_CODE` and `ZERO_TRUST_PROTOCOL`.
2. Confirm every entry above CONCEPT either has `CARD_PRESENT: yes`, `CARD_MATCHES_CODE: yes` and a full-length `CARD_VERIFIED_AT` commit hash, or carries `DOWNGRADE_REVIEW`. Today that means NetSentinel (#41) is verified at `89031676001a6680409ba5e4f16e3ad559b90404` (live site still serves `ff7ad98fd03bb61839e8b01c2e4fa5fdadda1a25`) and ScamShield (#27) is verified at `94066603959b061d1ec9bdba67fa5da580fc3d76`. No entry is flagged.
3. For a verified entry, open the card at the pinned commit (for NetSentinel, the `Card:` link in AGENTS.md) and spot-check one claim against the code at that same commit.
4. Confirm the card's folder list in section 2 matches the actual top-level files and folders.

## How changes land on `main`

`main` is protected and the rules apply to admins too (`enforce_admins: true`, set 2026-11-29). Nobody, including the `CreigT` account, can push to `main` directly. Every change goes through a pull request:

```bash
git switch -c my-change
# edit, then commit with the approved identity
git push -u origin my-change
gh pr create --base main --fill
gh pr merge --squash --delete-branch
```

The PR needs 0 approvals and there are no required checks, so `CreigT` can merge its own PR with `gh`. Force pushes and branch deletion of `main` are blocked. Honest limit: agents also act as `CreigT`, so a merged PR is not proof that Terrence approved it. That needs a separate agent account (O-10, [docs/APPROVER_IDENTITY.md](docs/APPROVER_IDENTITY.md)).

## DOCUMENT

- [docs/OPERATIONAL_CARD.md](docs/OPERATIONAL_CARD.md): this repository's operational card.
- [docs/CARD_GATE.md](docs/CARD_GATE.md): the card-as-gate rule, required fields and markers.
- [AGENTS.md](AGENTS.md): the master registry.
- [docs/OPEN-SOURCE-CHECKLIST.md](docs/OPEN-SOURCE-CHECKLIST.md): the release checklist.
- [templates/](templates/): starter README and operational card for new agents.
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) and [docs/SETUP.md](docs/SETUP.md).

Walkthrough: when the registry or a rule changes, update the [operational card](docs/OPERATIONAL_CARD.md) in the same commit, then re-run the VERIFY steps above.

## Architecture

The common pattern is:

Intake -> Validate -> Analyze -> Policy Gate -> Human Approval when required -> Execute -> Verify -> Audit

## Licensing

The foundation uses Apache License 2.0. Each agent must verify third-party dependency and asset compatibility before release.

## Branding

Projects may display:

> Sponsored by CREIGNIFICENT LLC.

Open-source licensing covers the licensed source code; it does not automatically grant trademark rights.

## Maintainer

CREIGNIFICENT LLC / CreigT
