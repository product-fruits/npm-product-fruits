# Security Policy

## Scope

This document covers the `product-fruits` npm package — a thin wrapper that loads
the Product Fruits browser script and exposes a typed `init` / `safeExec` API. The
package has **no runtime dependencies**. At runtime it loads the Product
Fruits application script (`https://app.productfruits.com/static/script.js`), which
is maintained and secured as part of the Product Fruits platform.

## Organizational security

Product Fruits is **SOC 2 Type II** and **ISO/IEC 27001** certified. Vulnerability
management, incident response, and remediation timelines for this package are
governed by those certified processes. Customers can request our security
documentation (including report summaries under NDA) through their Product Fruits
account contact.

## Supported versions

The latest version published on npm is the supported, recommended version for
production use. We recommend pinning to it and keeping it up to date.

## Reporting a vulnerability

Please report suspected vulnerabilities privately — do **not** open a public
GitHub issue.

- Use GitHub's private vulnerability reporting: the **"Report a vulnerability"**
  button under the repository's **Security** tab, or
- contact us through your Product Fruits account contact.

Please include a description, affected version(s), reproduction steps, and impact.
Reports are triaged and remediated under our SOC 2 / ISO 27001 incident-management
process, prioritized by severity.

## Verifying a published release

Each npm release is published from CI with a provenance attestation, so every
published version is verifiably linked to the source commit and workflow that
produced it. You can verify the package you installed:

```
npm audit signatures
```

and inspect the "Provenance" section on the package's npm page.
