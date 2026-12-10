# BizNameChecker MCP

BizNameChecker is a free remote MCP server maintained by One Six LLC. It lets an assistant check business names against state LLC records, federal trademarks, domains, and social handles. Results are dated. Trademark searches do not establish legal clearance.

## Connect

In a client that supports remote MCP servers, add `https://biznamechecker.com/mcp` using Streamable HTTP. No account or API key is required. Clients using the `mcpServers` configuration format can use [mcp.json](mcp.json).

## Try it

Ask “What LLC naming rules apply in Indiana?” The `get_state_naming_rules` tool accepts `{"state":"IN"}` and returns the naming requirements, a statute reference, and a registry link.

Other tools are `check_business_name`, `check_llc_name`, `check_trademark_conflicts`, `check_domain_availability`, `check_social_handles`, and `get_trademark`. All tools are read-only. Some results include disclosed affiliate links, which do not affect ranking.

[Documentation](https://biznamechecker.com/mcp-server) · [Privacy](https://biznamechecker.com/privacy) · [Contact](mailto:support@biznamechecker.com)
