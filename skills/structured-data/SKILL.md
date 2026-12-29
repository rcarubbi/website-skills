---
name: structured-data
description: Schema.org JSON-LD designed as one connected entity graph and generated from a website's own content files. Use to add, fix or audit structured data, schema markup, JSON-LD, sameAs or @id, for local businesses, services, products, offers, breadcrumbs and organizations.
---

Describe the business as one **entity graph**: each real thing is defined once, has one permanent `@id`, and is referenced by that `@id` everywhere else. Reply in the user's language; values follow the language of the page.

Boundaries:

- Every value is verified and also visible to visitors, on that page or on the page its `url` names. Omit unknown properties and report them.
- Keep the design and visible content as they are, apart from moving facts into a shared source. Add no external services, accounts, backend or paid APIs.
- Leave to separate work: writing FAQ or service copy, page titles, canonicals and social tags.

## 1. Inventory

Build and serve the production site. From every page, extract existing structured data (JSON-LD, microdata, RDFa, including what plugins and widgets inject) and note its source in the code. Then list the real entities the site describes: business, locations, people, services, products, offers, articles, events, videos, page hierarchy. For each fact record its value, source, and where it is visible. Ask the user when sources conflict and none clearly wins.

Done when every page template and every existing block is accounted for.

## 2. Design the graph

**Types.** Look up current definitions at schema.org rather than relying on memory. Choose the most specific type that is true of the business (`Plumber`, `AutoRepair`, `HairSalon`, `Restaurant`), and `LocalBusiness` or `Organization` when none fits. A `LocalBusiness` is already an `Organization`, so a single-location business is one node. With several branches, use one `Organization` plus a node per branch, linked by `parentOrganization` or `department`.

**Identifiers.** Absolute production URL plus a fragment: `https://example.com/#business`, `https://example.com/#website`, `https://example.com/boilers/#service`. They stay the same across pages, builds, languages and preview hosts.

**Relationships.**

| Node | Where | Links to |
|---|---|---|
| Business | full on the home or contact page | `logo`, `hasMap`, `sameAs`, `hasOfferCatalog` if there is a real catalogue |
| `WebSite` | full on the home page | `publisher` → business |
| `WebPage` or subtype (`AboutPage`, `ContactPage`) | every page | `isPartOf` → website, `about` or `mainEntity` → its subject, `breadcrumb` |
| `BreadcrumbList` | pages below the home page | the real hierarchy |
| `Service` | its page or section | `provider` → business, `areaServed`, `offers` |
| `Product` | its page | `brand`, `offers` → `seller` |

A page that references an entity defined elsewhere repeats only its `@type`, `@id`, `name` and `url`, so it can still be read alone.

**Values that often go wrong:**

- `telephone` in international format; `addressCountry` as a two-letter code; `priceCurrency` as an ISO 4217 code; `price` as a plain number.
- "From £40" is a minimum: use `priceSpecification` with `minPrice`, not a fixed `price`. No published price means no price property.
- `openingHoursSpecification` for each distinct set of days, with exceptions such as holidays given by `validFrom` and `validThrough`.
- `geo` comes from the verified map pin. A business that visits customers and hides its address gets `areaServed` and no street address.
- `availability` only if the site really tracks stock.
- `sameAs` holds official profiles of this exact entity, already in the project and checked to open. Directories, posts and booking links are not `sameAs`.
- `aggregateRating` and `review` only for genuine reviews shown on the page. Google gives no stars to a business's reviews of itself on its own site.
- `potentialAction` only for functions that exist.

Before promising any search appearance, check Google's current structured-data documentation: supported features are withdrawn from time to time, and valid markup without a feature still has descriptive value.

## 3. Implement

- Put business facts in the project's existing config or content file, or create one, and have both the visible page and the JSON-LD read from it. Replace hard-coded copies.
- Generate one `<script type="application/ld+json">` with a single `@graph` per page, in the server-rendered or built HTML, through the framework's normal means.
- Serialise with a JSON encoder and escape `<` as `\u003c`, so content cannot close the script tag.
- Remove or merge the old blocks, including those from plugins, so no entity is defined twice.

Done when every entity from the inventory is in the graph or listed as omitted with a reason.

## 4. Verify

Check the built output of every page with a small script, kept in the project's test suite if there is one:

- each block parses, and no property is empty, `null` or `undefined`
- every type and property exists in schema.org and is allowed on its type. Test against the published vocabulary file (`schemaorg-current-https.jsonld` from schema.org), downloaded to a temporary folder
- every `@id` reference resolves to a node in the site, and the same `@id` never has two values for one property
- URLs are absolute, on the production domain, and return 200; `WebPage` URLs equal the canonical
- names, phones, addresses, hours and prices match the visible text

Then run the build, lint and existing tests, and confirm pages look unchanged. Google's Rich Results Test and validator.schema.org need a public URL or pasted code, so list them as steps for the owner if not run.

## 5. Report

Types by page, a short diagram or list of the relationships, validation results, files modified, and checks not run. List missing facts the owner could supply and which property each would fill. State that valid markup makes a page eligible for features and guarantees none.
