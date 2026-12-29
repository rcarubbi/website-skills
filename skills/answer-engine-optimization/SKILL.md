---
name: answer-engine-optimization
description: Answer Engine Optimization (AEO) made directly in a website's codebase, so customer questions get direct, extractable answers in search, voice assistants and AI chat. Use for AEO, voice search, FAQ sections or pages, question headings, or FAQPage markup.
---

Give each real customer question one **answer-first** passage: the answer in the opening sentence, detail after it. Reply in the user's language; write site copy in the business's own language and tone.

Boundaries:

- Answers use only facts verified in the site or repository. An unanswerable question goes in the report, not on the page.
- Keep the visual identity and functionality. Add no external services, accounts, backend or paid APIs.
- Leave to separate work: rewriting service descriptions and business identity, structured data other than questions and answers, and general technical SEO. Keep what exists consistent with your changes.

## 1. Collect the questions

Read the whole site as served, plus its content files. Gather questions from evidence, in this order: existing FAQs, what reviews and forms reveal customers ask, conditions buried in service or legal pages, then what a customer must know before the site's main action.

Check each of these topics and keep those that apply to this business: price and what changes it, availability and lead time, opening hours, location and parking, delivery, areas covered, how to book, what the customer must bring or prepare, cancellation, payment, guarantees.

Phrase each question as a customer would say it aloud, and merge those with the same answer. For each record: the verified answer and its source, where the site answers it today, and a status of **answered**, **buried**, **conflicting** or **missing**. Ask the user about conflicts no source settles.

Done when every topic has been checked against every page.

## 2. Place the answers

Give each question one home:

- **On the page it concerns**, when it is about one service, product or location. This is the default.
- **In a general FAQ**, when it concerns the whole business: booking, payment, hours, areas. Group by topic when long. Create a separate page only when there are enough questions to fill one.

Elsewhere, link to that home instead of repeating the answer.

## 3. Write

- First sentence: the complete answer, naming its subject, so it makes sense read aloud by itself. "A full groom takes about two hours", not "It depends" or "Yes, we do".
- Then, only if useful, the conditions, exceptions and next step. Two or three sentences usually suffice. Use a list for steps and a table for prices.
- If the answer varies, say what it varies by and give the verified range.
- Include units, currency, days and place names. Date anything that expires, or link to the page that keeps it current.
- Link to the relevant service, price or booking page with descriptive text.
- Use a question as the heading where the section answers one; other headings stay as they are.

**Markup.** The question is a real heading, the answer follows it in the HTML. For collapsible answers, use the site's existing accordion, or `<details>` with the question in `<summary>`; the answer must be in the served HTML, operable by keyboard and readable without JavaScript. Give each question a stable `id` so it can be linked to.

**Structured data.** Google removed FAQ rich results in May 2026, so `FAQPage` earns no special display there. It remains valid schema.org vocabulary that other consumers may read. Check current guidance, then add it only where the page is a genuine list of questions answered by the business: one `FAQPage` per URL, generated from the same source as the visible text, each question with one answer, matching word for word. `QAPage` is for pages where users submit answers.

Done when every question with a verified answer has exactly one home, and none is left buried or conflicting.

## 4. Verify

Build and serve the production version, then:

- Fetch the HTML without JavaScript and confirm every question and its full answer are present on an indexable page.
- Read each opening sentence alone, out of context. Rewrite any that needs the question or the page to make sense.
- Trace every figure, day, place and condition to its source, and search the site for contradictions.
- Parse any JSON-LD and compare it with the visible text.
- Check links, `id`s, keyboard use, and mobile and desktop layout; run the project's build, lint and tests.

## 5. Report

Questions answered before and after, files modified, results, and checks not run. List separately the missing information, phrased as questions the owner can answer in one line, most useful first. State that neither the content nor the markup guarantees rich results, voice answers or AI citations.
