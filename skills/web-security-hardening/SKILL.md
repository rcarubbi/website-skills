---
name: web-security-hardening
description: Reviews and hardens the security of a static or mostly static website the user owns or maintains, in its codebase and hosting config. Use for DOM XSS, exposed keys or secrets, dependency vulnerabilities, Content Security Policy, HSTS and other security headers, unsafe redirects, browser storage or third-party scripts.
---

Trace every path from what an outsider **controls** to where it takes **effect**, close the ones that are open, then add headers as a second layer. Reply in the user's language.

Boundaries:

- Review the code and builds of the user's own site. Test against a local copy; send no attack traffic to production or to third parties.
- **Secrets stay out of sight.** Report a secret by type, file and line, with at most its last four characters, in chat, commits, tests and reports alike. Use tools' redaction options.
- Keep the site working: legitimate scripts, maps, videos, fonts and forms still load.
- Add no WAF, security platform, authentication provider, paid API or infrastructure.
- A public site or preview may be public on purpose. Report it as an observation; add access control only when asked.

## 1. Review

Build the production version and review both source and **output**, since the output is what everyone can download.

- **Injection.** Inputs: URL path, query and hash, `postMessage`, storage, form fields, fetched data, CMS or user content. Effects: `innerHTML`, `outerHTML`, `insertAdjacentHTML`, `document.write`, `eval`, `new Function`, timers given strings, `href`/`src`/`srcdoc` set from data, framework escapes such as `dangerouslySetInnerHTML`, `v-html` and `{@html}`, and JSON written into a `<script>`. Follow each pair to a verdict: reachable or not, and why.
- **Redirects and messages.** Destinations taken from parameters; `postMessage` handlers that do not check origin.
- **Secrets.** Source, configuration, Git history, built JavaScript, source maps and variables the framework marks as public. Tell real secrets from keys meant to be public, such as a map key, which need referrer and API restrictions at the provider.
- **Disclosure.** Source maps, `.env`, `.git`, backups, drafts, internal hosts, personal data, and location or author metadata in photos and PDFs.
- **Dependencies.** The package manager's own audit, plus libraries copied into the repository, which an audit does not see. For each advisory, state whether the affected code reaches the site or only the build.
- **Third parties.** Every external script, style, frame and connection, with its purpose.
- **Storage and forms.** Sensitive data in `localStorage`, `sessionStorage`, IndexedDB or URLs; forms sent over HTTP or by GET; claims such as "secure" or "encrypted" that nothing supports. Any server endpoint: validation, size limits, abuse protection, header injection in emails, and error detail.
- **WebMCP tools**, if present: scope, validation inside the handler, side effects needing the visitor's confirmation, and untrusted output marked as such.
- **Live headers**, if the site is published: read them with ordinary requests.

Rate each finding by what an attacker would gain and what they would need, and separate confirmed from suspected.

Done when each area above has findings or an explicit "none found", with how it was checked.

## 2. Fix

1. **Exposed secrets.** Tell the user at once: the owner must revoke and replace the secret at the provider, because deleting it from the code does not undo exposure. Then take it out of the code. Rewriting Git history needs the user's explicit approval.
2. **Injection.** Use `textContent`, DOM methods or the framework's escaping. Where HTML from data is truly needed, sanitise with a maintained library. Parse URLs with `URL` and allow only expected schemes; choose redirects from a fixed list or same-origin paths, remembering that `//host` and `\` leave the origin. Escape `<` in embedded JSON. Replace inline handlers with listeners.
3. **Dependencies.** Remove unused ones, update within compatible versions, and test. Explain major upgrades instead of forcing them.
4. **Third parties.** Host libraries locally where the licence allows. Use `integrity` with `crossorigin` for fixed-version external files; a script that changes at its source cannot use it, so report that risk. Give frames only the `sandbox` and `allow` they need.
5. **Links.** `rel="noopener noreferrer"` on links opening a new tab.
6. **Output.** Exclude private files from the build and strip metadata from published images and documents.

**Headers.** Use the host's existing configuration (`_headers`, framework config, server file) and check that it applies to every response, errors included.

- **CSP**: build it from the resources the site really loads. Start with `default-src 'self'`, `object-src 'none'`, `base-uri 'self'`, `form-action` and `frame-ancestors`, then open only what is needed. For inline scripts use hashes on static pages, or nonces where each response is rendered by a server; a nonce fixed at build time protects nothing. Avoid `'unsafe-inline'` and `'unsafe-eval'` for scripts; if the framework forces one, say so and what it costs. Try the policy as `Content-Security-Policy-Report-Only` first, on every page and interaction, then enforce it.
- **HSTS**: only when the whole host works over HTTPS. Browsers remember it, so begin with a short `max-age` and raise it. `includeSubDomains` and `preload` affect the owner's other subdomains: ask first.
- **Others**: `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, a `Permissions-Policy` denying features the site does not use, and `X-Frame-Options` beside `frame-ancestors` for old browsers.

If the host cannot send headers, a `<meta>` CSP covers part of the policy, without `frame-ancestors`; list the rest as hosting limits.

Done when every confirmed finding is fixed or has an owner and a next step.

## 3. Verify

- Add regression tests where the project supports them: harmless payloads through each input that had a problem, redirect attempts off the site, and expected headers and a secret-pattern search on the built output.
- In a browser, visit every page with the CSP enforced and use menus, forms, maps, videos, galleries and animations. The console shows no violations.
- Rebuild from clean, search the output again for secrets and private files, and repeat the audit.
- Run the build, type check, lint and existing tests.

## 4. Report

Findings by severity: what it was, where, status, and evidence of the fix, without secrets or ready-made attack instructions. Then headers before and after, dependencies changed, files modified and checks not run. Separate three lists: fixed in code, set at the hosting level, and left for the owner (keys to rotate, provider restrictions, account settings). If the repository or report is public, hold back open vulnerabilities and give them to the owner privately. This is a review of what was examined; it does not prove the absence of vulnerabilities.
