# Digadop MCP examples

Connect your own AI agent or assistant to the [Who Sees What](https://whoseeswhat.com/) MCP server over Salesforce (access and permission auditing), using the [Model Context Protocol](https://modelcontextprotocol.io/) (MCP). This repository is example code and setup guides, not a product. It links to the canonical, maintained reference page for the server.

## The servers

- **Who Sees What MCP server**, live today on every Who Sees What plan, including Free, for Salesforce admins. A hosted MCP server at `https://whoseeswhat.com/mcp`, reached with a self-serve Bearer credential you create yourself in the app (organization menu, then API access). It lets an agent run access audits and search for users, objects, and records. Questions your agent asks count toward your plan like any other. Over MCP, report export and the schedule tools are Enterprise features, and so is the REST API. See the canonical reference: [whoseeswhat.com/developers/mcp](https://whoseeswhat.com/developers/mcp/).
- **Digadop Help tools on the Who Sees What MCP server**, also live today. If your org holds both a Who Sees What credential and a Digadop Help entitlement, the same `https://whoseeswhat.com/mcp` server also serves the Digadop Help tools. See the [live reference](https://whoseeswhat.com/developers/mcp/) for the tool catalog; it is not documented further in this repository.

Every host shown in this repository's generic examples is a placeholder, written as `https://<your-gateway-host>/mcp` or similar. For Who Sees What the address is `https://whoseeswhat.com/mcp`.

## What's in this repo

| Path | What it covers |
| --- | --- |
| [`docs/connect-any-client.md`](docs/connect-any-client.md) | A generic "connect any MCP client" walkthrough, covering the TypeScript MCP SDK and the `mcpServers` JSON block, written up for Claude Desktop, Claude Code, and Cursor. |
| [`examples/`](examples/) | The config files and code referenced by the connect guide above, ready to copy and edit. |

## Products

- [Who Sees What](https://whoseeswhat.com/), Salesforce access and permission auditing.
- [Digadop Help](https://digadop.ai/), in-app help for Salesforce, in context.
- [digadop-ai on GitHub](https://github.com/digadop-ai), our other public work.

## Status and scope

This repository holds generic connect guides: no internal infrastructure, no customer data, no credentials.

Found a problem with one of these guides, or connected a client we don't cover yet? [Contact us](https://digadop.ai/contact/) or open an issue.
