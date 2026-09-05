# MetaNum Blog

An article-publishing project built with Astro and EmDash for a searchable, organized reading experience.

This repository contains the `blog-metanum` publishing site: article and archive views, content-management integration, and Cloudflare runtime configuration. It is separate from the upstream template project. Production URLs and editorial launch status should be confirmed with the maintainer before referring readers to a public instance.

[Report an issue](https://github.com/mralexgarrido/blog-metanum/issues) · [Maintainer guide](MAINTAINING.md) · [Upstream EmDash documentation](https://github.com/emdash-cms/emdash/tree/main/docs)

## Site capabilities

The included publishing implementation provides a featured-post homepage, article archive, category and tag browsing, search, RSS, article metadata, and light/dark presentation. Astro integrates with EmDash for content, with configured forms and webhook-notifier plugins. A plugin being configured does not establish that a production form destination or webhook is ready.

| Reading view | Route pattern |
| --- | --- |
| Home | `/` |
| Article archive | `/posts` |
| Individual article | `/posts/:slug` |
| Category | `/category/:slug` |
| Tag | `/tag/:slug` |
| Search | `/search` |
| Content page | `/pages/:slug` |

These describe the included site routes, not a claim that a particular deployed instance has published content on each route.

## Architecture

| Component | Repository configuration |
| --- | --- |
| Framework | Astro, with React integration |
| Content management | EmDash |
| Runtime | Cloudflare Workers through `@astrojs/cloudflare` |
| Database binding | D1, named `DB` in application configuration |
| Media binding | R2, named `MEDIA` |
| Plugin runtime | Cloudflare sandbox integration and worker-loader binding |

The Astro configuration uses server output. This is **not a static GitHub Pages application**, and it should not inherit deployment instructions from unrelated frontend repositories.

## Local development

The existing project uses pnpm workspace configuration. Install Node.js compatible with the Astro and adapter versions in [package.json](package.json), and pnpm, then work in a local checkout:

```sh
git clone https://github.com/mralexgarrido/blog-metanum.git
cd blog-metanum
pnpm install
pnpm dev
```

The actual validation scripts are:

```sh
pnpm typecheck
pnpm build
```

There is no `bootstrap` script in the current manifest. Do not follow older template instructions that assume one exists. A preview script is present, but runtime-dependent behavior must be tested in an environment that supports the configured Cloudflare bindings.

The current repository has no committed dependency lockfile. Dependency reproducibility should be addressed in a separate reviewed maintenance change, not silently mixed into this documentation update.

## Content and publishing

Use a maintainer-approved CMS instance and deployment for editorial work. Treat `seed/seed.json` as seed material, not proof of published production content. Before publishing, check the title, slug, excerpt, headings, image permissions and alt text, internal links, category/tag assignments, and visible content against its metadata.

For an existing site, inspect its real database and media configuration before applying seed data or running migrations. Do not initialize, replace, or reset a remote database merely to test the frontend.

**Preview isolation requires review:** the checked-in R2 configuration uses the same bucket name for the normal and preview media bindings. Do not assume remote preview media operations are isolated from production. See [MAINTAINING.md](MAINTAINING.md).

## Deployment and support

The manifest includes a `deploy` script that invokes Wrangler. It is an operational command, not a prerequisite for reading the code or testing documentation. Confirm the Cloudflare project, build integration, resource bindings, and rollback target before running it; no deployment is performed by following the documentation review process.

For a bug report, identify the affected route and expected versus actual behavior. Use non-sensitive examples and omit credentials, CMS exports, visitor data, and webhook secrets. Submit focused changes on a branch and record the checks performed.

Maintained by [Alex Garrido](https://github.com/mralexgarrido).

## Acknowledgments

This project builds on the [EmDash Cloudflare blog template](https://github.com/emdash-cms/templates/tree/main/blog-cloudflare), [EmDash](https://github.com/emdash-cms/emdash), Astro, and the Cloudflare ecosystem. Existing upstream notices and dependency licenses remain applicable. This README changes the project introduction, not authorship history or licensing.
