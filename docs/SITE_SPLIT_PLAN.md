# Plan: split fourfoxes.com.au into AML and local marketing

Status: steps 0, 2, 3, 4 and 8 built locally on 10 to 12 Dec 2026, **not yet committed or deployed**. Steps 1, 5, 6, 7 (marketing part) and 9 not started. Written 10 Dec 2026, updated 12 Dec 2026.
Target: live before the first GBP client conversations in January 2027.

## Progress

| Step | State |
| --- | --- |
| 0. Stop publishing `docs/` and `.claude/` | Done locally (`deploy.yml`) |
| 1. Shared CSS | Skipped for now, CSS stays inline per page |
| 2. `/aml/` | Done locally, Verify-led merge (see step 2) |
| 3. how-it-works links | Done locally |
| 4. Hub at `/` | Done locally, split layout (see step 4) |
| 5. `/marketing/` | Not started. Hub shows "Coming soon" |
| 6. Privacy | Not started |
| 7. Structured data | Hub and `/aml/` done, `/marketing/` pending |
| 8. Sitemap | Done locally (`/aml/` added) |
| 9. Marketing inbox | Not decided |

Local preview: `.claude/launch.json` runs `python -m http.server 8781` from the repo root.

## Goal

fourfoxes.com.au is currently one AML page. Four Foxes now has two lines of business:

1. **AML** for real estate agencies (programs, health checks, reviews, Verify)
2. **Local marketing**: Google Business Profile (GBP) setup and management, review generation, basic websites

The homepage becomes a neutral hub that points to both. The AML content moves to `/aml/`.
Marketing gets its own section at `/marketing/`.

## Decisions already made

- One brand (Four Foxes), one domain, two sections.
- Neutral hub homepage (not "AML home with a marketing link").
- Stay on GitHub Pages, plain HTML/CSS, no build step, no framework.
- No fake testimonials or invented results anywhere (same rule as the rank-and-rent sites).
- Verify checks are the main AML business, so `/aml/` leads with Verify and consulting services sit lower down (decided 10 Dec 2026).
- The "Grow Your Business" side of the hub stays "Coming soon" with no link until `/marketing/` is built, so no empty page gets indexed.
- The marketing page's lead form feeds the CRM in the rank-and-rent Supabase project (built separately). Until that exists, use mailto.

## Constraints found in the repo

- Hosting is GitHub Pages via `.github/workflows/deploy.yml`, which uploads the whole repo root (`path: .`). **Any file committed here is published**, including this plan if it sits in `docs/`. See step 0.
- GitHub Pages cannot do server-side 301 redirects. Only meta refresh + canonical + JS redirect stubs (the pattern already used in `collection.html`).
- Every page carries its CSS inline in a `<style>` block (index.html and how-it-works/index.html duplicate it).
- GA4 property `G-ZTELW1SDRV` is on the homepage.
- Homepage has `ProfessionalService` JSON-LD with `@id` `https://www.fourfoxes.com.au/#organization` and the AML offer catalog.
- `how-it-works/index.html` links back to `/`, `/#services` and `/#contact`.
- The deploy step injects Supabase secrets into `questionnaire/index.html`. Don't touch that path.
- `verify.fourfoxes.com.au` is a separate repo and is out of scope.

## URL map

| URL | Now | After |
| --- | --- | --- |
| `/` | AML landing page | New neutral hub |
| `/aml/` | does not exist | Current homepage merged with the verify.fourfoxes.com.au landing page, Verify first |
| `/how-it-works/` | AML guide | **Unchanged URL.** Update internal links only. |
| `/marketing/` | does not exist | New GBP / reviews / websites landing page |
| `/privacy/` | Privacy | Updated to cover marketing data (step 6) |
| `/collection-notice.html` | AML collection notice | Unchanged |
| `/collection/`, `/questionnaire/` | AML client tools | Unchanged |

Why `/how-it-works/` stays put: it already ranks as its own page and moving it would need a client-side redirect. It can move to `/aml/how-it-works/` later if there is a reason.

## The SEO risk and how to limit it

The homepage currently ranks for AML terms. After the change, `/` no longer holds that content, so Google has to learn that `/aml/` is the new home for it. There is no redirect here, because `/` still exists. Mitigations:

1. **Before changing anything**, record a baseline in Search Console: queries and clicks landing on `/` over the last 3 months. If the property isn't set up yet, set it up first (domain property via DNS TXT).
2. Keep a short AML block on the hub with a descriptive link ("AML/CTF programs for real estate agencies") to `/aml/`, so the hub still signals AML relevance.
3. Move the AML JSON-LD offer catalog to `/aml/` (see structured data below).
4. After deploy: submit the new sitemap and request indexing of `/aml/` and `/marketing/` in Search Console.
5. Watch for 4 to 6 weeks. Rollback trigger: AML clicks from Search down more than 50% for 3 weeks running with no recovery trend. Rollback means putting the AML content back on `/` and making the hub a section.

