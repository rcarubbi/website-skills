# Documented crawlers

Checked against the official pages on 2026-12-29. Tokens and behaviour change; confirm before relying on a row.

| Token | Operator | Purpose | `robots.txt` |
|---|---|---|---|
| `Googlebot` | Google | search, including its AI features | obeys |
| `Google-Extended` | Google | control token, no crawler of its own: Gemini training and grounding outside Search | control only; no effect on Search inclusion or ranking |
| `Applebot` | Apple | search (Siri, Spotlight, Safari); its data may also train Apple's models | obeys |
| `Applebot-Extended` | Apple | control token, no crawler of its own: Apple model training | control only |
| `OAI-SearchBot` | OpenAI | search (ChatGPT search) | controlled by it |
| `ChatGPT-User` | OpenAI | user-requested | may not apply |
| `GPTBot` | OpenAI | training | controlled by it |
| `Claude-SearchBot` | Anthropic | search | obeys |
| `Claude-User` | Anthropic | user-requested | obeys |
| `ClaudeBot` | Anthropic | training | obeys |
| `PerplexityBot` | Perplexity | search, not training | controlled by it |
| `Perplexity-User` | Perplexity | user-requested | generally ignores |
| `meta-webindexer` | Meta | AI search | controlled by it |
| `meta-externalfetcher` | Meta | user-requested | may bypass |
| `meta-externalagent` | Meta | training and indexing | controlled by it |
| `facebookexternalhit` | Meta | link previews when shared; blocking it breaks them | may bypass for security checks |

Not checked on that date, so confirm first: `Bingbot` (Microsoft, search), `CCBot` (Common Crawl, open dataset used for training), `Amazonbot`, `Bytespider`, `DuckDuckBot`.

Points that are easy to get wrong:

- Google's AI Overviews and AI Mode are controlled in Search Console, not by `Google-Extended`.
- Cloudflare can prepend managed rules to `robots.txt` and block training crawlers at the edge, depending on the zone's AI crawler settings. The live file then differs from the repository.
- A user agent is easily faked. Where identity matters, check it against the operator's published IP ranges.

## Official sources

- OpenAI: https://developers.openai.com/api/docs/bots
- Anthropic: https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler
- Perplexity: https://docs.perplexity.ai/guides/bots
- Google crawlers: https://developers.google.com/search/docs/crawling-indexing/google-common-crawlers
- Google-Extended: https://developers.google.com/crawling/docs/google-extended
- Apple: https://support.apple.com/en-us/119829
- Meta: https://developers.facebook.com/docs/sharing/webmasters/web-crawlers
- Cloudflare: https://developers.cloudflare.com/bots/additional-configurations/managed-robots-txt/
