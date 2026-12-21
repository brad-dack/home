# Plan: the Grow Your Business pages

Status: phase 1 built locally on 12 Dec 2026 (`grow/index.html`, `grow/thanks/index.html`, hub
button live, privacy and sitemap updated), **not yet committed or deployed**. Written 12 Dec 2026.

Decided 12 Dec 2026:
- URL `/grow/`; accent fox orange `#c8642a` (`#a14d1b` for text, for contrast).
- Email: `brad@fourfoxes.com.au` for all Grow contact.
- Prices: "from" prices, ex GST, all inside the `PRICES START` / `PRICES END` block of `grow/index.html`.
- Form: Formspree for now, same endpoint as `/aml/` (`mvzvzreb`). To route Grow requests to
  brad@ separately, create a new Formspree form and swap the `action` URL in `grow/index.html`.
  Move to `ingest-form` when the CRM exists (needs `sites.twilio_number` and `greeting_text`
  made nullable, or a placeholder, since Grow has no tracking number).
- No required tick box: a short collection notice sits under the submit button.
- Same entity and ABN as AML (Four Foxes Consulting, ABN 78 538 005 810).
- SEO changes from the pre-build audit are in `SEO.md` (12 Dec 2026).
Follows `SITE_SPLIT_PLAN.md`. The hub (`/`) already has a "Grow Your Business" card with a
"Coming soon" button; this plan builds what that button points to.

## Goal

One section of fourfoxes.com.au that sells the local business suite to Perth businesses
(and, first, to existing AML agency clients). Its single job: get a business owner to ask for
the **free Google profile check**. Everything else on the page supports that.

## What's being sold

Source: the "GBP pricing model" Sheet (claude.ai/artifact/72zdrJupVczVwQHe7rgRUU), Tiers and
Scenarios tabs, read 21 Dec 2026. The page's setup and monthly lists come from its task list.

| Product | Price (ex GST, from the pricing model) | Notes |
| --- | --- | --- |
| Reviews + Profile (core plan) | $250 setup, $250 a month | Review requests by SMS, profile clean-up, directory fixes, 4 posts a month, photos, review replies, rank check, monthly report |
| Website add-on | $400 setup, $50 a month | Simple site on the template, copy, hosting, forms and tracking, small edits |
| Missed-call text-back add-on | $39 / $49 / $69 a month, no setup | 50 / 100 / 200 missed calls, email summary to client, alerts at 80% and 100% with upgrade link |
| Local Boards ad spot | $599 a year, up front | One of 6 spots on a board; ad tile designed for them |

Prices are still being tested. Show them as "from" prices, say "ex GST" (or decide GST first),
and keep them in one place on the page so they're easy to change.

## Pages and URLs

Use `/grow/` (matches the hub label; shorter than `/marketing/`). Update `SITE_SPLIT_PLAN.md`
where it says `/marketing/`.

| Phase | URL | Purpose |
| --- | --- | --- |
| 1 (January) | `/grow/` | The whole offer on one page, ending in the free check form |
| 1 | `/grow/thanks/` | Form confirmation: what happens next and when |
| 2 | `/grow/missed-call-text-back/` | Add-on page with the three tiers (can be sold on its own) |
| 2 | `/grow/websites/` | Website add-on page with examples from the template |
| 3 | `/grow/real-estate/` | Version of the pitch for agencies (first market, uses AML relationships) |
| 3 | `/grow/results/` | Real client results, once there are any |

Phase 1 is enough for the first client. Don't build phase 2 or 3 until someone asks for
that product or there's proof to show.

## `/grow/` page outline

In this order. Mobile first: most visitors will come from an email or a text on their phone.

1. **Hero**
   - Headline about the outcome, not the service: getting found on Google Maps and getting
     more reviews from customers who are already happy.
   - One supporting line: owner-operated, Perth based, no lock-in.
   - Button: **Get a free Google profile check**. Secondary link: See what's included.
2. **The problem, in their words** (three short points)
   - Customers pick from the top 3 on Google Maps.
   - The business with more recent reviews usually wins.
   - Happy customers rarely leave a review unless they're asked at the right moment.
3. **How it works** (three steps)
   1. Free check: we compare your profile with the top 3 businesses near you.
   2. Setup: we fix your profile and set up review requests.
   3. Every month: posts, photos, review replies and a short report.
