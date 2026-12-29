---
name: ai-crawler-access
description: Crawler access policy for a website, separating search indexing, user-requested retrieval and AI training. Use to audit or change robots.txt rules for GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot, Google-Extended and similar agents, to opt out of AI training, or when a site is unreachable to AI search.
---

Decide access by **purpose**, then apply it to each documented crawler. Reply in the user's language.

| Purpose | What allowing it does | Default |
|---|---|---|
| Search indexing | the site can appear in and be cited by search and AI search | allow public pages |
| User-requested retrieval | an assistant can open a page someone asked about | allow public pages |
| Model training | content may be used to train models | **keep what the site does today** |

Training is the owner's decision. Preserve existing restrictions, and where there are none, change nothing and present the choice. Ask only if the request itself implies a change without saying which.

Boundaries: every visitor and crawler gets the same content, with no hidden instructions. Add no accounts, infrastructure or paid APIs. Leave titles, copy, structured data and `llms.txt` to separate work.

## 1. See what crawlers get

Read the source of `robots.txt`, the sitemap, robots meta tags, `X-Robots-Tag` headers, middleware, redirects and hosting configuration. Then request the production site, if it is reachable, and compare: the host or CDN may change the file or block at the edge.

- Fetch `/robots.txt` and note any rules that are absent from the source.
- Fetch the home page and one deep page with a normal browser user agent and with each main crawler's. Record status, redirects, headers and challenge pages. This shows rules based on user agent only: a CDN can also verify IP addresses, so a 200 is not proof that the real crawler gets in, and a block may target only impostors.
- Fetch the raw HTML without JavaScript and check that it holds the main copy, contact details, services and links.

Note what the site does today for each purpose, including unlisted crawlers under `*`.

Done when source and live behaviour are both recorded for every agent in [CRAWLERS.md](CRAWLERS.md), or the live site is stated as unreachable.

## 2. Confirm the agents

CRAWLERS.md lists tokens, purposes and official sources as of its date. Open the official page for each agent you will write a rule for, and use the current page where they differ. Include only agents with official documentation. If a page cannot be opened, say in the report that the rule rests on the dated list.

## 3. Set the policy

**`robots.txt`**, through the framework's native route if it has one:

- Group agents by purpose, with a comment on each group giving its purpose and effect.
- A crawler follows only the group that best matches its name and ignores `*`. So **repeat every path restriction from `*` in each named group**; a bare `Allow: /` for a named bot opens the paths `*` was closing.
- Add a named group only where it differs from `*` or records a deliberate decision.
- Reference the sitemap by absolute production URL. Keep CSS, JavaScript and images crawlable.

**Private, admin, draft and preview pages.** `robots.txt` is a public request: it neither protects nor hides anything, and listing a secret path announces it. Protect private content with authentication; if it has none, report that first. Keep public but unlisted pages out of search with `noindex`, left crawlable so it can be read. Scope preview rules to preview hosts, so they cannot reach production.

**Sitemap.** Only public, indexable URLs on the production host, each returning 200.

**Rendering.** Where essential information needs JavaScript, move it into the generated HTML with the framework's own rendering. If that would mean re-architecting, report it with its cost.

**Hosting.** Fix what the repository controls. For CDN bot settings, firewall rules and dashboards, write the owner exact steps.

Done when each purpose has a policy and every agent on the list falls under a rule you can point to.

## 4. Verify

Build, serve the production version, and test the output:

- For each agent, evaluate the served file with a robots.txt parser against the home page, a deep page and a restricted path. Compare with the intended policy, before and after. Name the agents whose access changed; each needs a reason.
- Validate the sitemap and compare its URLs with the robots rules and `noindex` pages for contradictions.
- Request pages with a production and a preview `Host` header and check the robots headers.
- Compare the HTML served to a browser and to a crawler user agent: identical.
- Run the project's build, lint and tests.

After deployment, fetch the live `robots.txt` again, since a CDN may prepend rules.

## 5. Report

One table: agent, purpose, policy before, policy now, consequence. Then files modified, results, checks not run, and what the code cannot settle: CDN settings, crawlers that may ignore `robots.txt`, content already collected, and controls that live in search consoles. If training policy is undecided, end with that choice and its trade-off in two lines. Access permits discovery; it does not promise inclusion or citation.