## Old anchor links

Emails, bookmarks and the how-it-works page use `/#services`, `/#verify` and `/#contact`. The hub page needs a small script in `<head>`:

```js
// Send old AML anchors to their new home.
(function () {
  var map = { '#services': '/aml/#services', '#verify': '/aml/#verify', '#contact': '/aml/#contact' };
  var t = map[location.hash];
  if (t) location.replace(t);
})();
```

Check outbound email templates (AML cold outreach, Power Automate mail merge) for links to `/#...` and update them anyway.

## Steps

### 0. Stop publishing repo-only files

Change the deploy workflow so non-site files are not published. Add this before "Upload Pages artifact":

```yaml
      - name: Remove non-site files
        run: rm -rf docs .claude SEO.md
```

Do this in the same commit that adds this plan, or keep the plan out of the repo until it's done.

### 1. Shared CSS

**Deferred.** The hub is small and has its own inline CSS. `/aml/` and how-it-works keep theirs. Revisit when `/marketing/` is built.

Original intent: adding two pages to an inline-CSS site means four copies of the same styles. Extract the common rules (variables, nav, footer, buttons, type) into `/assets/site.css` and link it from every page. Page-specific rules stay inline. Keep the current palette and fonts (navy/teal/sand, DM Serif Display headings, system sans body).

Optional colour cue: keep teal as the AML accent and pick one second accent for marketing, used only on marketing pages and the marketing card on the hub.

### 2. Build `/aml/` (Verify-led)

`aml/index.html` started from the old homepage (head, CSS, contact form and `generate_lead` GA event kept) and merges in the verify.fourfoxes.com.au landing content. Section order:

