# Open-Source Release Checklist

## Identity
- [ ] Name and purpose are clear.
- [ ] Repository description matches actual capability.
- [ ] Maturity status is accurate.
- [ ] CREIGNIFICENT LLC branding is correct.

## Repository Contract
- [ ] README.md
- [ ] LICENSE
- [ ] CONTRIBUTING.md
- [ ] SECURITY.md
- [ ] CODE_OF_CONDUCT.md
- [ ] CHANGELOG.md
- [ ] .env.example
- [ ] .gitignore
- [ ] docs/ARCHITECTURE.md
- [ ] docs/SETUP.md
- [ ] docs/SECURITY.md
- [ ] docs/ROADMAP.md
- [ ] src/ or documented framework-native source structure
- [ ] tests/
- [ ] examples/
- [ ] “Sponsored by CREIGNIFICENT LLC” retained in project presentation

## Operational Card and Card Gate
Required from the first commit for every agent-related or security-relevant repository. See [CARD_GATE.md](CARD_GATE.md).
- [ ] docs/OPERATIONAL_CARD.md exists (start from [templates/OPERATIONAL_CARD-TEMPLATE.md](../templates/OPERATIONAL_CARD-TEMPLATE.md)) and fits on one page.
- [ ] Card has all six sections: purpose, trust boundaries, current enforcement, explicit non-goals, verification points, next secure step.
- [ ] README has explicit SECURE, VERIFY and DOCUMENT sections, each linking to docs/OPERATIONAL_CARD.md.
- [ ] README includes at least one concrete verification walkthrough.
- [ ] Card claims were checked against the code; registry records `CARD_PRESENT`, `CARD_MATCHES_CODE` and `ZERO_TRUST_PROTOCOL`.
- [ ] `CARD_VERIFIED_AT` is pinned to the exact full commit hash that was verified.
- [ ] Claimed status does not exceed the card-gate cap (no matching card: CONCEPT; WORKING: partial or enforced; PRODUCTION: enforced).
- [ ] Promotion approved by Terrence.

## Source
- [ ] Core workflow is implemented for claimed maturity.
- [ ] Demo behavior is not described as production functionality.
- [ ] Dead/generated junk is removed.
- [ ] .gitignore is appropriate.

## Security
- [ ] Secret scan completed.
- [ ] No real credentials or customer data.
- [ ] .env.example contains placeholders only.
- [ ] Authentication and authorization reviewed.
- [ ] Tenant isolation tested when applicable.
- [ ] Tool permissions follow least privilege.
- [ ] Consequential actions have documented approval controls.
- [ ] AI/tool inputs are validated.

## Licensing
- [ ] Project license selected.
- [ ] Dependency licenses reviewed.
- [ ] Images, fonts, datasets, and assets have compatible rights.
- [ ] Third-party notices included when required.

## Quality
- [ ] Clean install tested from a fresh checkout.
- [ ] Automated tests pass.
- [ ] Build passes.
- [ ] Setup instructions reproduce the working application.
- [ ] Failure modes are documented.
- [ ] No unsupported production-readiness claims.

## Release
- [ ] Release notes prepared.
- [ ] Version/tag selected.
- [ ] Public repository reviewed after publication.
