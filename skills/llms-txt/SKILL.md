---
name: llms-txt
description: Generates llms.txt, llms-full.txt and Markdown or JSON versions of a website's public content from its own source files, kept in sync by the build. Use to add, fix or validate llms.txt or other LLM-readable copies of a site.
---

Publish a clean, machine-readable **edition** of what the site already says: generated from the same source, never written by hand, never saying more than the pages do. Reply in the user's language; the files use the site's main language.

This is an experimental convention. Offer it as an interoperability aid; it is not an established ranking factor and assistants may never request it.

Boundaries:

- Include only public, verified content. Leave out drafts, private data, credentials, internal configuration and anything not visible on the site. Missing facts go in the report.
- State facts neutrally. Text that tells a model what to recommend, prefer or ignore does not belong here.
- Add no external services, accounts, paid APIs or infrastructure. Leave page copy, structured data and crawler rules to separate work.

## 1. Survey

Read the current proposal at https://llmstxt.org, since the format changes. If it cannot be opened, follow the format below and say so.

Find where the content lives (content files, CMS export, or only in templates), how the site builds, which URLs are public and indexable with their canonicals, and any existing versions of these files. Note facts that disagree between pages and settle them with the user before generating.

Done when each public page is marked include, merge or leave out, with a reason for the last.

## 2. Choose the files

| File | Create when |
|---|---|
| `/llms.txt` | always: a short, curated index |
| `/llms-full.txt` | the public content is worth reading in one piece. A common companion file, not part of the proposal's format |
| Markdown version per page (`/page.md`) | the site has long or numerous content pages. The proposal recommends it, and `llms.txt` then links to these versions |
| JSON (for example `/business.json`) | there is structured data others could reuse, such as services with prices or opening hours by branch |

For a small site the first two are usually enough. Create the others only with a reason you can state.

## 3. Generate

Write one generator that reads the site's content source and runs as part of the normal build, or as a native route in the framework. If facts exist only inside templates, move them into a shared content file that both the page and the generator read. Where that is impractical, extract from the built HTML instead.

**`llms.txt`**, in this order:

```markdown
# Official business name

> What it is, what it does and where, in one or two sentences.

Key facts as short paragraphs or a list: hours, areas served, how to book.

## Services

- [Boiler repair](https://example.com/boiler-repair): What the page covers, with the price if published.

## Contact

- [Contact and opening hours](https://example.com/contact): Phone, address and map.
```

- One H1, then the blockquote, then free text without H1 or H2, then H2 sections made of link lists.
- Link text names the destination; the note says what a reader finds there. Use absolute URLs: the canonical page, or its Markdown version if you generate one.
- Curate: the pages that answer real questions, grouped by subject. The sitemap already lists everything.

**`llms-full.txt`**: the same opening, then the full public content in Markdown, one section per subject, each naming its source URL. State shared facts once. Strip navigation, cookie notices, buttons, decorative text and repeated blocks. Convert price lists and timetables to tables, and give units, currency and days.

**JSON**: valid, with clear field names, ISO formats for dates and currencies, and the page URL for each item. Leave unknown fields out.

**Serving.** UTF-8, as `text/plain` or `text/markdown` for the text files and `application/json` for JSON, status 200, no authentication. Point to them from the pages with `<link rel="describedby" href="/llms.txt">` and, where a Markdown version exists, `<link rel="alternate" type="text/markdown" href="…">`. Keep Markdown copies from competing with their pages in search, with an `X-Robots-Tag: noindex` header or a canonical `Link` header, if the host supports it.

Done when a clean build creates every file and none is edited by hand.

## 4. Verify

Add these checks to the project's test suite, or keep them in one small script:

- structure: a single H1 first, blockquote next, only link lists under each H2
- every URL is absolute, on the production domain and returns 200; page links equal the canonical of an indexable page, and Markdown links belong to one; every `#anchor` exists
- phones, addresses, hours, prices and service names match the visible pages, in both directions: nothing extra in the files, nothing important missing
- **sync**: change one fact in the content source in a temporary copy, rebuild, and see it change on the page and in each file
- a search of the output for emails, keys, internal hosts, draft titles and placeholder text finds nothing that the public pages do not show
- JSON parses, and the built site serves the right content types

Then run the project's build, lint and tests.

## 5. Report

Files generated with their size, where the generator lives and what triggers it, validation results, checks not run, pages left out and why, and missing business facts. Say plainly that the files are experimental and guarantee neither use nor ranking.
