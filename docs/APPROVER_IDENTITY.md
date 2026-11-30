# Approver identity: design and partial implementation (O-10)

> **Status: PARTIAL. Built where no new account is needed; NOT enforced.** Approved by Terrence on 2026-11-29 (t110u). What exists now:
> - **Verifier (Proof A):** `scripts/verify_approval.py` in `CreigT/creignificent-repo-template` (template `main` `2610bb55c42a15aed8535121d564d51b724ff002`), 11 unit tests. It approves a PR only if `CreigT` approved its current head and the author is someone else; anything missing fails closed. It runs as the informational `Approver Identity` workflow, which never blocks. On template PR #2 it reported `NOT APPROVED - author is CreigT` (run 46361330272), as expected.
> - **CODEOWNERS** `* @CreigT` in the template (`.github/CODEOWNERS`) and in this repo (`docs/CODEOWNERS`). It requests Terrence's review; it is not required.
> - **`enforce_admins: true`** on `main` here and in the template, so admin pushes no longer bypass the PR rule. PRs still need 0 approvals.
>
> **The one remaining step that needs Terrence:** create a separate GitHub machine account (or a GitHub App) for agents, give it write but not admin access to the in-scope repos, and sign the agent box's `gh` in as that account instead of `CreigT`. Agents can't do this. After that: add `--enforce` to the workflow, make `approver-identity` a required status check, require 1 code-owner review, and turn on "Dismiss stale approvals". Proof B (signed commits with an allow-listed key) is not built.
>
> Sponsored by **CREIGNIFICENT LLC** · Owner and sole approver: Terrence Creig · Drafted 2026-11-29

## 1. Problem

The security layer card says Terrence Creig is the only approver for ACT-level actions (section 3, rules 2 and 3). Today that is **policy only**:

- No repo checks *who* approved. SAIEC checks an approver role, AetherMesh checks a role token, WardenAi checks `owner`/`admin`, IdMA checks a scope. Each proves the caller holds a credential, not that the caller is Terrence.
- Agents relay approvals in chat ("Terrence said go"). The layer can't tell a real approval from an agent's claim.
- **Agents currently act on GitHub as `CreigT`.** The `gh` CLI on the agent box is signed in as `CreigT`, and agent commits use Terrence's name and no-reply email. So "the actor was `CreigT`" doesn't prove a human approved anything. Any design that checks only the account name is defeated by today's setup.

## 2. Proposal

Bind every approval to the GitHub account **`CreigT`**, and make sure that only Terrence can produce that proof. One of these two proofs is required for every ACT-level change.

### Proof A: PR approval or merge by `CreigT`, with agents on a separate identity

1. Agents stop using `CreigT` credentials. Each agent gets its own non-human GitHub identity (a GitHub App installation or a dedicated machine account) with write access to branches but not admin.
2. Agents open pull requests from that identity. They never push to `main`.
3. Branch protection on `main` in each in-scope repo:
   - require a pull request, with **1 approving review**,
   - restrict who can approve or merge to `CreigT` (CODEOWNERS with `* @CreigT` plus "Require review from Code Owners"),
   - **enforce for admins** (today `enforce_admins` is false on the registry repo, so admin pushes bypass the rule),
   - block force pushes and deletions (already on for the registry repo).
4. GitHub already refuses to let a PR's author approve their own PR. Because agents author as a different identity, a `CreigT` approval can only come from someone signed in as `CreigT`.

The approval record is the GitHub review event: `user.login == "CreigT"`, `state == "APPROVED"`, tied to the exact head commit SHA. A new push after approval dismisses it ("Dismiss stale approvals").

### Proof B: a commit or tag signed by Terrence's verified key

For changes that don't go through a PR (for example, a release tag that triggers a deploy):

1. Terrence registers a signing key on `CreigT` (SSH or GPG), ideally on a hardware key, so it never sits on the agent box.
2. The approval is a signed tag or commit whose GitHub verification is `verified: true` **and** whose signing key fingerprint is on an allow-list kept in this repo (`docs/approver-keys.txt`, proposed).
3. Agents must never hold that key. The agent box must not have it in any keyring or ssh-agent.

