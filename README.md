# archit.xyz

Personal blog built with [Hugo](https://gohugo.io/).

## Commands

| Command | Description |
|---------|-------------|
| `hugo server -D` | Start development server with drafts |
| `npm run build` | Build production site |

## Development

```bash
hugo server -D
```

## Build

```bash
npm run build
```

## Deployment

Every push to `master` deploys the site twice:

- [archit.xyz](https://archit.xyz), built by Cloudflare Pages
- [arkits.github.io](https://arkits.github.io), built by GitHub Actions (`.github/workflows/github-pages.yml`)

Canonical URLs on both point to archit.xyz (`canonicalBaseURL` in `config.toml`).
