---
name: generative-engine-optimization
description: Generative Engine Optimization (GEO) made directly in a business website's codebase, so AI assistants such as ChatGPT, Gemini, Perplexity and Copilot can identify the business, understand it and cite it accurately. Use for GEO, AI search visibility, or when assistants ignore or misdescribe a business.
---

An assistant cites a passage it can lift out of a page and still trust. Give this site **quotable** passages: true, specific, and complete without the text around them. Reply in the user's language; write site copy in the site's own language.

Boundaries:

- Every claim traces to the site, its codebase, the business's own verified profiles, or the user. When a fact is missing, leave it out and report the gap; this covers reviews, awards, certifications, prices, history and "leading" or "best" claims.
- Write for the customer reading the page. Everything offered to machines is visible to people and says the same thing.
- Keep the design, branding and functionality. Add no external services, infrastructure, accounts or paid APIs.
- Leave to separate work: FAQ and direct-answer formats, the full structured-data graph, AI crawler rules, `llms.txt`, and general technical SEO. Keep what exists consistent with your changes, and report a blocker such as a page marked `noindex`.

## 1. Establish the facts

Read every page as served, without running JavaScript, plus the content files. Build a fact sheet, one row per fact, with its value, every place it appears, its source, and a status of **verified**, **conflicting** or **missing**:

- identity: exact name, trading names, what the business is, in one sentence
- place: address, service area, coordinates or map link
- contact, opening hours, booking route
- each service and product: what it is, who it is for, what it includes, price or price basis, duration, conditions
- credibility: people and their qualifications, years trading, memberships, awards, genuine reviews, official profiles

Settle conflicts from the strongest source. If no source is clearly right (two phone numbers, two sets of hours), ask the user.

Then write 10 to 20 questions a customer would ask an assistant, using the business's real services and places: "who repairs boilers in Romford on a Saturday", "how much is a puppy groom at …". Include comparisons and conditions, not only names. For each, note whether the site answers it today, and where.

Done when every page has been read and every question is marked answered, partly answered or unanswered.

## 2. Improve the content

1. **One source.** Put shared facts (name, address, phone, hours, area) in one place in the code and render them everywhere from it.
2. **Identity.** The home page states in plain text, near the top, what the business is, what it does and where. The about and contact pages agree with it word for word on the facts.
3. **Quotable passages.** Open each service section with one to three sentences that name the service, the business and the place where relevant, and give the concrete facts. Replace "we", "this" and "here" where the sentence would lose its meaning out of context. Replace adjectives with details the fact sheet supports.
4. **Facts as text.** Hours, prices and service areas that live only in images, PDFs, scripts or widgets also appear as HTML text, in tables or lists with units, currency and conditions.
5. **Service pages.** Give a service its own page when the verified material fills it with something the overview does not say. Otherwise a clear section with its own `id` is enough. Skip near-identical pages per town: one honest list of areas covered serves better.
6. **Structure.** One subject per section, under a heading that names it, in semantic elements (`main`, `article`, `section`, `address`, `time`, `table`).
7. **Connections.** Link services to their prices, the people who do them, related work and the booking route, with anchor text that names the target. Merge or differentiate passages that repeat each other.
8. **Credibility.** Bring forward evidence the business already has: named people, qualifications, memberships, real projects, sourced reviews. Link each to its proof. Date content that ages, using the true date.
9. **Machine-readable identity.** Provide JSON-LD for the business, using the most specific schema.org type and the fields the fact sheet verifies. If there is one already, correct it instead of adding a second.

Weave the vocabulary of the questions in only where a person would naturally say it.

Done when every verified fact is on the page where a customer would look for it, and every question that the verified facts can answer is answered.

## 3. Verify

Build and serve the production version, then:

- **Extraction test.** Give the served HTML text, and nothing else, to a fresh subagent and have it answer the questions, quoting the passage used for each. Compare with the fact sheet. Fix wrong or missing answers in the content and run it again. Without subagents, do it yourself, answering only from passages you can quote.
- Search the whole output for old or conflicting phones, addresses, hours and prices.
- Compare every new or changed claim with its source on the fact sheet.
- Parse the JSON-LD and match its values with the visible text.
- Run the project's build, lint and tests, and check changed pages on mobile and desktop.

## 4. Report

Questions answered before and after, changes and files modified, test results, and checks not run. List the facts the owner should supply or confirm, starting with those that would answer the most questions. Mention that official profiles elsewhere should carry the same facts. State plainly that assistants choose their own sources, so nothing here guarantees a citation, recommendation or ranking.