### Agents can't self-approve

- No agent credential may approve a PR, merge to `main`, create a signed tag, or hold the approver signing key.
- An approval that comes from the same identity that authored the change is rejected, even if that identity is `CreigT`.
- An approval relayed in chat, a task description, a commit message or a PR comment is never an approval (card section 3, rule 3). Only the GitHub review event (Proof A) or the verified signature (Proof B) counts.
- Missing, stale, mismatched or unverifiable approval fails closed: the action is blocked, logged and reported.

## 3. What code would enforce it later

As of 2026-11-29: the Proof A verifier logic and CODEOWNERS exist in the template (informational, see the status box at the top), and `enforce_admins` is on for this repo and the template. Everything else in this table is future work, and each item needs Terrence's approval.

| Where | What it would do | Test that would prove it |
|---|---|---|
| GitHub settings (each in-scope repo) | CODEOWNERS `* @CreigT`; branch protection with 1 code-owner review, `enforce_admins: true`, stale-review dismissal. | `gh api .../branches/main/protection` shows those values; an agent-identity push to `main` is rejected. |
| Agent identities | Move agents off `CreigT` to a GitHub App or machine account with no admin and no approve rights. | An agent token calling the review API to approve gets 403/422; `gh auth status` on the agent box no longer shows `CreigT`. |
| Shared verifier (proposed home: SAIEC, which already has one-time, action-bound approvals) | `verify_approval(repo, sha, action)`: fetches PR reviews for `sha`, requires an `APPROVED` review by `CreigT` on the current head, author ≠ approver; or checks a `verified` signature with an allow-listed fingerprint. Returns a one-time approval bound to `sha` and the action, with an expiry. | Unit tests with recorded GitHub API responses: approved by `CreigT` → allow; approved by another user → deny; author == approver → deny; stale (head moved) → deny; unsigned or unknown key → deny; replay → deny. |
| WardenAi | REVIEW approvals (`server/controlPlaneRoutes.ts`) call the verifier instead of trusting the `owner`/`admin` role alone. | An `owner` session without a matching `CreigT` approval can't approve a REVIEW action. |
| AetherMesh | Queue resolve and thaw require a verifier-issued approval in addition to the role token. | The role token alone gets 403; the token plus a valid approval gets 200, once. |
| IdMA | Issuing `identity:issue` scope requires a verifier-issued approval. | Bootstrap issuance of `identity:issue` without an approval is refused. |
| CI in each repo | A required status check that fails if the merge commit lacks a qualifying `CreigT` approval. | A PR merged without one shows the check failing. |

## 4. Decisions still needed from Terrence

1. Whether agents move to a GitHub App or a machine account.
2. Whether to turn on `enforce_admins` and CODEOWNERS for the registry repo first, as the pilot.
3. Whether his signing key lives on a hardware key, and which key type.
4. Which repo owns the shared verifier (proposal: SAIEC).

## Truth Test

Checked on 2026-11-29 (PST) against `CreigT/Creignificent-ai-agents-` `main`:

- Branch protection on `main`: `gh api repos/CreigT/Creignificent-ai-agents-/branches/main/protection` returned 0 required approving reviews, `enforce_admins: false` and required signatures `false`.
- The registry's latest commit at the time of drafting (`4dfa6c384350014429e9af577c94fd4a89c99ad6`) has GitHub verification `false`. It was pushed by an agent signed in as `CreigT`, which is the gap described in section 1.
- No repo in the security layer calls GitHub to verify an approver. This is based on the code read for `SECURITY_LAYER_CARD.md`; there's no new code to check.
- Update, 2026-11-29 (fifth pass): `enforce_admins` is now `true` on this repo's `main` (see the security layer card, Fifth pass). Required approving reviews stay at 0 and required signatures stay off.
- **Not verified:** whether a GitHub App can be set up without new paid services (GitHub Apps are free, but that wasn't tested); CODEOWNERS behavior on private repos under the current plan.
