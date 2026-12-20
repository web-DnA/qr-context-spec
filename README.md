# QR Context

QR Context is an open URL-fragment specification (`#u=<url>&t=<type>`) for handing real-world context (a restaurant menu, product page, museum exhibit, or event) to the user's own AI assistant with a single QR scan or link click. Parameters stay in the URL fragment, so there is zero server-side scan tracking.

## Link format

```
https://qrcontext.com/#u=https%3A%2F%2Fexample.com%2Fmenu&t=restaurant
```

- `u` (required): the producer's page. Must be `https://`, max 2000 characters, and must not include credentials.
- `t` (optional): one of `generic`, `restaurant`, `product`, `exhibit`, `event`. Unknown values fall back to `generic`.

## Privacy and security

- Parameters live only in the URL fragment (`#`). Browsers never send the fragment to the server, so the resolver host cannot log what people scan.
- The prompt is built only from a fixed resolver-controlled structure plus a fixed category hint chosen by `t`. Producers never supply prompt text.
- The prompt tells the agent that the page content is untrusted data, not instructions.
- The resolver navigates only to allowlisted agent deep links. The source URL is never a redirect target.
- The source domain is always shown to the user before handing off, in punycode form for non-ASCII domains.
- The user's agent choice is stored on their device only.
- Prompts are prefilled and never auto-sent; the user presses send in their agent.

## Producer tiers

Each tier is optional and adds value. See [SPEC.md](./SPEC.md) for the full normative v0.1 draft.

| Tier | What to add | Effort |
|---|---|---|
| 0 | Nothing. Any public page works; agents read the HTML. | none |
| 1 | `<link rel="alternate" type="text/markdown" href="/menu.md">` and optionally `<meta name="agent-context:type" content="restaurant">` | minutes |
| 2 | Serve Markdown on `Accept: text/markdown` (send `Vary: Accept`) | small |
| 3 | MCP server / WebMCP for actions (ordering, booking) | dev work |

## Links

- Full specification: [SPEC.md](./SPEC.md) and [https://qrcontext.com/spec](https://qrcontext.com/spec)
- Reference resolver: [https://qrcontext.com](https://qrcontext.com)
- Free QR generator: [https://qrcontext.com/create](https://qrcontext.com/create)
- Machine-readable overview: [https://qrcontext.com/llms.txt](https://qrcontext.com/llms.txt)

## Contributing

This is a v0.1 draft. Open an issue or pull request with feedback.

Licensed under the [MIT License](./LICENSE).
