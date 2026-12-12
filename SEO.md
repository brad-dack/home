# SEO record: fourfoxes.com.au

Repo-only file (removed by the deploy workflow, not published). Read this before SEO work on the site.

## Site profile

| | |
| --- | --- |
| Goal action | AML: enquiry via the `/aml/` contact form (Formspree) or email to `aml@fourfoxes.com.au`. Grow: free Google profile check request (form not built yet) |
| Site type | Professional/B2B service with compliance (YMYL) content, plus a local service section (Grow) to come |
| Audience and place | AML: real estate agencies Australia-wide (small to medium, not franchises). Grow: local businesses, Perth first |
| Trust level | YMYL. Every AML rule, date or threshold needs a primary source (AUSTRAC or legislation) with a "checked on" date |
| Data available | GA4 `G-ZTELW1SDRV` (event `generate_lead` on the AML form). Search Console status unknown. Bing Webmaster Tools not set up as far as known |

### Money pages and the search each should own

| Page | Primary search |
| --- | --- |
| `/aml/` | AML checks for real estate agents (KYC/PEP/sanctions, pricing) |
| `/how-it-works/` | AML compliance steps / process and costs for real estate agents |
| `/` | Brand (Four Foxes Consulting). Hub only, not targeting a service search |
| `/grow/` (planned) | Google Business Profile management and reviews, Perth |

Related: the guide pages on `verify.fourfoxes.com.au` (separate repo) cover "do real estate agents need AML", KYC, KYB and PEP/sanctions.

## AI question set (to run monthly once live)

Run each in ChatGPT, Claude, Gemini and Grok, signed out, 3 runs each. Record: site cited, brand named, competitors named.

1. Do real estate agents in Australia need an AML/CTF program?
2. How much does an AML check cost for a real estate agent in Australia?
3. Cheapest KYC check for real estate agents Australia
4. Best AML software for small real estate agencies in Australia
5. What does AUSTRAC require real estate agents to do from July 2026?
6. Can a real estate agent rely on the conveyancer's AML checks?
7. How do I verify a vendor's identity for AML as a real estate agent?
8. Who can do an independent AML review for a real estate agency?
9. AML health check for real estate agency
10. How to get more Google reviews for a small business in Perth

Results: none yet.

## Audit history

### 12 Dec 2026: pre-launch audit of `/` (new hub) and `/aml/` (local, not deployed)

Top findings:
1. Compliance claims on `/aml/` need checking and sourcing: "Program Parts A & B" may be outdated after the 2024 reforms; "independent reviews every 2–3 years" and "AUSTRAC will notify you when your audit [is] due" are unsourced (the notify claim looks wrong); the "1 July 2026" badge is correct but unlinked ([AUSTRAC source](https://www.austrac.gov.au/news-and-media/news/anti-money-laundering-and-counter-terrorism-laws-cover-thousands-more-businesses), checked 12 Dec 2026).
2. Ranking risk from moving AML content off `/`, and duplicate copy between `/aml/` and the verify.fourfoxes.com.au landing page.
3. On-page tidy-ups: `/aml/` title 64 chars (suggested `AML Checks for Real Estate Agents, $13.50 | Four Foxes`), description 197 chars (cut to about 150), slogan H2s instead of search phrases, author shown as "Brad" only with no "last reviewed" date, `provider` on `ProfessionalService` schema (use `Service`), hub title mixes national AML with "Perth".

Already fine: one H1 and self-canonical per page, `/aml/` in sitemap, robots.txt allows all and lists the sitemap, no old `/#...` anchors left, LCP is text, no invented results or testimonials.

Status: findings reported, no fixes applied yet.

## Decisions

- 10 Dec 2026: homepage becomes a neutral hub; AML content moves to `/aml/` with Verify first; `/how-it-works/` keeps its URL. See `docs/SITE_SPLIT_PLAN.md`.
- 10 Dec 2026: Grow side of the hub stays "Coming soon" with no link until `/grow/` exists, so no empty page is indexed.
- 12 Dec 2026: no Grow prices on the hub while they're being tested.

## Dated checks

- **Before deploying the hub and `/aml/`:** export Search Console queries, clicks and impressions for `/` over the last 3 months (the baseline). Without it the move can't be judged.
- **4 to 6 weeks after deploy:** compare AML clicks to `/` + `/aml/` combined against the baseline (equal 28-day windows). Rollback trigger from the split plan: AML clicks from Search down more than 50% for 3 weeks running with no recovery trend.
- **After deploy:** submit the sitemap and request indexing of `/aml/` in Search Console; run Google's Rich Results Test on `/` and `/aml/`; confirm GA4 fires on both.
- **Once the verify repo is updated:** check which URL Google shows for "AML checks real estate agents" (should be `/aml/`, not the verify landing page).