4. **What's included**: the Reviews + Profile plan as a checklist, with the price.
5. **Add-ons**: three cards (Missed-call text-back, Website, Local Boards ad spot), each one
   line, a price and a link (phase 1: link to the form; phase 2: link to its own page).
6. **How we ask for reviews** (trust section, also a selling point)
   - Every customer gets the same request: no filtering out unhappy customers (Google's rules).
   - No fake reviews, ever.
   - Every text says who it's from and how to opt out (Spam Act).
7. **Who it suits**: trades, clinics, salons, cafes, real estate agencies. Keep it short.
8. **About Brad**: same owner-operator story as the AML side, plus why this offer exists.
   Reuse the photo and tone from `/aml/`.
9. **FAQ** (5 to 6 questions): lock-in, what access you need from them, how long until more
   reviews, what if they already have a website, what the report shows, GST.
10. **Free check form** (anchor `#check`)

Not on the page: testimonials or results until real ones exist; logos of businesses that
aren't clients; ranking guarantees.

## The free check form

Fields:
- Business name (required)
- Suburb (required)
- Website (optional)
- Your name (required)
- Email (required)
- Mobile (optional)
- What matters most: More reviews / Show up on Maps / Fewer missed calls / Not sure
- Tick box: agree to be contacted about the check and the collection notice (required)

What they get: a short report comparing their profile with the top 3 in the map pack
(reviews, rating, categories, photos, posts, website link, reply rate), by email within
2 business days. Produced with the `gbp-audit` skill.

Where it goes:
- **Phase 1:** POST to the rank-and-rent `ingest-form` Edge Function. Add a `sites` row for
  Four Foxes Grow (`slug: fourfoxes-grow`) with its own `ingest_secret`, `forward_from_email`
  and `inbound_email`, so each request becomes a lead and is forwarded by email. Add
  `fourfoxes.com.au` to the Turnstile widget's hostnames.
- **When the CRM exists:** the same submission also creates an organisation, contact and `gbp`
  deal at `new` (see `rank-and-rent-backend/docs/CRM_PLAN.md`).
- `/grow/thanks/` explains next steps; GA4 event `generate_lead` fires there.

## Look and feel

- Same base as the hub and `/aml/`: navy, sand, DM Serif Display headings, system sans body,
  shared `/assets/site.css`.
- One accent colour for Grow only, so the two halves of the business feel related but
  distinct. Suggestion: a fox orange around `#c8642a` (check contrast on buttons and text).
  Teal stays the AML accent.
- Photos: real Perth businesses or Brad on the job, not stock and not AI-generated images of
  fake shopfronts. Until there are real photos, use simple illustrations of a map pack and a
  review text, built in HTML/SVG.
- A small shared header across `/`, `/aml/` and `/grow/` with links to both halves.

## Tracking

- GA4 (same property `G-ZTELW1SDRV`): events for form start, form submit (`generate_lead`),
  clicks on the hero button, add-on cards and the email link.
- Search Console: submit `/grow/` in the sitemap.

## SEO basics

- Title: Google Business Profile management and reviews, Perth | Four Foxes
- One H1, descriptive H2s, its own meta description and canonical.
- JSON-LD: `Service` for GBP management with `provider` pointing to `#organization`. Add offers
  only once prices are final.
- Not a priority to rank: most traffic will come from outreach and referrals.

## Legal and admin before launch

- Privacy policy: add the marketing side, including the client's customers' names and mobiles
  used for review requests and missed-call texts.
- A short collection notice for the free check form.
- Marketing inbox (open decision from the split plan): `grow@`, `hello@` or `local@`.
- Terms for the monthly plan: no lock-in, notice period, what happens to the profile access
  and the website if they leave.
- Decide GST wording and the trading entity (ABN) shown in the footer.

## Build order

1. Hub button: change "Coming soon" to a link to `/grow/` (last, when the page is live).
2. `/grow/` with sections 1 to 9 and placeholder prices in one block.
3. Form wired to `ingest-form`, `/grow/thanks/`, GA4 events.
4. Privacy update and collection notice.
5. Sitemap, Search Console, hub button live.
6. Phase 2 pages when asked for.

## Open decisions

- None for phase 1 (see the decisions at the top). Still to do before launch: terms for the
  monthly plan, a real test submission of the form, and Brad's review of the privacy wording.
