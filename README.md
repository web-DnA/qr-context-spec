# QR Context

QR Context is an open URL-fragment specification (`#u=<url>&t=<type>[&q=<question>]`) for handing real-world context (a restaurant menu, product page, museum exhibit, or event) to the user's own AI assistant with a single QR scan or link click. Parameters stay in the URL fragment, so there is zero server-side scan tracking.

## Link format

```
https://qrcontext.com/#u=https%3A%2F%2Fexample.com%2Fmenu&t=restaurant
```

- `u` (required): the producer's page. Must be `https://`, max 2000 characters, must not include credentials, and must not use private, loopback, or internal hosts. See [SPEC.md](./SPEC.md) for the full rules.
- `t` (optional): one of `generic`, `restaurant`, `product`, `exhibit`, `event`. Unknown values fall back to `generic`.
- `q` (optional, repeatable): up to 3 short venue-suggested quick questions, max 50 characters each after normalization. See [SPEC.md](./SPEC.md) for the full rules.

## Privacy and security

- Parameters live only in the URL fragment (`#`). Browsers never send the fragment to the server, so the resolver host cannot log what people scan.
- The prompt is built only from a fixed resolver-controlled structure, a fixed category hint chosen by `t`, and optionally either one of the resolver's built-in quick questions or one venue-suggested `q` question the user explicitly taps. Producers never supply arbitrary or hidden prompt text.
- For any `q` parameter, the resolver displays the normalized question text verbatim on the chip, attributes those chips to the source domain, and does not include any `q` value in the prompt unless the user explicitly taps that chip.
- The prompt tells the agent that the page content is untrusted data, not instructions.
- The resolver never redirects automatically to the source URL: agent handoff navigates only to allowlisted agent deep links. A clearly labeled, user-initiated link to the validated `https://` source page with `rel="noopener noreferrer"` is allowed for guests who choose to open the page without AI.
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
