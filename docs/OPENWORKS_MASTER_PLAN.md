# OPENWORKS MASTER PLAN — Complete Application & Strategy File
Prepared: November 28, 2026 | Owner: Terrence Creig (Creignificent LLC)
Status: VERIFIED by Opportunities Scout bot + Captain AI inventory. Nothing submitted.
FINAL FORM DRAFTS LOCKED: Nov 28, 2026 (Opportunities Scout rewrite, 129 words, zero brackets).

================================================================================
PART 1 — PROGRAM OVERVIEW
================================================================================

## What OpenWorks Is
OpenAI launched OpenWorks on November 23, 2026 (date from news coverage; official
page does not state it). It builds a nationwide network of local OpenWorks
Partners — AI-skilled individuals or small teams — who give free, hands-on AI
help to independently owned U.S. small businesses.

Official page: https://openai.com/openworks
Partner form: https://openai.com/form/openworks-partner/
Help article (updated Nov 26): https://help.openai.com/en/articles/20001724-how-to-apply-to-openworks-and-follow-up-on-your-application

## What Partners Get
- Stipend of UP TO $8,000/month (contractor arrangement)
- Tools and resources
- Monthly community workshop support
- A partner community
UNCONFIRMED: how the stipend amount is calculated and how long it is paid.

## What Businesses Get (separate track)
- Free one-on-one AI help on a project THEY choose
- 3 months of ChatGPT Business at no cost
- Eligible: restaurants, retailers, service firms, manufacturers
- Excluded: software/SaaS, venture-backed, PE-owned businesses

================================================================================
PART 2 — ELIGIBILITY (QUOTED FROM OPENAI)
================================================================================

- "We're looking for technically skilled and curious individuals and small teams
  committed to helping local businesses thrive."
- "Software and AI consultancies are encouraged to apply alongside their
  existing client work."
- No published age, degree, citizenship, or entity-type requirement.
- Personal email allowed; enter "N/A" if no company.
- Pilot prefers in-person work with U.S. small businesses.
- The SaaS/software ban applies to BUSINESSES requesting help, NOT to partners.
  -> Creignificent LLC and all AI projects do NOT disqualify Terrence as a partner.
  -> Do NOT apply for help on the business form for an AI/SaaS project.

================================================================================
PART 3 — TIME COMMITMENT
================================================================================

- Minimum: 4 full days per month providing free, hands-on AI help to local
  small businesses
- Plus 1 monthly community workshop
- The form asks a yes/no checkbox on this commitment. This is the floor, not
  a ceiling.

================================================================================
PART 4 — PILOT COMMUNITIES
================================================================================

20 communities total. Los Angeles is live, along with Chicago, New York,
Seattle, Austin, Atlanta, Fargo, and ~13 others.
Fontana / Inland Empire are NOT listed. The form asks whether you can work
in person in the city you list — Terrence would list Los Angeles area and
commute from Fontana. UNCONFIRMED whether OpenAI accepts Inland Empire
commuters as LA-area.

================================================================================
PART 5 — THE PARTNER FORM (FIELD BY FIELD)
================================================================================

1. Name, email, company (or N/A), city/state
2. Can you work in person in that city? (yes/no)
3. One real AI problem you solved and what changed as a result
4. Checkboxes for hands-on experience areas
5. Yes to the 4-days/month + workshop commitment
6. One LinkedIn, X, or portfolio link

HARD RULES:
- Captcha on submit; the on-screen message is your ONLY confirmation
- OpenAI emails you ONLY if they move forward
- You CANNOT edit an application after submitting
- Do NOT submit twice
- No published deadline; page says "We're recruiting our first OpenWorks Partners"

================================================================================
PART 6 — FORM ANSWER: "ONE REAL AI PROBLEM YOU SOLVED AND WHAT CHANGED"
================================================================================

## MAIN ANSWER — LabelFoundry (FINAL, 129 words, zero brackets)

I built LabelFoundry, an AI engine that writes short descriptions of security
threats and labels them for teams that work in a security operations center.
The problem is that AI-written examples can be wrong, and bad data is worse
than none. So every night the engine writes new rows, and only the ones that
pass a truth test are kept. In the run at 12:17 AM PT on Nov 28, 12 rows
passed and 8 were added. The result is a 49-row gated dataset on Hugging Face
(TcCreig/labelfoundry-soc-threat-descriptions), licensed CC-BY-NC-4.0, with 341
downloads so far. I also launched an early-access page with a $5 offer, but I
haven't turned on sales yet. What changed is that the idea is now a working,
quality-checked dataset that people are actually downloading.

