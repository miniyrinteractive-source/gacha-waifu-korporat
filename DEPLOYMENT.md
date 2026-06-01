# Waifu Gacha Corporate Release

This folder is the production-only static release. Use this folder as the deploy root or as its own GitHub repository.

## GitHub Pages

1. Push the contents of this folder to a GitHub repository.
2. In the repository settings, enable Pages with GitHub Actions.
3. The included workflow at `.github/workflows/deploy-pages.yml` publishes the current folder.

## Netlify

Use this folder as the site root. Netlify can deploy it with no build command and publish directory `.`. The included `netlify.toml` and `_redirects` keep the single-page app fallback working.

## Vercel

Import this folder/repository as an Other/static project. The included `vercel.json` keeps SPA routing and asset caching ready.

## Notes

- No source code, tests, or `node_modules` are required in this release folder.
- No secrets are included. If cloud save or Sentry is added later, configure secrets in the hosting provider and rebuild from source.
