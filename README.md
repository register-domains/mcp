# Register.Domains MCP server

Domain tools for AI agents. Connect Claude Code, Codex or another MCP client that supports remote (Streamable HTTP) servers to [Register.Domains](https://register.domains)
and ask in plain language: which names are available, which ideas fit a project, and what a country-code domain asks of
its owner (local presence, a Trustee service or documents) before anyone buys it.

**No signup and no API key.**

```
https://public-mcp.register.domains/v1/mcp
```

Remote server, Streamable HTTP, read-only. This repository holds the server's public description (`server.json`) and
setup instructions; the server itself is hosted by Register.Domains.

[![Register.Domains MCP connector](https://glama.ai/mcp/connectors/domains.register/domain-search/badges/score.svg)](https://glama.ai/mcp/connectors/domains.register/domain-search)

## Connect

**Claude Code**

```bash
claude mcp add --transport http register-domains https://public-mcp.register.domains/v1/mcp
```

**Codex**

```bash
codex mcp add register-domains --url https://public-mcp.register.domains/v1/mcp
```

**Grok Build CLI (formerly Cursor CLI)**

```bash
grok mcp add --transport http register-domains https://public-mcp.register.domains/v1/mcp
```

**ChatGPT:** open the [Register.Domains plugin](https://chatgpt.com/plugins/plugin_asdk_app_6ae381726f848191a29546fa949932b5)
and select Connect. It checks availability, suggests names and explains the requirements of each extension.

**Claude on the web and desktop:** add the [Register.Domains connector](https://claude.ai/directory/register-domains)
from the Claude directory.

**Other MCP clients:** add the URL above as a remote MCP server. It is listed in the
[official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=domains.register) as
`domains.register/domain-search`.

## Tools

| Tool | What it does |
| --- | --- |
| `check_domains` | Whether up to 20 full domain names can be registered, checked live (recent results may come from a short cache). |
| `suggest_domains` | Up to 5 name ideas for a project or business, each with its availability. Give a country and it adds that country's domains next to .com. |
| `get_extension_info` | For up to 30 extensions: list prices in USD, whether a Trustee service is offered, and the registration requirements. |
| `get_domain_link` | A link to register.domains with the names already in the search. Opening it does not reserve or buy anything. |

The tools only read. They do not register domains or take payments: the purchase happens on register.domains.

This is a free, shared service with low limits, sized for conversations rather than bulk checks. When a limit is
reached, the call fails with error `-32300` and a message that says when to try again.

## Country-code domains: the rules before the purchase

Some country-code domains limit who can own them or ask for documents after the order. Your agent can check first what
Register.Domains publishes. Examples verified by hand:

| Extension | Who can register | What is asked after the order |
| --- | --- | --- |
| .ca | Owners with a Canadian presence (CIRA rules) | A Canadian ID or passport, a permanent resident card, the certificate of a Canadian company, or a registered Canadian trade mark |
| .jp | Owners with a postal address in Japan; a paid Trustee service is offered for everyone else | No documents |
| .fr | Residents of the EU/EEA or Switzerland; a paid Trustee service is offered for everyone else | No documents at order time; the registry may later ask the owner to prove eligibility |
| .cn | Individuals and companies from any country | Identity verification: a passport (individuals) or a registration certificate (companies) |
| .de | Individuals and companies from any country | No documents; the registry verifies the owner's contact details by e-mail |

Each answer carries its source: verified by hand, or derived automatically from the requirements text Register.Domains
publishes. Where Register.Domains publishes no text for an extension, the tool answers "no special requirements"; that is
not a check against the registry. `null` means not verified or, for documents, dependent on the owner. Check the
extension's page on register.domains before you buy.

## Try asking

- "Find five available names for a bakery in Lima, with .pe and .com."
- "Can a company in the United States register a .fr domain? What would it need?"
- "Compare .ca and .com.au for a business based outside both countries."

## Your own account

With a Register.Domains account and an API token, an agent can also work with your own account through the Customer
API. See [developers.register.domains/ai-agents](https://developers.register.domains/ai-agents#account) to connect, and
[request API access](https://developers.register.domains/request-access).

## Links

- Setup page: https://developers.register.domains/ai-agents
- Customer API reference: https://developers.register.domains/ ([llms.txt](https://developers.register.domains/llms.txt))
- Terms of Service: https://register.domains/en/terms/terms-and-conditions
- Privacy Policy: https://register.domains/en/terms/privacy-policy

© Register.Domains LLC
