# bruzit.com

[![License](https://img.shields.io/badge/license-MIT%20%2B%20proprietary-blue)](#license-and-copyright)
[![Last commit](https://img.shields.io/github/last-commit/bruzit/bruzit.com)](https://github.com/bruzit/bruzit.com/commits)
[![MegaLinter](https://github.com/bruzit/bruzit.com/actions/workflows/megalinter.yaml/badge.svg)](https://github.com/bruzit/bruzit.com/actions/workflows/megalinter.yaml)
[![REUSE](https://github.com/bruzit/bruzit.com/actions/workflows/reuse.yaml/badge.svg)](https://github.com/bruzit/bruzit.com/actions/workflows/reuse.yaml)
[![Semantic Release](https://github.com/bruzit/bruzit.com/actions/workflows/semantic-release.yaml/badge.svg)](https://github.com/bruzit/bruzit.com/actions/workflows/semantic-release.yaml)
[![Deploy](https://github.com/bruzit/bruzit.com/actions/workflows/deploy.yaml/badge.svg)](https://github.com/bruzit/bruzit.com/actions/workflows/deploy.yaml)

BruzIT web: e-business card. Today it is an under-construction page, a static site on [Cloudflare Pages](https://pages.cloudflare.com/).

Maturity: `v0`, best-effort support.

## Features

- Under-construction page served as `404.html`: every path answers with a real 404 status.
- Security headers for Cloudflare Pages in [`public/_headers`](public/_headers): a Content Security Policy (CSP) with no scripts, HSTS (HTTPS only), `noindex`, and friends.
- [`security.txt`](public/.well-known/security.txt) per RFC 9116, its expiry checked weekly.
- Self-hosted Libre Franklin font; light and dark theme, following the system.

## Requirements

- [Node.js](https://nodejs.org/) LTS with npm, for wrangler (Cloudflare CLI).

## Installation and Setup

```shell
npm ci
```

## Usage

Edit the static files in [`public/`](public/); no build step. Preview locally with the Cloudflare Pages emulator:

```shell
npx wrangler pages dev public
```

## Support

[Open a GitHub issue](../../issues). I answer best effort, as a community project.

## Testing

Deploy smoke-tests every preview and production deployment: 404 status and page on `/` and a missing path, `security.txt` served, every `_headers` header present. CI also lints with MegaLinter and checks licensing with `reuse lint`.

## Integration and Deployment

| Workflow                                                            | Trigger                                | Purpose                                                                                     |
|---------------------------------------------------------------------|----------------------------------------|---------------------------------------------------------------------------------------------|
| [MegaLinter](.github/workflows/megalinter.yaml)                     | Pull request                           | Lint changed files; required check `Required (MegaLinter)`                                  |
| [MegaLinter Scheduled](.github/workflows/megalinter-scheduled.yaml) | Weekly, Monday 06:13 UTC; manual       | Lint the whole codebase                                                                     |
| [REUSE](.github/workflows/reuse.yaml)                               | Pull request                           | Lint licensing with `reuse lint`                                                            |
| [security.txt](.github/workflows/security-txt.yaml)                 | Pull request; weekly, Monday 06:23 UTC | Check `Contact` and that `Expires` is 30 days to a year ahead                               |
| [Semantic Release](.github/workflows/semantic-release.yaml)         | Push to `main`                         | Version, changelog and GitHub release via the shared semantic-release action                |
| [Deploy](.github/workflows/deploy.yaml)                             | Pull request; push to `main`           | Deploy to Cloudflare Pages: a smoke-tested preview per pull request, production from `main` |

Deploy uploads `public/` to Cloudflare Pages with wrangler (Direct Upload).

## Contributing

Open a pull request to `main`. Write commits per the [Conventional Commits 1.0.0 specification](https://www.conventionalcommits.org/en/v1.0.0/); semantic-release sets the version and changelog from them.

## License and Copyright

Copyright © 2026 Martin Bružina. [REUSE 3.3](https://reuse.software/spec-3.3/) compliant; [`REUSE.toml`](REUSE.toml) maps paths to licenses:

- Code (configuration, workflows): MIT, [`LICENSES/MIT.txt`](LICENSES/MIT.txt).
- Content and visual style (`public/404.html`, `public/style.css`): all rights reserved, [`LICENSES/LicenseRef-Proprietary.txt`](LICENSES/LicenseRef-Proprietary.txt).
- Third party: Libre Franklin (`public/fonts/`), SIL OFL 1.1, [`LICENSES/OFL-1.1.txt`](LICENSES/OFL-1.1.txt).

## References

- [Cloudflare Pages](https://developers.cloudflare.com/pages/)
- [BruzIT GitHub Actions and Workflows](https://github.com/bruzit/github-actions-and-workflows)
- [BruzIT Repository Template](https://github.com/bruzit/template)

## Stats

| Metric           | Badges                                                                                                                                                                                                                                                                                                                                                                                                                                         |
|------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Commits          | [![Commits total](https://img.shields.io/github/commit-activity/t/bruzit/bruzit.com?label=commits%20total)](https://github.com/bruzit/bruzit.com/commits/main)                                                                                                                                                                                                                                                                                 |
| Issues           | [![Issues open](https://img.shields.io/github/issues/bruzit/bruzit.com?label=issues)](https://github.com/bruzit/bruzit.com/issues) [![Issues total](https://img.shields.io/github/issues-search?query=repo%3Abruzit%2Fbruzit.com%20is%3Aissue&label=issues%20total)](https://github.com/bruzit/bruzit.com/issues?q=is%3Aissue)                                                                                                                 |
| Pull requests    | [![Pull requests open, not draft](https://img.shields.io/github/issues-search?query=repo%3Abruzit%2Fbruzit.com%20is%3Apr%20is%3Aopen%20draft%3Afalse&label=PRs%20open)](https://github.com/bruzit/bruzit.com/pulls?q=is%3Apr+is%3Aopen+draft%3Afalse) [![Pull requests total](https://img.shields.io/github/issues-search?query=repo%3Abruzit%2Fbruzit.com%20is%3Apr&label=PRs%20total)](https://github.com/bruzit/bruzit.com/pulls?q=is%3Apr) |
| Checks on `main` | [![Checks on main](https://img.shields.io/github/check-runs/bruzit/bruzit.com/main?label=checks%20%28main%29)](https://github.com/bruzit/bruzit.com/actions?query=branch%3Amain)                                                                                                                                                                                                                                                               |
| Releases         | [![Latest release](https://img.shields.io/github/v/release/bruzit/bruzit.com)](https://github.com/bruzit/bruzit.com/releases/latest) [![Commits since latest release](https://img.shields.io/github/commits-since/bruzit/bruzit.com/latest)](https://github.com/bruzit/bruzit.com/releases)                                                                                                                                                    |
| Community        | [![Stargazers](https://img.shields.io/github/stars/bruzit/bruzit.com)](https://github.com/bruzit/bruzit.com/stargazers) [![Forks](https://img.shields.io/github/forks/bruzit/bruzit.com)](https://github.com/bruzit/bruzit.com/forks) [![Contributors](https://img.shields.io/github/contributors/bruzit/bruzit.com)](https://github.com/bruzit/bruzit.com/graphs/contributors)                                                                |
