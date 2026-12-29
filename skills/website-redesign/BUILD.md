# Build

Follow the user's conventions file and their most recent similar project where they exist: open its config, tests and image script before writing yours.

## Stack

Build with Next.js (App Router, TypeScript), content kept apart from components and pages prerendered wherever nothing needs the server. A site already started on another stack stays on it unless the user asks to move it. Pick a host only if the user has none in mind.

## Conventions

- **Links** to other sites open in a new tab with `rel="noopener noreferrer"`. Internal, `tel:` and `mailto:` links stay native.
- **Map**: an embed at the verified public address, plus a link to open it. With several locations, one interactive map with a pin for each. If only the locality is verified, label it approximate; keep private addresses out.
- **Images**: local, responsive, modern formats, with dimensions. Fonts self-hosted where licensed. Animation library bundled locally.
- **Sharing**: `og:image` as a landscape 1200x630 JPG with an absolute URL.
- **Search**: metadata, canonical, accurate structured data, sitemap, robots, a real 404, and redirects from the old URLs.
- **Forms** post for real or say plainly that they are not configured. List missing credentials in `.env.example`.
- **Menu and dialogs**: keyboard, Escape, focus return, scroll unlock, reduced motion.
- **Git**: ignore `research/`, build output and `.env*` (keep `.env.example`). Client work goes to a private remote; confirm that an existing one is private before pushing. Secrets pasted in chat stay out of files and commits.

## Preview

- Keep previews out of search with a `noindex` header scoped to the preview host, so it can never reach the production domain. Ask whether the preview should be open or protected if the conventions do not say.
- Check that the project name is not already in use at the host before deploying.
- After deploying, check the live site itself: the header, a changed page and its assets compared with the local build, then the tests against the live URL. Redeploy if they differ.

## Checklist

Automate in the project's tests:

- every piece of original copy, service, price and photo in the ledger appears in the served HTML
- one `h1` per page, safe external links, every internal link and `#anchor` resolves
- map, favicon, `og:image`, sitemap and 404 respond
- forms reject bad input; submissions are tested with mocks only
- none of the glyphs banned in TASTE.md

Check in a browser:

- no horizontal overflow, clipped text or overlap, including long names and mixed scripts
- menu, dialogs, galleries and tabs by mouse and keyboard, with and without reduced motion
- a menu link to a section on another page lands on that section
- each video plays, each social link opens the right profile
- clean console and network, contrast at AA, visible focus
