# CI/CD Templates (Node.js) — 2026

This repo contains **copy‑paste GitHub Actions** templates for modern Node.js projects (2026).

## Included templates

### 1) Node.js CI (test matrix + dependency caching)
File: `.github/workflows/node-ci.yml`

- Uses `actions/setup-node@v6` with `cache: npm`
- Runs `npm ci` then `npm test`
- Matrix on Node `22.x` + `24.x` (adjust as needed)

**Sources:**
- GitHub Docs: Build & test Node.js: https://docs.github.com/en/actions/tutorials/build-and-test-code/nodejs
- actions/setup-node: https://github.com/actions/setup-node

### 2) CodeQL (security scanning for JavaScript/TypeScript)
File: `.github/workflows/codeql.yml`

- Uses `github/codeql-action@v4`
- Runs on push/PR + weekly schedule
- Query suite: `security-and-quality`

**Source:**
- GitHub Docs: About CodeQL: https://docs.github.com/en/code-security/concepts/code-scanning/codeql/about-code-scanning-with-codeql

### 3) Dependabot (npm + GitHub Actions updates)
File: `.github/dependabot.yml`

- Weekly dependency updates for:
  - npm (`package.json` + lockfile)
  - GitHub Actions workflow versions

**Source:**
- GitHub Docs: Dependabot version updates: https://docs.github.com/en/code-security/concepts/supply-chain-security/about-dependabot-version-updates

## Recommended usage

For most Node projects:
- Start with **Node CI** + **Dependabot**
- Add **CodeQL** if the repo is public, security-sensitive, or you want automated security regression checks

## License
MIT (feel free to copy/paste).
