# Griffin's Web Services

This is a brand project built on Greastro (Project Mode). Read `../greastro/AGENTS.md`
for the shared architecture and rules, and `../AGENTS.md` for private deployment
verification. This file adds only this brand's facts.

## Identity and positioning

- Public brand and legal entity: Griffin's Web Services LLC. `src/content/siteData.ts`
  holds sitewide facts. Canonical origin: `https://griffinswebservices.com`.
- Structured-data type: `OnlineBusiness`. There is no published office; do not invent
  an address or hours.
- The site sells custom-built websites with premium motion, 3D and interactive effects.
  Copy speaks to people who want a site that looks and feels custom, not to
  budget or template buyers.
- The site structure and design came from the Webmaxxers site (Webmaxxers repo
  `e2e0e678`). The two brands share the circle-square-diamond mark, its Lottie, the 3D
  hero model and the favicon. Only the wordmark differs. Never reintroduce Webmaxxers
  names or artwork here.
- Griffin Surett's JSON author is tagged `founder` and is the default blog author.
- `BaseLayout` owns the document, header and footer. The consent banner always stays in
  BaseLayout. Preserve article UI, carousel, 3D/media and promotions.
- The testimonial carousel shows no stars, so testimonials carry no ratings.

## Existing integration exceptions

Keep `output: static` and the existing Vercel adapter/API routes. The chatbot's
OpenAI/Supabase runtime paths and the `/api/sync` cron are existing exceptions to the
static-content baseline. Do not expand them, and do not invoke chat or sync during QA.

**Do not use `astro dev` for read-only visual QA:** its background-sync hook can write to
Supabase. Build, then serve `dist/client` with a local static server.

`robots.txt`, `llms.txt`, `llms-full.txt`, video thumbnails and the chatbot's
`knowledge-base.generated.ts` are generated. Change the content, config or generators;
never hand-edit these files.

## Sanctioned third parties & endpoints

- Vercel hosting/functions, Web Analytics and Speed Insights. Preserve the security
  headers in `vercel.json` and deployment protection.
- Formspree (`https://formspree.io/f/`) through `PUBLIC_FORMSPREE_CONTACT_ID`,
  `PUBLIC_FORMSPREE_QUOTE_ID` and the space game's `PUBLIC_FORMSPREE_WINNER_ID`.
- Google Tag Manager via `PUBLIC_GTM_ID`, with the Google Analytics/Ads destinations
  allowed in `vercel.json`. Preserve consent behavior.
- Google Translate (`translate.google.com`, `translate.googleapis.com`,
  `translate-pa.googleapis.com`, Google static assets) through the language preferences.
- OpenAI API (`api.openai.com`) from the server-side chatbot and knowledge sync.
  `OPENAI_API_KEY` is private.
- The configured Supabase project (`SUPABASE_URL`, `*.supabase.co`) for server-side chat
  and knowledge storage. Service-role credentials stay private.
- The Blueprint Agent API on Railway (`PUBLIC_AGENT_API_URL`, allowed in the CSP
  `connect-src`). Its code lives in the Webmaxxers repository's `backend/`; this site
  only calls it. Its CORS settings must list this site's origins.

Calendly is an outbound booking link in siteData, not an embedded integration.

## Hosting

The shared new-repository runbook is `../greastro/docs/VERCEL_SETUP.md`. Never copy
`.vercel` project linkage or private bypass keys into this repository.
