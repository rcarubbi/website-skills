---
name: technical-seo
description: Technical SEO audit and fixes made directly in a website's codebase. Use when pages are missing from search results or wrongly indexed, or for titles, meta descriptions, canonicals, sitemap.xml, robots.txt, hreflang, redirects, headings, internal links or broken links.
---

Make the site crawlable, indexable and unambiguous, in code. Reply in the user's language; write metadata in each page's own language.

Boundaries:

- Visual design, functionality and facts stay as they are. Metadata states only what the page itself supports.
- Use the framework's native features (metadata API, sitemap and redirect config, build script) before writing your own. Add no external services, trackers, paid APIs, infrastructure or backend dependencies.
- Leave to separate work: structured data, translation of content, AI crawler policy, share-image design and page speed. Where these already exist, keep them intact; report problems you notice.

## 1. Map

Find the framework, how HTML is produced, where metadata lives, and the production domain. Get the domain from config or existing canonicals; if they disagree or there is none, ask, since every absolute URL depends on it.

Build and serve the production version, then crawl it from the home page, the current sitemap and the route files. For each URL record: status, final URL, title, description, canonical, robots directives (meta **and** `X-Robots-Tag` header), `h1`s, hreflang, inbound internal links, and whether the main content is in the raw HTML (fetched without running JavaScript).

Classify each URL as **indexable**, **excluded** (previews, drafts, internal search, thank-you pages, private areas), or **redirect**. This table drives every later step.

Done when every route and every sitemap entry is in the table.

## 2. Fix

Work in this order; earlier items decide whether later ones matter.

1. **Indexing control.** Indexable pages carry no `noindex`, in HTML or headers. Preview and development hosts are kept out with a host-scoped `noindex` that cannot reach the production domain. A page needs to be crawlable for its `noindex` to be seen, so do not also block it in `robots.txt`. Private data needs access control; neither mechanism protects it.
2. **One URL per page.** Settle protocol, `www`, trailing slash, `index.html` and letter case; the other variants redirect permanently in one hop. Keep existing URLs unless they are truly broken or meaningless, and redirect any you change. Real 404 status for missing pages.
3. **Content in HTML.** Main copy, headings and links are server-rendered or prerendered. Navigation uses `<a href>`. Mobile serves the same content and metadata as desktop, with a viewport tag.
4. **Canonicals.** Each indexable page has one absolute, self-referencing canonical. Point elsewhere only for true duplicates.
5. **Titles and descriptions.** Unique, specific, most distinctive words first, business name and place where they help. Write for the person choosing a result; lengths of about 60 and 155 characters are display guides, not limits.
6. **Headings.** One `h1` naming the page's subject, then levels that follow the content's structure. Change the element and keep its appearance.
7. **Internal links.** Fix broken links and `#anchors`, point links at final URLs, give orphan pages a relevant inbound link, and replace vague anchor text such as "click here".
8. **Images.** `alt` describes informative images in context; decorative ones get `alt=""`.
9. **hreflang.** Only where translated pages exist: reciprocal, self-referencing, valid codes, `x-default` where there is a fallback, and each translation canonical to itself.
10. **Sharing.** `og:title`, `og:description`, `og:url`, `og:type`, `og:image` and a Twitter card, consistent with the page's own metadata.
11. **Sitemap and robots.** Generate `sitemap.xml` from the same source as the routes so it cannot drift: exactly the indexable, canonical URLs, with `lastmod` only when a true date is available. `robots.txt` allows the site and its CSS and JavaScript, references the absolute sitemap URL, and keeps any existing crawler-specific rules.

Done when every row of the table meets every item that applies to it.

## 3. Verify

Rebuild, crawl the production build again and compare with the first table. Confirm:

- the sitemap parses as XML and its URLs equal the set of indexable URLs, each returning 200 with a matching canonical
- titles and descriptions are present and unique; no internal link or anchor is broken; redirects take one hop
- the production host sends no `noindex`; a preview host does. Test this by request, with the `Host` header set if there is no deployment
- the site's own build, lint and tests pass, and pages look unchanged on mobile and desktop

If the project has a test suite, add the sitemap, canonical and broken-link checks to it.

## 4. Report

Changes grouped by effect, files modified, before-and-after counts from the two crawls, and remaining limitations. List decisions for the owner (thin or duplicate pages, facts that contradict each other) and steps outside the code, such as submitting the sitemap in Search Console. Name any check that was not run. Promise no rankings.
