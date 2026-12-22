# Sandra Leifer — site mirror

Mirror of the artist website sandraleifer.com, for networks that block the domain. Published with GitHub Pages at https://eligrumman.github.io/sandra-preview/

The source is [eligrumman/sandra-books](https://github.com/eligrumman/sandra-books). The Pages workflow checks out the branch named in `.github/workflows/pages.yml` (now `preview/quality-integration`), where `portfolio/` links to the site in `dist/`, runs the site checks and publishes it. To refresh after the site changes: bring that branch up to date with `main`, then run Actions → Publish artist preview → Run workflow, or push to this repository's `main`.

Pages source: Settings → Pages → Source: GitHub Actions. No custom domain.

Last refreshed 2026-12-22: quality pass (3D museum, AVIF images, self-hosted fonts, typography/contrast, SEO structure, perf) on branch preview/quality-integration (612f3ed, from quality/integration d2f81c1). Every preview page carries robots noindex,nofollow so it is never indexed. Rollback: set ref back to preview/ng-workshop-guides. Production sandraleifer.com untouched.
