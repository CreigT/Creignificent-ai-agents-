# Operational Card: [Agent Name]

Copy this file to `docs/OPERATIONAL_CARD.md` in the agent's repository and keep it to one page. Every claim must match the code at the commit recorded in the registry's `CARD_VERIFIED_AT` field. See the [card-as-gate rule](https://github.com/CreigT/Creignificent-ai-agents-/blob/main/docs/CARD_GATE.md).

**Repository:** `[owner/repo]`
**Status:** CONCEPT (new agents enter as CONCEPT)
**Sponsored by CREIGNIFICENT LLC.**

## 1. Purpose
What problem this agent solves, for whom, in one or two sentences.

## 2. Trust boundaries
What the agent can read, write and call. What data leaves the user's control, if any. Which actions require human approval. Who has write access to the repository.

## 3. Current enforcement
Controls that are actually implemented today, with file paths. State the zero-trust status: `enforced`, `partial` or `unverified`.

## 4. Explicit non-goals
What this agent does not do and must not be described as doing.

## 5. Verification points
Concrete checks a reviewer can run to confirm each claim above (commands, files to open, expected results).

## 6. Next secure step
The single most important security improvement to make next.
