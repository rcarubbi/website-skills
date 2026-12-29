---
name: webmcp
description: Adds WebMCP tools to a website so browser-based AI agents can search, filter, calculate and read business information through the site's own code. Use to implement, update or test WebMCP, document.modelContext, window.toolManager, registerTool or toolname form attributes.
---

Expose what the site **already does** as tools an agent can call in the page. Each tool is a thin wrapper over existing data and logic. Reply in the user's language.

Boundaries:

- Progressive enhancement: without WebMCP the site behaves and looks exactly as before.
- Client side only. No remote MCP server, LLM API, backend, database, paid dependency or new hosting.
- A tool reports only what really happened. If booking or payment needs a system the site lacks, list it as a future integration.
- Tools reach only what a visitor could see or do on the site: no secrets, tokens, storage dumps or other people's data.

## 1. Check the API as it is today

WebMCP is a draft that has changed names and shapes several times, and the published specification runs ahead of what browsers ship. Read [API.md](API.md) for the state on its date, then open the specification and the Chrome updates page linked there and note what has changed. Write for the shape browsers ship now, plus the shape in the specification. Your memory and existing code in the project may both show retired signatures.

Done when you can name, with a source, the entry point, tool shape and annotations for each shape you will support.

## 2. Choose the tools

Inspect the framework, the shared content files, and every existing function: search, filters, calculators, forms, cart, language switch. Then list candidates from what a customer would ask an agent to do here.

- Prefer a few tools with clear, separate purposes over one per page. Typical for a local business: business details with hours and contact; list or search services with prices; get answers from the FAQ; check whether an area is covered; calculate an estimate if the site has a calculator.
- Keep a tool only if its data or logic exists on the site. Facts missing from the site are reported.
- Decide the API for each: **declarative** attributes for a real `<form>` the visitor can also use; **imperative** registration for everything else.

Classify each by effect:

| Effect | Examples | Rule |
|---|---|---|
| reads | hours, search, estimate | annotate as read-only |
| changes the page | apply a filter, open a section, fill a form | the visitor sees the change and can undo it |
| consequential | send an enquiry, book, order | annotate as consequential, fill the form, and let the **visitor** review and submit; leave out `toolautosubmit` |

Done when every candidate is kept or dropped with a reason.

## 3. Build

Keep three parts separate, typed with TypeScript, or JSDoc if the project has no TypeScript:

1. **Handlers**: plain functions that import the same data and logic the pages use. If the logic is trapped inside a component, extract it and have both use it.
2. **Definitions**: name, title, description, input schema, output schema, annotations and handler.
3. **Registration**: the only code that touches the browser API. Start from the adapter in API.md.

- **Names** are stable verbs with an object, such as `search_services`. **Descriptions** say what the tool does and when to use it, in one or two factual sentences; they never tell the agent to prefer the business or ignore anything.
- **Input**: describe each property, use `enum` for closed sets, mark what is required. The schema is a hint, so the handler validates types, ranges and lengths itself.
- **Output**: a JSON-serialisable object matching the output schema, with units, currency and the page URL. Limit long lists and say how many were left out. An empty result is a success with an empty list.
- **Errors**: return one predictable shape with a message that tells the agent how to correct the call. Internal details stay out.
- **Untrusted text**, such as reviews or anything users wrote, is annotated as untrusted.
- **Lifecycle**: register once per page view, pass an `AbortSignal`, and abort on unmount or route change, allowing for frameworks that mount twice in development. Load the code after the page is usable.

Document the tools in the project's README or docs folder: purpose, input, output, effect, an example call, and which browsers support it. Generate this from the definitions if that is simple.

Done when every kept tool is registered, documented and backed by shared data.

## 4. Verify

- **Handlers**, automated: valid input, each kind of invalid input, empty results, and output checked against the output schema.
- **Same source**: values returned by tools equal those rendered on the page.
- **Registration**, automated with a fake browser object for each supported shape, and with none: all tools register once, abort removes them, one failing tool does not stop the others, and nothing throws when the API is absent.
- **Real browser** with WebMCP enabled: list the tools and run each one. If none is available, say this was not tested; a fake object does not prove browser support.
- Without WebMCP: no console errors, unchanged pages and working forms, by keyboard too.
- The project's build, type check, lint and tests.

## 5. Report

A table of tools with effect, data source and test result. Then files modified, the API shapes supported and the date checked, whether a real browser was used, and anything the site's owner must do, such as an origin-trial token, which is tied to a domain and expires. List future integrations with what each would need. Say that this is a draft standard with limited support, so the code will need revisiting.
