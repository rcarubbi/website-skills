---
name: web-performance
description: Measures and improves a website's loading speed and Core Web Vitals (LCP, INP, CLS) in its own codebase. Use for slow pages, poor Lighthouse or PageSpeed results, heavy JavaScript, CSS, images or fonts, layout shift, sluggish interactions, or caching headers.
---

Work by **bottleneck**: measure, find what is limiting this page, fix that, measure again. Phones on ordinary connections come first. Reply in the user's language.

Boundaries:

- Visual quality, accessibility, SEO and function stay as they are. A higher score that visitors would not feel is not a goal.
- Use local, build-time tools. Add no CDN, image service, analytics, paid API or infrastructure.
- Before removing a third-party script, find out what it does. Remove it if nothing uses it; if it serves the business (analytics, chat, booking, consent), ask, and meanwhile load it later or on interaction where that is safe.

Good values, at the 75th percentile of real visits: **LCP** 2.5 s or less, **INP** 200 ms or less, **CLS** 0.1 or less.

## 1. Baseline

Build and serve the production version, with compression as the host applies it. Pick one page per template, including the heaviest. For each, on mobile emulation with throttling and then on desktop:

- Run Lighthouse five times, one run at a time on an otherwise idle machine, and take the median with its range. Lighthouse and its browser may be run through `npx` without adding them to the project.
- Record LCP and **which element it is**, CLS and the elements that shift, Total Blocking Time, requests, and bytes transferred by type.
- INP needs interactions. With Playwright and CPU slowdown, use the menu, filters, dialogs and forms, and record event durations and long tasks. Total Blocking Time is only a hint of it.
- Scroll the whole page: late shifts and slow scroll effects do not show in a load test.

If field data already exists, use it to choose priorities. Save the results, the exact commands and the tool versions; the comparison at the end depends on the same conditions.

Done when each template has a baseline and a named main bottleneck for every metric that misses its target.

## 2. Fix

Take bottlenecks in order of the time they cost visitors. After each group of changes, rebuild and measure; undo what brings no measurable benefit and adds complexity.

**LCP.** Split it into server response, delay before the resource starts, download, and delay before it is painted, then treat the largest part.

- The LCP image is in the initial HTML as `<img>` or `<picture>`, loads eagerly, and has `fetchpriority="high"`. Preload only what the browser cannot discover early, such as a CSS background, and one image at most.
- It is visible from the first paint. An entrance animation that starts from transparent, or a script that reveals the hero, delays LCP by its whole duration.
- Remove redirects, chains of `@import`, and blocking scripts and styles ahead of it.

**CLS.** Give images, videos, iframes and embeds `width` and `height` or `aspect-ratio`. Reserve room for banners and late content. Match the fallback font's metrics with `size-adjust` and related descriptors. Animate `transform` and `opacity`, not layout.

**INP.** Break up long tasks, do less in each handler, give visual feedback first and defer the rest. Avoid reading layout after writing it. Use passive listeners, one observer in place of many scroll handlers, and stop animations that are off screen.

**Images and video.** Generate AVIF or WebP at the widths the layout uses, with correct `srcset` and `sizes`, and compare quality by eye at full size. Use `loading="lazy"` below the first screen only. Heavy embeds such as maps and video players load when approached or clicked, with a labelled placeholder. Keep the originals.

**JavaScript and CSS.** Use the bundler's own analysis and browser coverage. Remove dead code and unused or duplicate dependencies, replace a large library used for one small job, import only what is needed, and load below-the-fold or on-demand features separately. In component frameworks, keep static content out of the client bundle. Coverage on one page does not prove that a rule is unused: check other pages, states and widths.

**Fonts.** Self-host where the licence permits, as WOFF2, subset to the characters the site's languages need. Keep the weights in use, choose `font-display` deliberately, and preload only a font seen on the first screen.

**Rendering.** Reduce needless wrappers and oversized blurs, filters and shadows. Consider `content-visibility: auto`, with an intrinsic size, for long sections.

**Caching.** Through the host's own configuration files: a year and `immutable` for files with a hash in the name, revalidation for HTML, and moderate lifetimes for unhashed files, which cannot be recalled once cached. Keep pages eligible for the back/forward cache.

Done when each metric meets its target on every template, or what remains is explained with its cost.

## 3. Verify

- Repeat the baseline exactly: same machine, commands, conditions and number of runs. A difference smaller than the range between runs is no change.
- Compare screenshots at phone and desktop widths, and look at images and the font swap closely.
- Exercise menus, forms, galleries, maps, video and animations, with and without reduced motion. Check the console, and check that content is still in the HTML.
- Run the project's build, type check, lint and tests.

If the project has continuous integration, propose a size budget for JavaScript and images; add it only if asked.

## 4. Report

A table per template: metric, before, after, range, target. Then bytes and requests before and after, the changes that mattered most, files modified, dependencies removed, changes tried and undone, checks not run, and remaining limits such as hosting response time or required third parties. Label every figure as **laboratory** or **field**. Laboratory gains predict real ones without proving them; field data takes about four weeks of visits to reflect a change.