1. **Hero:** "AML checks for real estate agents. Simple, per check, no lock-in." Text paragraph stays above any image (it's the LCP element). $13.50 per KYC check, with "Or have your client pay instead" linking to pricing. Buttons: Book a quick chat, See pricing, Agent login (`verify.fourfoxes.com.au/agent-login.html`).
2. **The problem** (`#problem`): four cards (too expensive, too complicated, manual doesn't scale, real penalties) plus links to the Verify guide pages.
3. **How Verify works** (`#verify`): three steps, the product image (now root-relative and lazy-loaded), what's included, links to the KYC/KYB/PEP guides, and the "not a compliance determination" disclaimer.
4. **Pricing** (`#pricing`): KYC/PEP/Sanctions $13.50, KYB $33.50, invoiced monthly. **Client Pays** callout: the vendor or purchaser pays for their own check and the agency isn't billed for it. Optional and switched on per agency.
5. **Consulting services** (`#services`): the three existing service cards, unchanged, under "Need more than checks?".
6. About Brad, then contact. The contact heading changed from the stale "July 1" wording.

Meta: title `AML Checks for Real Estate Agents, $13.50 per Check | Four Foxes`, Verify-first description, canonical and `og:url` `/aml/`. Nav: How it works, Pricing, Services, Contact. Logo links to `/`.

The old help banner and "Product spotlight" Verify card were removed (their content is now in the hero, pricing and Verify sections). Some of their CSS rules are still in the page and can be pruned.

**Follow-up in the verify repo (out of scope here):** the verify.fourfoxes.com.au landing page now duplicates `/aml/`. Either point its landing page to `/aml/` or cut it down to the login page. Keep the guide pages there.

### 3. Update `how-it-works/index.html`

- `/#services` becomes `/aml/#services`, `/#contact` becomes `/aml/#contact`.
- Logo link `/` stays (goes to the hub). The "Home" nav link became "AML home" pointing to `/aml/`. Done.

### 4. Build the hub at `/`

Built as a split page with no images and small inline CSS (updated 12 Dec 2026):

1. Big "Four Foxes Consulting" heading top and centre (DM Serif Display), nothing else in the header.
2. Below it, two full-height columns side by side, split down the middle. They stay side by side down to 600px wide and only stack on phones (AML on top).
   - **Left, AML for real estate** (white, teal accent): Agent login link directly under the heading, short lead, four points (ID checks from $13.50, business checks $33.50, audit trail, programs from $499 and reviews), a Client Pays note, button "AML/CTF for real estate agencies →" to `/aml/`.
   - **Right, Grow Your Business** (eyebrow "For local businesses", sand, fox orange `#c8642a` accent from `GROW_PAGES_PLAN.md`): lead on Maps and reviews leading to more work, or more of the work you want. Four equal points: Google Maps, reviews without chasing, missed-call text-back, simple website. A "Simple, done for you, no stress" note (monthly report, no fake reviews, no lock-in, just results). Greyed "Coming soon", not a link, with "Starting with a free Google profile check." No Grow prices on the hub while they're being tested. When `/grow/` goes live, turn the button into a link to `/grow/`.
3. Minimal footer: AML, Privacy, Collection Notice, `aml@fourfoxes.com.au`, ABN line.

Not on the hub (dropped from the original plan): About Brad block and the two contact routes. Add the marketing contact route when `/marketing/` launches.

Meta (done):
- Title: `Four Foxes | AML compliance and local marketing, Perth`
- Description mentions both, AML first.
- Canonical `https://www.fourfoxes.com.au/`.
- GA4 tag as on other pages.
- Old-anchor redirect script in `<head>` (tested: `/#verify` on a fresh load lands on `/aml/#verify`).

### 5. Build `/marketing/`

Audience: Perth local businesses and existing agency clients. Plain English, no jargon ("GBP" spelled out as "Google Business Profile" at first use).

Sections:
1. Hero: getting found on Google Maps and turning happy customers into reviews. CTA: **Free Google Business Profile check**.
2. What's included: profile setup and optimisation, review requests sent by SMS (you add a customer, we send the request), ongoing management (posts, photos, review replies, monthly report), simple websites that support the profile.
3. How the free check works: you send your business name, we send back a short report comparing you with the top 3 on Maps. (Runs on the existing `gbp-audit` skill.)
4. Pricing: placeholder "from $X/month" until the pricing model is settled. Say whether prices include GST.
5. Rules we follow: no fake reviews, no review gating (every customer gets the same request), no lock-in. These are selling points, not small print.
6. Contact / audit form.

Form:
- Phase 1 (January): mailto or a simple form to a marketing inbox.
- Phase 2: POST to the rank-and-rent `ingest-form` Edge Function with Turnstile and an `ingest_secret`, so each request lands as a lead in the CRM. Add `fourfoxes.com.au` to the Turnstile widget's hostname list.

Meta: title along the lines of `Google Business Profile management and reviews, Perth | Four Foxes`. Own canonical, own description.

### 6. Privacy and collection notice

The marketing side collects different data: business owners' contact details for the audit, and later the **client's customers' names and mobile numbers** for review requests. Update `/privacy/` to cover both. The AML collection notice stays AML-only. Get this right before the first review SMS goes out, not just before launch.

### 7. Structured data

- Hub (done): `Organization` with the existing `@id` `#organization`, name, logo, email, Perth address, founder. No offer catalog.
- `/aml/` (done): `ProfessionalService` with `@id` `/aml/#service`, `provider` referencing `#organization`, offer catalog including the $13.50 KYC and $33.50 KYB checks.
- `/marketing/`: a `ProfessionalService` (or `Service`) for GBP management, `provider` referencing `#organization`. Add offers only once prices are final.
- Validate each page with Google's Rich Results Test.

### 8. Sitemap and robots

Done: `/aml/` added and `lastmod` bumped on `/` and `/how-it-works/` (2026-12-10). Add `/marketing/` when it exists. robots.txt needs no change.

### 9. Email addresses

AML keeps `aml@fourfoxes.com.au`. Marketing needs its own address (see open decisions) so enquiries can be routed and, later, ingested into the CRM.

## Test checklist (before pushing to main)

- [x] `/`, `/aml/`, `/how-it-works/` load locally with no broken images or CSS (`/marketing/` not built yet).
- [x] `/#verify` on a fresh load lands on `/aml/#verify` (same script handles `#services` and `#contact`).
- [x] No links to old `/#...` anchors left in the repo.
- [x] Canonical and `og:url` correct on `/` and `/aml/`.
- [ ] GA4 fires on all pages (GA4 DebugView or Realtime, after deploy).
- [x] JSON-LD parses on `/` and `/aml/`. Still to run Google's Rich Results Test after deploy.
- [x] Mobile layout checked at 375px width, no horizontal scroll.
- [ ] `questionnaire/` and `collection/` still work after deploy (secret injection untouched).
- [ ] `docs/` and `.claude/` are not reachable on the live site.

## Order of commits

1. Workflow change (step 0) and this plan.
2. ~~Shared CSS extraction~~ (deferred).
3. `/aml/`, how-it-works link updates, hub, anchor script and sitemap in one commit (never deploy `/aml/` without the hub, or the reverse). **Record the Search Console baseline for `/` before pushing this.**
4. `/marketing/` page, then switch the hub's "Coming soon" to a link.
5. Privacy update, sitemap entry for `/marketing/`, Search Console submission.

## Open decisions

- Client Pays prices: the Verify updates page lists $20 (individual) and $40 (business), no GST. `/aml/` currently describes Client Pays without prices. Confirm the figures and GST treatment before adding them.
- verify.fourfoxes.com.au landing page: redirect or link to `/aml/`, or cut it down to login only (separate repo).

- Marketing inbox: `hello@`, `local@` or `marketing@fourfoxes.com.au`?
- Section name on the site: "Local marketing", "Google Business Profile" or a short sub-brand?
- Pricing shown on `/marketing/`: wait for the pricing model.
- Whether the hub shows a phone number (and if so, a Twilio number so calls are logged).
- If the marketing work ends up under a different ABN (e.g. a separate sole trader), the footer, privacy policy and invoices need the right entity. Confirm with the accountant before launch.
