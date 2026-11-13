# Deploying to Cloudflare Workers

The app can run on Cloudflare Workers through [OpenNext](https://opennext.js.org/cloudflare), alongside the existing Vercel deployment. Nothing here changes Vercel; the Worker only takes traffic once a custom domain points at it.

## How it fits together

- `npm run cf:build` runs `next build` and bundles the output into `.open-next/` (a Worker plus static assets).
- Static files (`/_next/static`, `public/`) are served by Cloudflare's asset layer without running the Worker, and aren't billed per request. Their headers come from `public/_headers`, not `next.config.ts`, so security headers added in one belong in the other too.
- ISR pages are stored in an R2 bucket, time-based revalidation runs through the `DOQueueHandler` Durable Object, and `revalidateTag`/`revalidatePath` timestamps go to a D1 database. See `open-next.config.ts` and `wrangler.jsonc`.
- The Worker runs in AWS us-east-2, next to Supabase (`placement` in `wrangler.jsonc`), since each page queries the database several times. If Supabase ever moves, change the region there.
- Each deploy populates the R2 cache and creates the D1 table (`opennextjs-cloudflare deploy`).

## Environments

| | Staging | Production |
|---|---|---|
| Deployed by | Every push to `main`, once the repository variable `STAGING_ENABLED` is `true` | Publishing a GitHub release |
| Worker | `hackdex-website-staging` | `hackdex-website-production` |
| Address | `staging.hackdex.app` | `hackdex-website-production.<account>.workers.dev` until the switch, then `hackdex.app` |
| Page cache (R2) / tag cache (D1) | `hackdex-staging-next-cache` / `hackdex-staging-next-tag-cache` | `hackdex-next-cache` / `hackdex-next-tag-cache` |
| Settings | GitHub Environment `staging` | GitHub Environment `production` |

`wrangler.jsonc` declares both, and it's the only place resource names are written. Each run of `.github/workflows/deploy_cloudflare.yaml`:

1. creates the environment's buckets and databases if they don't exist yet,
2. uploads the GitHub Environment's secrets to the Worker (all of them except the Cloudflare credentials),
3. builds with the environment's `NEXT_PUBLIC_*` values and deploys. Wrangler creates the custom domain with its DNS record and certificate.

A deploy fails if one of the secrets in `secrets.required` is missing, instead of shipping a Worker that can't reach its storage. Staging and production need separate Supabase projects; otherwise staging writes to production data. That's why staging is off until `STAGING_ENABLED` is set: production can go live first, and staging follows once it has its own database.

## One-time setup

These are the only manual steps; everything else comes from the repository.

1. Upgrade the Cloudflare account to **Workers Paid** ($5/month). The free plan's 10 ms CPU limit per request is too low for server rendering.
2. Create an API token (My Profile → API Tokens) from the "Edit Cloudflare Workers" template, and add **Account → D1 → Edit** and **Account → Workers R2 Storage → Edit**. Limit it to this account and the `hackdex.app` zone.
3. In the GitHub repo settings, create the Environments `staging` and `production`. Optionally, require a reviewer for `production`. Give each:
   - **Secrets:**
     - `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`, used by CI only
     - the Worker's runtime secrets, which are the same values Vercel has today:
       - required: `SUPABASE_SECRET_KEY`, `TURNSTILE_SECRET_KEY`, `S3_ENDPOINT`, `S3_USE_SSL`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`, `PATCHES_BUCKET`, `COVERS_BUCKET`
       - optional: `S3_PORT`, `S3_REGION`, `PATCH_TOKEN_SECRET`, `PATCHES_DOWNLOAD_BASE_URL`, the `RESEND_*`/`EMAIL_*` values for email, and the `DISCORD_*` values for Discord
   - **Variables:** the `NEXT_PUBLIC_*` values (`NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`, `NEXT_PUBLIC_SITE_URL`, `NEXT_PUBLIC_SITE_DOMAIN`, `NEXT_PUBLIC_HACK_COVERS_DOMAIN`, `NEXT_PUBLIC_TURNSTILE_SITE_KEY`, `NEXT_PUBLIC_DOWNLOADS_MILESTONE`, and optionally `NEXT_PUBLIC_CF_ANALYTICS_TOKEN`, see [Analytics](#analytics))

   Values set at repository level apply to both environments unless an environment overrides them.
4. Deploy staging (push to `main`, or **Actions → Deploy to Cloudflare Workers → Run workflow**), then production by publishing a release.

To change a secret, change it in the GitHub Environment and redeploy. Secrets removed there stay on the Worker until you delete them with `npx wrangler secret delete <NAME> --env <environment>`.

**Switching production from Vercel:** remove the DNS records of `hackdex.app` that point to Vercel, add the `routes` shown in the comment in `wrangler.jsonc` under `env.production`, and publish a release. A custom domain can't take over a hostname that still has a CNAME record.

`SUPABASE_SECRET_KEY` is needed at build time as well as runtime, because `/discover` and `/hack/[slug]` are prerendered from Supabase.

## Public catalog

Third-party clients read the hack catalog as static JSON from the R2 bucket `hackdex-catalog`, never from the app:

- `catalog/v1/catalog.json`: base ROMs, tags, and the list of public hacks. It changes only when a hack is approved or deleted, or tags change.
- `catalog/v1/hacks/{slug}.json`: one public hack with its published patches and their download links. Each object's `Last-Modified` header is the time of its last real change.
- `index.html`: a page for people who open the hostname in a browser, with what the files are and how to use them. The reconcile writes it with the site URL, so it changes only with a deploy.

**How it stays current:**
- Server actions that change a public hack update its file right after the response (`src/utils/catalog/schedule.ts`).
- A daily cron at 03:17 UTC (`worker.ts`) reconciles the whole bucket with the database. It normally writes nothing; if it does, Workers Logs get a warning naming the files, which means a live update was missed.
- Admins can reconcile right away at `/api/catalog/refresh`, or for one hack at `/api/catalog/refresh?slug=…`. Do that after changing data by hand in SQL, or after changing `NEXT_PUBLIC_HACK_COVERS_DOMAIN`, since cover URLs are in every file.

Without the `CATALOG_BUCKET` binding all of this is switched off, e.g. on Vercel or in `next dev`.

**One-time setup:**

1. Create the bucket and connect it to its own subdomain, e.g. `data.hackdex.app` (R2 → hackdex-catalog → Settings → Custom Domains). Don't use the `r2.dev` URL: it's rate-limited and not cached.

   ```sh
   npx wrangler r2 bucket create hackdex-catalog
   ```

2. Allow browsers to read it from any site:

   ```sh
   npx wrangler r2 bucket cors set hackdex-catalog --file catalog-cors.json
   ```

   with `catalog-cors.json`:

   ```json
   { "rules": [{ "allowed": { "origins": ["*"], "methods": ["GET", "HEAD"] }, "exposeHeaders": ["ETag", "Last-Modified"], "maxAgeSeconds": 86400 }] }
   ```

3. Add a Cache Rule for that hostname (Caching → Cache Rules: hostname equals `data.hackdex.app` → eligible for cache, edge TTL "use cache-control header"). Files are sent with `Cache-Control: public, max-age=300, stale-while-revalidate=600`.

4. Serve the landing page at `/`, since R2 has no index document: Rules → Transform Rules → Rewrite URL, hostname equals `data.hackdex.app` and URI path equals `/` → rewrite path to static `/index.html`.

5. Set the cron secret, which lets the daily cron call the reconcile route. Any long random string works:

   ```sh
   openssl rand -hex 32 | npx wrangler secret put CATALOG_CRON_SECRET
   ```

6. Fill the bucket once by opening `/api/catalog/refresh` as an admin.

## Deploying

Deploy through the GitHub workflow, not from a laptop. OpenNext bakes `.env`, `.env.local` and `.env.production*` files into the bundle, so a local deploy would ship your local development values.

To try the Worker locally against your `.env.local`, run `npm run cf:preview`. It serves on http://localhost:8787.

## Analytics

Vercel and Cloudflare deployments can run side by side, each reporting to its own analytics (`src/components/SiteAnalytics.tsx`). Vercel keeps Vercel Analytics without any change. The Cloudflare build gets `NEXT_PUBLIC_HOSTING=cloudflare` from the deploy workflow, which drops Vercel Analytics there and uses Cloudflare Web Analytics instead:

1. Cloudflare dashboard → Web Analytics → Add a site, using the hostname the environment is served on. Choose the **manual** JS snippet setup, not automatic: the app adds the beacon itself, and a page must have only one.
2. Copy the token from the snippet and set it as the variable `NEXT_PUBLIC_CF_ANALYTICS_TOKEN` in that GitHub Environment. The next deploy adds the beacon.

The Vercel history stays in Vercel. Once the site has moved, `@vercel/analytics` can be removed.

## Known gaps

- **Next.js 15 is past end of support.** OpenNext refuses to build it without `--dangerouslyUseUnsupportedNextVersion`, which the `cf:*` scripts pass. Upgrading to Next 16 removes the flag, and is worth doing regardless of hosting.
