# Maintainer guide

## Inspect before operating

Read `package.json`, `astro.config.mjs`, `wrangler.jsonc`, and `src/worker.ts` together. The project uses Astro server output, the Cloudflare adapter, EmDash, D1 `DB`, R2 `MEDIA`, and the plugin sandbox. The checked-in Worker is named `blog-metanum` and has a compatibility date of `2026-03-29` with `nodejs_compat`. These are repository facts, not confirmation of deployed dashboard settings.

Inspect **Cloudflare dashboard > Workers & Pages > the verified project** for its Git/build integration, production branch, build command, domains, and deployment history. Compare bindings and environment settings with Wrangler before changing either. Do not borrow another project's resource identifiers or create a replacement configuration without reconciliation.

## Important existing constraints

The R2 configuration names the same bucket for normal and preview use. Remote preview operations are therefore not automatically isolated. Do not upload, delete, or seed test content against that binding without an explicit resource-isolation plan. This documentation change does not alter bindings or create resources.

The manifest defines `dev`, `build`, `preview`, `deploy`, and `typecheck`. It does not define `bootstrap`. The repository has pnpm workspace configuration but no committed lockfile. Review dependency reproducibility and runtime compatibility separately before a production release.

The deployment script invokes `wrangler deploy`; it is not a substitute for verifying the full build and hosting process. An application rollback does not necessarily undo database or media changes.

## Local and preview validation

Start with `pnpm install`, `pnpm typecheck`, and `pnpm build` in an isolated checkout. Do not install against production credentials. Record any environment or initialization prerequisites encountered instead of claiming a successful build from source inspection alone.

Using an appropriately isolated runtime, inspect the homepage, article page, archives, search, RSS, missing-page behavior, navigation, mobile layout, keyboard access, images, and metadata. Verify CMS access and form/webhook destinations separately. Use only test content and controlled destinations.

Do not create a remote resource, migrate data, seed a database, publish a Worker, change a domain, or modify access as part of this checklist without maintainer approval.

## Editorial handoff

Record the actual CMS entry point and production URL only after verification. Keep credentials out of GitHub. Explain who reviews and publishes content through a separately approved operating process rather than inventing one in repository documentation.

For each article, check title, slug, excerpt, heading hierarchy, sources, image rights and alt text, internal links, category/tag choices, canonical URL, and schema consistency with visible content. Replace template examples before public promotion of a new instance.

## Repository presentation and updates

Suggested About description: **An Astro and EmDash publishing site with article archives, search, and Cloudflare Workers integration.** Suggested topics: `astro`, `cms`, `blog`, `cloudflare-workers`, `emdash`.

Set the website field only to a verified public instance. Use actual screenshots, not upstream template screenshots, as evidence of this project's appearance. Those settings are not configured by this file.

For a tested milestone, publish release notes only after approval and tie them to the reviewed commit. Distinguish application changes from editorial or resource changes. Do not invent release history.

## Rollback

Keep documentation work separate from application and infrastructure changes. Before merge, close the documentation PR to leave the default branch unchanged. After an approved merge, revert that documentation commit through a new PR. Preserve the last working Cloudflare deployment; database and media recovery require their own plan when those resources are changed.
