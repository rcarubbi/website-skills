---
name: web-accessibility
description: Audits a website against WCAG 2.2 Level AA and fixes the failures in its codebase. Use for accessibility or a11y reviews, axe or Lighthouse accessibility findings, contrast, alt text, keyboard and focus problems, zoom and reflow, reduced motion, captions, or accessibility regression tests.
---

Judge every page by **criterion**: each applicable WCAG 2.2 A and AA success criterion ends as pass, fail, not applicable, or needs a person. Tools find only part of the failures; the rest takes using the page. Reply in the user's language; interface text and alternatives stay in the site's language.

Boundaries:

- Keep the branding. When a brand colour fails, change how it is used, or its shade by the least that passes, and show the user the before and after values.
- Prefer native HTML; ARIA fills only the gaps it leaves.
- Add no overlay widgets, external services, paid APIs or infrastructure.
- Leave rewriting copy for marketing, SEO and speed to separate work.

## 1. Audit

Build and serve the production version. Take one page per template plus every page with a form, media or special component, and include their states: open menu, open dialog, invalid form, no results, cookie notice, dark theme.

**Automated.** Run axe-core with the WCAG 2.2 A and AA tags on every page **and state**, at phone and desktop widths. Look into its "incomplete" results by hand: contrast over photos and gradients is usually there.

**By use.** Go through each page and state:

- **Keyboard only**: everything reachable, operable and escapable; order matches the reading order; focus always visible and never hidden behind a sticky header or banner.
- **Accessibility tree**: names, roles, states, landmarks and headings make sense read alone.
- **Zoom and reflow**: 200% zoom, a 320 CSS pixel width without two-way scrolling, and increased text spacing, with nothing clipped or lost.
- **Colour**: text 4.5:1, large text 3:1, control edges, icons and focus indicators 3:1, in every state, measured on the worst part of a photo behind text. Meaning never depends on colour alone.
- **Pointer**: targets at least 24 by 24 CSS pixels or adequately spaced; anything done by dragging has a click alternative.
- **Motion**: anything moving for more than five seconds can be paused, nothing flashes more than three times a second, and `prefers-reduced-motion` is respected.
- **Media**: captions, transcripts or audio description where they apply; no surprise sound.
- **Forms and journeys**: errors identified in text with a remedy, information not asked for twice, sign-in without a memory or puzzle test, help in the same place on every page, a chance to review anything legal or financial.
- **Language**: `lang` on the page, and on passages in another language.

Consult the criteria at https://www.w3.org/TR/WCAG22/ where in doubt instead of relying on memory. For each failure record criterion, page, state, element, who it stops from doing what, and the shared component it comes from.

Done when every applicable criterion has a result for every template.

## 2. Fix

Order: what blocks a task completely, then failures repeated through shared components, then the rest.

- **Structure**: a skip link as the first focusable item, landmarks labelled when repeated, one `h1`, headings by hierarchy instead of size, lists and tables as real ones, unique page titles.
- **Images**: `alt` conveys what the image contributes at that place, and text within it. Decorative images get `alt=""`; decorative SVGs get `aria-hidden="true"`. A linked image is named by its destination. If you cannot tell what an image is for, ask; alternatives stay in `alt`, not added as visible captions.
- **Names**: every control has one, containing its visible text. Links make sense out of context.
- **Forms**: a visible `<label>` for each field, instructions before the field, `autocomplete` for personal data, errors tied to their field with `aria-describedby` and `aria-invalid`, focus moved to the first error or a summary.
- **Dialogs, menus, disclosures, tabs**: native `dialog` and `details` where possible, otherwise the matching pattern from the ARIA Authoring Practices, complete with its keys. State updates, focus moves in and returns, Escape closes, closed content is out of the tree.
- **Focus**: one consistent indicator that shows on every background in use, with `scroll-padding` for sticky headers.
- **Dynamic content**: a live region present from the start for results, errors and confirmations; focus moves only when the context really changes.
- **Reduced motion**: replace movement with an instant change or a gentle fade, keeping every piece of content reachable, including text that animation reveals.
- **Zoom**: relative units, no `user-scalable=no` or `maximum-scale`, containers that grow with their text.

Correct design tokens at the source, so new pages inherit the fix.

Done when each failure is fixed or recorded with the reason and what would solve it.

## 3. Verify

- Repeat the automated run on every page and state, and the manual checks wherever something changed.
- Complete the main journeys by keyboard, at 320 pixels wide, and with reduced motion.
- Compare screenshots with the originals and confirm the design holds.
- Where the project has browser tests, add axe checks for each template and its main states, plus tests for focus movement in menus and dialogs. Exceptions name the rule, element and reason.
- Run the build, type check, lint and existing tests.

## 4. Report

Results by criterion, with counts of passes, failures fixed, failures open and items needing a person. Then visual changes with their values, files modified, automated results before and after, and checks not run.

List what a person still has to test: the main journeys with NVDA, VoiceOver and TalkBack, whether alternatives and captions are accurate, whether language is clear, and use by disabled people. Third-party embeds are listed with their own failures. Describe the outcome as "no known failures in what was tested" when that is true; a claim of conformance needs a full manual evaluation.
