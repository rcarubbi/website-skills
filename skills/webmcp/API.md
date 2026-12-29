# WebMCP API

Checked on 2026-12-29. This is a draft and it moves: confirm at the sources before coding.

- Specification (Community Group draft, 24 December 2026): https://webmachinelearning.github.io/webmcp/
- Declarative explainer: https://github.com/webmachinelearning/webmcp/blob/main/declarative-api-explainer.md
- Chrome status and flag: https://developer.chrome.com/docs/ai/webmcp
- Chrome changes by version: https://developer.chrome.com/docs/ai/webmcp/updates

Availability: Chrome, by origin trial from version 149 or locally with `chrome://flags/#enable-webmcp-testing`. Secure contexts only.

## Two shapes

| | Chrome documentation | Specification |
|---|---|---|
| Entry point | `document.modelContext` | `window.toolManager` |
| Description and schemas | on the tool itself | inside `naturalLanguageProperties` |
| `outputSchema` | optional, from Chrome 159 | required |
| Reads only | `annotations.readOnlyHint: true` | `annotations.effectHint: "none"` |
| Changes state, easily undone | no hint | `effectHint: "modifies"` |
| Real-world or irreversible | `consequentialHint: true` | `effectHint: "consequential"` |
| Contains untrusted text | `untrustedContentHint: true` | `outputTrustHint: "untrusted"` |
| `waitForToolsUntil(promise)` | from Chrome 160 | yes |

`navigator.modelContext` was an earlier entry point; support it only if a browser you target still needs it.

Common to both: `registerTool(tool, { signal })` returns a promise, a duplicate name is rejected, and aborting the signal unregisters the tool. In the specification, names use ASCII letters, digits, `_`, `-` and `.`, up to 128 characters, and `execute(input, { signal })` returns a promise.

## Adapter

Definitions use one neutral shape: `{ name, title, description, inputSchema, outputSchema, effect, untrusted, execute }`, with `effect` as `"none"`, `"modifies"` or `"consequential"`.

```js
export async function registerTools(tools, { signal, win = globalThis.window } = {}) {
  const current = win?.toolManager;
  const chrome = win?.document?.modelContext;
  const api = current ?? chrome;
  if (typeof api?.registerTool !== "function") return { supported: false, failed: [] };

  const toTool = ({ name, title, description, inputSchema, outputSchema, effect, untrusted, execute }) => {
    const text = { title, description, inputSchema, outputSchema };
    return current
      ? { name, execute, naturalLanguageProperties: { ...text, annotations: { effectHint: effect, outputTrustHint: untrusted ? "untrusted" : "trusted" } } }
      : { name, execute, ...text, annotations: { readOnlyHint: effect === "none", consequentialHint: effect === "consequential", untrustedContentHint: !!untrusted } };
  };

  // The async wrapper turns a synchronous throw into a rejection, so one bad tool cannot stop the rest.
  const done = Promise.allSettled(tools.map(async (tool) => api.registerTool(toTool(tool), { signal })));
  api.waitForToolsUntil?.(done);
  const results = await done;
  return { supported: true, failed: tools.filter((_, i) => results[i].status === "rejected").map((t) => t.name) };
}
```

## Declarative forms

```html
<form toolname="request_quote" tooldescription="Fills in the quote request form for the visitor to check and send." action="/quote" method="post">
  <label for="postcode">Postcode</label>
  <input id="postcode" name="postcode" required toolparamdescription="UK postcode of the property">
  <button>Send request</button>
</form>
```

- Each control's `name` becomes an input property. Without `toolparamdescription`, Chrome uses the label.
- Without `toolautosubmit` the visitor presses the button. Use that attribute only for harmless forms such as search.
- In the `submit` handler, `event.agentInvoked` identifies an agent, and `event.respondWith(promise)`, after `preventDefault()`, returns the real result, including validation errors.
- `:tool-form-active` and `:tool-submit-active` style a form an agent has filled.
- The explainer still marks schema generation and responses as open questions, so test in the browser.