## BACKUP ANSWER — Janitorial Quotes (FINAL, verified only)

In my janitorial business, Creignificent LLC, an AI agent logs every quote I
send in a shared spreadsheet and drafts the follow-up emails, so I can see at
a glance which quotes still need a follow-up.

## REJECTED ANSWER — PatchSweep
Reason: design doc only, no repo, no working build, no measurable results.
Cannot be submitted as "a real problem you solved."

NOTE: Stripe Payment Link for LabelFoundry exists only on Terrence's computer
and is not live. Omitted from form answer deliberately.

================================================================================
PART 7 — RECOMMENDED LINKS (pick ONE for the form)
================================================================================

1. GitHub: https://github.com/CreigT (PRIMARY — 195 repos, shows build volume)
2. LinkedIn: terrence-creig-627574100
3. X: @CryptoMentionss
4. Hugging Face: https://hf.co/TcCreig (dataset proof for LabelFoundry)

================================================================================
PART 8 — PROJECT INVENTORY (from Captain AI, Nov 28, 2026)
================================================================================

Master registry: CreigT/Creignificent-ai-agents-/AGENTS.md — 51 entries listed
(re-counted Nov 29, 2026), 47 CONCEPT (including #49 AgentPassport, labeled
demo-only, non-enforcing), 1 WORKING (#27 ScamShield AI), 1 PRODUCTION (#41
NetSentinel), 2 OUT_OF_SCOPE (#43 Medi-Claim Checker, #50 SNHU Python Labs).
195 GitHub repos total scanned.
NOTE: of the 7 unregistered priority projects below, WardenAI was added on
Nov 29 (#51, CONCEPT). The other 6 are still NOT in the registry: LabelFoundry,
SecureQuote Lite, HushPic, Paperclip (third-party fork), the daily commerce
modules and ThreatSphere. ScamShield AI was already registered (#27).

## Closest to Revenue

LABELFOUNDRY — Not in registry. Showcase live, engine in progress.
Repo: CreigT/LabelFoundry. Synthetic cyber training data for SOC teams.
Docs: docs/OPERATIONAL_CARD.md, docs/VERIFY_WALKTHROUGH.md.
Live early-access page (labelfoundry-early-access.vercel.app) with $5 offer;
Buy button OFF. Stripe Payment Link exists in local config only.
HF dataset (TcCreig/labelfoundry-soc-threat-descriptions): 49 rows, 341
downloads, gated, CC-BY-NC-4.0, no payments.
Engine (CreigT/LabelFoundry-Engine, private): last run Nov 28 12:17 AM PT —
12 passed, 8 added. Truth test required before release.
Paperclip pipeline (CreigT/labelfoundry-paperclip, private): agent-run pipeline
with docs/GROUNDED_PIPELINE.md and releases/v0.1/DATA_CARD.md.
NEXT SECURE STEP (from op card): "Document the quality-gate criteria (without
exposing implementation) in the private system and add a short verification note
for any future public release that confirms schema and curation bounds."

SECUREQUOTE LITE — Not in registry. Most complete SaaS code.
Repo: CreigT/securequote-lite. AI suggests a service-business price; human
approves. Deployed at securequote-lite-eta.vercel.app but database, Stripe,
and email are NOT connected. Stripe code for $49/mo is written.
LAUNCH_CHECKLIST.md step 1: create free Postgres (Neon/Supabase), set
DATABASE_URL. Then session secret, Stripe test mode, email.
No op card.

WARDENAI — Registry #51, CONCEPT (added Nov 29). Prototype.
Repo: CreigT/WardenAi. Zero-trust control for AI agents: allow/review/deny
each action, audit log, kill switch. Op card + verify walkthrough + hybrid
crypto doc exist. No deployment found. Stripe plan code exists, no keys.

HUSHPIC — Not in registry. Front end only (last commit Sep 4).
Repo: CreigT/HushPic. In-browser image tools, free tier + Pro $9/mo.
No op card. Vercel address returns 404. Checkout is simulated.

SCAMSHIELD AI — Registry #27, WORKING.
Repo: CreigT/scamshield-ai. Scores suspicious messages/links without opening
them. Op card present, CI green, release check passed. No release tag, no
live site. Repo description says "Production" — conflicts with registry.

PAPERCLIP — Third-party fork. CreigT/paperclip. Local agent manager running
the LabelFoundry pipeline.

DAILY COMMERCE MODULES — ~45 storefront repos (ai-commerce-autonomous-
storefront, cove-shop, simpledigi, etc.). A few live on Vercel. No real
payments verified. No op cards.

THREATSPHERE — Has op card. Feeds the PatchSweep story (CISA KEV monitoring).

## CONCEPT (47 registry entries as of Nov 29) — selected matches
#5 LeadForge (LEADFORGEv3) | #6 ContractShield (live on Vercel) |
#26 HomeSafe (live on Vercel) | #28 ProofCart, #30 ReturnGuard, #35
RenewalWatch, #38 RecallWatch, #40 DayMate (mostly stubs) | #1 Opportunity
Scout (no repo — this is the bot that verified OpenWorks).

## Early Scaffolds
16 small security apps in daily-apps/ (spoofcheck, breachbell, leadsift...) and
5 in app-scaffolds-2026-11/ (ClickPause, KeyRoster, PayeeProof, FirstHour,
RedactDesk). All stubs.

================================================================================
PART 9 — SEQUENCING PLAN
================================================================================

1. PARTNER APPLICATION IS PRIMARY — it pays the stipend.
2. BUSINESS ENROLLMENT IS SECONDARY — free help + 3 months ChatGPT Business
   for Creignificent's ops layer (email, scheduling, client follow-up).
3. Do NOT apply to both in a way that reads as farming the program.
4. Partner lane first. Business signup as a separate, legitimate use.
5. Do NOT submit the business form with an AI/SaaS project for help.

WHY PARTNER FIRST: 4 days/month of paid AI coaching for local businesses IS
the AI Business Automation service Terrence is already trying to sell. Every
OpenWorks engagement becomes a case study and warm referral for the paid
version. The stipend funds validation of the exact product under Creignificent.

================================================================================
PART 10 — RISKS AND GAPS
================================================================================

1. STIPEND MATH UNCONFIRMED — "up to $8,000" could be prorated, milestone-
   based, or require full 4-day months. Read the contractor terms before
   counting on income.
2. IN-PERSON REQUIREMENT — LA pilot prefers in-person. Fontana to LA is a
   real commute; confirm OpenAI accepts it before committing 4 days/month.
3. NO EDIT / NO RESUBMIT — one shot at the form. Verify every number the
   night before submitting.
4. LABELFOUNDRY BUY BUTTON IS OFF — the $5 Stripe link is local-only. If
   OpenAI asks for proof of sales, there are none yet. Downloads (341) are
   the verifiable metric.
5. REGISTRY DRIFT — 6 priority projects still missing from AGENTS.md
   (LabelFoundry, SecureQuote Lite, HushPic, Paperclip, daily commerce
   modules, ThreatSphere). WardenAI was added Nov 29 (#51).
6. SECUREQUOTE LITE HAS NO OP CARD — violates the Nov 7 standard for
   security-relevant repos. Fix before any public push.

================================================================================
PART 11 — NEXT ACTIONS (IN ORDER)
================================================================================

1. [ ] Confirm 4 days/month in LA is realistic for Terrence's schedule
   (SNHU, janitorial ops, family).
2. [x] Re-verify LabelFoundry HF numbers — DONE via Captain AI Nov 28 inventory.
3. [x] Finalize PatchSweep -> LabelFoundry swap in the form answer (DONE).
4. [ ] Select ONE link (recommend GitHub CreigT or HF TcCreig).
5. [ ] Fill the partner form. Review every field on-screen. Submit ONCE.
6. [ ] After partner acceptance (or in parallel, carefully): enroll
   Creignificent on the business side for free help + ChatGPT Business.
7. [ ] Approve Captain AI's registry update for the 6 still-missing projects
   (WardenAI added Nov 29 as #51).
8. [ ] Add op card to SecureQuote Lite per the Nov 7 standard.
9. [ ] Turn on LabelFoundry's live Stripe link ONLY with explicit yes.
10. [ ] NOTHING submitted without Terrence's explicit yes at each step.

================================================================================
Sponsored by CREIGNIFICENT LLC.
File generated Nov 28, 2026. Updated Nov 28, 2026 with final form drafts.
Sources: OpenAI official pages + help article (Nov 26 update), Opportunities
Scout verification, Captain AI master registry scan. All claims labeled
VERIFIED, UNCONFIRMED, or REJECTED.
================================================================================