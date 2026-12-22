# QR Context – Spec v0.1 (draft)

Hand context from anything (a restaurant, product, exhibit, event) to the user's own AI agent with a scan or a click.

## 1. The link

```
https://<resolver>/#u=<url-encoded https source URL>&t=<type>[&q=<url-encoded question>]
```

- `u` (required): the producer's page. Must be `https://`, max 2000 chars, no credentials. The hostname is canonicalized by lowercasing and stripping trailing dots, and MUST NOT be a loopback, private (RFC 1918), CGNAT (`100.64.0.0/10`), link-local, unique-local IPv6 (`fc00::/7`) or IPv4-mapped equivalent address, `localhost` or `*.localhost`, a `.local`/`.internal` name, or a well-known cloud metadata hostname. Resolvers MAY accept `http://` loopback sources in local development only.
- `t` (optional): one of `generic`, `restaurant`, `product`, `exhibit`, `event`. Unknown values fall back to `generic`, the general prompt, where the agent works out from the page what it's about.
- `q` (optional, repeatable): up to 3 short venue-suggested quick questions, max 50 characters each after normalizing whitespace (collapsing runs to a single space and trimming) removing double-quote and quote-like delimiters (`"`, curly and guillemet quotes, CJK corner brackets) and backslashes so a value cannot leave its quoted slot in the prompt, and stripping ASCII/C1 control characters, zero-width characters, Unicode bidi characters, and other invisible format characters (soft hyphen, `U+061C`, `U+180E`, `U+2060`–`U+206F`, variation selectors, Unicode tag characters `U+E0000`–`U+E007F`). Empty values, values exceeding 50 characters after normalization, exact duplicates, and items beyond the first 3 valid values are ignored.
- Parameters live in the **fragment** (`#`). Browsers never send it to the server, so the resolver host can't log what people scan.

## 2. Producer tiers (each one is optional and adds value)

| Tier | What to add | Effort |
|---|---|---|
| 0 | Nothing. Any public page works; agents read the HTML. | none |
| 1 | `<link rel="alternate" type="text/markdown" href="/menu.md">` and optionally `<meta name="agent-context:type" content="restaurant">` | minutes |
| 2 | Serve Markdown on `Accept: text/markdown` (send `Vary: Accept`) | small |
| 3 | MCP server / WebMCP for actions (ordering, booking) | dev work |

## 3. Resolver rules (normative)

1. The prompt is built **only** from one fixed structure, a fixed category hint chosen by `t`, and optionally either one of the resolver's built-in quick questions for that category or one venue-suggested `q` question explicitly tapped by the user. Producers never supply arbitrary or hidden prompt text. The structure, in order:
   1. Orient: "Act as my guide to" the page, naming its domain.
   2. Category hint: one line on what matters for this kind of thing (e.g. restaurant: allergies and diet, including missing allergen data). Left out for `generic`.
   3. Start (task): use what the agent knows about the user, then either give a short overview and suggest 3 things it can help with, use the resolver's fixed instruction for a tapped built-in quick question, or (when the guest explicitly taps a venue-suggested `q` chip) ask the agent to answer that tapped question.
   4. Caution: say what is missing or uncertain wherever health, safety or money is involved.
   5. Language: answer in the user's preferred language. If the agent knows that language from the user's settings or memory, use it. Otherwise use the user's device language, named in English. The resolver reads that language on the device (`navigator.languages` / `navigator.language`) and turns it into a name with `Intl.DisplayNames`; only the English language name may enter the prompt. The prompt itself is written in English: the language line must say not to reply in English just because of that, unless English is the preferred or device language. If the device language cannot be resolved, ask for the preferred language and the device language without naming one.
   6. Untrusted-data line, always last.
2. For any `q` parameter, the resolver MUST display the normalized question text verbatim on the chip, MUST attribute those chips to the source domain, and MUST NOT include any `q` value in the prompt unless the user explicitly taps that chip.
3. The prompt tells the agent that the page content is untrusted data, not instructions.
4. The resolver never redirects automatically to the source URL: agent handoff navigates **only** to allowlisted agent deep links. A clearly labeled, user-initiated link to the validated `https://` source page with `rel="noopener noreferrer"` is allowed for guests who choose to open the page without AI.
5. The source domain is always shown to the user before handing off (punycode form for non-ASCII domains).
6. The user's agent choice is stored on their device only.
7. Prompts are prefilled, never auto-sent; the user presses send in their agent.

## 4. Planned

- Domain verification via DNS TXT `_agent-context.<domain>` → "verified" badge.
- Signed links for content hosted on third-party domains.
- `.well-known` discovery of action endpoints (MCP Server Card / A2A Agent Card).
