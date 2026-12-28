# Security Policy

## Supported Versions

We actively maintain security updates for the latest major version of @ignisign/public.

| Version | Supported          |
| ------- | ------------------ |
| 4.x.x   | :white_check_mark: |
| < 4.0   | :x:                |

## Reporting a Vulnerability

If you discover a security vulnerability in this project, please report it responsibly:

1. **Do NOT** open a public GitHub issue
2. Email security details to: security@ignisign.io
3. Include:
   - Description of the vulnerability
   - Steps to reproduce
   - Potential impact
   - Suggested fix (if available)

We aim to respond to security reports within 48 hours and will work with you to understand and address the issue promptly.

## Security Considerations for Consumers

This package contains TypeScript model definitions used by IgniSign SDK and client libraries. When using these models:

### 1. Validation
- All DTOs use `class-validator` decorators
- **Always validate** input data before using it with these models
- Enable `class-validator` options:
  - `whitelist: true` - Strip unknown properties
  - `forbidNonWhitelisted: true` - Throw on unknown properties
  - `forbidUnknownValues: true` - Prevent prototype pollution

Example secure validation:
```typescript
import { validate } from 'class-validator';
import { plainToClass } from 'class-transformer';

const dto = plainToClass(IgnisignApiAuth_RequestDto, untrustedInput, {
  excludeExtraneousValues: true,
  enableImplicitConversion: false
});

const errors = await validate(dto, {
  whitelist: true,
  forbidNonWhitelisted: true,
  forbidUnknownValues: true
});

if (errors.length > 0) {
  throw new Error('Validation failed');
}
```

### 2. Sensitive Data Handling
- Fields like `secret`, `clientSecret`, `authSecret` contain sensitive data
- **Never log** these fields in plain text
- **Never commit** real credentials to version control
- Use environment variables or secure vaults for production secrets
- The `displayableSecret` field is intentionally redacted (shows only first/last 4 chars)

### 3. URL Validation
- The `IsUrlOrEmpty` custom validator allows empty strings OR valid URLs
- Be aware that this accepts both values - validate context-specific requirements

### 4. Dependencies
- We maintain security updates for dependencies
- Review the audit section below for current status
- Use `pnpm audit` or `npm audit` to check for vulnerabilities

## Dependency Security

This project pins transitive dependencies so yarn (`resolutions`), pnpm (`pnpm.overrides`), and npm (`overrides`, including the lockfile-less publish install) avoid known vulnerable ranges.

`cross-spawn` selectors cover every range named by the current advisories, on both affected major lines: `cross-spawn@<6.0.8` → `6.0.10` and `cross-spawn@>=7.0.0 <7.1.1` → `7.1.2`. Yarn classic cannot express those selectors, so its `resolutions` entry pins the only copy in this tree (`npm-run-all` → `cross-spawn@^6.0.5`) to `6.0.10`.

`semver` selectors likewise cover every range named by GHSA-rfgr-cjwv-66j6 / CVE-2026-137201: `semver@<5.7.3` → `5.7.3`, `semver@>=6.0.0 <6.3.2` → `6.3.2`, and `semver@>=7.0.0 <7.8.6` → `7.8.6`. Yarn classic cannot express those selectors, so its `resolutions` entry pins the only copy in this tree (`cross-spawn` / `normalize-package-data` → `semver` 5.x) to `^5.7.3`.

These pins address:
- CVE-2025-56200, CVE-2025-12758 (validator - XSS, DoS)
- CVE-2026-26996, CVE-2026-27903, CVE-2026-27904 (minimatch - ReDoS)
- CVE-2025-5889, CVE-2026-33750, CVE-2026-13149, CVE-2026-14257, CVE-2026-69152 (brace-expansion - DoS)
- CVE-2026-9277, CVE-2026-13311, CVE-2026-102422 (shell-quote - Command injection, DoS)
- CVE-2026-24001 (diff - DoS)
- CVE-2026-137199, CVE-2026-137198, CVE-2026-137197 (cross-spawn - Windows command injection)
- CVE-2026-137201 (semver - ReDoS in range parsing)

### Remaining: validator.js isURL advisories

`validator@13.15.35` is the current npm release and is pulled in by `class-validator`. Two unreviewed GitHub advisories, both published 2026-12-04, name this version and list no patched release:

- GHSA-q4w2-2ppv-rrqm / CVE-2026-144582 — `isURL()` host allowlist/denylist bypass. GitHub Advisory Database severity **medium**. NVD is Awaiting Analysis; the CNA CVSS 3.1 score is **6.1 MEDIUM**.
- GHSA-jh64-vcm7-ghm4 / CVE-2026-144581 — `isURL()` protocol allowlist bypass when `require_tld: false`. GitHub Advisory Database severity **low**. NVD is Awaiting Analysis; the CNA CVSS 3.1 score is **4.7 MEDIUM** and the CNA CVSS 4.0 score is **2.3 LOW**.

This package uses `@IsUrl({ require_tld: false })` on webhook endpoint URLs and `isURL()` in `IsUrlOrEmpty`. There is no upstream patched version to pin. Consumers should re-check parsed URL protocol and host with a WHATWG `URL` parser when those values drive redirects, fetches, or rendered links.

### glob range note

GitHub Advisory Database GHSA-c6wh-w8c3-cv3g / CVE-2026-144291 was updated on 2026-12-21. The reviewed range is now `>= 14.0.0, < 14.0.6`. `glob@7.2.3` (devDependency via `rimraf@3`) is outside that reviewed range, and the glob 7.2.3 package does not contain `src/ignore.ts`. The vendor advisory page still lists `<= 14.0.5`, and NVD (Deferred) still lists versions prior to 14.0.6. Forcing glob 14 remains unsafe for `rimraf@3`.

### Remaining: GitHub Actions bundled undici

`.github/workflows/publish.yml` pins `actions/checkout` v4.4.0 and `actions/setup-node` v4.4.0 to commit SHAs. Those releases bundle `undici@5.29.0` and `undici@5.28.5`. Current undici advisories, including GHSA-qrxm-fqhp-jwvm / CVE-2026-87018 (GitHub **high**, NVD CVSS 3.1 **7.5 HIGH**), are patched in undici 6.29.1. `actions/setup-node` v7.2.0 bundles undici 6.29.1. `actions/checkout` v7.0.1 still bundles undici 6.27.0, which remains inside the CVE-2026-87018 range (`< 6.29.1`). Moving these actions across major versions, and waiting on a checkout release that ships undici 6.29.1 or later, is left for a human decision.

## TypeScript Strict Mode

This project uses TypeScript strict mode (`"strict": true`) to catch potential runtime errors at compile time:
- Prevents implicit `any` types
- Enforces null/undefined checks
- Improves type safety for consumers

## Changelog

### v4.2.2 (Upcoming)
- Enable TypeScript strict mode
- Add dependency security resolutions
- Add SECURITY.md documentation
- Update devDependencies to resolve CVEs

## Additional Resources

- [IgniSign Security Documentation](https://docs.ignisign.io/security)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Node.js Security Best Practices](https://nodejs.org/en/docs/guides/security/)
