---
name: multilingual-website
description: Prepares a website for several languages, or adds and repairs them, inside its own codebase. Use for internationalisation, i18n, localisation, l10n, locale files, translating a site, language selectors, hreflang, localised URLs and formats, right-to-left layout, or missing translation keys.
---

Give each language its own complete, addressable **edition** of the site, built from one set of facts. Reply in the user's language.

Boundaries:

- The current language stays the default, at its current URLs.
- Publish a language only if the user asks for it or verified translations exist. "Prepare the site" means the architecture with one language, without an empty selector or placeholder pages.
- Translations you write are drafts. State this, and hold legal, medical, financial and safety text back from publication until a qualified person approves it.
- Add no translation service, automatic translation widget, paid API, database or backend. Keep design and functions.

## 1. Survey

Inspect the framework, routes, rendering, any existing i18n, and how the host handles paths and redirects. Then inventory every text a person or machine reads:

- interface, content files, validation and error messages, emails, empty and loading states
- `alt`, `aria-label`, titles, descriptions, social tags, structured data, `llms.txt`, sitemap
- text inside images, videos and PDFs, and strings joined together in code
- dates, times, prices, numbers, phone numbers, units, plurals and sort order

Ask the user which languages, for which region, and who verifies them, unless already given. Portuguese for Brazil and for Portugal are different editions.

Done when every template is covered and each text is classed as interface, content, shared fact, or never translated (names, brands, addresses, quoted reviews).

## 2. Architecture

- Use the framework's own i18n or the library already installed. On a static site, a locale file per language and the existing build are enough. Add a dependency only if plurals or routing really need it.
- **URLs**: a stable address for each language, normally a path prefix (`/pt/`), with the default language left where it is. Language never lives only in a cookie or in JavaScript. Translate slugs only if you can maintain them, with redirects.
- **Resources**: interface messages in one file per language with the same keys, named by meaning (`booking.confirm`), not by English text. Long content in one file per page and language. **Shared facts** such as phones, prices and hours in a single file without language, used by all.
- Whole sentences with named placeholders, never joined fragments; plurals through `Intl.PluralRules` or the library's equivalent.
- Formats through `Intl`, with an explicit locale, currency and the business's time zone. Changing language does not convert a currency.
- Only the page's own language reaches the browser.

**Fallback.** A missing key in development or in the build is an error or a visible warning. In production, show the default language's text marked with its `lang`, never a raw key. If a page has no translation, leave it out of that language, and have its selector entry lead somewhere sensible that says so.

Extract text in small groups, comparing the rendered page before and after: in this step the default language must not change.

Done when no text for people remains in components and the default edition is identical to the original.

## 3. Each language edition

- `<html lang>` with a correct tag, `dir="rtl"` where needed, and `lang` on passages in another language.
- Translated title, description, social tags, image alternatives, error messages and legal links. Structured data keeps the same `@id` for the business, with text in the page's language.
- Canonical to itself, not to the default edition. `hreflang` between all published equivalents, including itself and `x-default`, every reference reciprocal. All in the sitemap.
- Internal links stay in the same language.
- **Selector**: real links to the equivalent page, each language written in its own name with its `lang`, the current one marked with `aria-current`, reachable by keyboard on mobile and desktop. Flags stand for countries, so do not use them alone.
- Suggest a language if useful, and remember the choice, but do not redirect visitors or crawlers automatically by browser or IP address.
- **Layout**: allow for text about 35% longer, long words and different scripts. Use logical CSS properties (`margin-inline-start`), font files that contain the characters, and line height suited to the script. In right-to-left, mirror direction icons but not logos, numbers or media controls.

When translating, use a short glossary of business terms and the tone agreed with the user, and mark every entry as draft or verified, with who verified it. Quoted reviews stay original; a translation shown beside one is labelled.

Done when each published language is complete, or its gaps are listed and handled by the fallback.

## 4. Verify

- Add a script to the build or tests that reports missing, extra and unused keys, placeholders that differ between languages, and drafts of sensitive text marked for publication. Keys built dynamically need an explicit list, or they will look unused.
- Render with a pseudo-language (accented, longer text) to find what was not extracted and what does not fit.
- For each edition, crawl the built HTML: `lang`, canonical, reciprocal `hreflang`, links in the right language, metadata, no raw keys. Phones, prices and hours equal across languages.
- In a browser: selector from a deep page and by keyboard, form errors, and layouts at phone and desktop widths, plus right-to-left where it applies.
- Run the build, type check, lint and existing tests.

## 5. Report

A table by language: pages and keys translated, verified, draft, missing. Then URL structure, where the texts are and how to add a language, files modified, results, checks not run, and what needs a human translator or professional before publication.
