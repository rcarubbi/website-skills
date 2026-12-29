# Website skills

Sixteen agent skills for redesigning and improving small-business websites. Each one audits the site, changes the code, verifies the result and reports what is left. They work in the site's own codebase, without paid APIs or extra infrastructure, and never invent facts about the business.

## Skills

| Skill | Use it to |
|---|---|
| [website-redesign](skills/website-redesign/SKILL.md) | audit a site, choose among three directions, build and preview the new one |
| [technical-seo](skills/technical-seo/SKILL.md) | fix crawling, indexing, canonicals, metadata, sitemap and links |
| [generative-engine-optimization](skills/generative-engine-optimization/SKILL.md) | help AI assistants identify, understand and cite the business |
| [answer-engine-optimization](skills/answer-engine-optimization/SKILL.md) | answer customer questions directly |
| [structured-data](skills/structured-data/SKILL.md) | describe the business as one schema.org graph |
| [ai-crawler-access](skills/ai-crawler-access/SKILL.md) | set policy for search, retrieval and training crawlers |
| [llms-txt](skills/llms-txt/SKILL.md) | generate `llms.txt` and related files from the site's content |
| [webmcp](skills/webmcp/SKILL.md) | offer site functions as tools to browser agents |
| [agent-friendly-ui](skills/agent-friendly-ui/SKILL.md) | make key journeys work from the accessibility tree |
| [web-performance](skills/web-performance/SKILL.md) | improve loading speed and Core Web Vitals |
| [web-accessibility](skills/web-accessibility/SKILL.md) | audit against WCAG 2.2 AA and fix failures |
| [web-security-hardening](skills/web-security-hardening/SKILL.md) | close injection paths, protect secrets, set headers |
| [interactive-business-tools](skills/interactive-business-tools/SKILL.md) | build calculators, finders and filters |
| [social-sharing](skills/social-sharing/SKILL.md) | improve link previews and sharing |
| [multilingual-website](skills/multilingual-website/SKILL.md) | prepare for or add languages |
| [client-side-search](skills/client-side-search/SKILL.md) | add search without a server |

## Install

Copy the skills you want into your agent's skills folder. For Claude Code that is `~/.claude/skills/` for every project, or `.claude/skills/` inside one project:

```sh
cp -r skills/technical-seo ~/.claude/skills/
```

Each skill works alone. Ask for the task in your own words, or call it by name, for example `/technical-seo`. `website-redesign` runs only when called by name: `/website-redesign https://example.com`.

To give `website-redesign` your own stack, hosting and house rules, write them in `~/.website-skills/conventions.md`.

## Suggested order

For several on one site: security, technical SEO, accessibility, agent-friendly UI, then content (generative and answer engines), structured data, crawlers and `llms.txt`, then sharing, languages, search, business tools and WebMCP. Finish with performance, which measures the result of all the others.

## Limits

Standards and crawler behaviour change; reference files carry the date they were checked. No skill promises rankings, citations, rich results, conformance or absence of vulnerabilities.

## Licence

[MIT](LICENSE)
