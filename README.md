# site_test — smoke-test harness for `seo-regression-guard`

A throwaway static site on **Cloudflare Pages**, used to validate
[`jeremN/seo/seo-regression-guard`](https://github.com/jeremN/seo) end-to-end on a real PR.

- `public/` — the static site (`index.html`, `pricing.html`, `sitemap.xml`), all known-good.
- `.github/workflows/deploy-prod.yml` — on push to `main`, deploys **production** → `https://site-test-4rj.pages.dev`.
- `.github/workflows/seo.yml` — on every PR, deploys a **preview** and runs the SEO guard (prod vs preview).

## One-time setup (≈ 3 min)

1. **Create the Cloudflare Pages project** named exactly `site-test`
   (so its production URL is `https://site-test-4rj.pages.dev`):
   ```bash
   npx wrangler pages project create site-test --production-branch main
   ```
   (or create it in the Cloudflare dashboard → Workers & Pages → Create → Pages).

2. **Add two repo secrets** (Settings → Secrets and variables → Actions → New repository secret):
   - `CLOUDFLARE_API_TOKEN` — a token with the **Account › Cloudflare Pages › Edit** permission
   - `CLOUDFLARE_ACCOUNT_ID` — your Cloudflare account id

3. Push `main` (done by the initial commit). `deploy-prod.yml` publishes production.
   > The very first `deploy-prod` run **fails until the secrets exist** — that's expected. Re-run it after step 2.

## Run the smoke test (≈ 2 min)

1. Open a PR that **breaks a signal** — the simplest is to add a `noindex` to the home page:
   ```html
   <!-- in public/index.html, inside <head> -->
   <meta name="robots" content="noindex">
   ```
2. The `SEO Regression Guard` check runs, deploys a preview, and compares it to production.
3. **Expected result:**
   - A sticky comment appears on the PR: `🔴 1 critical … indexability … noindex (meta)`.
   - The check **fails** (`fail-on: critical`).
4. Remove the `noindex`, push again → the comment **updates in place** to ✅ and the check passes.

If all four happen, `seo-regression-guard` is validated in real conditions. 🎉

> Note: this site is hosted at the **root** of `*.pages.dev` on purpose — the action currently
> assumes root-hosted origins (a sub-path fix is tracked for v0.1).
