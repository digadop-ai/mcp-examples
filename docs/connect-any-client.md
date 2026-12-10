# Connect any MCP client

The Who Sees What MCP server speaks standard [Streamable HTTP MCP](https://modelcontextprotocol.io/), authenticated with a Bearer token on the initialize request. Any MCP client that supports a remote HTTP server with custom headers can connect, not just the ones named below.

Replace `https://<your-gateway-host>/mcp` and `<your-token>` with your own values everywhere in this document:

- The host is `whoseeswhat.com`, so the address is `https://whoseeswhat.com/mcp`.
- The token is the credential you create yourself in the Who Sees What app (organization menu, then API access, then Create credential). It is shown once. Any plan, including Free, can create one, signed in as a Salesforce user with Manage Users or Modify All Data. See [whoseeswhat.com/developers/mcp](https://whoseeswhat.com/developers/mcp/) for the live reference.

## The TypeScript MCP SDK

```ts
import { Client } from '@modelcontextprotocol/sdk/client/index.js';
import { StreamableHTTPClientTransport } from '@modelcontextprotocol/sdk/client/streamableHttp.js';

const client = new Client({ name: 'my-agent', version: '1.0.0' });
const transport = new StreamableHTTPClientTransport(
  new URL('https://<your-gateway-host>/mcp'),
  { requestInit: { headers: { authorization: 'Bearer <your-token>' } } },
);
await client.connect(transport);

// Discover the tools your token is entitled to
const { tools } = await client.listTools();
console.log(tools.map((t) => t.name));

// Call one: list the orgs your credential can see. A lookup does not count as a question.
const res = await client.callTool({
  name: 'whoseeswhat_list_orgs',
  arguments: {},
});
console.log(res.structuredContent);
```

A successful tool call returns the resource both as text content and, when the result is an object, as `structuredContent`. A refused call comes back as a normal tool result with `isError: true` and a `{code, message}` body, for example with the code `forbidden`.

The full runnable version of this example is in [`examples/typescript-sdk/connect.ts`](../examples/typescript-sdk/connect.ts).

## Claude Desktop

Claude Desktop's custom connector screen has no field for a header, so add the server to its configuration file (Settings, then Developer, then Edit Config) through the open-source `mcp-remote` bridge, which needs Node.js 18 or later. The header goes through an environment variable, with no space after the colon, because some launch paths split a header value on spaces. Quit and reopen Claude Desktop afterwards:

```json
{
  "mcpServers": {
    "digadop": {
      "command": "npx",
      "args": [
        "-y", "mcp-remote",
        "https://<your-gateway-host>/mcp",
        "--header", "Authorization:${AUTH_HEADER}"
      ],
      "env": { "AUTH_HEADER": "Bearer <your-token>" }
    }
  }
}
```

See [`examples/claude-desktop/claude_desktop_config.json`](../examples/claude-desktop/claude_desktop_config.json).

## Claude Code

Claude Code reads a project-level `.mcp.json` file at the root of your repository, so the server is available to anyone working in that project. A remote server needs `"type": "http"`. Set `WHOSEESWHAT_TOKEN` in your environment to your token, so the file can be committed without it:

```json
{
  "mcpServers": {
    "digadop": {
      "type": "http",
      "url": "https://<your-gateway-host>/mcp",
      "headers": { "Authorization": "Bearer ${WHOSEESWHAT_TOKEN}" }
    }
  }
}
```

See [`examples/claude-code/.mcp.json`](../examples/claude-code/.mcp.json).

## Cursor

Cursor reads MCP server definitions from `.cursor/mcp.json` (per-project) or `~/.cursor/mcp.json` (global), using the same `mcpServers` shape:

```json
{
  "mcpServers": {
    "digadop": {
      "url": "https://<your-gateway-host>/mcp",
      "headers": { "Authorization": "Bearer <your-token>" }
    }
  }
}
```

See [`examples/cursor/mcp.json`](../examples/cursor/mcp.json).

## Notes for every client

- The entitlement gate runs both at tool discovery (`listTools`) and at call time, so a tool you are not entitled to is neither listed nor callable.
- Treat your Bearer token the way you would any other credential: never paste it into a chat, a ticket, a document, or a public repository.
