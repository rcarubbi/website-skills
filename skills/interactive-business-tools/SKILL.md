---
name: interactive-business-tools
description: Chooses and builds in-browser tools for a business website from its own published facts, such as price calculators, quote estimators, catalogue filters, comparisons, service finders, timetable filters and open-now indicators. Use when a site should help customers decide, estimate or prepare an enquiry without a backend.
---

Build the one or two tools that settle a real customer **decision**, using rules the business has already published. Reply in the user's language; the tool speaks the site's language and tone.

Boundaries:

- Prices, rules, areas, stock and availability come from verified material in the project. If a tool needs a rule nobody has published, ask the user for it; without an answer, build a version that does without it, or leave the tool out.
- Everything runs in the browser. Add no external service, LLM API, database, paid dependency or hosting.
- A tool ends in something the site can truly do: a call, a message, an email, an existing form, a printout. It never shows a booking, payment or order as done.
- Keep the branding and reuse existing components.

## 1. Choose

Read the site and its content files. Note the sector, the action a visit should end in, and what customers must work out for themselves today: which service suits them, what it would cost, whether they are covered, when to come.

List candidate tools, each with the decision it settles, the published data it uses, what is missing, and what the site already offers for it. Typical fits:

| Customer's question | Tool |
|---|---|
| Which one is right for me? | short questionnaire with fixed rules, comparison, filter by need or budget |
| What will it cost? | calculator or configurator giving an itemised estimate |
| Is there something for me at that time or place? | timetable filter, area checker, open-now indicator |
| Where is it in this long list? | search, filters and sorting |
| What do I tell them? | summary to print, download or send by message, email or phone |

Keep a tool if its data is complete enough to be right and it beats reading the page: ten items rarely need a filter, and three prices are clearer as a table. Choose one main tool, at most two more, and tell the user the choice and reason before building. If nothing qualifies, say so and name the data that would change that.

Done when each candidate is chosen or dropped with a reason, and every input of the chosen ones has a source.

## 2. Build

**Data.** Put products, prices and rules in one configuration or content file that the visible page also reads. Record the source and date of each rule beside it.

**Logic.** Pure functions, apart from the interface: same input, same result, with the current time and the data passed in.

- Money in whole pence or cents, rounded once, at a point you state. Show whether tax is included.
- Dates and hours in the **business's** time zone, whatever the visitor's: closing after midnight, clock changes, and holidays if published. If holidays are not, the open-now indicator says so.
- A recommendation shows the rule behind it ("because you chose a long-haired dog"). When answers fit nothing, say so and offer contact.
- Postcode or area checks compare with the published list. Distances need real data; without it, do not estimate them.

**Interface.**

- Native controls with visible labels, sensible defaults, usable at 320 pixels wide and by keyboard. The result is announced and stays near the inputs.
- Impossible combinations are prevented or explained, and what was typed is kept.
- **Show the working**: line items, assumptions, what is not included, and the date of the prices.
- Name the result for what it is: "Estimate", with what may change it and who confirms the final price. Use a range where the business publishes one. Printouts and messages carry the same wording.
- Lead on to the site's action with the result filled in: `mailto:`, `tel:`, a messaging link or the existing form, with text encoded and short enough for a link. The visitor sees it and sends it.
- Without JavaScript the underlying prices, timetable or list is still on the page.
- Filters worth sharing go in the URL. Save preferences in local storage only if useful, without personal details, and with a way to clear them.
- Load the tool's code only where it is used.

If the site already has WebMCP tools, expose the same functions through them, unchanged. Do not introduce WebMCP here.

Done when a customer can go from the question to the site's action with the tool, and every figure shown traces to the data file.

## 3. Verify

- **Unit tests** for each rule: typical values, limits, zero, maximum, invalid input, rounding, and time cases at opening, closing, midnight and clock change, seen from another time zone. Work out expected results by hand from the published prices, not with the code under test.
- **Consistency**: values in the tool equal those on the page.
- **Browser tests** of the full journey at phone and desktop widths, by keyboard, with an error, and with JavaScript off. Open the generated links and check their text; send nothing.
- Look at the printed or downloaded version.
- Run the build, type check, lint and existing tests.

## 4. Report

What was built and which decision it settles, what was dropped and why, where data and rules live and how the owner changes a price, assumptions for the **owner to confirm**, files modified, results, and checks not run. State expected business value as a hypothesis with a way to observe it, such as enquiries that arrive with an estimate. List separately what a backend would allow, such as live availability, booking or payment.
