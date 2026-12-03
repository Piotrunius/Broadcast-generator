# Security Policy

Broadcast Generator is a static HTML/CSS/JavaScript web application hosted on GitHub Pages at `broadcast.piotrunius.dev`.

## Supported Versions

Only the current `main` branch deployed to GitHub Pages is supported for critical security fixes.

| Version | Supported |
| :--- | :--- |
| Latest (`main`) | Yes |
| Older commits | No |

## Reporting a Vulnerability

> [!CAUTION]
> Please do **not** open a public GitHub issue, pull request, or discussion for security vulnerabilities.

Report issues privately through [GitHub Security Advisories](https://github.com/Piotrunius/Broadcast-generator/security/advisories/new) or directly by email at [security@piotrunius.dev](mailto:security@piotrunius.dev), including:

- Affected page or script path under `pages/` or `src/`.
- Reproduction steps or a minimal proof of concept.
- Expected security impact.

## Scope

### In scope

- **Client-side injection:** Cross-site scripting (XSS) or unsafe DOM rendering in user-controlled broadcast inputs or recipe search fields.
- **Third-party asset integrity:** Unexpected external script execution or unsafe redirects on `broadcast.piotrunius.dev`.

### Out of scope

- Bugs or gameplay changes inside Roblox SCP Site Roleplay or external wiki content.
- Scanner noise without a reproducible client-side impact.
