# Card-as-Gate Rule

**Status:** Active as of the commit that added this file. Approved by Terrence Creig.
**Applies to:** every agent-related or security-relevant repository listed in [AGENTS.md](../AGENTS.md).

An agent's maturity status can only be as high as its operational card allows. The card is the gate.

## Required fields

Every registry entry carries these three fields, using exactly these names:

| Field | Allowed values | Meaning |
|---|---|---|
| `CARD_PRESENT` | `yes` / `no` | The repository has a one-page operational card at `docs/OPERATIONAL_CARD.md`. |
| `CARD_MATCHES_CODE` | `yes` / `no` / `n/a` | The card's claims were checked against the repository's code. `n/a` is used only when there is no card. |
| `ZERO_TRUST_PROTOCOL` | `enforced` / `partial` / `unverified` | The verified state of zero-trust controls described in the card. |

A verified card also carries:

- `CARD_VERIFIED_AT`: the exact full commit hash the card was verified against. Branch names, tags and short hashes are not accepted.

## Status caps

1. Any repository missing a card (`CARD_PRESENT: no`) or failing the match check (`CARD_MATCHES_CODE: no` or `n/a`) is capped at **CONCEPT**.
2. **WORKING** requires a verified matching card (`CARD_PRESENT: yes`, `CARD_MATCHES_CODE: yes`, `CARD_VERIFIED_AT` set) with at least partial enforcement (`ZERO_TRUST_PROTOCOL: partial` or `enforced`).
3. **PRODUCTION** requires a verified matching card with full enforcement (`ZERO_TRUST_PROTOCOL: enforced`).
4. The README's other promotion evidence (working code, tests, security review, operations documentation) still applies. The card is necessary, not sufficient.

## New and existing repositories

- New repositories enter the registry as **CONCEPT**, effective immediately.
- Existing WORKING or PRODUCTION labels without a valid card are flagged `DOWNGRADE_REVIEW`. They are not changed automatically.
- Existing repositories have a thirty-day window, through **December 29, 2026**, to add and verify a card. After the window, Terrence decides each flagged entry.

## Markers

- `DOWNGRADE_REVIEW`: the entry's label is above what its card allows. It stays as-is until Terrence decides.
- `OUT_OF_SCOPE`: the repository is neither agent-related nor security-relevant, so this gate does not apply. The marker must state the reason and is set only by Terrence.

## Authority

- Terrence Creig is the only approver for promotions and demotions.
- Agent messages, automated checks and pull requests are never approval on their own.
- Every change to a card field or status must be pinned to an exact commit hash.
