# CREIGNIFICENT SEO & AI Discoverability Standard (CSADS v1.0)

Approved policy direction: December 14, 2026. Sponsored by CREIGNIFICENT LLC.
Applies to new and maintained public-facing web applications; private and local-only surfaces are excluded from indexing, not security review.

## Required controls
- Unique descriptive titles, meta descriptions, canonical URLs, semantic headings, descriptive links and image alt text.
- Branded favicon, Open Graph images and metadata, X Card metadata.
- Crawlable public HTML, responsive mobile layout, compressed assets, valid HTTP statuses, sitemap.xml and robots.txt consistent with canonical public URLs.
- Accurate applicable Schema.org JSON-LD; no invented ratings, reviews, claims or AI-specific markup requirements.
- Useful original content, clear publisher identity and trustworthy source attribution. Search Console and Bing Webmaster Tools readiness; verify ownership and submit sitemap only when authorized.
- HTTPS; authenticated and authorized private routes, no confidential data in public HTML, metadata, sitemap or structured data. noindex and robots.txt are not access controls.
- WCAG 2.2 AA target, including manual checks; Lighthouse alone cannot certify accessibility.

## Internal acceptance targets
Lighthouse SEO 100, Performance >=90, Accessibility >=95, Best Practices >=95 on representative public pages using recorded test settings. Core Web Vitals good thresholds: LCP <=2.5 s, INP <=200 ms, CLS <=0.1 at the 75th percentile of field visits. Lab measurements are not field evidence; absent field data must be marked unverified.

## Delivery and verification
Inspect existing framework and preserve functionality. Use native metadata APIs and reusable components, avoid unnecessary dependencies. Add automated checks to project CI for metadata, canonical URLs, sitemap/robots consistency, broken links, public/private route behavior and applicable structured data. Run Lighthouse and manual accessibility checks. Record deployment URL, exact commit SHA, test commands, settings, results, failures, retest evidence and limitations in docs/SEO_AUDIT.md and docs/SEO_ACCEPTANCE_REPORT.md. Never claim indexing, compliance or scores without evidence.

## Governance gate
Applicable projects must demonstrate compliance before Agent-Proof approval or new production promotion; existing status labels are not automatically changed. Report each requirement PASS, FAIL, UNVERIFIED or N/A with evidence or rationale. Unverified or failed requirements block approval unless Terrence explicitly accepts a documented exception; privacy and access control failures must be fixed. Existing card-as-gate, zero-trust and anti-slop requirements remain intact. No ranking or indexing guarantee.

## References
- https://developers.google.com/search/docs/essentials
- https://developers.google.com/search/docs/appearance/ai-features
- https://web.dev/articles/vitals
- https://www.w3.org/TR/WCAG22/
- https://validator.schema.org/

Central policy does not automatically modify downstream repositories. Each project must adopt this standard, implement its controls, and run its own checks.
