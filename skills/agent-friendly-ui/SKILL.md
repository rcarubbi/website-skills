---
name: agent-friendly-ui
description: Makes a website's existing interface reliable for browser agents and automation, working from the accessibility tree. Use when AI agents or Playwright cannot find, name or operate controls, menus, dialogs, forms or multi-step flows, or to add tests for key user journeys.
---

A browser agent mostly acts on the **accessibility tree**: roles, names, states and values. Make every important journey completable from that tree alone. The same work serves people using keyboards and screen readers. Reply in the user's language; interface text stays in the site's language.

Boundaries:

- Keep the visual identity and business functions. A restyle to look the same after changing an element is part of the change.
- Authentication, CAPTCHA, rate limits, consent and confirmation steps stay as strong as they are, even where they stop an agent.
- Add no external services, automation platforms, paid APIs or backend.
- Leave to separate work: the full WCAG audit (contrast, media, reading level), WebMCP tools, page speed and SEO.

## 1. Walk the journeys

List what visitors come to do, taken from the site's own calls to action: find a service and its price, call or message, send an enquiry, book, buy, filter a catalogue, change language, open the menu on mobile. Include the wrong turns: invalid input, no results, going back, a failed request.

Build and serve the production version. At a phone and a desktop width, go through each journey with Playwright or the available browser tool, using only role and name locators (`getByRole`, `getByLabel`), and save the accessibility snapshot at each step. Stub submissions, or use a sandbox, so no real enquiry or order is sent.

Record each point where the tree lets the journey down:

- a control missing from it, without a name, or sharing its name with another ("Read more" six times)
- a role that does not match the behaviour, or a state that does not change when the screen does
- something reachable only by hover, drag, gesture, canvas or position
- an outcome that is only visual: a colour, an icon, a toast that vanishes
- an element that moves, is covered, or is replaced while being used

Done when every journey has been attempted at both widths and every failure is recorded with its step and element.

## 2. Fix

Fix shared components first, since one correction reaches many pages.

1. **Native elements.** `<a href>` for going somewhere, `<button>` for doing something, plus real `input`, `select`, `details` and `dialog` where they fit the design. Set `type="button"` on buttons that do not submit. Add ARIA only for what HTML cannot express, with the keyboard behaviour that role promises.
2. **Names.** Each control has a visible label or text that says what it acts on, tied to it with `<label for>`. Keep the visible words inside the accessible name. Distinguish repeats: "Read more about boiler repair". Icon-only buttons get a name; decorative icons are hidden.
3. **Structure.** One `main`, labelled `nav`s, `header`, `footer`, and headings that outline the page. Lists and tables are marked up as such.
4. **State.** `aria-expanded`, `aria-current`, `aria-selected`, `aria-pressed`, `disabled` and values change together with the screen. Closed menus and panels leave the tree (`hidden`, `inert` or `display: none`), and anything off screen or transparent does too.
5. **Forms.** Say what is required and in what format before submission. Use proper `type`, `autocomplete` and `inputmode`. An error states the problem and the remedy in text, is linked by `aria-describedby` with `aria-invalid`, and takes focus on a failed submit. What was typed is kept.
6. **Outcomes.** Loading, success, empty and failure each appear as text that remains on the page, in a live region that exists before its content changes. Success appears only after the server confirms it. Prevent a double submission while one is pending.
7. **Focus.** Order follows reading order; focus is visible, moves into a dialog and returns to what opened it; Escape closes. After a client-side route change, move focus to the new content and update the title.
8. **Alternatives.** Whatever works by hover, drag, swipe, map or canvas also works through an ordinary control or text list.
9. **Addresses.** Pages, tabs, filters and steps worth returning to have stable, readable URLs, and Back does what it says.
10. **Flows.** Remove steps and choices that serve no purpose. Show the current step, allow going back without losing data, and show a summary before anything consequential.
11. **Stability.** Reserve space for images, embeds and late content. Controls keep their position and identity while in use, and are operable without waiting for an animation to end.
12. **Identifiers.** Add `data-testid` only where role and name cannot single out an element, such as repeated rows. It is never a substitute for a name.

Done when every failure recorded in step 1 is fixed or listed as a limitation with its reason.

## 3. Verify

- **Repeat every journey** as in step 1, at both widths, again by keyboard only, and again with `prefers-reduced-motion`.
- **Blind run.** Give a fresh subagent a goal in a customer's words ("find out what a puppy groom costs and ask for Saturday") and only the accessibility snapshots, one step at a time; it names the next control to use. Fix the interface where it hesitates or picks wrong. Without subagents, do this yourself from the saved snapshots, without looking at screenshots.
- **Tests.** Where the project supports them, add Playwright tests for the main journeys, with role and name locators, web-first assertions and no fixed waits. Cover one failure path per form.
- Compare before and after screenshots, check the console, and run the build, type check, lint and existing tests.

## 4. Report

A table of journeys: completed before, completed now, what changed. Then files modified, accessibility improvements, test results, checks not run (real screen readers and commercial agents usually are not), and remaining limitations, including third-party widgets and protections deliberately left in place.
