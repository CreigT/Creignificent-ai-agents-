# [Agent Name]

**[One-sentence purpose]**  
**Sponsored by CREIGNIFICENT LLC.**

**Status:** CONCEPT | PROTOTYPE | MVP | WORKING | PRODUCTION (new agents start at CONCEPT; status is capped by the [card-as-gate rule](https://github.com/CreigT/Creignificent-ai-agents-/blob/main/docs/CARD_GATE.md))  
**Version:** x.y.z

## Problem
Describe the specific problem and intended users.

## What the Agent Does
Describe only implemented behavior for the current status.

## Workflow
Intake → Validate → Analyze → Policy Gate → Human Approval when required → Execute → Verify → Audit

## Repository Contract
Every release-ready agent repository follows:

```text
agent-name/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── SECURITY.md
├── CODE_OF_CONDUCT.md
├── CHANGELOG.md
├── .env.example
├── .gitignore
├── docs/
│   ├── OPERATIONAL_CARD.md
│   ├── ARCHITECTURE.md
│   ├── SETUP.md
│   ├── SECURITY.md
│   └── ROADMAP.md
├── src/
├── tests/
└── examples/
```

Framework-native application directories may coexist with `src/` when required, but the contract documentation, tests, examples, and governance files remain mandatory.

## SECURE
Trust boundaries, current enforcement and non-goals are in the [operational card](docs/OPERATIONAL_CARD.md). Start the card from `templates/OPERATIONAL_CARD-TEMPLATE.md` in the master registry repository.

Walkthrough: open [docs/OPERATIONAL_CARD.md](docs/OPERATIONAL_CARD.md), read section 2 (Trust boundaries), and confirm each listed boundary is enforced at the file path given in section 3 (Current enforcement).

## VERIFY
Every claim in the [operational card](docs/OPERATIONAL_CARD.md) must match the code at the commit recorded as `CARD_VERIFIED_AT` in the master registry.

Walkthrough:
1. Check out the commit recorded as `CARD_VERIFIED_AT`.
2. Run each check in section 5 (Verification points) of [docs/OPERATIONAL_CARD.md](docs/OPERATIONAL_CARD.md), for example: `[command]` and confirm `[expected result]`.
3. Confirm the README's Status does not exceed what the card allows under the card-as-gate rule.

## DOCUMENT
- [docs/OPERATIONAL_CARD.md](docs/OPERATIONAL_CARD.md): one-page operational card.
- `docs/ARCHITECTURE.md`, `docs/SETUP.md`, `docs/SECURITY.md`, `docs/ROADMAP.md`.

Walkthrough: when code changes a trust boundary or control, update the [operational card](docs/OPERATIONAL_CARD.md) in the same commit and re-run the VERIFY steps.

## Architecture
See `docs/ARCHITECTURE.md`.

## Human Approval Boundary
State what the AI may propose and what requires a person to approve.

## Security
See `SECURITY.md` and `docs/SECURITY.md`.

## Setup
See `docs/SETUP.md`.

## Testing
Document exact commands and coverage.

## Limitations
Be explicit about incomplete or experimental functionality.

## Roadmap
See `docs/ROADMAP.md`.

## License
State the project license after dependency and asset review.

## Contributing
See `CONTRIBUTING.md`.
