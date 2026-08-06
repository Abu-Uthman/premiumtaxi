# Premium Maxi Taxi Melbourne

Astro website for Premium Maxi Taxi Melbourne, focused on Melbourne and Victoria taxi, maxi cab, airport transfer, accessible transport, and regional trip search visibility.

## Stack

- Astro 6
- Static site generation
- Vercel deployment
- Resend email endpoint at `/api/send-email`
- Sitemap generation with `@astrojs/sitemap`

## Commands

```sh
npm install
npm run dev
npm run build
npm run seo:audit
npm run preview
```

## Deployment

This project is configured for Vercel:

- Build command: `npm run build`
- Output directory: `dist`
- Node version: `22.x`
- Production canonical host: `https://www.premiummaxicab.com.au/`

Keep the Vercel primary production domain, sitemap host, canonical tags, Open Graph URLs, and JSON-LD URLs on the same host. If Vercel redirects apex to `www`, source canonicals must also use `www`.

Required Vercel environment variables for form emails:

```sh
RESEND_API_KEY=
BOOKING_EMAIL_TO=book@premiummaxicab.com.au,awaledev36@gmail.com
RESEND_FROM_EMAIL="Premium Maxi Taxi Melbourne <book@premiummaxicab.com.au>"
CLOUDFLARE_TURNSTILE_SITE_KEY=
CLOUDFLARE_TURNSTILE_SECRET_KEY=
PUBLIC_CLOUDFLARE_TURNSTILE_SITE_KEY=
```

Optional environment variables (forms work without them; setting both enables IP/email rate limiting and duplicate-submission blocking):

```sh
UPSTASH_REDIS_REST_URL=
UPSTASH_REDIS_REST_TOKEN=
```

`BOOKING_EMAIL_TO` accepts a comma-separated list, so booking/contact emails can be delivered to multiple recipients.
`RESEND_FROM_EMAIL` must use a domain verified in Resend before production emails can send reliably.
`PUBLIC_CLOUDFLARE_TURNSTILE_SITE_KEY` should match `CLOUDFLARE_TURNSTILE_SITE_KEY`; it is exposed in the form HTML so Turnstile can render. The secret key and Upstash token must remain server-only.

## SEO Structure

The site generates:

- Core service pages from `src/data/services.json`
- Location pages from `src/data/locations.js`
- High-intent service/location pages from `src/data/priorityPages.json`

Run `npm run build` before deployment to verify all generated routes.
Run `npm run seo:duplicates` after a build to confirm sitemap URLs and generated source slugs/titles are not duplicated.

## Google Readiness

- Treat the business as a Google Business Profile service-area business.
- Keep the public address hidden unless a real customer-facing address is verified and approved for publication.
- Keep business name, phone, email, website, and service areas aligned with `src/data/business.js`.
- Do not add fake reviews, ratings, addresses, operating hours, licence numbers, ABNs, fleet counts, or response-time guarantees.
- Before Search Console submission, run `npm run build` and validate representative URLs in Google's Rich Results Test.
- Submit `https://www.premiummaxicab.com.au/sitemap-index.xml` only after generated page metadata and schema checks pass.
- Confirm the Resend sender domain before relying on `/api/send-email` in production.
- Configure Cloudflare Turnstile and Upstash Redis before relying on `/api/send-email`; the server rejects form submissions when either protection layer is not configured.

See `docs/google-readiness-checklist.md` for the deployment, Search Console, GBP, and lead-handling checklist.
