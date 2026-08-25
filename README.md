# BuiltToWinWeb MCP Server

[![smithery badge](https://smithery.ai/badge/camp52401/built2win)](https://smithery.ai/servers/camp52401/built2win)

A remote [Model Context Protocol](https://modelcontextprotocol.io) server that lets an AI
assistant search BuiltToWinWeb's services, industries, pricing and blog, read any page of
the site as Markdown, and submit a project quote request.

Hosted and maintained by [BuiltToWinWeb](https://built2winweb.com). This repository holds
the server's public documentation and its registry manifest — the server itself runs on
built2winweb.com and is not distributed as a package.

- **Transport:** Streamable HTTP
- **Endpoint:** `https://built2winweb.com/mcp`
- **Authentication:** none — every read tool is public and unauthenticated
- **Registry name:** `com.built2winweb/built2winweb`

## Connect

### Claude Desktop / Claude Code

```json
{
  "mcpServers": {
    "built2winweb": {
      "type": "http",
      "url": "https://built2winweb.com/mcp"
    }
  }
}
```

### Claude Code, one line

```bash
claude mcp add --transport http built2winweb https://built2winweb.com/mcp
```

Any client that speaks Streamable HTTP can point at the same URL. There is nothing to
install and no API key to obtain.

## Tools

| Tool | What it does |
| --- | --- |
| `search_site` | Searches 167 service, industry and blog pages and answers from the site's own FAQ content when there's a confident match, otherwise returns ranked pages with snippets. Tolerates misspellings. |
| `list_offerings` | Lists every service page and industry page with URLs — use it to check whether a business type or service is covered. |
| `get_services` | What BuiltToWinWeb builds: hand-coded PHP sites for restaurants, law firms, dentists, contractors, salons, ecommerce and SaaS, with links. |
| `get_pricing` | Pricing model — flat one-time fee, no monthly costs, full code ownership. |
| `get_contact` | How to reach BuiltToWinWeb or start a free quote. |
| `get_page_markdown` | Fetches any page on built2winweb.com and returns it as Markdown, via the site's Markdown content negotiation. |
| `request_quote` | Submits a real project enquiry and returns a reference number. Call only after the user has explicitly asked for a quote and given their own name and email. |

`request_quote` is the only tool that writes anything. Everything else is read-only.

## Interactive widgets

The server ships MCP Apps UI resources, so clients that support them render results as
interactive cards rather than plain text:

- `ui://widget/search-results.html`
- `ui://widget/pricing.html`
- `ui://widget/offerings.html`
- `ui://widget/contact.html`

## Discovery and machine-readable docs

| File | Purpose |
| --- | --- |
| [`/.well-known/mcp.json`](https://built2winweb.com/.well-known/mcp.json) | SEP-2127 server card |
| [`/server.json`](https://built2winweb.com/server.json) | MCP registry manifest (mirrored in this repo) |
| [`/AGENTS.md`](https://built2winweb.com/AGENTS.md) | What agents should do once they find the server |
| [`/llms.txt`](https://built2winweb.com/llms.txt) | Site summary for language models |
| [`/openapi.json`](https://built2winweb.com/openapi.json) | REST surface for the same content |

## Privacy

The read tools take no personal data. `request_quote` transmits the name, email and
project description the user supplies, and uses them only to reply to the enquiry. See the
[privacy policy](https://built2winweb.com/privacy) and [terms](https://built2winweb.com/terms).

## Support

Open an issue here, or use the contact form at
[built2winweb.com](https://built2winweb.com/#contactFormSection).

## License

The documentation in this repository is MIT licensed (see [LICENSE](LICENSE)). Use of the
hosted service is governed by the [BuiltToWinWeb terms](https://built2winweb.com/terms).
