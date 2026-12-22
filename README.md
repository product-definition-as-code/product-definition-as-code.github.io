# pdac.dev

The website for Product Definition as Code: landing page, the manifesto, and the specification rendered per chapter. Built with [Astro Starlight](https://starlight.astro.build).

## Source of truth

This repository contains no specification content. Everything under `/spec/` and `/manifesto/` is synced at build time from the [`spec`](https://github.com/product-definition-as-code/spec) repository by `scripts/sync-spec.mjs`. To change the spec or the manifesto, open a PR there.

## Local development

```bash
npm ci
npm run sync            # expects ../spec checked out next to this repo
npm run dev
```

`npm run sync <path>` accepts an explicit path to a spec checkout.

After `npm run build`, `npm run check:links` fails if any internal link, image or anchor in `dist/` points nowhere. The deployment runs the same check before publishing.

`npm run sync` replaces the `%PRODSHAPE_VERSION%` placeholder in `src/content/docs/index.mdx` and `public/demo.sh`. Restore both before committing.

The homepage shows a screenshot of the example shop, `src/assets/example-shop.webp`. Take a new one when the Snapshot below is regenerated.

## Example Product Snapshot

`/example/shop/` serves a Product Snapshot of the shop model in the ProductShape repository (`examples/shop`). It is generated, not authored: `scripts/update-example-snapshot.mjs` runs a ProductShape checkout's built CLI against that model and writes `public/example/shop/index.html` together with `src/data/example-snapshot.json`, which the `/example/` page reads for its provenance line.

```bash
# in ../productshape: pnpm install && pnpm build
node scripts/update-example-snapshot.mjs ../productshape          # regenerate and commit both files
node scripts/update-example-snapshot.mjs ../productshape --check  # exit 1 if the committed copy differs
```

Run `--check` against the revision named in the JSON. When the example or the Snapshot changes in ProductShape, regenerate from the new revision so the page and the file move together.

## Deployment

Pushed to `main`, built and deployed by `.github/workflows/deploy.yml` (GitHub Actions → GitHub Pages). One-time repository setup:

1. Settings → Pages → Source: **GitHub Actions**.
2. Settings → Pages → Custom domain: `pdac.dev` (DNS: CNAME to `product-definition-as-code.github.io`, DNS-only), then enable **Enforce HTTPS** once the certificate is issued.
3. Org Settings → Verified and approved domains → add `pdac.dev`.

To rebuild when the spec changes without touching this repo, the spec repository can send a `repository_dispatch` event of type `spec-updated` (or just re-run the workflow manually).
