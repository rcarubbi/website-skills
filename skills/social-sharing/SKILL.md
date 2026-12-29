---
name: social-sharing
description: Improves how a website's pages look when shared on WhatsApp, Facebook, LinkedIn, X, iMessage and similar apps, and adds accessible share buttons. Use for Open Graph or Twitter card tags, og:image creation, link previews that are missing, small, cropped or outdated, or the Web Share API.
---

Design the **link preview**: what a person sees in a chat before deciding to tap. Reply in the user's language; preview text uses the page's language.

Boundaries:

- Text, images and profiles come from the site. Claims stay as the page states them.
- Generate images locally. Add no social SDK, tracking pixel, image service, paid API or infrastructure.
- Search titles, canonicals and structured data belong to separate work. Reuse them where right, and report conflicts.

## 1. Inspect

Build and serve the production site. For every page people may share, take the **raw HTML** (preview bots rarely run JavaScript) and record: title, description, canonical, all `og:` and `twitter:` tags, whether the image URL loads, its real type, dimensions and bytes, and any existing share buttons. If the site is live, repeat there, and check that `robots.txt`, bot protection and redirects let preview bots reach the page and the image.

Open each image reduced to about 300 pixels wide, as a chat shows it. Is the business recognisable, and is the text legible?

Done when each shareable page has a row with what is missing or wrong.

## 2. Tags

Through the framework's native metadata feature or the build, from the same source as the page:

```html
<meta property="og:type" content="website">
<meta property="og:site_name" content="Business name">
<meta property="og:title" content="What this page offers">
<meta property="og:description" content="One factual sentence that helps someone decide to open it.">
<meta property="og:url" content="https://example.com/page">
<meta property="og:image" content="https://example.com/share/page.jpg">
<meta property="og:image:width" content="1200">
<meta property="og:image:height" content="630">
<meta property="og:image:alt" content="What the image shows">
<meta property="og:locale" content="en_GB">
<meta name="twitter:card" content="summary_large_image">
```

- `og:url` equals the canonical, and every URL is absolute on the production domain. On a preview host the image must still load, so point to one that is already published there.
- Titles are written for a person in a conversation: specific, about 60 characters, without repeating the site name that appears beside them.
- X falls back to the Open Graph title, description and image, so add `twitter:` versions only when they differ. Add `twitter:site` only for a verified account.
- Use a more exact `og:type`, such as `article` with its properties, where true.
- Emit each tag once; check that a layout and a page do not both write it.

## 3. Images

- **1200 by 630 pixels, JPG or PNG**, served as such: WebP and SVG are not reliable in previews. Aim for less than 300 KB, since messaging apps may skip heavier files. Small or square images usually produce a small thumbnail.
- Start from the best real photo of the business. Add the logo or a few words only if they read at 300 pixels wide. Keep essentials away from the edges, because apps crop differently.
- One shared composition using the site's own fonts and colours, one image for the home page, and another for each page with a subject of its own. Others use the default.
- Produce them with the project's tools, or by capturing an HTML template with a local browser, from a script kept in the repository. If quality photos are lacking, use the logo on a brand colour and report it.
- **When an image changes, change its file name.** Apps cache by URL, some for weeks and some on the sender's device.

Look at every finished image at full size and at 300 pixels.

## 4. Share buttons

Add them where visitors have a reason to share, such as an article, product, event or result; a small business home page seldom needs one. If they are not justified, say so and skip this part.

- One native `<button>`. On click, call `navigator.share({ title, text, url })` when available, with the canonical URL. A cancelled share (`AbortError`) is not an error.
- Otherwise copy the link with `navigator.clipboard.writeText` and confirm in a live region. If that fails too, show the link in a selectable field.
- Direct links, such as WhatsApp or email, are ordinary encoded links without scripts. External ones open safely in a new tab.
- Sharing needs HTTPS and a visitor's click.

Done when every page from step 1 has complete tags, a suitable image, and a justified decision about sharing.

## 5. Verify

- Script a check on the built HTML, added to the test suite if there is one: required tags present once, titles and descriptions unique, `og:url` equal to the canonical, and each image returning 200 with the declared dimensions and an image content type.
- Test the button with sharing available, cancelled, unavailable, and with the clipboard refused; by keyboard and at phone width.
- After publication, request a page and its image as a preview bot would, using its user agent. Then try the platforms' own inspectors, which also refresh their caches, and send the link in a real chat. Inspectors usually need the owner's login: list them as steps if not run.
- Run the build, type check, lint and existing tests.

If a preview still looks wrong after publication, separate the causes before editing: compare the live HTML and image with what is expected; try a URL never shared before; try another device. Correct tags with an old picture mean a cache. An inspector's thumbnail may be a reduced copy, not the final size.

## 6. Report

Pages changed, images generated with size and weight, script location, validation results, checks not run, and steps for the owner. Each platform decides layout, cropping and refresh time, so promise correct input, not an identical appearance everywhere.
